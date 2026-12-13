# Kubernetes Complete Study Notes: The "Company A" Support Center Model

Welcome to the comprehensive Kubernetes study guide built around the real-world **Company A Support Center** analogy. Every Kubernetes concept, workload, and security rule in this guide maps directly to a real role inside Company A, followed by complete, verified YAML configurations and command-line validation steps.

---

## 1. Master Reference Table: Company A Roles vs. Kubernetes Concepts

| Company A Real-World Role | Kubernetes Object | Core Purpose & Behavior | Key Status / Lifecycle |
| :--- | :--- | :--- | :--- |
| **Junior Operations Trainee** | `ServiceAccount` (`junior-ops`) | A dedicated non-human identity badge created so an automated tool or junior operator can log into the cluster. | Active Identity |
| **Read-Only Visitor Pass Rules** | `Role` (`pod-reader`) | Defines exact permissions inside a single namespace—specifically allowing `get` and `list` on `pods`, while blocking `delete` or `create`. | Scoped to `default` namespace |
| **Assigning the Badge to the Pass** | `RoleBinding` (`read-pods-binding`) | Connects the `junior-ops` identity (`ServiceAccount`) to the `pod-reader` permissions (`Role`). | Enforces RBAC |
| **Regular Support Agents** | `Deployment` | Permanent customer support staff who stay at their desks continuously (`Running`) answering incoming customer calls. If one leaves, another replaces them. | Continuous `Running` (`1/1`) |
| **Building Security Guard** | `DaemonSet` (`support-node-guard`) | Every physical office building (`Node`) must have **exactly one** permanent security guard on duty. Adding a new building automatically assigns a new guard. | Continuous `Running` (`1/1` per Node) |
| **One-Time Project Contractor** | `Job` (`support-batch-check`) | Hired for a single, specific batch task (such as auditing old tickets). Once the task finishes, their contract ends and they leave. | Runs once, then `Completed` (`0/1`) |
| **QA Analyst (Quality Assurance)** | `CronJob` (`support-qa-check`) | Nobody has to call or remind the QA Analyst. On a fixed schedule (e.g., every minute), QA automatically arrives, inspects agent tickets (`Job`), and leaves (`Completed`). | Scheduled (`*/1 * * * *`), can be paused via `suspend: true` |

---

## 2. Role-Based Access Control (RBAC): Managing Staff Permissions

### Concept & Company A Analogy
In Company A, you do not give every new trainee the master keys to the building. Instead, HR issues a specific **ID Badge (`ServiceAccount`)**, writes a **Permission Policy (`Role`)** that only allows viewing office desks without modifying anything, and links the badge to that policy using an **Assignment Record (`RoleBinding`)**.

### Key Technical Rules
* **Namespace Scope:** A `Role` and `RoleBinding` apply only within a specific namespace (such as `default`). For cluster-wide permissions across all namespaces, Kubernetes uses `ClusterRole` and `ClusterRoleBinding`.
* **Least Privilege Principle:** Grant only the exact verbs needed (`get`, `list`) on the exact resources (`pods`). Write actions (`create`, `delete`, `patch`) are denied by default unless explicitly listed.
* **Impersonation Testing (`--as`):** Administrators test permissions safely using `kubectl auth can-i` or `--as=system:serviceaccount:default:junior-ops`.

### Hands-On YAML & Verification Commands
* **Create ServiceAccount (`sa-junior-ops.yaml`):**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: junior-ops
  namespace: default
