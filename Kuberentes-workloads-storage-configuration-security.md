 Complete Study Notes — "Company A" Real-Time Model

This guide is designed for your GitHub repository so you can revise every concept, real-world analogy, behavioral rule, and `kubectl` command step by step.

## 1. Real-Time Scenario: "Company A" (Customer Support & E-Commerce)

Imagine **Company A**, a growing customer support and e-commerce organization operating a multi-floor office building. Mapping Kubernetes to Company A helps connect every infrastructure object to a clear operational role.

### A. Software Delivery Pipeline (Code $\rightarrow$ GitHub $\rightarrow$ Docker Image)

1. **Developer Code (Standard Operating Procedure / Script):** Developers write the application code (such as `support-portal` or `checkout-app`) that defines how customer requests are handled.

2. **GitHub (Central Document & Code Vault):** Developers store versioned code (`v1`, `v2`, etc.) safely in GitHub so every change is tracked and recoverable.

3. **Docker Image (Complete Agent Training & Role Kit):** Code alone is not enough to run in production. A Docker image packages the application code along with its runtime, dependencies, and libraries into a portable **Role Kit** so any worker can start immediately in a consistent environment.

### B. Office Hierarchy & Roles

* **YAML Manifest (HR Requisition / Job Request Form):** Your declarative specification telling Kubernetes what you want—for example: *"In the support department (`Namespace`), keep `3` agents running the `support-app:v1` kit."*

* **Kubernetes Control Plane (HR & Central Admin Office):** Watches desired vs. actual state, schedules workloads onto available desks (**Worker Nodes**), and coordinates cluster health.

* **Namespace (Department Floor):** Separates teams, environments, or departments logically within a cluster (for example, `support`, `billing`, `dev`, `prod`).

* **Labels & Selectors (Employee ID Badges & Team Filters):** Labels are key-value tags (`app=suppor-deploy`, `dept=support`) attached to Pods; selectors are how controllers (like ReplicaSets, Deployments, and Services) find the exact Pods they manage.

* **Container (Working Support Agent):** The live process running inside a Pod using a Docker image kit.

