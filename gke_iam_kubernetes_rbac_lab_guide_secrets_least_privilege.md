# GKE Security Lab: GCP IAM vs. Kubernetes RBAC (Secrets & Least Privilege)

## 📌 Lab Overview
The objective of this hands-on lab is to practically understand and troubleshoot the **Principle of Least Privilege** in **Google Kubernetes Engine (GKE)**. In this walkthrough, we test how **GCP IAM Roles** (`Admin`, `Browser`, `Reader`) and **Kubernetes RBAC (`Role` & `RoleBinding`)** interact, and observe real-world behaviors such as session/token caching, `403` permission errors, and the distinction between `get` and `list` verbs.

### 🛠️ Lab Environment
- **Cluster Name:** `rbac-test` (Zonal GKE Cluster)
- **Location / Region:** `us-east4`
- **Target Namespace:** `dev-test`
- **Test Secret:** `my-secret`
- **Primary Admin Account:** Main GCP Project Owner/Admin
- **Secondary Test User:** `rajdevrala@gmail.com`
- **Manifest Repository:** GitHub (`rbac-test`)

---

## 🚀 Phase 1 & 2: Cluster, Namespace & Secret Verification (Admin Account)

First, using the primary administrator account, we connected to the `rbac-test` cluster and verified the `dev-test` namespace and test secret.

### 🔍 Troubleshooting Moment #1: `NotFound` Error & Missing Namespace Flag
1. **Incorrect Secret Name / Missing Namespace:**
   Running `kubectl get secret` without specifying `-n dev-test` or querying a non-existent secret name returned a `NotFound` error—indicating a resource/namespace lookup mismatch rather than an authorization failure.
2. **Base64 Decoding & Terminal Prompt Formatting:**
   After specifying `-n dev-test`, the secret values were decoded:
   ```bash
   kubectl get secret my-secret -n dev-test -o jsonpath='{.data.username}' | base64 --decode; echo
   kubectl get secret my-secret -n dev-test -o jsonpath='{.data.password}' | base64 --decode; echo
   ```
   > **💡 Key Takeaway:** Running `base64 --decode` without `; echo` causes the shell prompt (`username@cloudshell:~$`) to appear immediately after the decoded string on the same line because Kubernetes secret values do not include a trailing newline (`\n`).

---

## 🔐 Phase 3: Testing GCP IAM Roles on Secondary User (`rajdevrala@gmail.com`)

### Step 1: Granting GCP Admin Role
- **Action:** From the main admin account, `rajdevrala@gmail.com` was granted GCP IAM **Admin** access.
- **Observation:** The secondary user connected to the GKE cluster via Cloud Shell, fetched `my-secret` in `dev-test`, and decoded both the username and password using `base64 --decode`.
- **Security Takeaway:** Granting broad GCP-level Admin permissions exposes sensitive secrets and workloads across the entire cluster, violating the Principle of Least Privilege.

---

### Step 2: Downgrading Role from `Admin` to `Browser` (`roles/browser`)
- **Action:** From the main admin account, the user's IAM role was edited from **Admin** down to **Basic -> Browser** (`roles/browser`).

#### 🔍 Troubleshooting Moment #2: Secret Still Accessible in Existing Session!
- **Observation:** Immediately after changing the IAM role to `Browser`, running the secret-fetch command inside the secondary user's *already open* Cloud Shell session **still successfully decoded the password!**
- **Root Cause:**
  1. **Active Session & Cached Credentials:** The existing Cloud Shell session still held an active OAuth/IAM access token and pre-populated `~/.kube/config`.
  2. **IAM Propagation & Token TTL:** GCP IAM role changes and cached tokens do not instantly invalidate existing in-flight sessions until a fresh authentication/credential flow is initiated.

#### 🔍 Troubleshooting Moment #3: Closing & Reopening Cloud Shell (`403 Forbidden`)
- **Action:** The secondary user's Cloud Shell session was closed and reopened to force a fresh session, followed by an attempt to connect to the cluster.
- **Exact Error Received:**
  ```text
  ERROR: (gcloud.container.clusters.get-credentials) ResponseError: code=403, message=Required "container.clusters.get" permission(s) for "projects/project-3d4a341c-9414-42a7-984/locations/us-east4/clusters/rbac-test". This command is authenticated as rajdevrala@gmail.com which is the active account specified by the [core/account] property.
  ```
- **Root Cause & Takeaway:**
  - GCP's **`Browser` (`roles/browser`)** role only allows browsing basic project/resource hierarchy metadata—it does **not** grant `container.clusters.get` permissions required to fetch GKE cluster credentials.
  - To immediately revoke a user's access in production, editing your own local `kubeconfig` has no effect (each user maintains their own local `kubeconfig`); instead, you must **remove/downgrade their GCP IAM role** and **delete/update their Kubernetes `RoleBinding`**.

---

