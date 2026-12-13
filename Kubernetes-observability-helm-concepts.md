# Kubernetes Complete Study Notes (Company A Model)

## 1. Observability with Prometheus & Grafana (`monitoring` Namespace)

### Core Architecture & Mental Model
- **IT Staff (`Prometheus`)**: Scrapes metrics endpoints from targets on a regular interval and stores time-series data.
- **IT Manager (`Grafana`)**: Connects to Prometheus as a data source to query, visualize, and analyze metrics via **Explore** and dashboards.
- **Namespace Isolation**: Both Prometheus and Grafana are deployed in the `monitoring` namespace so observability workloads stay separated from application workloads.

### Key Service & Connectivity Details
- **Prometheus Service**: `prometheus-service` (`ClusterIP`, port `9090`)
  - In-cluster DNS URL used by Grafana:
    ```text
    http://prometheus-service.monitoring.svc.cluster.local:9090
    ```
- **Grafana Service**: `grafana-service` (`ClusterIP`, port `3000`)
  - In-cluster DNS URL:
    ```text
    grafana-service.monitoring.svc.cluster.local:3000
    ```

### Accessing Grafana & Verifying Metrics
1. **Port-Forward Grafana to Localhost**:
   ```bash
   kubectl port-forward svc/grafana-service -n monitoring 3000:3000
   ```
   *(Keep this terminal running while browsing to `http://localhost:3000`.)*

2. **Connect Prometheus Data Source**:
   - Navigate to **Connections -> Data sources** (or select the existing **Prometheus** entry if already present).
   - Set **Prometheus server URL** to:
     ```text
     http://prometheus-service.monitoring.svc.cluster.local:9090
     ```
   - Click **Save & test** and verify `"Successfully queried the Prometheus API"`.

3. **Query Metrics in Explore**:
   - Open **Explore** and run `up`.
   - A value of `1` (e.g., `{__name__="up", instance="localhost:9090", job="prometheus"}`) confirms the target is up and being scraped.
   - Try additional queries such as `process_cpu_seconds_total` to observe counter growth over time.

---

## 2. Kubernetes Package Management with Helm (`v4.3.3`)

### Core Helm Concepts
- **Repository (`repo`)**: An online store of packaged charts (similar to `apt` repositories).
- **Chart**: A bundle of Kubernetes manifest templates (`Deployment`, `Service`, `ConfigMap`, etc.) and default configuration values.
- **Release**: A running instance of a chart deployed into a Kubernetes cluster. You can install multiple releases from the same chart with different release names.

### Installation & Repository Workflow
```bash
# Check Helm version
helm version

# Install via snap if not installed
sudo snap install helm --classic

# Add Bitnami repository, update index, and search for NGINX
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo bitnami/nginx
```

### Release Lifecycle Commands (`helm-lab` Namespace)
1. **Install a Release (`helm install`)**:
   ```bash
   helm install my-nginx bitnami/nginx \
     --namespace helm-lab \
     --create-namespace \
     --set resources.requests.memory=128Mi \
     --set resources.requests.cpu=100m \
     --set resources.limits.memory=256Mi \
     --set resources.limits.cpu=250m
   ```

2. **Inspect & Verify**:
   ```bash
   helm list -n helm-lab
   kubectl get pods -n helm-lab
   ```

3. **Upgrade a Release (`helm upgrade`)**:
   ```bash
   helm upgrade my-nginx bitnami/nginx \
     --namespace helm-lab \
     --set replicaCount=2 \
     --set resources.requests.memory=128Mi \
     --set resources.requests.cpu=100m \
     --set resources.limits.memory=256Mi \
     --set resources.limits.cpu=250m
   ```

4. **Check Revision History (`helm history`)**:
   ```bash
   helm history my-nginx -n helm-lab
   ```

5. **Rollback to a Previous Revision (`helm rollback`)**:
   ```bash
   helm rollback my-nginx 1 -n helm-lab
   kubectl get pods -n helm-lab
   ```

6. **Uninstall Release & Clean Up Namespace**:
   ```bash
   helm uninstall my-nginx -n helm-lab
   kubectl delete namespace helm-lab
   kubectl get pods,svc -n monitoring
   ```

---

## 3. Custom `values.yaml` (In Progress)

### Why Use `values.yaml` Instead of Only `--set`?
- Keeps configuration declarative, version-controlled, and readable in Git.
- Easier to manage multi-line settings and nested structures (such as `resources`, `replicaCount`, or custom chart options).

### Workflow with `nginx-values.yaml`
```bash
# Inspect default chart values
helm show values bitnami/nginx | head -n 30

# Create custom values file
cat << 'EOF' > nginx-values.yaml
replicaCount: 1
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "256Mi"
    cpu: "250m"
EOF

# Install or upgrade using -f
helm install my-nginx bitnami/nginx \
  --namespace helm-lab \
  --create-namespace \
  -f nginx-values.yaml
```

---

## 4. Upcoming Topics Roadmap

### A. NetworkPolicies
- **Core Concept**: Kubernetes `NetworkPolicy` (`networking.k8s.io/v1`) controls ingress and egress traffic between Pods and namespaces.
- **Relationship to Helm**: `NetworkPolicy` is a native Kubernetes resource, not a Helm-only feature—though charts often include a `NetworkPolicy` template controlled by values (such as `networkPolicy.enabled`).
- **CNI Enforcement**: Rules only take effect if the cluster's CNI plugin enforces `NetworkPolicy`, so traffic testing is essential.

### B. Kubernetes Troubleshooting Playbook
- **Core Diagnostic Loop**:
  - `kubectl get pods,svc,events -n <namespace>`
  - `kubectl describe pod <pod-name> -n <namespace>`
  - `kubectl logs <pod-name> -n <namespace> --previous`
- **Common Failure Modes**: `Pending` (scheduling/resources/PVC), `CrashLoopBackOff` (app startup/config errors), and `ImagePullBackOff` (registry/tag/auth issues).

### C. PagerDuty & Alerting Flow
- **Role**: Incident management and on-call alerting platform for routing alerts, notifications, and escalation policies.
- **Integration with Observability**: Alert rules / Alertmanager / Grafana alerts send webhook notifications when thresholds or availability rules trigger, prompting engineers to inspect (`kubectl`) and recover (`helm rollback` / config fix).