* **Pod (Agent's Desk / Cubicle):** The smallest deployable unit in Kubernetes. It holds one or more tightly coupled containers (such as a main app container plus a **Sidecar Container** acting as a log shipper at the same desk) that share network IP and storage volumes.

* **ReplicaSet (Team Lead / Shift Supervisor):** Ensures a specified number of identical Pod replicas are running at all times. If a Pod crashes or is deleted (**Agent leaves desk mid-shift**), the ReplicaSet immediately replaces it (**Self-Healing**).

* **Deployment (Project / Operations Manager):** Manages ReplicaSets declaratively. When upgrading from `v1` to `v2`, the Manager rolls out a new ReplicaSet gradually (**Rolling Update**) and can revert to the previous version if something breaks (**Rollback**).

* **SME — Subject Matter Expert (PersistentVolume `PV` & PersistentVolumeClaim `PVC`):** Pods are temporary (agents can rotate or be replaced), whereas customer records and knowledge bases must persist. A **PV** is backing storage capacity, and a **PVC** is a request/claim for durable storage that outlives individual Pods.

* **Networking (ClusterIP, NodePort, LoadBalancer, Ingress):**

  * **ClusterIP:** Internal extension/intercom so services inside the cluster can talk to each other.

  * **NodePort:** Exposes a service on a static port on each node's IP.

  * **LoadBalancer:** Distributes external traffic across healthy Pods/nodes.

  * **Ingress:** Routes external HTTP/HTTPS requests by host or URL path (such as `/support` vs. `/billing`) to backend services.

## 2. Core Workloads: Pods, ReplicaSets, and Deployments

### Pods (The Support Agents)

* A Pod wraps one or more containers and gives them a shared network namespace (Pod IP) and volume mounts.

* Pods are **ephemeral**: if a Pod dies, its IP and local writable filesystem changes can be lost, which is why controllers like ReplicaSets and Deployments manage them.

* **Inspect Pods:**

  ```bash
  kubectl get pods -l app=suppor-deploy -o wide
  ```

### ReplicaSets (The Team Lead)

* A ReplicaSet's primary job is maintaining the desired count (`replicas`) of matching Pods using a `selector`.

* **Self-Healing:** If an active Pod is deleted or crashes, the ReplicaSet creates a replacement Pod to restore the target count.

* **Direct vs. Managed:** When a Deployment manages a ReplicaSet, scale or update through the **Deployment** rather than editing the ReplicaSet directly so the Deployment does not overwrite your change.

* **Step-by-Step Commands: ReplicaSets**

  1. **List ReplicaSets and inspect details:**

     ```bash
     kubectl get replicasets
     kubectl get rs -l app=suppor-deploy -o wide
     kubectl describe rs -l app=suppor-deploy
     ```

  2. **Test self-healing by deleting a Pod and watching the ReplicaSet recreate it:**

     ```bash
     POD_NAME=$(kubectl get pods -l app=suppor-deploy -o jsonpath='{.items[0].metadata.name}') && kubectl delete pod "$POD_NAME"
     kubectl get pods -l app=suppor-deploy -w
     ```

### Deployments (The Manager)

* A Deployment sits above ReplicaSets to provide declarative updates, scaling, rollout tracking, and rollbacks.

* **Rolling Updates:** When the Pod template changes (new image, new env source, or new volume mount), the Deployment creates a new ReplicaSet and scales it up while scaling down the old ReplicaSet smoothly.

* **Rollout Status, History, Restart, and Rollback:** You can monitor progress, inspect revision history, restart Pods cleanly, or revert a bad rollout.

* **Step-by-Step Commands: Deployments**

  1. **Check Deployment status and details:**

     ```bash
     kubectl get deployments
     kubectl describe deployment suppor-deploy
     ```

  2. **Scale replicas (change active Pod count):**

     ```bash
     kubectl scale deployment/suppor-deploy --replicas=3
     ```

  3. **Check rollout progress and revision history:**

     ```bash
     kubectl rollout status deployment/suppor-deploy
     kubectl rollout history deployment/suppor-deploy
     ```

  4. **Restart running Pods cleanly:**

     ```bash
     kubectl rollout restart deployment/suppor-deploy
     ```

  5. **Roll back to the previous revision if needed:**

     ```bash
     kubectl rollout undo deployment/suppor-deploy
     ```

## 3. ConfigMaps: Real-Time Example of a "Team Group"

### The Team Group Analogy

Think of a **ConfigMap** (`support-config`) as a **Support Team Group / Shared Team Notice Board** used by a specific team group (such as Tier-1/Gold Support) to share **non-sensitive** operational settings:

* `SUPPORT_TIER=GOLD` (later updated to `PLATINUM`)

* `SHIFT_WINDOW=24x7`

Instead of hardcoding `GOLD` or `24x7` inside the Docker image, the team group puts those settings in `support-config`. When team policies change, you update the team group configuration without rebuilding the image.

### Two Ways a Team Group Gets Information

1. **Environment Variables (`env`) — "Welcome Note at Shift Start":**

   * Handed to the agent when the Pod starts.

   * If the team group updates the notice board mid-shift, the agent's **already-printed welcome note** in memory/environment does **not** change automatically.

2. **Volume Mounts (`volumeMounts`) — "Live Broadcast / Shared Team Folder":**

   * Mounted as files inside a directory (such as `/etc/support-config`).

   * Kubernetes (`kubelet`) updates the mounted files automatically via an atomic `..data` symlink swap (though the application must re-read the file to use the new value).

### Step-by-Step Commands: ConfigMap & Live `GOLD` $\rightarrow$ `PLATINUM` Experiment

1. **Create the `support-config` ConfigMap (Team Group settings):**

   ```bash
   kubectl create configmap support-config \
     --from-literal=SUPPORT_TIER=GOLD \
     --from-literal=SHIFT_WINDOW=24x7
   ```

2. **Inject `support-config` as Environment Variables ("Welcome Note") into `suppor-deploy`:**

   ```bash
   kubectl set env deployment/suppor-deploy --from=configmap/support-config
   ```

3. **Verify Environment Variables inside a running Pod:**

   ```bash
   POD_NAME=$(kubectl get pods -l app=suppor-deploy -o jsonpath='{.items[0].metadata.name}') && kubectl exec "$POD_NAME" -- printenv SUPPORT_TIER SHIFT_WINDOW
   ```

4. **Mount `support-config` as a Volume ("Live Broadcast") at `/etc/support-config`:**
   *(Note: If `kubectl set volume --add` returns `unknown flag: --add` in your `kubectl` version, use `kubectl patch` below.)*

   ```bash
   kubectl patch deployment/suppor-deploy --type='json' -p='[{"op":"add","path":"/spec/template/spec/volumes","value":[{"name":"support-config-vol","configMap":{"name":"support-config"}}]},{"op":"add","path":"/spec/template/spec/containers/0/volumeMounts","value":[{"name":"support-config-vol","mountPath":"/etc/support-config"}]}]'
   ```

5. **Wait for the rollout to finish:**

   ```bash
   kubectl rollout status deployment/suppor-deploy
   ```

6. **Inspect mounted files and symlinks inside `/etc/support-config`:**

   ```bash
   POD_NAME=$(kubectl get pods -l app=suppor-deploy -o jsonpath='{.items[0].metadata.name}') && kubectl exec "$POD_NAME" -- ls -la /etc/support-config
   ```

7. **Read `SUPPORT_TIER` from the mounted file:**

   ```bash
   POD_NAME=$(kubectl get pods -l app=suppor-deploy -o jsonpath='{.items[0].metadata.name}') && kubectl exec "$POD_NAME" -- cat /etc/support-config/SUPPORT_TIER
   ```

8. **Live Update Test — Patch `SUPPORT_TIER` from `GOLD` to `PLATINUM`:**

   ```bash
   kubectl patch configmap support-config --type=merge -p='{"data":{"SUPPORT_TIER":"PLATINUM"}}'
   ```

9. **Check Environment Variable (`env`) — Still `GOLD` (Welcome Note unchanged without restart):**

   ```bash
   POD_NAME=$(kubectl get pods -l app=suppor-deploy -o jsonpath='{.items[0].metadata.name}') && kubectl exec "$POD_NAME" -- printenv SUPPORT_TIER
   ```

10. **Check Volume Mount File — Updates to `PLATINUM` (Live Broadcast synced by kubelet):**

    ```bash
    POD_NAME=$(kubectl get pods -l app=suppor-deploy -o jsonpath='{.items[0].metadata.name}') && kubectl exec "$POD_NAME" -- cat /etc/support-config/SUPPORT_TIER
    ```

## 4. Secrets & Secret Volume Mounts

### Real-Time Company Example: The Confidential Vault

While a **ConfigMap** is like a team group notice board for non-sensitive values, a **Secret** (`support-secret`) is like a **locked company safe/vault** for sensitive credentials such as API keys, tokens, or passwords (for example, `API_KEY=sup-secret-999`). Secrets are stored base64-encoded in Kubernetes API objects rather than plain text literals in configs, and can be consumed either as environment variables or as **Secret Volume Mounts**.

### Why Use a Secret Volume Mount?

Mounting a Secret as files in a directory (for example, `/etc/support-secret`):

* Keeps sensitive values out of process environment listings (`env` / `printenv`) where accidental logging or child processes might inspect them.

* Allows secret files in the mounted directory to be updated by `kubelet` without recreating the Pod (provided your application re-reads the secret file).

### Step-by-Step Commands: Secret Env & Secret Volume Mount

1. **Create the `support-secret` Secret:**

   ```bash
   kubectl create secret generic support-secret --from-literal=API_KEY=sup-secret-999
   ```

2. **Inject `support-secret` as an Environment Variable into `suppor-deploy`:**

   ```bash
   kubectl set env deployment/suppor-deploy --from=secret/support-secret
   ```

3. **Verify the Rollout and Check `API_KEY` Environment Variable:**

   ```bash
   kubectl rollout status deployment/suppor-deploy
   ```

   ```bash
   POD_NAME=$(kubectl get pods -l app=suppor-deploy -o jsonpath='{.items[0].metadata.name}') && kubectl exec "$POD_NAME" -- printenv API_KEY
   ```

4. **Mount `support-secret` as a Volume at `/etc/support-secret`:**

   ```bash
   kubectl patch deployment/suppor-deploy --type='json' -p='[{"op":"add","path":"/spec/template/spec/volumes/-","value":{"name":"support-secret-vol","secret":{"secretName":"support-secret"}}},{"op":"add","path":"/spec/template/spec/containers/0/volumeMounts/-","value":{"name":"support-secret-vol","mountPath":"/etc/support-secret","readOnly":true}}]'
   ```

5. **Verify the Rollout and Read `API_KEY` from the Mounted Secret File:**

   ```bash
   kubectl rollout status deployment/suppor-deploy
   ```

   ```bash
   POD_NAME=$(kubectl get pods -l app=suppor-deploy -o jsonpath='{.items[0].metadata.name}') && kubectl exec "$POD_NAME" -- ls -la /etc/support-secret && kubectl exec "$POD_NAME" -- cat /etc/support-secret/API_KEY
   ```

## 5. Rollout Restart: Refreshing Pods for New Environment Values

### Real-Time Company Example: Shift Change / Re-Issuing Welcome Notes

Suppose you update an environment-injected value in a ConfigMap or Secret (`kubectl patch configmap` or `kubectl patch secret`). Because **environment variables act as a "welcome note" given when a Pod starts**, running Pods keep their old environment variable values.

A **Rollout Restart** (`kubectl rollout restart`) triggers a controlled replacement of existing Pods with new Pods so every fresh Pod starts with the latest environment variables from ConfigMaps and Secrets—without taking down the entire application at once.

### Step-by-Step Commands: Rollout Restart

1. **Trigger a Rollout Restart on `suppor-deploy`:**

   ```bash
   kubectl rollout restart deployment/suppor-deploy
   ```

2. **Monitor the Rollout Until Complete:**

   ```bash
   kubectl rollout status deployment/suppor-deploy
   ```

3. **Verify Updated Environment Variables on a Freshly Started Pod:**

   ```bash
   POD_NAME=$(kubectl get pods -l app=suppor-deploy -o jsonpath='{.items[0].metadata.name}') && kubectl exec "$POD_NAME" -- printenv SUPPORT_TIER API_KEY
   ```

## 6. Master Mapping Table: Company A $\leftrightarrow$ Kubernetes

| Company A Role / Concept | Kubernetes Object / Mechanism | What It Does in Real Time | Key `kubectl` Command |
| --- | --- | --- | --- |
| **Code & Version History** | **Application Code & GitHub** | Stores source code and version history (`v1`, `v2`) | `git commit` / `git push` |
| **Role / Training Kit** | **Docker Image** | Packages code + dependencies into a runnable image | `docker build` / `docker push` |
| **HR Job Request Form** | **YAML Manifest** | Declares desired state for resources | `kubectl apply -f <file.yaml>` |
| **Department Floor** | **Namespace** | Isolates teams or environments logically | `kubectl get ns` |
| **ID Badge / Team Filter** | **Labels & Selectors** | Groups and matches Pods by key-value tags | `kubectl get pods -l app=suppor-deploy` |
| **Working Agent** | **Container** | Runs the application process from an image | `kubectl exec <pod> -- <cmd>` |
| **Agent's Desk / Cubicle** | **Pod** | Runs one or more containers with shared IP/volumes | `kubectl get pods` |
| **Team Lead / Shift Supervisor** | **ReplicaSet** | Keeps exact Pod replica count; replaces crashed Pods | `kubectl get rs` |
| **Manager** | **Deployment** | Manages ReplicaSets, rolling updates, and rollbacks | `kubectl rollout status deployment/<name>` |
| **SME (Durable Locker)** | **PV & PVC** | Provides persistent storage across Pod restarts | `kubectl get pv,pvc` |
| **Internal Intercom / Reception** | **ClusterIP / NodePort / LoadBalancer / Ingress** | Routes internal or external traffic to Pods | `kubectl get svc,ing` |
| **Team Group Notice Board** | **ConfigMap** | Stores non-sensitive team settings (`SUPPORT_TIER`, `SHIFT_WINDOW`) | `kubectl create configmap` / `kubectl patch configmap` |
| **Confidential Vault / Safe** | **Secret** | Stores sensitive data (`API_KEY`) safely | `kubectl create secret generic` |
| **Welcome Note at Shift Start** | **Environment Variables (`env`)** | Injected at Pod startup; unchanged until Pod restart | `kubectl set env` / `printenv` |
| **Live Broadcast / Shared Folder** | **Volume Mount (`volumeMounts`)** | Exposes ConfigMap/Secret keys as files; auto-syncs via `..data` | `kubectl patch deployment` / `cat <path>` |
| **Shift Change / Desk Refresh** | **Rollout Restart** | Replaces Pods so `env` picks up updated ConfigMap/Secret values | `kubectl rollout restart deployment/<name>` |:wq!

