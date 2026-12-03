# AWS VPC Deployment & Real-World Troubleshooting with Terraform

This document captures the end-to-end hands-on workflow, architecture verification, and real-world troubleshooting steps executed while provisioning an AWS VPC infrastructure using Terraform modules (as foundational networking for AWS EKS and related cloud workloads).

---

## 1. Objective & Prerequisites

### Objective
* Transition from manual resource creation to **modular Infrastructure as Code (IaC)** using the official `terraform-aws-modules/vpc/aws` module.
* Provision a multi-Availability Zone (`us-west-2`) VPC with Public Subnets, Private Subnets, an Internet Gateway, NAT Gateways, and a Virtual Private Gateway.
* Diagnose, troubleshoot, and resolve real-world Terraform initialization and apply errors.
* Validate network routing and perform safe teardown (`terraform destroy`) to prevent unnecessary cloud billing.

### Prerequisites (Already Configured)
* An AWS IAM user with programmatic access configured for Terraform execution.
* Terraform CLI and Git Bash / Terminal environment set up locally.
* Foundational AWS resources (such as EC2/IAM prerequisites and S3/EKS lab context) prepared prior to VPC modularization.

---

## 2. Modular VPC Configuration (`main.tf`)

Instead of manually defining individual `aws_vpc`, `aws_subnet`, `aws_internet_gateway`, `aws_nat_gateway`, and `aws_route_table` resources, the official community VPC module was adopted to standardize network provisioning:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.28"
    }
  }

  required_version = ">= 0.14.9"
}

provider "aws" {
  region = "us-west-2"
}

module "vpc" {
  source = "terraform-aws-modules/vpc/aws"

  name = "my-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["us-west-2a", "us-west-2b", "us-west-2c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

  enable_nat_gateway = true
  enable_vpn_gateway = true