### Step 3: Assigning GCP `Reader` / Viewer Access
- **Action:** `rajdevrala@gmail.com` was granted minimal GCP **Reader** (cluster viewer) access so the user could authenticate to the cluster, without inheriting cluster-wide secret access.
- **Observation:** `gcloud container clusters get-credentials` succeeded, but attempting to read secrets in `dev-test` was blocked by the Kubernetes API Server:
  ```text
  kubectl get secret -n dev-test
  Error from server (Forbidden): secrets is forbidden: User "rajdevrala@gmail.com" cannot list resource "secrets" in API group "" in the namespace "dev-test": default: requires one of ["container.secrets.list"] permission(s) in Cloud IAM or a Kubernetes RBAC role with verb "list" for resource "secrets". (Error ID: CiQwMWEyM2EwNC01ZjE5LTc3YjEtOGNmNi1jM2UwZjQzZWY0OTASAA==)
  ```
- **Architecture Decision (Best Practice):**
  - Granting broad secret permissions at the GCP IAM level exposes secrets across all namespaces and clusters in the project.
  - Best practice is to grant **minimal GCP IAM access** to reach the cluster, and enforce fine-grained, namespace-scoped permissions using **Kubernetes RBAC (`Role` + `RoleBinding`)**.

---

## ⚙️ Phase 4: Implementing Kubernetes RBAC via GitHub Manifests

### 1. Repository & `.gitignore` Best Practice
- Created a public GitHub repository (`rbac-test`) to store `role.yaml` and `rolebinding.yaml`.
- Configured `.gitignore` patterns (`*secret*.yaml`, `*secret*.yml`, `*.env`) to ensure raw or base64-encoded secrets are never committed to Git, while keeping declarative RBAC manifests version-controlled.

### 2. RBAC Manifests (`role.yaml` & `rolebinding.yaml`)

#### `role.yaml`
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: secret-reader
  namespace: dev-test
rules:
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["my-secret"]
  verbs: ["get"]
```

#### `rolebinding.yaml`
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-secrets-binding
  namespace: dev-test
subjects:
- kind: User
  name: rajdevrala@gmail.com
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```
> **💡 Key Concept:** A `RoleBinding` explicitly binds **allowed users (`subjects`)** to a `Role`. Because Kubernetes RBAC operates on a **Default Deny** model, any user omitted from a `RoleBinding` is automatically denied access.

### 3. Applying Directly from GitHub Raw URLs
```bash
kubectl apply -f https://raw.githubusercontent.com/<username>/rbac-test/main/role.yaml
kubectl apply -f https://raw.githubusercontent.com/<username>/rbac-test/main/rolebinding.yaml
```
- **Verification:** Applying manifests via a raw URL does not save local files in Cloud Shell (`ls` will not show them); instead, the resources are stored directly as API objects inside the target namespace (`dev-test`):
  ```bash
  kubectl get roles -n dev-test
  kubectl get rolebindings -n dev-test
  ```

---

## 🧪 Phase 5: Deep RBAC Troubleshooting (`get` vs `list` Verb)

### 🔍 Troubleshooting Moment #4: Missing `-n dev-test` Flag
- After applying the RBAC manifests, running `kubectl get secrets` without `-n dev-test` checked the `default` namespace and returned a `Forbidden` error.

### 🔍 Troubleshooting Moment #5: `get` Verb vs. `list` Verb on `secrets`
- When the secondary user ran `kubectl get secret -n dev-test` (without specifying the secret's name), Kubernetes returned:
  ```text
  kubectl get secret -n dev-test
  Error from server (Forbidden): secrets is forbidden: User "rajdevrala@gmail.com" cannot list resource "secrets" in API group "" in the namespace "dev-test": default: requires one of ["container.secrets.list"] permission(s) in Cloud IAM or a Kubernetes RBAC role with verb "list" for resource "secrets". (Error ID: CiQwMWEyM2EzYi0wODEzLTdkZjYtOGE1Mi00MzVmNmYxNzdkM2ESAA==)
  ```
- **Why This Happened & Resolution:**
  - **`list` verb:** Running `kubectl get secret -n dev-test` or `kubectl get secrets -n dev-test` without a specific object name is treated by the Kubernetes API Server as a collection query requiring the **`list`** verb.
  - **`get` verb:** Explicitly querying the authorized resource by name succeeds with only `verbs: ["get"]` and `resourceNames: ["my-secret"]`:
    ```bash
    kubectl get secret my-secret -n dev-test
    ```
  - This enforces strict least privilege: the user cannot enumerate all secrets in the namespace, but can read the single secret explicitly granted to them.

---

## ✅ Summary of Key Takeaways
1. **IAM vs. RBAC Separation:** Use GCP IAM to control cluster-level entry and Kubernetes RBAC (`Role` + `RoleBinding`) to enforce granular permissions inside specific namespaces.
2. **Session & Token Behavior:** Always account for active tokens and cached Cloud Shell credentials when testing IAM role downgrades.
3. **`get` vs. `list` Precision:** Combining `verbs: ["get"]` with `resourceNames` prevents users from listing all resources in a namespace while allowing targeted reads.
4. **GitOps Hygiene:** Version-control RBAC manifests in GitHub while using `.gitignore` to keep secret manifests out of source control.