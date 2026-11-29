# How `kube-proxy` Works in Kubernetes: Internal (`ClusterIP`) vs. External (`NodePort` & `LoadBalancer`) Traffic

## 1. Introduction: What is `kube-proxy`?

In a Kubernetes cluster, **Pods are ephemeral** (temporary). If a Pod crashes or scales up/down, Kubernetes destroys the old Pod and creates a new one with a **brand-new IP address**. Because Pod IPs change constantly, applications cannot rely on hardcoding Pod IPs to communicate with each other.

To solve this, Kubernetes provides **Services**, which give a **stable, fixed IP address and DNS name** in front of a dynamic group of Pods.

### Where does `kube-proxy` fit in?
`kube-proxy` is a network agent that runs on **every Worker Node** in your Kubernetes cluster. Its primary job is to watch the Kubernetes API Server for changes in **Services** and **Endpoints (Pods)**, and then translate those Service rules into **local OS-level network routing rules** (using `iptables`, `IPVS`, or `nftables`) on that Node.

> **Important Mental Model:**
> * `kube-proxy` is **NOT** a firewall or security gateway.
> * `kube-proxy` does **NOT** sit in the data path reading every HTTP packet like an Nginx reverse proxy.
> * Instead, `kube-proxy` acts like a **Traffic Rule Manager / Road Signboard Setter**—it configures the Linux kernel's routing table so network packets automatically know which Pod IP to go to when they hit a Service IP.

---

## 2. How Label & Selector Matching Drives `kube-proxy`

`kube-proxy` never tracks Pods by their changing IP addresses manually. Instead, it relies on **Labels** and **Selectors**:

1. **Pod Labels (`metadata.labels`):** Stickers attached to Pods (e.g., `app: payment-api`).
2. **Service Selector (`spec.selector`):** A filter rule on the Service saying *"Route traffic only to Pods carrying the label `app: payment-api`."*
3. **Endpoints / EndpointSlices:** Kubernetes continuously updates a list of healthy Pod IPs matching that selector.
4. **`kube-proxy` Sync:** `kube-proxy` reads that updated list and immediately updates the Node's routing rules so traffic goes only to healthy, active Pods.

---

## 3. Scenario A: How `kube-proxy` Works with Internal Traffic (`ClusterIP`)

`ClusterIP` is the **default Service type** in Kubernetes. It creates an internal virtual IP address that is reachable **only from inside the cluster** (Pod-to-Pod or Service-to-Service communication).

### Real-Time Example: E-Commerce Microservices (Order Service $\rightarrow$ Payment Service)
Imagine an e-commerce platform running on Kubernetes:
* **Frontend / Order Pods** need to process payments by calling the **Payment Microservice**.
* There are **3 Payment Pods** running across Worker Nodes:
  * `payment-pod-1` $\rightarrow$ `10.244.1.12:8080`
  * `payment-pod-2` $\rightarrow$ `10.244.2.19:8080`
  * `payment-pod-3` $\rightarrow$ `10.244.2.25:8080`
* We create a `ClusterIP` Service named `payment-internal-svc` which gets a fixed virtual IP: **`10.96.50.10`**.

#### `payment-clusterip.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-internal-svc
  namespace: default
spec:
  type: ClusterIP          # Accessible only inside the cluster
  selector:
    app: payment-service   # Matches Pods with label app=payment-service
  ports:
    - name: http
      protocol: TCP
      port: 80             # Virtual Service Port
      targetPort: 8080     # Actual Container Port inside the Pod
```

### Step-by-Step Packet Flow (Internal)

```text
[Order Pod (10.244.1.5)]
       │
       │  1. Calls http://payment-internal-svc:80 (resolves to 10.96.50.10:80)
       ▼
┌──────────────────────────────────────────────────────────┐
│ Worker Node Kernel Networking (Configured by kube-proxy) │
│                                                          │
│  2. Kernel sees destination 10.96.50.10:80               │
│  3. iptables/IPVS rule rewrites destination IP (DNAT) to │
│     one of the healthy Payment Pod IPs:                  │
│       • 33% -> 10.244.1.12:8080                          │
│       • 33% -> 10.244.2.19:8080                          │
│       • 33% -> 10.244.2.25:8080                          │
└──────────────────────────────────────────────────────────┘
       │
       │  4. Packet is routed directly to the chosen Pod
       ▼
[Payment Pod 2 (10.244.2.19:8080)]
```

1. **Request Initiated:** The Order Pod sends an API request to `http://payment-internal-svc` (`10.96.50.10:80`).
2. **Kernel Interception:** Before the packet leaves the Worker Node's network stack, the Linux kernel checks the rules programmed by **`kube-proxy`**.
3. **DNAT (Destination Network Address Translation):** `kube-proxy`'s rules replace the virtual Service IP (`10.96.50.10:80`) with one of the real Pod IPs (e.g., `10.244.2.19:8080`).
4. **Self-Healing Routing:** If `payment-pod-2` crashes and is replaced by `payment-pod-4` (`10.244.1.99`), `kube-proxy` automatically removes `10.244.2.19` and adds `10.244.1.99` to the routing rules. The Order Pod never notices any downtime.

---

## 4. Scenario B: How `kube-proxy` Works with External Traffic (`NodePort` & `LoadBalancer`)

Internal `ClusterIP` services cannot be reached from the public internet. To allow real users outside the cluster to access your application, you expose it using **`NodePort`** or **`LoadBalancer`**.

