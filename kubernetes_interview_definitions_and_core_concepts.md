# Kubernetes (K8s) Interview Definitions & Core Concepts

## 1. What is Kubernetes (K8s) & How Was It Created?

* **Definition:** Kubernetes (often abbreviated as **K8s**) is an open-source container orchestration platform used to automate the deployment, scaling, networking, and lifecycle management of containerized applications across a cluster of machines.
* **Origin / Creation:** It was originally designed and built by **Google**, drawing on over a decade of internal experience running massive production workloads on their internal cluster management system called **Borg**. Google open-sourced Kubernetes in **2014** and later donated it to the **Cloud Native Computing Foundation (CNCF)**, where it became its first graduated project.

---

## 2. Core Principles to Remember in K8s

These four foundational principles define how Kubernetes operates:

1. **Declarative Configuration:** You define *what* you want (the desired state in YAML/JSON) rather than *how* to do it step-by-step.
2. **Desired State vs. Current State:** Kubernetes continuously runs reconciliation loops to ensure the actual cluster state matches your declared desired state.
3. **Immutable Infrastructure & Ephemeral Pods:** Pods are disposable and can be replaced at any time with new IP addresses—you never rely on a single Pod's IP directly; you use Services.
4. **Label-Driven Loose Coupling:** Resources like Deployments and Services connect to Pods dynamically using **Labels and Selectors**, rather than hardcoded names or IPs.

---

## 3. Key Features of Kubernetes

* **Automated Rollouts & Rollbacks:** Gradually updates application versions with zero downtime and automatically rolls back if health checks fail.
* **Self-Healing:** Automatically restarts failed containers, replaces unresponsive Pods, and reschedules workloads from dead nodes onto healthy nodes.
* **Horizontal Auto-Scaling:** Scales applications up or down automatically based on CPU, memory, or custom metrics using the Horizontal Pod Autoscaler (HPA).
* **Service Discovery & Load Balancing:** Assigns stable DNS names and virtual IPs to groups of Pods and distributes traffic across healthy instances.
* **Secret & Configuration Management:** Separates application configuration (`ConfigMaps`) and sensitive credentials (`Secrets`) from container images so images remain portable.
* **Storage Orchestration:** Dynamically mounts local, cloud block storage (e.g., AWS EBS, GCP Persistent Disk), or network storage systems into Pods.

---

## 4. Kubernetes Cluster Architecture: Control Plane vs. Worker Node

A Kubernetes cluster consists of a **Control Plane (Master)** that manages the cluster and **Worker Nodes** that run the actual applications.

### What is the Control Plane (Master)?
The **Control Plane** is the brain of the cluster responsible for global decision-making, scheduling, maintaining cluster state, and responding to cluster events. Its four core components are:

* **`kube-apiserver`:** The central entry point for all REST/CLI (`kubectl`) requests; validates and processes cluster operations.
* **`etcd`:** A distributed, consistent key-value database that stores the entire cluster state and configuration (the single source of truth).
* **`kube-scheduler`:** Watches for newly created Pods with no assigned node and selects the optimal Worker Node based on resource availability and scheduling constraints.
* **`kube-controller-manager`:** Runs background control loops (such as the Node Controller and ReplicaSet Controller) to drive current state toward desired state.

### What is a Node (Worker Node)?
A **Node** is a physical or virtual machine in a Kubernetes cluster that provides the compute, memory, and networking resources required to run application workloads (Pods). Each Worker Node runs three key components:

* **`kubelet`:** The node agent that communicates with the API Server, ensures containers described in PodSpecs are running and healthy, and reports node/Pod status back.
* **`kube-proxy`:** Maintains network rules (`iptables` / `IPVS`) on the node so traffic destined for a Service is properly routed to backend Pods.
* **Container Runtime:** The underlying software (such as `containerd` or CRI-O) responsible for pulling container images and running containers.

### Control Plane (Master) vs. Worker Node

| Aspect | Control Plane (Master) | Worker Node |
| :--- | :--- | :--- |
| **Primary Role** | Orchestration, scheduling, state management | Running actual containerized applications |
| **Core Components** | API Server, etcd, Scheduler, Controller Manager | kubelet, kube-proxy, Container Runtime |
| **User Workloads** | Does not run regular application Pods (tainted by default) | Hosts all application Pods |

---

## 5. Core Kubernetes Concepts

* **Namespaces:** Virtual clusters within a single physical Kubernetes cluster used to logically isolate resources, enforce access controls (RBAC), and manage resource quotas across teams or environments (e.g., `dev`, `staging`, `prod`).
* **Pods:** The smallest deployable compute unit in Kubernetes. A Pod encapsulates one or more tightly coupled containers that share the same network namespace (IP address and port space) and storage volumes.
* **Services:** An abstraction that defines a logical set of Pods (via label selectors) and provides a stable virtual IP address and DNS name to access them—supporting internal communication (`ClusterIP`) as well as external exposure (`NodePort`, `LoadBalancer`).
* **ReplicaSets (and Deployments):** A **ReplicaSet** ensures that a specified number of identical Pod replicas are running at any given time for high availability. In practice, we manage ReplicaSets through a **Deployment**, which adds declarative updates, rolling deployments, and rollback capabilities on top of ReplicaSets.