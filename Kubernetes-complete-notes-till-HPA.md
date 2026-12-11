# Kubernetes Complete Study Guide — The "Company A" Model

> **Purpose:** A comprehensive, hands-on study guide mapping every Kubernetes architectural component, command, and operational behavior to a real-world **Company A Support Center** analogy, verified on Minikube / Ubuntu.

---

## 1. The "Company A" Master Analogy

| Kubernetes Component | Company A Role | Real-World Responsibility |
| :--- | :--- | :--- |
| **Cluster** | **Company A Building** | The entire infrastructure (Control Plane + Worker Nodes) running all customer operations. |
| **Control Plane (Master)** | **Executive Management** | Makes high-level decisions, schedules work, tracks desired state (`API Server`, `Scheduler`, `Controller Manager`, `etcd`). |
| **Worker Node** | **Operations Floor** | The actual server/VM where customer support work happens. |
| **Kubelet** | **Floor Supervisor / Team Lead** | Watches every Agent on the floor, runs health checks, and restarts unresponsive Agents. |
| **Pod** | **Support Agent** | The smallest deployable unit holding one or more containers handling customer requests. |
| **ReplicaSet** | **Shift Supervisor** | Ensures the exact target number of Agents (`replicas`) are always active on duty. |
| **Deployment** | **Operations Manager** | Manages rolling updates, rollbacks, and instructs the ReplicaSet how many Agents are needed (`suppor-deploy`). |
| **Service (`ClusterIP`)** | **Internal Call Router** | Gives a single stable internal phone extension (`support-svc`) and load-balances calls across active Agents. |
| **Service (`NodePort`)** | **Public Reception Gate** | Exposes the internal call router to external visitors via a dedicated building port (`support-np` on `30855`). |
| **ConfigMap** | **Office Notice Board** | Stores non-sensitive configuration rules, welcome banners, and environment settings. |
| **Secret** | **Locked Security Vault** | Stores sensitive credentials (API keys, DB passwords) in Base64/encrypted form. |
| **PersistentVolume (PV)** | **Company Archive Room** | Dedicated physical storage provisioned on the server/cloud that survives Agent restarts. |
| **PersistentVolumeClaim (PVC)** | **Storage Request Ticket** | An Agent team's formal request for a specific size and access mode of Archive Room space. |
| **Resource `requests` & `limits`** | **Desk Space & Overtime Cap** | `requests` guarantees minimum CPU/RAM; `limits` enforces a hard ceiling so one Agent cannot starve others. |
| **Readiness Probe** | **Desk Ready Sign** | Checks if an Agent is ready to take calls; if failing, the Call Router (`Service`) stops sending new traffic. |
| **Liveness Probe** | **Supervisor Pulse Check** | Checks if an Agent is alive; if failing repeatedly, `kubelet` kills and restarts the container (`Self-Healing`). |
| **Metrics Server** | **Live Performance Dashboard** | Collects real-time CPU & Memory metrics from every Node and Pod (`kubectl top`). |
| **Horizontal Pod Autoscaler (HPA)** | **Smart Workforce Manager** | Automatically scales `replicas` up during peak call volume and down when traffic subsides. |

---

## 2. Core Workloads (`Pod`, `ReplicaSet`, `Deployment`)

### How They Work Together
1. **Pod:** Wraps a container (e.g., `nginx:1.25`). Pods are **ephemeral**—if a Pod dies, it is never "resurrected" with the same IP; a brand-new Pod is created.
2. **ReplicaSet:** Uses **Label Selectors** (e.g., `app=suppor-deploy`) to maintain the desired count of healthy Pods.
3. **Deployment:** Wraps the ReplicaSet to provide zero-downtime **Rolling Updates** (`kubectl rollout status`, `kubectl rollout undo`).

### Essential Verification Commands
```bash
# View deployments, replicasets, and pods
kubectl get deploy,rs,pods -l app=suppor-deploy -o wide

# Inspect full configuration and recent events of a Pod
kubectl describe pod <pod-name>

# Scale manually (overridden if HPA is active)
kubectl scale deployment suppor-deploy --replicas=3
```

---

## 3. Storage (`EmptyDir`, `PersistentVolume`, `PersistentVolumeClaim`)

### Ephemeral vs. Persistent Storage
* **Container Filesystem / `emptyDir`:** Tied to the container/Pod lifecycle. When a container crashes or restarts (`Liveness Probe` failure), temporary files created inside the container layer are wiped and reset to the base image state.
* **PersistentVolume (`PV`) & PersistentVolumeClaim (`PVC`):** Decouples storage from Pod lifecycles so customer logs or database records survive Pod deletion and rescheduling.

