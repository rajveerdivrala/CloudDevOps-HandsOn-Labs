# Cloud DevOps Learning Notes: Kubernetes Manifests, Deployment, Service, ServiceAccount & End-to-End App Flow

> **Learner Context:** Transitioning into Cloud DevOps (L2/L3 target) from a non-IT background (German language support, database queries, and content/threat security UI tools), focusing on building strong fundamentals step-by-step with practical examples and clear recaps.

---

## 1. What is `release/manifest.yaml` and Why Does It Exist?

### Source Code vs. `release/manifest.yaml`
* **Source Code (`src/`):** Contains how the application itself is written (business logic, APIs, routes, dependencies for microservices like `order-service`, `payment-service`, `adservice`, `frontend`, `catalog`).
* **`release/manifest.yaml`:** Contains the declarative **Kubernetes YAML resource definitions** for a release—telling Kubernetes what objects to create and how to run/wire them. It is **not** merely a plain list of service names; it holds full resource specifications (`apiVersion`, `kind`, `metadata`, `spec`), often separated by `---` inside a multi-document YAML file.

### Why `release/manifest.yaml` is Created
1. **Reproducible, Versioned Releases:** Pins specific image tags/versions and configurations so the same release deploys consistently.
2. **Single-Command Apply & Rollbacks:** Can be applied cleanly (e.g., `kubectl apply -f release/manifest.yaml`) and tracked/diffed across versions in Git.
3. **Separation of Build vs. Deployment:** Packaging/building happens during build/CI, while Kubernetes applies the declarative state to the cluster.

### Key Checks Before Applying a Release Manifest
1. **Target `namespace`** (where resources are created).
2. **Container `image` tags** (exact version being rolled out).
3. **RBAC / `Service` / `Ingress` / security changes** (permissions, networking, or exposure impacts).

---

## 2. How Source Code Connects to Kubernetes & How It Runs

### The End-to-End Build-to-Pod Flow
1. **Code + `Dockerfile` in Git / Repo:** The developer writes service code (e.g., `src/adservice` or `payment-service`) and places a `Dockerfile` alongside it.
   * **Important distinction:** `Dockerfile` does **not** contain the application source code itself—it is a set of **build instructions** (copying files, setting up runtime/dependencies, defining how the app starts).
2. **Build & Push Container Image:** Building the `Dockerfile` (via Docker / CI pipeline) produces a **Container Image** (e.g., `us-central1-docker.pkg.dev/online-boutique-ci/microservices-demo/adservice:v0.10.7`) and pushes it to a container registry (like Docker Hub or Artifact Registry).
3. **Reference Image in `Deployment`:** Inside the `Deployment` YAML under `spec.template.spec.containers`, the `image:` field points to that built container image.
   * **Important distinction:** Container images package code and runtime dependencies, while environment-specific settings (like `PORT`, config values, or secrets) are commonly passed via `env`, `ConfigMap`, or `Secret`.
4. **Apply to Cluster with `kubectl`:**
   ```bash
   kubectl apply -f manifest.yaml
   ```
   Kubernetes API Server records the desired state, controllers/scheduler place the **Pod**, and `kubelet` pulls the image and starts the **Container** running the application code.

### Helpful `kubectl` Commands to Inspect & Troubleshoot
* `kubectl apply -f manifest.yaml` — Creates/updates the Kubernetes resources defined in the YAML.
* `kubectl get pods` — Checks Pod status (`Running`, `CrashLoopBackOff`, `ImagePullBackOff`, etc.).
* `kubectl describe pod <pod-name>` — Shows detailed events, image pull info, attached `serviceAccountName`, probes, and conditions.
* `kubectl logs <pod-name>` — Shows application logs from the running code inside the container.
* `kubectl get svc` — Lists Services, their `ClusterIP`s, and port mappings.

---

## 3. Core Trio in a Manifest: `Deployment`, `Service`, and `ServiceAccount`

### High-Level Roles
* **`Deployment`:** Runs and maintains healthy Pods/containers (replicas, rolling updates, self-healing restarts, resource limits/requests, health probes, security context).
* **`Service`:** Provides a stable network identity (DNS name + `ClusterIP`) and routes network traffic to matching healthy Pods via `labels` and `selector`.
* **`ServiceAccount`:** Provides an **identity** attached to a Pod for the **running application code/workload**—used when that workload interacts with permissions/auth (such as the Kubernetes API or external/cloud resources), **not** for normal network routing.

