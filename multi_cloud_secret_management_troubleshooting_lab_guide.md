# Multi-Cloud Secret Management, Terraform, Kubernetes & Troubleshooting Lab Guide (Steps 1–5)

## Table of Contents

1. [Lab Overview & Architecture](#1-lab-overview--architecture)

2. [Security Design: Least Privilege, IAM Policies, Assume Role & Shell Hygiene](#2-security-design-least-privilege-iam-policies-assume-role--shell-hygiene)

3. [Step-by-Step Practical Walkthrough (Steps 1–5)](#3-step-by-step-practical-walkthrough-steps-15)

4. [Complete Troubleshooting, Debugging & Resolution Log](#4-complete-troubleshooting-debugging--resolution-log)

5. [End-to-End Cleanup & Verification Checklist](#5-end-to-end-cleanup--verification-checklist)

## 1. Lab Overview & Architecture

This lab demonstrates how to securely store, manage, provision, consume, and clean up sensitive secrets across multi-cloud and container environments:

* **AWS Secrets Manager & AWS KMS (`ap-south-1`):** Encrypted secret storage, rotation configuration, and retrieval using customer-managed KMS keys (`aws_kms_key`, `aws_kms_alias`) and Secrets Manager resources (`aws_secretsmanager_secret`, `aws_secretsmanager_secret_version`).

* **Google Cloud Secret Manager:** Centralized secret storage and CLI retrieval within GCP project `<GCP_PROJECT_ID>` using `gcloud`.

* **Terraform (`~/tf-secret-lab`):** Infrastructure as Code (IaC) provisioning and teardown with `sensitive = true` variables and KMS encryption.

* **Kubernetes:** Secret delivery/mounting into workloads and application-level consumption verification, followed by local cluster cleanup in Docker Desktop.

* **IAM & STS Security Model:** Base identity (`tf-base-user`) paired with target IAM role assumption (`aws sts assume-role`) for short-lived session credentials (`--duration-seconds 900`).

## 2. Security Design: Least Privilege, IAM Policies, Assume Role & Shell Hygiene

### 2.1 Why Base User + IAM Role Assumption Matters

* **Least Privilege & Blast Radius Reduction:** Instead of attaching broad administrative or direct KMS/Secrets Manager delete permissions to `tf-base-user`, permissions are scoped strictly to assuming a dedicated IAM role when privileged operations are required.

* **Short-Lived Temporary Credentials:** `aws sts assume-role --duration-seconds 900` issues temporary `AccessKeyId`, `SecretAccessKey`, and `SessionToken` values that expire automatically after 900 seconds (15 minutes).

* **Terraform State vs. Caller Identity:** Terraform does not lock destruction to the exact identity that created resources; `terraform destroy` evaluates `terraform.tfstate` and executes API calls using whichever AWS credentials/role are active in the current shell session.

### 2.2 IAM JSON Policies Used in the Lab

#### A. Base IAM User (`tf-base-user`) — Identity-Based Policy (Allow AssumeRole Only)

This policy is attached to `tf-base-user` so it can only assume the target lab role and cannot directly create, read, or delete KMS keys or secrets:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAssumeTerraformSecretLabRole",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::############:role/<TARGET_LAB_ROLE_NAME>"
    }
  ]
}

```

#### B. Target IAM Role (`<TARGET_LAB_ROLE_NAME>`) — Trust Relationship Policy

This trust policy allows `tf-base-user` inside the AWS account to assume the role via STS:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowBaseUserToAssumeRole",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::############:user/tf-base-user"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}

```

#### C. Target IAM Role (`<TARGET_LAB_ROLE_NAME>`) — Permissions Policy (Secrets Manager + KMS Encryption/Decryption/Rotation/Key Lifecycle)

This permissions policy grants the assumed role scoped access to manage Secrets Manager secrets (including rotation and deletion) and customer-managed KMS keys (encrypt, decrypt, describe, alias management, and scheduled key deletion). Notice the use of `key/*` in the KMS resource ARN so dynamically generated KMS keys across Terraform destroy/re-apply cycles are automatically covered:

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SecretsManagerLifecycleAndRotationAccess",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:CreateSecret",
        "secretsmanager:DescribeSecret",
        "secretsmanager:GetSecretValue",
        "secretsmanager:PutSecretValue",
        "secretsmanager:UpdateSecret",
        "secretsmanager:UpdateSecretVersionStage",
        "secretsmanager:RotateSecret",
        "secretsmanager:CancelRotateSecret",
        "secretsmanager:DeleteSecret",
        "secretsmanager:RestoreSecret",
        "secretsmanager:TagResource",
        "secretsmanager:UntagResource",
        "secretsmanager:GetResourcePolicy",
        "secretsmanager:ListSecrets",
        "secretsmanager:ListSecretVersionIds"
      ],
      "Resource": "arn:aws:secretsmanager:ap-south-1:############:secret:*"
    },
    {
      "Sid": "KMSKeyLifecycleEncryptDecryptAccess",
      "Effect": "Allow",
      "Action": [
        "kms:CreateKey",
        "kms:DescribeKey",
        "kms:GetKeyPolicy",
        "kms:GetKeyRotationStatus",
        "kms:EnableKeyRotation",
        "kms:DisableKeyRotation",
        "kms:ScheduleKeyDeletion",
        "kms:CancelKeyDeletion",
        "kms:Encrypt",
        "kms:Decrypt",
        "kms:ReEncrypt*",
        "kms:GenerateDataKey*",
        "kms:CreateAlias",
        "kms:DeleteAlias",
        "kms:UpdateAlias",
        "kms:ListAliases",
        "kms:ListResourceTags",
        "kms:TagResource",
        "kms:UntagResource"
      ],
      "Resource": [
        "arn:aws:kms:ap-south-1:############:key/*",
        "arn:aws:kms:ap-south-1:############:alias/*"
      ]
    }
  ]
}

