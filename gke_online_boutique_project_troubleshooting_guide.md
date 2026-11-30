# Project Track: GKE Microservices Deployment, Fault Isolation & Troubleshooting (Online Boutique)

> **Project Objective:** Gain practical, hands-on experience deploying a multi-service application on **Google Kubernetes Engine (GKE)**, validating end-to-end user workflows, testing fault isolation and Kubernetes self-healing, and documenting troubleshooting behaviors for Cloud DevOps readiness.

---

## 1. Environment Setup & Initial Deployment

### Step-by-Step Workflow Executed
1. **Cluster Provisioning & Connection:**
   * Created a **Google Kubernetes Engine (GKE)** cluster.
   * Opened **Google Cloud Shell** and connected `kubectl` to the target GKE cluster.
2. **Workspace & Repository Setup:**
   * Created a dedicated working directory (`raj`) inside Cloud Shell.
   * Cloned Google Cloud's **`microservices-demo` (Online Boutique)** repository into the `raj` directory.
3. **Manifest Deployment:**
   * Navigated to the `release` directory containing the Kubernetes release manifest YAML.
   * Applied the manifest to the cluster:
     ```bash
     kubectl apply -f <manifest-file>.yaml
     ```
4. **Resource Creation Verified:**
   * Kubernetes created the full set of microservice **Deployments**, **Pods**, and **Services**—from `adservice`, `cartservice`, and `checkoutservice` through `paymentservice`, `shippingservice`, and `frontend`.

---

## 2. End-to-End Application Verification

### User Journey Validation via External IP
1. Retrieved the `frontend` `LoadBalancer` **External IP** from the cluster Services (`kubectl get svc`).
2. Opened the storefront UI in a browser using the External IP.
3. Executed a complete purchase workflow:
   * Browsed the product catalog and selected **Sunglasses**.
   * Added **2 quantities** of Sunglasses to the cart (`cartservice`).
   * Proceeded to checkout (`checkoutservice`), verified shipping (`shippingservice`), and submitted payment (`paymentservice`).
   * Confirmed the **"Your order is complete"** screen, proving inter-service communication across all microservices was functioning properly.

---

## 3. Hands-On Troubleshooting & Fault Isolation Experiments

### Experiment 1: Deleting a Single `paymentservice` Pod (`kubectl delete po`)

* **Goal:** Observe how killing one microservice Pod affects the rest of the application and how Kubernetes responds.
* **Commands Executed:**
  ```bash
  kubectl get po
  kubectl delete po <paymentservice-pod-name>
  ```
* **Observed Behavior:**
  1. **Fault Isolation:** `frontend`, `productcatalogservice`, and `cartservice` remained up and responsive—users could still browse products and add items to the cart.
  2. **Transient Error (`500 Internal Server Error`):** Quickly attempting checkout/payment before the replacement Pod became ready resulted in a **`500 Internal Server Error`** because `checkoutservice` could not reach a ready `paymentservice` endpoint.
  3. **Kubernetes Self-Healing:** Within seconds, the `paymentservice` `Deployment` (via `ReplicaSet`) automatically created a new `paymentservice` Pod. Once the new Pod reached `Running`/`Ready` state and registered with the `Service`, refreshing the UI restored normal payment functionality.
* **Key Takeaway (Replicas & Availability):**
  * With `replicas: 1`, Pod replacement creates a brief window where requests can fail with `500 Internal Server Error`.
  * Configuring **multiple replicas** (e.g., `replicas: 2` or `3`) alongside proper `readinessProbe` checks keeps healthy Pods serving traffic while a failed Pod is replaced—minimizing user-facing downtime.

---

### Experiment 2: Deleting the `paymentservice` Deployment (`kubectl delete deploy`)

* **Goal:** Understand the difference between deleting a `Pod` vs. deleting its managing `Deployment`, and verify what happens to the corresponding `Service`.
* **Commands Executed:**
  ```bash
  kubectl get deploy
  kubectl delete deploy paymentservice
  ```
* **Observed Behavior:**
  1. **Permanent Pod Removal (Until Re-applied):** Deleting the `Deployment` terminated the `paymentservice` ReplicaSet and Pods, and **no replacement Pods were created** because the managing controller no longer existed.
  2. **`Service` Remained Intact:** The `paymentservice` `Service` object (`ClusterIP`) was **not deleted** because a `Service` is an independent Kubernetes resource not managed by a `Deployment`—it simply had zero backing Pods/endpoints.
  3. **Persistent Failure:** Attempting checkout/payment on the UI consistently returned **`500 Internal Server Error`** and did not self-recover until the `Deployment` was re-applied.

---

## 4. Recovery & Declarative State Verification (`kubectl apply`)

### Re-applying the Manifest
* **Action Taken:** Re-ran `kubectl apply -f <manifest-file>.yaml` to restore the missing `paymentservice` resources.
* **Observed Behavior & Key Insights:**
  1. **Declarative Reconciliation:** Kubernetes detected that the `paymentservice` `Deployment` was missing and recreated it along with fresh `paymentservice` Pods.
  2. **IP & Service Preservation:**
     * Existing `Service` objects were untouched—preserving internal **`ClusterIP`** addresses and keeping the **`frontend` `LoadBalancer` External IP unchanged**.
     * *Important distinction:* `ClusterIP` belongs to a **`Service`** object, not a `Deployment`. Since `paymentservice`'s `Service` was never deleted, its `ClusterIP` remained the same; only its `Deployment` and Pods were recreated.
  3. **Full Service Restoration:** Verified via the same External IP that checkout and payment worked smoothly again.

---

## 5. Summary Cheat Sheet (Quick Recap)

| Action / Concept | What Happens in Kubernetes | Impact on Application |
| :--- | :--- | :--- |
| **`kubectl delete po <pod>`** | `Deployment` detects missing replica and auto-creates a new Pod (**Self-Healing**). | Brief `500 Internal Server Error` if hit during pod startup (with 1 replica); auto-recovers in seconds. |
| **Multiple Replicas (`replicas: 2+`)** | `Service` routes traffic only to healthy/ready Pods while failed Pod is replaced. | Prevents single-pod crash downtime; keeps service responsive. |
| **`kubectl delete deploy <name>`** | Deletes ReplicaSet & Pods; **no auto-recreation**. `Service` remains intact with 0 endpoints. | Persistent `500 Internal Server Error` on dependent flows until `Deployment` is re-applied. |
| **`kubectl apply -f <manifest>`** | Reconciles desired state: recreates missing `Deployment`/Pods; preserves existing `Services` & IPs. | Restores full functionality without changing `ClusterIP`s or `frontend` External IP. |