### Real Manifest Example (`adservice` — Online Boutique / `microservices-demo`)
In the `adservice` manifest:
* **`ServiceAccount` (`name: adservice`):** Creates a dedicated workload identity for `adservice` instead of falling back to `default`. No `Role`/`ClusterRole` is bound here, keeping default API permissions minimal (least privilege), while leaving a clean identity hook for future cloud/IAM integration.
* **`Service` (`name: adservice`, `type: ClusterIP`, `selector: app: adservice`, port `9555` → `targetPort: 9555`):** Exposes gRPC port `9555` internally inside the cluster and routes traffic to Pods labeled `app: adservice`.
* **`Deployment` (`name: adservice`, `serviceAccountName: adservice`, `labels: app: adservice`):** Runs container `server` with image `...:v0.10.7`, `PORT="9555"`, non-root security hardening (`runAsNonRoot: true`, `runAsUser: 1000`, `allowPrivilegeEscalation: false`, `capabilities: drop: ["ALL"]`, `readOnlyRootFilesystem: true`), CPU/memory `requests` and `limits`, `terminationGracePeriodSeconds: 5`, and gRPC `readinessProbe` + `livenessProbe`.

### Why Declare `kind: ServiceAccount` Separately When `serviceAccountName` Is Already in `Deployment`?
* `serviceAccountName: adservice` inside `Deployment` is a **reference/pointer** to a name.
* `kind: ServiceAccount` (`metadata.name: adservice`) creates the **actual Kubernetes object** in the cluster. If the object does not exist (and isn't `default`), Pod creation/startup fails.
* Having a dedicated `ServiceAccount` object allows attaching Kubernetes RBAC (`Role` / `RoleBinding`) or Cloud IAM / Workload Identity mappings cleanly and isolating permissions per service.
* Also note: `metadata.name: adservice` on a `ServiceAccount` does **not** fetch source code from a folder; source code reaches the container via the built **container image** referenced in `Deployment`.

---

## 4. How Microservices Communicate & When `ServiceAccount` Matters

### Scenario A: User Searches for an iPhone (`frontend` → `catalog`)
1. An external user hits the **Load Balancer's** external IP/DNS over the internet.
2. Traffic reaches a **frontend Pod** (via frontend Service/Ingress).
3. **Application code running inside the `frontend` Pod** makes an internal network call (e.g., HTTP/gRPC) to `catalog` (resolved via cluster DNS to the **`catalog` `Service`'s `ClusterIP`**).
   * **Clarification:** Normal app traffic does **not** go through the **Kubernetes API Server**, nor does an outbound request start *from* the `frontend` Service's `ClusterIP`—the **running code inside the `frontend` Pod** initiates the call, and the `Service` routes to a healthy `catalog` Pod (`EndpointSlice`).
4. **Role of `ServiceAccount` here:** In a standard internal `frontend` → `catalog` call without API server or cloud IAM permissions involved, the `ServiceAccount` plays **no active role** in routing the user's search or order request.

### Scenario B: When `ServiceAccount` *Does* Come Into Play
1. **Talking to the Kubernetes API Server (RBAC):** Suppose an app/controller Pod queries the Kubernetes API to list Pods or inspect cluster resources. Kubernetes checks the Pod's `ServiceAccount` identity and `Role` / `RoleBinding` permissions (`get`, `list`, etc., or denies with `403 Forbidden`).
2. **Accessing External / Cloud Resources (e.g., S3 / Cloud Storage / Secret Manager):** Suppose a `payment-receipt-worker` Pod uploads payment receipts to a cloud storage bucket (like AWS S3 or Cloud Storage) or reads a secret/signing key from a secret store.
   * **Uploading receipts:** Needs write/upload permission to the target bucket—scoped via the workload's `ServiceAccount` mapped to cloud IAM / Workload Identity so only that authorized service can write to that bucket.
   * **Signing key / secret (when needed):** Not every receipt worker needs a signing key, but if a service generates tamper-evident signatures/signed links or calls external APIs/secret stores, sensitive keys are stored securely (e.g., Secret Manager/Vault or Kubernetes `Secret`, never hardcoded in source code) and accessed only by authorized identities.

---

## 5. Analogy Scenarios & Study Strategy for Non-IT Beginners

### Bank / Office Badge Analogy
* **`Deployment`:** Manages staffing/counters—ensuring the right number of workers/Pods are running and replaced if one goes down.
* **`Service`:** The counter number/directory—giving callers a stable destination to reach workers without tracking individual changing seats/IPs.
* **`ServiceAccount`:** The employee's **access ID badge**—doesn't route visitors to a counter, but proves **who the running workload is** and **what restricted doors/vaults/buckets/APIs** it is allowed to open.

### Quick Memory Recap (Cheat Sheet)
1. **Code + `Dockerfile`** → **Container Image** (pushed to Registry) → **`Deployment` (`image:`)** → **`kubectl apply`** → **Pods/Containers** run the app.
2. **`Deployment`** runs Pods; **`Service`** routes traffic (`labels` ↔ `selector` → `ClusterIP` → healthy Pods); **`ServiceAccount`** gives workload **identity** for API/cloud permissions.
3. **Learning pace:** Forgetting details at first is normal when starting from a non-IT background. Re-reading short recaps, connecting one piece to the next, and practicing hands-on builds lasting retention.