```

### 2.3 Avoiding Plain-Text Secrets in Bash History & Session Cleanup

* Typing `export AWS_SECRET_ACCESS_KEY="..."` directly on the command line risks recording sensitive values in `~/.bash_history`.

* Prefer parsing `sts assume-role` JSON output programmatically into environment variables rather than pasting raw secret strings into commands.

* Always clear temporary credentials after completing work:

```
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN

```

> **Security Rule:** Never paste real AWS access keys, secret access keys, STS session tokens, GCP keys, account IDs, or raw secret values into chat logs, screenshots, or uncommitted files.

## 3. Step-by-Step Practical Walkthrough (Steps 1–5)

### Step 1: AWS Secrets Manager & KMS Verification

* Created a secret in **AWS Secrets Manager** and fetched/verified it via AWS CLI while confirming KMS encryption and IAM access controls.

### Step 2: Google Cloud Secret Manager (`gcloud`)

* Created a secret in **Google Cloud Secret Manager** under project `<GCP_PROJECT_ID>` and verified retrieval using `gcloud` CLI.

* Example secret deletion command format for test cleanup:

```
gcloud secrets delete <YOUR_SECRET_ID> --project=<GCP_PROJECT_ID>

```

### Step 3: Terraform with `sensitive = true` Variables & KMS (`~/tf-secret-lab`)

* Managed AWS secret and KMS resources declaratively in `~/tf-secret-lab`:

  * `aws_kms_key.secret_kms_key`

  * `aws_kms_alias.secret_kms_alias`

  * `aws_secretsmanager_secret.app_secret`

  * `aws_secretsmanager_secret_version.app_secret_version`

* Used `sensitive = true` on sensitive input variables so Terraform treats sensitive values carefully instead of printing them freely in standard outputs.

### Step 4: Kubernetes Secret Injection & Consumption

* Injected/mounted secrets into Kubernetes workloads (Pod / Secret / external secret flow) and verified that the application inside the container could read and consume the secret values.

### Step 5: Security Review, `terraform destroy` & Docker Desktop Cleanup

* Verified active state resources via `terraform state list` inside `~/tf-secret-lab`.

* Resolved CLI path/environment and IAM role permission issues prior to destruction.

* Executed `terraform destroy` to remove all 4 Terraform-managed AWS resources after reviewing the destruction plan.

* Stopped/removed the local Kubernetes cluster in Docker Desktop and verified kubeconfig context cleanup where applicable.

* Unset temporary AWS session environment variables.

## 4. Complete Troubleshooting, Debugging & Resolution Log

> **Note on Accuracy:** Every error, command, and resolution recorded below comes directly from verified troubleshooting steps in this lab, with sensitive account and key identifiers masked (`############` / `<KMS_KEY_ID>`).

### Issue 1: Dynamic KMS Key Recreation & Hardcoded KMS Key ARN Mismatch on Re-Apply / Plan

* **What Happened / Symptom:** Whenever Terraform destroyed and re-created infrastructure (`terraform apply` after `terraform destroy` or state changes), AWS generated a **brand-new KMS Key UUID** (`arn:aws:kms:ap-south-1:############:key/<NEW_KMS_KEY_ID>`). Subsequent `terraform plan` or `terraform apply` runs failed with `AccessDeniedException` on KMS operations (`kms:DescribeKey`, `kms:Encrypt`, `kms:Decrypt`, `kms:ScheduleKeyDeletion`), even though the policy previously worked.