### Storage Lifecycle Flow
1. **Admin creates `PV`:** Defines capacity (e.g., `1Gi`), `accessModes` (`ReadWriteOnce`), and `persistentVolumeReclaimPolicy` (`Retain` or `Delete`).
2. **Developer creates `PVC`:** Requests storage (`1Gi`, `ReadWriteOnce`). Kubernetes binds the `PVC` to a matching `PV` (`STATUS: Bound`).
3. **Pod mounts `PVC`:** Defined under `spec.volumes` (`persistentVolumeClaim.claimName`) and mounted into the container via `volumeMounts.mountPath`.

```bash
# Check PersistentVolumes and PersistentVolumeClaims
kubectl get pv,pvc
```

---

## 4. Configuration & Security (`ConfigMap` & `Secret`)

### Key Differences
| Feature | ConfigMap | Secret |
| :--- | :--- | :--- |
| **Data Type** | Plain-text configuration (`APP_ENV=prod`, `nginx.conf`) | Passwords, tokens, TLS certs (`DB_PASSWORD`) |
| **Encoding** | Stored as plain UTF-8 key-value pairs | Stored as Base64-encoded strings (encrypt at rest in etcd) |
| **Injection Methods** | `envFrom`, `valueFrom.configMapKeyRef`, or Volume mount | `envFrom`, `valueFrom.secretKeyRef`, or Volume mount |

### Verification Commands
```bash
# View ConfigMaps and Secrets
kubectl get cm,secrets

# Inspect Secret keys without exposing decoded values
kubectl describe secret <secret-name>
```

---

## 5. Networking & Service Discovery (`ClusterIP` & `NodePort`)

### Why Services Are Mandatory
Pods receive dynamic internal IPs every time they are recreated. A **Service** provides a permanent virtual IP (`CLUSTER-IP`) and DNS name (`support-svc.default.svc.cluster.local`), routing traffic only to Pods whose labels match `spec.selector` **and** whose `Readiness Probe` is passing.

### Verified Services in Our Lab
* **`support-svc` (`ClusterIP` - `10.103.121.195:80`):** Internal-only load balancer reachable from any Pod inside the cluster via `http://support-svc`.
* **`support-np` (`NodePort` - `10.107.7.168:80:30855/TCP`):** Exposes the same Agents externally on Minikube Node IP at port `30855`.

```bash
# Verify Services and active Pod Endpoints
kubectl get svc
kubectl get endpoints support-svc
```

---

## 6. Resource Management (`requests` & `limits`)

### How Kubernetes Schedules and Enforces Resources
* **`resources.requests` (e.g., `cpu: 100m`, `memory: 128Mi`):**
  * Used by the **Scheduler** to pick a Worker Node with enough guaranteed free capacity.
  * Used by **HPA** as the `100%` baseline when calculating CPU utilization percentage!
* **`resources.limits` (e.g., `cpu: 250m`, `memory: 256Mi`):**
  * **CPU is compressible:** If a container exceeds `250m`, Linux CFS throttles its CPU speed (it slows down, does not crash).
  * **Memory is incompressible:** If a container exceeds `256Mi`, the kernel **OOMKills** (`Exit Code 137`) the container and `kubelet` restarts it.

### Set Requests & Limits Command
```bash
kubectl set resources deployment suppor-deploy \
  --requests=cpu=100m,memory=128Mi \
  --limits=cpu=250m,memory=256Mi
```

---

## 7. Health Probes & Self-Healing (`Readiness` & `Liveness`)

### Probe Comparison
| Probe Type | Question Answered | Action When Failing (`failureThreshold` reached) |
| :--- | :--- | :--- |
| **Readiness Probe** | *"Is this Agent ready to handle customer calls right now?"* | Removes Pod IP from `Service` Endpoints (`READY 0/1`). **Does NOT restart** the container. |
| **Liveness Probe** | *"Is this Agent still alive or frozen/deadlocked?"* | `kubelet` kills the container and restarts it (`RESTARTS` count increments). |

### Key Probe Parameters
* `initialDelaySeconds`: Wait time after container start before running the first check.
* `periodSeconds`: How often to run the probe (e.g., every `5` or `10` seconds).
* `timeoutSeconds`: Max seconds to wait for a response before marking the attempt failed.
* `failureThreshold`: Consecutive failures required before taking action (default `3`).

### Lab Verification: Self-Healing in Action
1. We simulated an application crash inside Pod `suppor-deploy-867db4f767-6sgf5` (removing/breaking its served page or health endpoint).
2. `Readiness Probe` failed first, immediately pulling the Pod out of `support-svc` rotation so users received zero errors.
3. After `failureThreshold` consecutive `Liveness Probe` failures, `kubelet` logged `Killing container` and restarted it (`RESTARTS` changed from `0` to `1`, returning to `1/1 Running`).

```bash
# Watch Pod status and restart count live
kubectl get pods -l app=suppor-deploy -w

# Inspect probe failure events
kubectl describe pod <pod-name> | grep -A 15 "Events:"
```

---

## 8. Horizontal Pod Autoscaler (`HPA`) — Deep Dive & Behavior