Even when traffic comes from the outside internet, **`kube-proxy` is still the engine on every Worker Node that routes that traffic from the Node to the right Pod.**

### Real-Time Example: Public Web Storefront (`web-frontend`)
Suppose customers on the internet visit `https://shop.example.com` (or your cloud Load Balancer's public IP `34.120.45.88`).
* Behind the scenes, you have **2 Web Frontend Pods** labeled `app: web-frontend`:
  * `web-pod-1` $\rightarrow$ `10.244.1.30:80` (on Worker Node 1)
  * `web-pod-2` $\rightarrow$ `10.244.2.40:80` (on Worker Node 2)

#### `web-loadbalancer.yaml`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-public-lb
  namespace: default
spec:
  type: LoadBalancer       # Provisions an external cloud Load Balancer + NodePort + ClusterIP
  selector:
    app: web-frontend      # Matches Pods with label app=web-frontend
  ports:
    - name: public-web
      protocol: TCP
      port: 80             # External Load Balancer Port
      targetPort: 80       # Container Port inside the Web Pod
      nodePort: 30080      # Port opened on every Worker Node (auto-assigned if omitted)
```

> **Key Architectural Detail:** When you create a `LoadBalancer` Service, Kubernetes actually builds it in **three layered steps**:
> `External Load Balancer IP` $\rightarrow$ `NodePort (on every Worker Node)` $\rightarrow$ `ClusterIP / Pod IPs (via kube-proxy)`

### Step-by-Step Packet Flow (External Internet $\rightarrow$ Pod)

```text
[Customer on Internet]
       │
       │  1. Visits Public IP: 34.120.45.88:80
       ▼
[Cloud External Load Balancer (GCP / AWS / Azure)]
       │
       │  2. Forwards traffic to any Worker Node on NodePort (e.g., Worker-Node-1:30080)
       ▼
┌──────────────────────────────────────────────────────────┐
│ Worker Node 1 (Port 30080)                               │
│                                                          │
│  3. kube-proxy has configured rules listening on :30080  │
│  4. kube-proxy routes packet to a matching Pod label     │
│     (app=web-frontend), even if the Pod is on Node 2!    │
└──────────────────────────────────────────────────────────┘
       │
       ├──────────────────────────┐
       ▼                          ▼
[Web Pod 1 on Node 1]      [Web Pod 2 on Node 2]
  (10.244.1.30:80)           (10.244.2.40:80)
```

1. **External Entry:** A user's browser sends a request to the static External IP **`34.120.45.88:80`** created by your cloud provider's Load Balancer.
2. **Hitting the Worker Node:** The Cloud Load Balancer forwards that request to one of your cluster's Worker Nodes on the allocated **`NodePort`** (e.g., `Worker-Node-1-IP:30080`).
3. **`kube-proxy` Takes Over:** Every Worker Node has `kube-proxy` rules watching port `30080`. As soon as the packet arrives at port `30080`, `kube-proxy`'s routing rules intercept it.
4. **Pod Selection & Forwarding:** `kube-proxy` translates the destination to one of the healthy Pods matching `app: web-frontend` (`10.244.1.30:80` on Node 1 or `10.244.2.40:80` on Node 2) and delivers the request.

*(Note: If you use `type: NodePort` without a cloud Load Balancer, step 1 & 2 are skipped—external clients directly hit `<Worker-Node-Public-IP>:30080`, and `kube-proxy` performs the exact same step 3 & 4 routing.)*

---

## 5. Side-by-Side Comparison: Internal vs. External Role of `kube-proxy`

| Feature | Internal Traffic (`ClusterIP`) | External Traffic (`NodePort` / `LoadBalancer`) |
| :--- | :--- | :--- |
| **Who sends the request?** | Another Pod/Service **inside** the cluster | External users/clients **outside** the cluster (Internet) |
| **Entry IP / Port** | Virtual Internal IP (e.g., `10.96.50.10:80`) | External LB IP (`34.120.45.88:80`) $\rightarrow$ NodePort (`:30080`) |
| **How Pods are matched** | `spec.selector` $\leftrightarrow$ Pod `metadata.labels` | `spec.selector` $\leftrightarrow$ Pod `metadata.labels` |
| **Role of `kube-proxy`** | Maps `ClusterIP:Port` $\rightarrow$ Healthy `PodIP:TargetPort` | Maps `NodeIP:NodePort` $\rightarrow$ Healthy `PodIP:TargetPort` |
| **Does `kube-proxy` inspect HTTP data?** | No (operates at Layer 3/4 via `iptables`/`IPVS`) | No (operates at Layer 3/4 via `iptables`/`IPVS`) |

---

## 6. Key Takeaways to Remember

1. **One Mechanism, Two Entry Points:** Whether traffic originates inside the cluster (`ClusterIP`) or enters from the internet (`NodePort` / `LoadBalancer`), **`kube-proxy` uses the exact same label-based Pod endpoints** to route packets on every Worker Node.
2. **Not a Firewall:** `kube-proxy` does not block unauthorized users or inspect payloads; it strictly manages network translation and load-balancing rules across healthy Pods.
3. **Always Active on Every Node:** Because `kube-proxy` runs as a `DaemonSet` on every Worker Node, any Node can receive traffic for any Service and seamlessly forward it to the right Pod—even if that Pod is running on a different Worker Node.