* **Root Cause / Deep Technical Understanding:**
  1. **AWS KMS Deletion Waiting Period:** AWS KMS keys are **never deleted immediately**; `terraform destroy` schedules the old key for deletion (`PendingDeletion`, minimum 7 days waiting window). It cannot be reused or recreated with the same UUID.
  2. **New UUID on Every Apply:** On the next `terraform apply`, Terraform provisions a completely new `aws_kms_key` resource with a brand-new UUID.
  3. **Hardcoded Resource ARN Failure:** Because the IAM permissions policy initially referenced a hardcoded specific KMS Key ID (`arn:aws:kms:ap-south-1:############:key/<OLD_KMS_KEY_ID>`), the assumed role lost permission to manage or use the newly created KMS key.

* **Resolution & Policy Fix:**

  * Replaced the hardcoded KMS Key ID in the IAM permissions policy with a wildcard (`*`) scoped to the account and region (`arn:aws:kms:ap-south-1:############:key/*` and `arn:aws:kms:ap-south-1:############:alias/*`).

  * Configured `deletion_window_in_days = 7` on `aws_kms_key` in Terraform for clean teardown scheduling.

  * **Result:** Any new KMS key dynamically provisioned by Terraform is automatically authorized under the role's IAM policy without manual ARN updates after every `destroy`/`apply` cycle.

### Issue 2: `/google/bin/terraform` Wrapper Shadowing `/usr/bin/terraform` in Google Cloud Shell

* **What Happened / Symptom:** Even after installing Terraform via `apt` (`sudo apt install terraform`), running `terraform version` still displayed the wrapper message/instructions (such as `wget` installation guidance) instead of running the newly installed Terraform binary.

* **Root Cause / Debugging:** Checking `which terraform` and searching for `terraform` binaries showed `/google/bin/terraform` appearing ahead of `/usr/bin/terraform` in `PATH`. The `/google/bin/terraform` wrapper script intercepted `terraform` invocations first.

* **Commands Used to Diagnose & Fix:**

```
which -a terraform
find / -name "terraform" -type f 2>/dev/null

# Option A: Run the installed binary directly
/usr/bin/terraform version
/usr/bin/terraform state list

# Option B: Prepend /usr/bin to PATH for the current session
export PATH="/usr/bin:$PATH"
terraform version
terraform state list

```

* **Outcome:** Confirmed the 4 Terraform state resources (`aws_kms_alias.secret_kms_alias`, `aws_kms_key.secret_kms_key`, `aws_secretsmanager_secret.app_secret`, `aws_secretsmanager_secret_version.app_secret_version`) inside `~/tf-secret-lab`.

### Issue 3: `aws: command not found` & AWS CLI Binary Inside `~/tf-secret-lab/aws/dist/aws`

* **What Happened / Symptom:** After setting AWS environment variables in Cloud Shell and running `aws sts get-caller-identity`, the shell returned `aws: command not found`.

* **Root Cause / Debugging:** Searching for `aws` located the executable at `~/tf-secret-lab/aws/dist/aws` (from an extracted AWS CLI bundle inside `~/tf-secret-lab`), which was not in `PATH` (or in sessions where AWS CLI was not yet installed globally).

* **Commands Used to Diagnose & Fix:**

```
which aws || find / -name "aws" -type f 2>/dev/null

# Run directly from the extracted bundle path
~/tf-secret-lab/aws/dist/aws --version
~/tf-secret-lab/aws/dist/aws sts get-caller-identity

# Or symlink into /usr/local/bin so `aws` works globally in the session
sudo ln -sf ~/tf-secret-lab/aws/dist/aws /usr/local/bin/aws
aws --version
aws sts get-caller-identity

```

*(If installing AWS CLI v2 fresh in a clean shell:)*

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "/tmp/awscliv2.zip"
unzip -q /tmp/awscliv2.zip -d /tmp
sudo /tmp/aws/install
rm -rf /tmp/aws /tmp/awscliv2.zip
aws --version