```
* **Create Read-Only Role (`role-pod-reader.yaml`):**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
```
* **Bind Role to ServiceAccount (`rolebinding-junior-ops.yaml`):**
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: junior-ops
    namespace: default
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```
* **Validation Commands:**
  * `kubectl get pods --as=system:serviceaccount:default:junior-ops` -> **Allowed** (lists pods).
  * `kubectl delete pod <pod-name> --as=system:serviceaccount:default:junior-ops` -> **Forbidden** (`Error from server (Forbidden)`).

---

## 3. DaemonSets: Building Security Guards (One Pod per Node)

### Concept & Company A Analogy
Company A operates multiple office buildings (**Worker Nodes**). Regardless of how many regular support agents (`Deployment` pods) work inside a building, Company A requires **exactly one Building Security Guard (`DaemonSet` pod)** stationed at every single building to monitor safety, collect logs, and watch server health.

### Why a Regular `Deployment` Is Not Enough
If you create a `Deployment` with `replicas: 3` across 3 Nodes, the Kubernetes scheduler might place 2 Pods on Node 1, 1 Pod on Node 2, and 0 Pods on Node 3. A `DaemonSet` bypasses uneven scheduling and guarantees **one Pod per matching Node**.

### Key Technical Behaviors
* **Automatic Scale-Out with Nodes:** When a new Node joins the cluster, the `DaemonSet` controller automatically schedules a Pod onto that new Node.
* **Automatic Cleanup:** When a Node is removed from the cluster, its `DaemonSet` Pod is garbage-collected automatically.
* **Continuous Lifecycle:** Because a security guard stays on duty as long as the building exists, `DaemonSet` Pods run continuously (`STATUS: Running`, `READY: 1/1`).
* **Real-World Production Use Cases:** Node log collectors (Fluentd, Filebeat), host monitoring agents (Prometheus Node Exporter, Datadog), and cluster networking/security daemons (kube-proxy, CNI plugins).

### Verified YAML Configuration (`daemonset-guard.yaml`)
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: support-node-guard
spec:
  selector:
    matchLabels:
      app: node-guard
  template:
    metadata:
      labels:
        app: node-guard
    spec:
      containers:
        - name: guard-agent
          image: busybox:1.36
          command:
            - /bin/sh
            - -c
          args:
            - while true; do echo "Building security guard active on $(hostname)"; sleep 30; done
```

### Verification Commands
* `kubectl apply -f daemonset-guard.yaml`
* `kubectl get daemonset` (Confirms `DESIRED`, `CURRENT`, and `READY` match the number of Nodes).
* `kubectl get pods -o wide` (Confirms one `support-node-guard-xxxxx` Pod is `Running` on each Node).

---

## 4. Jobs: One-Time Project Contractors (Run-to-Completion)

### Concept & Company A Analogy
Sometimes Company A needs a special, one-time project completed—such as auditing historical support tickets, cleaning up expired files, or generating a single end-of-quarter batch report. HR hires a **One-Time Project Contractor (`Job`)**. The contractor arrives, completes the assigned task, and leaves. They do not sit at a desk forever answering ongoing phone calls.

### Why a `Deployment` Is Wrong for Batch Tasks
A `Deployment` expects its Pods to stay alive forever. If a container finishes its script and exits with code `0`, a `Deployment` treats that exit as a crash and restarts the Pod in an infinite loop. A **`Job`** understands that exit code `0` means **mission accomplished**.

### Key Technical Behaviors & Fields
* **`STATUS: Completed` (`READY: 0/1`):** Once the container finishes its command successfully, the Pod transitions to `Completed` (internally `Succeeded`). It stops consuming CPU/RAM while keeping its logs available for inspection.
* **`restartPolicy: Never` or `OnFailure`:** Mandatory for `Job` Pod templates (cannot use `Always`).
* **`backoffLimit: 2`:** If the task fails due to a temporary glitch, Kubernetes retries up to 2 times before marking the entire `Job` as `Failed`.
* **`completions` & `parallelism`:** Can be configured when multiple batch items must be processed sequentially or in parallel.
* **Real-World Production Use Cases:** One-time database schema migrations, historical data backfills, batch PDF/CSV report generation, and post-deployment smoke tests.

### Verified YAML Configuration (`job-support-report.yaml`)
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: support-batch-check
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: batch-runner
          image: busybox:1.36
          command:
            - /bin/sh
            - -c
          args:
            - echo "Company A batch check started"; sleep 5; echo "Batch check completed"
