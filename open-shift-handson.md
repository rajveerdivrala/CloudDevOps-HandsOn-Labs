# Deploying Google's Microservices Demo on Red Hat OpenShift Developer Sandbox

This guide documents deploying Google's **Online Boutique (`microservices-demo`)** on the Red Hat OpenShift Developer Sandbox—including every issue encountered, root causes, and working fixes when moving from standard Kubernetes to OpenShift.

---

## 1. Environment Details
* **Platform:** Red Hat OpenShift Service on AWS (Developer Sandbox)
* **Project / Namespace:** `rajveerdivrala-dev`
* **Repository:** `rajveerdivrala/microservices-demo`
* **Live App URL (Route):** `http://frontend-rajveerdivrala-dev.apps.rm1.0a51.p1.openshiftapps.com`

---

## 2. Step-by-Step Deployment & Troubleshooting

### Issue 1: Creating a Single `BuildConfig` at the Root Directory (`/`)
* **Mistake / Confusion:** Tried creating a single `BuildConfig` pointing to the repository root (`/`) as the first step.
* **Why It Fails:**
  1. `microservices-demo` is a polyglot app with ~11 separate services under `src/`. There is no single root `Dockerfile`.
  2. A `BuildConfig` needs an existing `ImageStream` target to push built images into.
* **Solution:**
  * If you haven't modified source code, skip `BuildConfig` and deploy the pre-built Kubernetes manifests (`release/kubernetes-manifests.yaml`) directly.

---

### Issue 2: Using a GitHub `/blob/` URL with `oc apply`
* **Error:** Running `oc apply` against the standard GitHub browser URL fails:
  ```bash
  oc apply -f [https://github.com/rajveerdivrala/microservices-demo/blob/main/release/kubernetes-manifests.yaml](https://github.com/rajveerdivrala/microservices-demo/blob/main/release/kubernetes-manifests.yaml)
  ```
* **Why It Happens:** `/blob/` returns an **HTML webpage** instead of plain YAML, so `oc` cannot parse it.
* **Solution:** Use the **`raw.githubusercontent.com`** URL (without `/blob/`) to fetch raw YAML:
  ```bash
  oc apply -f [https://raw.githubusercontent.com/rajveerdivrala/microservices-demo/main/release/kubernetes-manifests.yaml](https://raw.githubusercontent.com/rajveerdivrala/microservices-demo/main/release/kubernetes-manifests.yaml)
  ```

---

### Issue 3: Web Terminal Pod Confusion (`2/2 Running`)
* **Confusion:** `oc get pods` showed only one pod (`workspaceea52f7f2b61d4d76-...`) with `2/2` containers running.
* **Root Cause:** That pod belongs to the **OpenShift Web Terminal** itself—not the microservices app. Application pods had not started yet.
* **Verification Commands:**
  ```bash
  oc get deployments
  oc get events --sort-by='.lastTimestamp' | tail -n 20
  ```

---

### Issue 4: Pods Blocked by OpenShift SCC (Security Context Constraints)
* **Error:** `oc get events` showed that pods were blocked by **SCC / permission constraints** rather than quota alone.
* **Why It Happens:**
  * Standard Kubernetes manifests hardcode UID/GID fields such as `runAsUser`, `runAsGroup`, and `fsGroup`.
  * OpenShift enforces strict security by assigning a random UID from the project's allowed range. Developer Sandbox users cannot grant `anyuid` SCC themselves.
* **Solution (Strip Hardcoded User/Group Fields):**
  1. **Download the manifest locally:**
     ```bash
     curl -O [https://raw.githubusercontent.com/rajveerdivrala/microservices-demo/main/release/kubernetes-manifests.yaml](https://raw.githubusercontent.com/rajveerdivrala/microservices-demo/main/release/kubernetes-manifests.yaml)
     ```
  2. **Delete the `runAsUser`, `runAsGroup`, and `fsGroup` lines with `sed`:**
     ```bash
     sed -i '/runAsUser:/d; /runAsGroup:/d; /fsGroup:/d' kubernetes-manifests.yaml
     ```
  3. **Apply the updated manifest:**
     ```bash
     oc apply -f kubernetes-manifests.yaml
     ```
  4. **Verify pod startup:**
     ```bash
     oc get pods
     ```

---

### Issue 5: No External `LoadBalancer` IP in `oc get svc`
* **Problem:** Unlike standard Kubernetes (GKE/EKS), `oc get svc` did not assign an external `LoadBalancer` IP to `frontend-external`.
* **Root Cause:** Shared free OpenShift Sandbox clusters restrict per-user cloud LoadBalancer provisioning. OpenShift exposes HTTP/HTTPS traffic via **Routes**.
* **Solution:**
  1. Expose the `frontend` service as a Route:
     ```bash
     oc expose svc/frontend
     ```
  2. Fetch the Route URL:
     ```bash
     oc get route frontend
     ```
  3. Open the **HOST/PORT** value in a browser with `http://`:
     ```text
     [http://frontend-rajveerdivrala-dev.apps.rm1.0a51.p1.openshiftapps.com](http://frontend-rajveerdivrala-dev.apps.rm1.0a51.p1.openshiftapps.com)
     ```

---

### Issue 6: Frequent Web Terminal Disconnections
* **Problem:** The browser Web Terminal repeatedly showed `The terminal connection has closed`.
* **Root Causes:** Idle timeouts, sandbox memory pressure (OOM), or transient WebSocket/network drops.
* **Solution (Recommended):**
  * Use a local terminal (**Git Bash / MobaXterm**) instead of the Web Terminal:
    * Click your username (`rajveerdivrala`) in the top-right of the OpenShift console → **Copy login command**.
    * Paste and run the `oc login ...` command locally.

---

## 3. Verification & Useful Commands

| Purpose | Command |
| :--- | :--- |
| List pods | `oc get pods` |
| List deployments | `oc get deployments` |
| Check project quota | `oc describe quota` |
| Recent events | `oc get events --sort-by='.lastTimestamp' \| tail -n 20` |
| Frontend logs | `oc logs -l app=frontend --tail=20` |
| Route URL | `oc get route frontend` |
| Scale down heavy services | `oc scale deployment loadgenerator adservice recommendationservice --replicas=0` |

---

## 4. Key Takeaways (Kubernetes vs. OpenShift)
1. **Security:** OpenShift blocks hardcoded `runAsUser`, `runAsGroup`, and `fsGroup` values unless permitted by SCCs.
2. **Ingress / Exposure:** Prefer **Routes** (`oc expose svc/<name>`) over `LoadBalancer` IPs on OpenShift.
3. **GitHub Manifests:** Always reference **`raw.githubusercontent.com`** URLs with `oc apply -f`.