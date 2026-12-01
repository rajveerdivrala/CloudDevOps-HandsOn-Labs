# Real-World Kubernetes Troubleshooting: Nginx Deployment (`CreateContainerConfigError` & Readiness Probe `404`)

## Overview
This document captures a hands-on Kubernetes troubleshooting session deploying an **Nginx** workload using a template manifest from **VS Code**, inspecting cluster behavior with `kubectl`, cross-referencing official Kubernetes documentation (such as configuring Pods to use ConfigMaps and `kubectl` deployment workflows), and resolving two real deployment blockers before exposing the service via a `LoadBalancer` (`EXTERNAL-IP`).

Whether you are a **recruiter** evaluating practical debugging habits or a **learner** working through your first cluster issues, this log shows how real errors look in practice and how each root cause was verified step by step.

---

## Key Concepts Covered (Beginner-Friendly)
* **Declarative Manifests vs. Template Defaults:** Starting from a VS Code deployment template saves typing, but templates often include sample environment variables (`env` / `configMapKeyRef`) or placeholder probe paths (`/_status-health`) that may not match your actual workload.
* **Pod Lifecycle vs. Readiness (`0/1` vs. `1/1`):** A Pod can be `Running` (container process started) while still showing `0/1` in `READY` if its **readiness probe** is failing. Traffic from a Service is routed to ready endpoints only once readiness checks pass.
* **ConfigMap Resolution (`CreateContainerConfigError`):** If a Pod references a ConfigMap (or key) that does not exist in the target namespace when `kubelet` prepares the container, container creation is blocked with `CreateContainerConfigError`.
* **HTTP Probe Path vs. Web Server Routing:** A readiness `httpGet.path` sends HTTP `GET` requests to a URL route on the container port (such as port `80`), not a local laptop folder. If no matching route/location exists on the server, it returns `404 Not Found`.
* **Exposing Workloads (`kubectl expose`):** Once the Pod is healthy and ready, `kubectl expose` (or a `Service` manifest) exposes the deployment on a port—creating a `LoadBalancer` service in cloud/cluster environments provisions an `EXTERNAL-IP` for external access.

---

## Step-by-Step Troubleshooting Journey

### Step 1: Deploying the Initial Nginx Manifest from VS Code
* Pulled/created an Nginx deployment YAML using a template in **VS Code** and applied it to the cluster using `kubectl apply`.
* Checked Pod status and saw that the workload was not immediately running/ready as expected due to template defaults that needed adjustment.

### Step 2: Issue #1 — `CreateContainerConfigError` (`nginx-config` Not Found)
* **Symptom:** Checking Pods showed the Pod was not ready/starting cleanly, hitting `CreateContainerConfigError`.
* **Investigation:** Ran `kubectl describe pod <pod-name>` and reviewed the `Events` section, which reported:
  * `Warning  Failed` — `Error: configMap "nginx-config" not found`
* **Root Cause:** The VS Code deployment template contained an environment variable configuration (`DB_HOST`) referencing a `ConfigMap` named `nginx-config`, which had not been created in the cluster yet.
* **Reference & Learning:** Reviewed official Kubernetes documentation around **ConfigMaps** and **configuring a Pod to use a ConfigMap** (along with `kubectl` deployment reference docs) to understand how `configMapKeyRef` binds ConfigMap keys to container environment variables.

```bash
kubectl get pods
kubectl describe pod <pod-name>
```

### Step 3: Resolving Issue #1 by Creating `nginx-config`
* **Action Taken:** Created a `ConfigMap` manifest with `metadata.name: nginx-config` and a `data` entry for `DB_HOST` (keeping the key aligned with the deployment reference), then applied it to the cluster.
* **Verification:** Re-checked Pod status—the missing ConfigMap error was resolved and the Pod moved into `Running` state.

```bash
kubectl apply -f nginx-configmap.yaml
kubectl get configmap nginx-config
kubectl get pods
```

### Step 4: Issue #2 — Pod `Running` (`0/1` Ready) & HTTP `404` on Readiness Probe
* **Symptom:** Even after the Pod became `Running`, `kubectl get pods` showed `READY` as `0/1`.
* **Investigation:**
  * Checked `kubectl describe pod <pod-name>` and noticed `Readiness probe failed: HTTP probe failed with status code 404` (alongside historical/earlier event context).
  * Inspected the deployment YAML and saw a health path configured under the readiness probe (such as `/_status-health` from the template).
  * Entered the container (`kubectl exec`) to inspect Nginx configuration locations under `/etc/nginx/` (using `grep -rn "location " /etc/nginx/`) and checked static content (`index.html`), confirming that the template's custom health path was not configured as a route on the server.
* **Root Cause:** The readiness probe was polling an HTTP path that did not exist in the Nginx location routing, resulting in an HTTP `404 Not Found` response and keeping the Pod at `0/1` Ready.

```bash
kubectl exec -it <pod-name> -- /bin/sh
grep -rn "location " /etc/nginx/
ls -la /usr/share/nginx/html
```

### Step 5: Resolving Issue #2 & Exposing Nginx via `LoadBalancer`
* **Action Taken:** Updated the deployment YAML by removing the mismatched health path from the readiness probe (keeping custom ConfigMap-based Nginx route configuration as a dedicated topic to explore separately later), re-applied the manifest with `kubectl apply`, and verified that the Pod became `Running` (`1/1` Ready) with clean recent events in `kubectl describe pod`.
* **Exposing the Service:** Exposed the deployment on port `80` using a `LoadBalancer` service, waited for the `EXTERNAL-IP`, and verified that the Nginx page loaded in the browser.

```bash
kubectl apply -f nginx-deployment.yaml
kubectl get pods
kubectl expose deployment <nginx-deployment-name> --type=LoadBalancer --port=80 --name=nginx-service
kubectl get svc -w
```

---

## Summary Table: Errors, Root Causes, and Fixes

| Stage | Observed Issue | Root Cause | Resolution & Verification |
| :--- | :--- | :--- | :--- |
| **Container Config** | `CreateContainerConfigError` (`configMap "nginx-config" not found`) | Deployment template referenced `nginx-config` ConfigMap (`DB_HOST`) that didn't exist yet | Created & applied `nginx-config` ConfigMap; Pod reached `Running` |
| **Pod Readiness** | `0/1` Ready; `Readiness probe failed: HTTP probe failed with status code 404` | Readiness probe targeted an unconfigured path (`/_status-health`) not present in Nginx locations | Removed mismatched probe path from YAML, re-applied manifest; Pod reached `1/1` Ready |
| **External Access** | Needed external browser reachability on port `80` | Deployment was not yet exposed externally | Exposed via `LoadBalancer` service (`--port=80`), obtained `EXTERNAL-IP`, verified in browser |

---

## What This Troubleshooting Demonstrates
1. **Methodical Root-Cause Analysis:** Did not guess blindly—used `kubectl describe pod`, YAML inspection, and `kubectl exec` (`/etc/nginx/` location checks) to separate config errors from HTTP routing/probe issues.
2. **Documentation-Backed Learning:** Cross-checked official Kubernetes ConfigMap and `kubectl` deployment docs alongside hands-on execution.
3. **Pragmatic Scope Control:** Solved the immediate blocker cleanly first and consciously parked deeper custom ConfigMap/Nginx routing experiments for a dedicated follow-up session.