```

### Issue 4: `Error: No valid credential sources found` & EC2 IMDS Metadata 404 on `terraform destroy`

* **What Happened / Symptom:** Running `terraform destroy` in Google Cloud Shell failed with:

```
Error: No valid credential sources found
│
│   with provider["registry.terraform.io/hashicorp/aws"],
│   on main.tf line 12, in provider "aws":
│   12: provider "aws" {
│
│ Please see https://registry.terraform.io/providers/hashicorp/aws
│ for more information about providing credentials.
│
│ Error: failed to refresh cached credentials, no EC2 IMDS role found, operation error ec2imds: GetMetadata, http response error StatusCode: 404, request to
│ EC2 IMDS failed

```

* **Root Cause / Debugging:** Google Cloud Shell does not automatically supply AWS credentials, and no static/session AWS environment variables were set yet. Terraform fell back to querying EC2 Instance Metadata Service (IMDS), which failed with HTTP `404`.

* **Commands Used to Diagnose & Fix:**

```
export AWS_ACCESS_KEY_ID="YOUR_ACCESS_KEY_ID"
read -s AWS_SECRET_ACCESS_KEY && export AWS_SECRET_ACCESS_KEY
export AWS_DEFAULT_REGION="ap-south-1"

```

### Issue 5: `AccessDeniedException` on `kms:DescribeKey` for `tf-base-user`

* **What Happened / Symptom:** Once `tf-base-user` credentials were exported and `terraform destroy` ran, Terraform failed while reading the KMS key (`<KMS_KEY_ID>`):

```
Error: reading KMS Key (<KMS_KEY_ID>): reading KMS Key (<KMS_KEY_ID>): operation error KMS: DescribeKey,
https response error StatusCode: 400, RequestID: <REQUEST_ID>, api error AccessDeniedException: User: arn:aws:iam::############:user/tf-base-user is not authorized to perform: kms:DescribeKey on resource: arn:aws:kms:ap-south-1:############:key/<KMS_KEY_ID> because no identity-based policy allows the kms:DescribeKey action

```

* **Root Cause / Debugging:** `arn:aws:iam::############:user/tf-base-user` did not have direct identity-based permission for `kms:DescribeKey` (nor direct broad permissions), because permissions were designed to flow through assuming the target IAM role.

* **Commands Used to Diagnose & Fix:**

```
CREDS=$(aws sts assume-role \
  --role-arn "arn:aws:iam::############:role/<TARGET_LAB_ROLE_NAME>" \
  --role-session-name "lab-cleanup-session" \
  --duration-seconds 900)

export AWS_ACCESS_KEY_ID=$(echo "$CREDS" | python3 -c "import sys,json; d=json.load(sys.stdin)['Credentials']; print(d['AccessKeyId'])")
export AWS_SECRET_ACCESS_KEY=$(echo "$CREDS" | python3 -c "import sys,json; d=json.load(sys.stdin)['Credentials']; print(d['SecretAccessKey'])")
export AWS_SESSION_TOKEN=$(echo "$CREDS" | python3 -c "import sys,json; d=json.load(sys.stdin)['Credentials']; print(d['SessionToken'])")

aws sts get-caller-identity
cd ~/tf-secret-lab
terraform destroy

```

* **Outcome:** All 4 AWS Terraform resources (`aws_kms_alias.secret_kms_alias`, `aws_kms_key.secret_kms_key`, `aws_secretsmanager_secret.app_secret`, `aws_secretsmanager_secret_version.app_secret_version`) were destroyed cleanly.

### Issue 6: Local Kubernetes Cluster Cleanup in Docker Desktop

* **What Happened / Symptom:** Needed to remove/stop the local Kubernetes cluster created in Docker Desktop during Step 5 cleanup, and observed `Stop` / `Create cluster` behavior in Docker Desktop's Kubernetes UI rather than a standalone `docker` CLI cluster-delete subcommand.

* **Root Cause / Debugging:** Docker Desktop's built-in Kubernetes cluster is managed through Docker Desktop's Kubernetes settings (`Stop` / `Create cluster`), while `kubectl config` manages local kubeconfig contexts/clusters/users (and `kind` / `minikube` use their own CLI delete commands if used).

* **Commands Used to Diagnose & Fix:**

```
# Inspect and optionally clean up local kubeconfig entries if present
kubectl config get-contexts
kubectl config get-clusters
kubectl config delete-context docker-desktop
kubectl config delete-cluster docker-desktop
kubectl config unset users.docker-desktop

```

* **Outcome:** Docker Desktop Kubernetes cluster was stopped/removed so no local test cluster remained active.

### Additional Notes Section for Earlier Steps (Steps 1–4)

*(Use this block to append any exact error outputs from Steps 1–4 saved in your local notes or screenshots:)*

* **Step 1 (AWS Secrets Manager / CLI):** `<Paste exact error or note if needed>`

* **Step 2 (GCP Secret Manager / `gcloud`):** `<Paste exact error or note if needed>`

* **Step 3 (Terraform KMS / `sensitive = true`):** `<Paste exact error or note if needed>`

* **Step 4 (Kubernetes Secret Injection / Consumption):** `<Paste exact error or note if needed>`

## 5. End-to-End Cleanup & Verification Checklist

* \[x\] Terraform resources destroyed via `terraform destroy` (`aws_kms_alias`, `aws_kms_key`, `aws_secretsmanager_secret`, `aws_secretsmanager_secret_version`).

* \[x\] Docker Desktop Kubernetes cluster stopped/removed.

* \[ \] Temporary AWS credentials unset in active shell (`unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN`).

* \[ \] Any leftover GCP test secrets deleted (`gcloud secrets delete <YOUR_SECRET_ID> --project=<GCP_PROJECT_ID>`).