```

### Critical YAML Indentation Lesson Learned
* Inside `containers:`, properties like `name`, `image`, `command`, and `args` are siblings and must align at the exact same indentation level (e.g., 12 spaces).
* Misaligning `args:` under `command:` causes `yaml: did not find expected '-' indicator` or schema validation errors. Always use spaces—never tabs.

### Verification Commands
* `kubectl apply -f job-support-report.yaml`
* `kubectl get jobs` (Shows `COMPLETIONS: 1/1`).
* `kubectl get pods` (Shows `support-batch-check-xxxxx` with `READY: 0/1` and `STATUS: Completed`).
* `kubectl logs <job-pod-name>` (Outputs `Company A batch check started` and `Batch check completed`).

---

## 5. CronJobs: The QA Analyst (Automated Scheduled Tasks)

### Concept & Company A Analogy
In Company A, the **QA (Quality Assurance) Analyst (`CronJob`)** monitors the quality of customer support work. Nobody has to call, email, or remind the QA Analyst to do their job. On a strict, recurring schedule, QA automatically walks in, inspects recent support tickets (by triggering a `Job`), writes a timestamped report, and leaves (`Completed`) until the next scheduled inspection time arrives.

### How `CronJob` Relates to `Job` and `Pod`
A `CronJob` is a **scheduler wrapper** around a `Job`:
1. **`CronJob`** watches the clock using standard Cron syntax (`minute hour day-of-month month day-of-week`).
2. When the scheduled time arrives, the `CronJob` creates a **`Job`** using its `jobTemplate`.
3. That `Job` creates a **`Pod`**, runs the QA inspection script, and finishes in **`Completed`** status.

### Key Technical Fields
* **`schedule: "*/1 * * * *"`:** Runs every 1 minute (great for testing; in production, schedules like `"0 2 * * *"` run daily at 2:00 AM).
* **`successfulJobsHistoryLimit: 2`:** Automatically retains only the last 2 completed `Job` records and deletes older ones so the cluster stays clean.
* **`suspend: true` / `false`:** Temporarily pauses future scheduled executions (like giving the QA Analyst a holiday) without deleting the `CronJob` definition or past logs.

### Verified YAML Configuration (`cronjob-qa-check.yaml`)
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: support-qa-check
spec:
  schedule: "*/1 * * * *"
  suspend: true
  successfulJobsHistoryLimit: 2
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: qa-analyst
              image: busybox:1.36
              command:
                - /bin/sh
                - -c
              args:
                - echo "Company A QA checking agent tickets at $(date)"
```

### Verification Commands
* `kubectl apply -f cronjob-qa-check.yaml`
* `kubectl get cronjob` (Displays `SCHEDULE`, `SUSPEND`, `ACTIVE`, and `LAST SCHEDULE`).
* `kubectl get pods` (Shows multiple `support-qa-check-<timestamp>-xxxxx` Pods in `Completed` status).
* `kubectl logs <qa-pod-name>` (Verifies the exact timestamped QA audit message).

---

## 6. Quick Side-by-Side Comparison: `DaemonSet` vs. `Job` vs. `CronJob`

| Feature | `DaemonSet` | `Job` | `CronJob` |
| :--- | :--- | :--- | :--- |
| **Company A Role** | Building Security Guard | One-Time Project Contractor | QA Analyst |
| **Trigger Mechanism** | Node existence in the cluster | Manual `kubectl apply` (one-time) | Recurring time schedule (`cron`) |
| **Target Placement** | 1 Pod per matching Node | Any suitable Node selected by scheduler | Any suitable Node via spawned `Job` |
| **End State** | Stays `Running` (`1/1`) indefinitely | Finishes as `Completed` (`0/1`) | Spawns `Job` Pods that finish as `Completed` |
| **API Version** | `apps/v1` | `batch/v1` | `batch/v1` |
| **How to Pause** | Delete or adjust `nodeSelector` | Delete the `Job` | Set `spec.suspend: true` |

---

## 7. Next Study Milestone (Upcoming)
* **StatefulSets & Headless Services:** Senior Support Specialists in Company A who have **permanent dedicated desks (`pod-0`, `pod-1`, `pod-2`)** and **personal locked filing cabinets (`PersistentVolumeClaims`)** that stay with them even if they step away and return.