  tags = {
    Terraform   = "true"
    Environment = "dev"
  }
}
```

---

## 3. Troubleshooting Log: Errors, Root Causes & Resolutions

During the lifecycle of initializing and applying the configuration, three distinct issues occurred. Below is the step-by-step diagnostic trace of how each issue was identified and resolved.

---

### Issue 1: Provider Version Constraint Conflict During `terraform init`

#### Symptom / Error
When running `terraform init` with `version = "~> 3.27"` in `required_providers`, Terraform failed to resolve compatible plugin versions, reporting a conflict between `~> 3.27` and `>= 6.28.0`.

#### Root Cause Analysis
1. **Misconception of `~>` (Pessimistic Constraint Operator):** `~> 3.27` does **not** mean "any version greater than 3.26." It strictly allows `>= 3.27.0` and `< 4.0.0` (minor/patch upgrades within major version `3` only).
2. **Module Dependency Requirement:** Because `module "vpc"` did not pin an older version, Terraform fetched the latest module release (`6.9.0`), which internally requires `hashicorp/aws >= 6.28.0`.
3. **Impossible Intersection:** No single AWS provider version can simultaneously satisfy `< 4.0.0` and `>= 6.28.0`.

#### Resolution Steps
1. Updated `required_providers` in `main.tf` from `version = "~> 3.27"` to:
   ```hcl
   version = "~> 6.28"
   ```
2. Executed `terraform init -upgrade` so Terraform ignored outdated constraints in `.terraform.lock.hcl`, downloaded the compatible `hashicorp/aws` provider, and updated the lock file.

---

### Issue 2: Cross-Region Availability Zone Mismatch During `terraform apply`

#### Symptom / Error
After running `terraform apply` and confirming with `yes`, Terraform created the VPC (`my-vpc`), but failed midway during subnet creation with the following AWS API error:

```text
Error: creating EC2 Subnet: operation error EC2: CreateSubnet, https response error StatusCode: 400, 
RequestID: 5e049419-2219-49c2-94b0-a8cbe91fa3a7, api error InvalidParameterValue: 
Value (eu-west-1c) for parameter availabilityZone is invalid. 
Subnets can currently only be created in the following availability zones: us-west-2a, us-west-2b, us-west-2c, us-west-2d.
```

#### Root Cause Analysis
* The AWS provider was configured for `region = "us-west-2"` (Oregon), whereas the `azs` list inside `module "vpc"` still contained `eu-west-1` Availability Zones from a sample template.
* **Important State Behavior Verified:** Terraform does **not** automatically roll back resources created prior to an error. Because `my-vpc` had already finished creating before `CreateSubnet` failed, `my-vpc` remained recorded in `terraform.tfstate` and existed in AWS.

#### Resolution Steps
1. Replaced the `eu-west-1` entries in `azs` with valid `us-west-2` Availability Zones in `main.tf`.
2. Verified that `terraform init` did **not** need to be re-run since no providers or modules were added/changed.
3. Executed `terraform apply` directly—Terraform read `terraform.tfstate`, preserved the existing `my-vpc` without recreating it, and proceeded to create only the missing subnets and dependent resources.

---

### Issue 3: Duplicate Availability Zone Mapping (`us-west-2b` Used Twice)

#### Symptom / Observation
While updating `azs`, a typo occurred where `"us-west-2b"` was entered twice instead of `"us-west-2c"`:
```hcl
azs = ["us-west-2a", "us-west-2b", "us-west-2b"]
```
As a result, Terraform created **two private subnets and two public subnets in `us-west-2b`**, and **none in `us-west-2c`**.

#### Root Cause Analysis
* The VPC module maps subnets by list index (`azs[0]`, `azs[1]`, `azs[2]`). Having `"us-west-2b"` at both index `1` and index `2` placed two pairs of subnets in the same AZ, reducing fault tolerance across three AZs.
* In AWS, an existing subnet's Availability Zone cannot be modified in-place; it must be replaced (`destroy and then create`).

#### Resolution Steps
1. Corrected index `2` in `main.tf` to `"us-west-2c"`:
   ```hcl
   azs = ["us-west-2a", "us-west-2b", "us-west-2c"]
   ```
2. Ran `terraform plan` to confirm that Terraform would **replace (`-/+`)** only the third (`index 2`) public and private subnets from `us-west-2b` to `us-west-2c`, rather than leaving extra duplicate subnets behind.
3. Applied the change with `terraform apply` and verified even distribution across `us-west-2a`, `us-west-2b`, and `us-west-2c`.

---

## 4. Architecture & AWS Console Verification

After a clean `terraform apply`, the resulting infrastructure was verified in the AWS Management Console (`us-west-2` region):

| Component | Count Created | Where It Lives / Scope | Role & Verification in AWS Console |
| :--- | :---: | :--- | :--- |
| **VPC (`my-vpc`)** | **1** | Regional (`us-west-2`, `10.0.0.0/16`) | Verified under **VPC > Your VPCs**. |
| **Public Subnets** | **3** | 1 per AZ (`2a`, `2b`, `2c`) | Associated with Public Route Table (`0.0.0.0/0` $\rightarrow$ `igw-...`). Hosts NAT Gateways / public-facing entry points. |
| **Private Subnets** | **3** | 1 per AZ (`2a`, `2b`, `2c`) | Associated with Private Route Tables (`0.0.0.0/0` $\rightarrow$ `nat-...`). Isolates backend workloads/nodes from direct inbound internet access. |
| **Internet Gateway (IGW)** | **1** | Attached to `my-vpc` | Automatically provisioned by the VPC module (`create_igw = true` by default). Enables public internet connectivity for Public Subnets. |
| **NAT Gateways + EIPs** | **3** | Placed inside **Public Subnets** (1 per AZ) | Created because `enable_nat_gateway = true` (with default `single_nat_gateway = false`). Provides **outbound-only** internet access for Private Subnets per AZ for high availability. |
| **Virtual Private Gateway** | **1** | Attached to `my-vpc` | Created because `enable_vpn_gateway = true`. Verified under **VPC > Virtual private gateways**. |

### Key Architectural Takeaways
* **Internet Gateway vs. NAT Gateway:** An **Internet Gateway** (1 per VPC) handles bidirectional internet traffic for **Public Subnets**. A **NAT Gateway** resides in a **Public Subnet** with an Elastic IP and allows resources in **Private Subnets** to initiate **outbound** internet connections (e.g., OS updates, package downloads) without exposing them to inbound internet traffic.
* **Route Tables Define Subnet Type:** Both Public and Private Route Tables share the `10.0.0.0/16 -> local` route for internal VPC communication, while `0.0.0.0/0` points to `igw-...` for Public Subnets and `nat-...` for Private Subnets.
* **Plan vs. Apply Safety:** `terraform plan` is strictly a read-only dry run; actual AWS resources are provisioned only after `terraform apply` is confirmed with `yes`.

---

## 5. Cost Management & Cleanup (`terraform destroy`)

Because **3 NAT Gateways** (along with Elastic IPs) and a **Virtual Private Gateway** incur hourly charges while active, the practice environment was cleanly decommissioned after verification:

```bash
terraform destroy
```
1. Reviewed the destruction plan (`Plan: 0 to add, 0 to change, X to destroy`).
2. Confirmed with `yes` and waited for Terraform to remove NAT Gateways, Elastic IPs, Subnets, Route Tables, Gateways, and `my-vpc` in dependency order.
3. Verified in the AWS Console (`us-west-2`) that all lab resources were removed to avoid ongoing billing.