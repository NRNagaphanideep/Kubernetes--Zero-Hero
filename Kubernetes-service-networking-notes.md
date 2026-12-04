Kubernetes Services & Networking: Complete Guide & Hands-on Notes

## 1. Kubernetes Networking Basics (Pod-to-Pod)

* **Ephemeral Pod IPs:** In Kubernetes, every Pod gets its own private IP address inside the cluster. However, Pods are temporary (ephemeral). When a Pod crashes, restarts, or is recreated, it receives a **new IP address**.
* **The Problem:** Because Pod IPs change dynamically, frontend applications or other microservices cannot reliably connect to Pods directly using their IP addresses.
* **The Solution (Service):** Kubernetes provides the **Service** resource, which gives a set of Pods a single **static IP address (`ClusterIP`)** and a stable **DNS name**, routing traffic to matching Pods using **Labels & Selectors**.

---

## 2. Kubernetes Service Types

Depending on how and from where traffic needs to reach your application, Kubernetes provides three primary Service types:

| Service Type | Access Scope | When to Use |
| :--- | :--- | :--- |
| **ClusterIP** | Internal to the cluster only | Internal communication between microservices (e.g., Backend to Database). This is the **default** type. |
| **NodePort** | External via `<NodeIP>:<NodePort>` | Development, testing, or direct external access using ports `30000–32767`. |
| **LoadBalancer** | External via Cloud Load Balancer IP | Production traffic handling on cloud providers (AWS, GCP, Azure). |

### A. ClusterIP Service

`ClusterIP` is the **default Service type** in Kubernetes. It assigns a virtual internal IP reachable only from inside the cluster.

#### Example Manifest (`clusterip-service.yaml`):
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-web-clusterip
spec:
  type: ClusterIP
  selector:
    app: web-app       # Routes traffic to Pods with this label
  ports:
    - protocol: TCP
      port: 80         # Port exposed by the Service
      targetPort: 80   # Port listening inside the Pod container
```

#### Key Commands:
```bash
# Create the ClusterIP Service
kubectl apply -f clusterip-service.yaml

# Inspect the Service and its backend Pod IP Endpoints
kubectl get svc my-web-clusterip
kubectl get endpoints my-web-clusterip
```

### B. NodePort Service

`NodePort` builds on top of `ClusterIP` and opens a static port (`30000`–`32767`) on every Worker Node's IP address. External requests hitting `<NodeIP>:<NodePort>` are forwarded to the `ClusterIP` and then to the Pods.

#### Example Manifest (`nodeport-service.yaml`):
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-web-nodeport
spec:
  type: NodePort
  selector:
    app: web-app
  ports:
    - protocol: TCP
      port: 80          # ClusterIP port
      targetPort: 80    # Container port
      nodePort: 30080   # Static port opened on the Node (30000-32767)
```

#### Key Commands:
```bash
# Create the NodePort Service
kubectl apply -f nodeport-service.yaml

# Retrieve the accessible URL in Minikube
minikube service my-web-nodeport --url
```

### C. LoadBalancer Service

In production cloud environments, `type: LoadBalancer` provisions an external cloud load balancer with a public **External IP**. In local Minikube environments, `minikube tunnel` simulates this behavior.

#### Example Manifest (`loadbalancer-service.yaml`):
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-web-lb
spec:
  type: LoadBalancer
  selector:
    app: web-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

#### Key Commands:
```bash
# Start Minikube tunnel in a separate terminal to assign an External IP
minikube tunnel

# Verify the External IP assignment
kubectl get svc my-web-lb
```

---

## 3. Kubernetes Ingress (Smart Layer 7 HTTP/HTTPS Routing)

### Why Do We Need Ingress?
* Provisioning a separate `LoadBalancer` for every Service is expensive and creates multiple public IP addresses.
* **Ingress** provides a **single entry point** for external HTTP/HTTPS traffic and routes requests to internal `ClusterIP` Services using **Host-based routing** (e.g., `my-web-app.local`) and **Path-based routing** (e.g., `/`, `/api`).
* **Requirement:** An **Ingress Controller** (such as the NGINX Ingress Controller) must be running in the cluster to process Ingress rules.

#### Enable Ingress Controller in Minikube:
```bash
# Enable the NGINX Ingress addon
minikube addons enable ingress

# Verify that the Ingress Controller Pod is Running
kubectl get pods -n ingress-nginx
```

#### Example Ingress Manifest (`my-web-ingress.yaml`):
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-web-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
    - host: my-web-app.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-web-clusterip
                port:
                  number: 80
```

#### Inspect & Verify Ingress:
```bash
# Apply the Ingress resource
kubectl apply -f my-web-ingress.yaml

# Check Ingress status and assigned ADDRESS
kubectl get ingress my-web-ingress -o wide
kubectl describe ingress my-web-ingress
```

---

## 4. Local Lab Connectivity & Troubleshooting (Ubuntu / WSL2 / Docker Desktop)

### Issue 1: Direct Minikube IP Timeout (`192.168.49.2`)
* **Symptom:** `curl -i -H "Host: my-web-app.local" http://192.168.49.2/` hangs or fails with `Connection timed out` / `Couldn't connect to server`.
* **Root Cause:** On Windows with WSL2 and Docker Desktop, local host/WSL2 networking is isolated from the internal Minikube bridge subnet (`192.168.49.x`).
* **Solution (`kubectl port-forward`):** Forward local port `8080` directly to the NGINX Ingress Controller Service port `80` and pass the `Host` header:

```bash
# Terminal 1: Start port-forwarding to the Ingress Controller
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80

# Terminal 2: Test Ingress routing using a custom Host header
curl -i --max-time 5 -H "Host: my-web-app.local" http://127.0.0.1:8080/
```
* **Expected Output:** `HTTP/1.1 200 OK` followed by the `Welcome to nginx!` HTML response.

### Issue 2: Bash Syntax Errors with URLs
* **Symptom:** `-bash: syntax error near unexpected token '('`
* **Root Cause:** Copying Markdown-formatted links (`[http://...](http://...)`) into Bash causes parentheses `(` `)` to be interpreted as subshell syntax.
* **Fix:** Always pass plain, unbracketed URLs to `curl` and include `--max-time 5` to prevent long hangs.

---

## 5. Quick Comparison Summary

| Feature | ClusterIP | NodePort | LoadBalancer | Ingress |
| :--- | :--- | :--- | :--- | :--- |
| **OSI Layer** | Layer 4 (TCP/UDP) | Layer 4 (TCP/UDP) | Layer 4 (TCP/UDP) | Layer 7 (HTTP/HTTPS) |
| **Access Scope** | Internal Cluster Only | External via `<NodeIP>:<Port>` | External Cloud IP | External Domain & Path Routing |
| **Cost / Efficiency** | Free (Internal) | Free (Limited ports) | 1 Cloud LB per Service | 1 LB shared across many Services |
| **Host / Path / TLS** | No | No | Basic | Yes (Host rules, Path rules, SSL/TLS) |

---

## 6. Lab Cleanup Commands

Before moving to the next Kubernetes topic, clean up practice resources:
```bash
kubectl delete ingress my-web-ingress --ignore-not-found
kubectl delete svc my-web-nodeport my-web-clusterip --ignore-not-found
```
