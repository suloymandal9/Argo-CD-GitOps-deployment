# Prometheus and Grafana Installation Commands

| Command | What it does |
|---|---|
| `kubectl get all` | Lists Kubernetes resources in the current namespace. |
| `curl -fsSL -o get_helm.sh <URL>` | Downloads the Helm installation script. |
| `ls` | Lists files and directories. |
| `chmod +x get_helm.sh` | Gives execute permission to the script. |
| `./get_helm.sh` | Installs Helm. |
| `helm` | Displays Helm commands and help. |
| `helm repo add prometheus-community <URL>` | Adds the Prometheus Community Helm repository. |
| `helm repo add stable <URL>` | Adds the Stable Helm repository. |
| `helm repo list` | Lists added Helm repositories. |
| `helm repo update` | Updates repository chart information. |
| `kubectl create namespace monitoring` | Creates the monitoring namespace. |
| `helm install kind-prometheus ...` | Installs Prometheus, Grafana, Alertmanager and monitoring components using Helm. |
| `kubectl get svc -n monitoring` | Lists services in the monitoring namespace. |
| `kubectl get pods -n monitoring` | Checks monitoring Pods and their status. |
| `kubectl port-forward ...9090:9090...` | Exposes Prometheus locally on port 9090. |
| `kubectl get svc` | Lists services in the current namespace. |
| `kubectl port-forward service/vote 5000:5000...` | Exposes the Vote application on port 5000. |
| `kubectl port-forward ...3000:80...` | Exposes Grafana locally on port 3000. |
| `kubectl get secrets -A \| grep grafana` | Searches all namespaces for Grafana Secrets. |
| `kubectl get secret ... -o jsonpath=... \| base64 -d` | Retrieves and decodes the Grafana admin password. |

## Important Command Options

- `-n monitoring` → Specifies the monitoring namespace.
- `-A` → Checks all namespaces.
- `&` → Runs the port-forward command in the background.
- `NodePort` → Exposes a Kubernetes service through a port on the cluster nodes.