### Prerequisites for HPA
1. **Metrics Server Enabled:** Provides live CPU/Memory metrics via the Metrics API (`kubectl top pods`).
2. **Resource `requests` Defined:** HPA calculates CPU percentage relative to `spec.containers[].resources.requests.cpu`. Without `requests.cpu`, `TARGETS` displays `<unknown>`.
3. **Scalable Target:** Points to `Deployment/suppor-deploy` with `minReplicas` and `maxReplicas`.

### The HPA Scaling Formula
HPA computes the desired replica count using the ratio between current metric usage and target metric usage:

$$\text{Desired Replicas} = \left\lceil \text{Current Replicas} \times \frac{\text{Current Metric Value}}{\text{Desired Metric Value}} \right\rceil$$

* **Example from our Lab (`suppor-deploy`):**
  * `requests.cpu` = `100m`, Target = `50%` (`50m` per Pod), `minReplicas` = `3`, `maxReplicas` = `6`.
  * If average CPU reaches `100%` (`100m`) across `3` Pods:
    $$\left\lceil 3 \times \frac{100}{50} \right\rceil = 6 \text{ Replicas}$$
  * If average CPU is `25%` (`25m`), it remains below the `50%` threshold, so `REPLICAS` stays at `3`.

### HPA Operational Behavior: Scale-Up vs. Scale-Down
1. **Polling Interval (`--horizontal-pod-autoscaler-sync-period`):**
   * The HPA controller queries Metrics Server every **15 seconds** by default.
   * `metrics-server` itself scrapes `kubelet` metrics roughly every **15–30 seconds**, so metric changes take ~30–60 seconds to reflect in `kubectl get hpa`.
2. **Tolerance Band (`10%` Default):**
   * To prevent unnecessary changes from tiny metric fluctuations, HPA ignores variations within **±10%** of the target (e.g., for a `50%` target, changes between `45%` and `55%` do not trigger scaling).
3. **Fast Scale-Up:**
   * When CPU crosses the threshold above the tolerance band, HPA scales up quickly (default stabilization window is `0` seconds) so customer requests are not dropped during sudden spikes.
4. **Conservative Scale-Down (Stabilization Window = 5 Minutes):**
   * When traffic drops and CPU falls (e.g., from `28%` down to `25%` or `1%`), HPA **does not** immediately terminate Pods.
   * It waits for the **5-minute (`300s`) stabilization window** and uses the highest recommended replica count within that window to prevent **flapping** (rapidly creating and destroying Pods on fluctuating traffic).
5. **Important Distinction (`CPU Usage %` vs. `CPU Limit`):**
   * HPA **never modifies** a Pod's `resources.limits` or `resources.requests` (that is Vertical Pod Autoscaler / VPA).
   * HPA only adjusts the **number of Pod replicas** (`horizontal` scaling) between `minReplicas` (`3`) and `maxReplicas` (`6`).

### Lab Commands Executed for HPA
```bash
# 1. Enable Metrics Server in Minikube
minikube addons enable metrics-server

# 2. Verify live Pod CPU & Memory metrics
kubectl top pods -l app=suppor-deploy

# 3. Create HPA on suppor-deploy (min 3, max 6, target CPU 50%)
kubectl autoscale deployment suppor-deploy --min=3 --max=6 --cpu-percent=50

# 4. Monitor HPA status
kubectl get hpa

# 5. Generate HTTP load against the correct ClusterIP Service (support-svc)
kubectl run -i --tty load-generator --rm --image=busybox:1.36 --restart=Never -- \
  /bin/sh -c "i=1; while [ \$i -le 15 ]; do while true; do wget -q -O- http://support-svc >/dev/null 2>&1; done & i=\$((i + 1)); done; wait"

# 6. Clean up load-generator Pod if still present
kubectl delete pod load-generator --force --grace-period=0
```

---

## 9. Quick Troubleshooting Cheatsheet

| Symptom | Root Cause | Fix / Verification Command |
| :--- | :--- | :--- |
| `TARGETS` shows `<unknown>/50%` | `metrics-server` not ready or Pod lacks `resources.requests.cpu` | `minikube addons enable metrics-server` & verify `kubectl describe deploy suppor-deploy` |
| Load test doesn't raise Pod CPU | Requests sent to Deployment name instead of `Service` name (`support-svc`) | Verify exact service name with `kubectl get svc` |
| `Error from server (AlreadyExists): pods "load-generator" already exists` | Previous `--rm` Pod did not terminate cleanly | `kubectl delete pod load-generator --force --grace-period=0` |
| Pod shows `1/1 Running` but `RESTARTS > 0` | `Liveness Probe` failed `failureThreshold` times and `kubelet` restarted container | `kubectl describe pod <pod-name>` and check `Last State: Terminated` |
| Service returns connection refused | `Readiness Probe` failing or Service `selector` labels do not match Pod labels | `kubectl get endpoints support-svc` (check if `<none>`) |
