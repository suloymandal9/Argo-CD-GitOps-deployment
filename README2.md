# **Kubernetes Monitoring using Prometheus, Grafana and Helm**

## **1. Project Overview**

The objective of this project is to implement Kubernetes monitoring using Prometheus, Grafana and Helm.

In the previous project, we deployed the Cats & Dogs Voting Application on a Kubernetes cluster using Kind and Argo CD. In this project, we extend that environment by installing Prometheus and Grafana to monitor Kubernetes nodes, Pods, containers and application performance.

Prometheus collects and stores metrics, while Grafana visualizes those metrics through monitoring dashboards.

**Project Flow:**

```plaintext
AWS EC2 Ubuntu
      |
      v
Docker
      |
      v
Kind Kubernetes Cluster
      |
      v
Cats & Dogs Voting Application
      |
      v
Helm
      |
      v
Prometheus + Grafana
      |
      v
Monitoring Dashboard
```

## **2. Technologies Used**

| Technology         | Purpose                                      |
| ------------------ | -------------------------------------------- |
| AWS EC2            | Hosting the monitoring environment           |
| Ubuntu             | Operating system                             |
| Docker             | Container runtime                            |
| Kind               | Kubernetes cluster                           |
| kubectl            | Kubernetes resource management               |
| Helm               | Kubernetes package manager                   |
| Prometheus         | Metrics collection and storage               |
| Grafana            | Metrics visualization                        |
| Alertmanager       | Alert management                             |
| Node Exporter      | Collecting node-level metrics                |
| Kube State Metrics | Collecting Kubernetes resource-state metrics |
| Argo CD            | GitOps-based application deployment          |

## **3. What is Observability?**

Observability means understanding the internal health and performance of an application or infrastructure by analyzing the data it generates.

There are three important pillars:

**Monitoring:** Continuously checking application and infrastructure performance, such as CPU, memory and network usage.

**Logging:** Collecting application and system events to troubleshoot errors.

**Tracing:** Tracking requests as they travel across different services to identify failures and performance issues.

**Alerting:** Sending notifications when configured monitoring conditions are met.

## **4. What is Prometheus?**

Prometheus is an open-source monitoring system and time-series database.

It collects metrics from applications and infrastructure at regular intervals and stores them with timestamps.

For example:

| Time     | CPU Usage |
| -------- | --------- |
| 10:00 AM | 30%       |
| 10:05 AM | 45%       |
| 10:10 AM | 60%       |
| 10:15 AM | 85%       |

Prometheus mainly performs two operations:

- Scraping: Collecting metrics from configured endpoints.
- Querying: Retrieving metrics using PromQL.

**Why?**

To collect and store Kubernetes and application performance metrics.

## **5. What is Grafana?**

Grafana is an open-source visualization and dashboard tool.

It connects to Prometheus as a data source and displays collected metrics through graphs, charts and dashboards.

**Why?**

To visualize CPU, memory, network and Kubernetes resource information in one place.

## **6. Prometheus vs Grafana**

| Prometheus                        | Grafana                        |
| --------------------------------- | ------------------------------ |
| Monitoring and metrics collection | Visualization and dashboard    |
| Collects metrics                  | Displays metrics               |
| Stores time-series data           | Queries data sources           |
| Uses PromQL                       | Supports multiple data sources |

# **PART 1 — Infrastructure and Application Setup**

## **7. Launch AWS EC2 Instance**

Launch an Ubuntu EC2 instance.

| Configuration    | Value         |
| ---------------- | ------------- |
| Instance Name    | observability |
| Instance Type    | t2.medium     |
| Operating System | Ubuntu        |
| Storage          | 15 GB         |

**Why?**

To host the Kubernetes cluster and monitoring components.

## **8. Install Docker**

```bash
sudo apt-get update
sudo apt-get install docker.io -y

sudo systemctl start docker
sudo systemctl enable docker

sudo usermod -aG docker $USER
newgrp docker

docker ps
```

**Why?**

Kind uses Docker containers to create Kubernetes nodes.

## **9. Clone GitHub Repository**

```bash
git clone <GITHUB_REPOSITORY_URL>

cd cats-voting-app

ls
```

**Why?**

To download the project source code, installation scripts and Kubernetes configuration files.

## **10. Install Kind and kubectl**

Install Kind:

```bash
chmod +x install-kind.sh
./install-kind.sh

kind version
```

Install kubectl using the provided installation script:

```bash
chmod +x install-kubectl.sh
./install-kubectl.sh

kubectl version --client
```

**Why?**

Kind creates the Kubernetes cluster, while kubectl manages its resources.

## **11. Create Kind Kubernetes Cluster**

Create a three-node cluster with one control-plane node and two worker nodes.

```bash
kind create cluster --name my-cluster --config config.yml
```

Verify:

```bash
kind get clusters
kubectl get nodes
```

**Why?**

To provide a Kubernetes environment for deploying the voting application and monitoring stack.

## **12. Deploy Cats & Dogs Voting Application**

Navigate to the Kubernetes specifications directory:

```bash
cd k8s-specifications
```

Apply the Kubernetes manifests:

```bash
kubectl apply -f .
```

Verify:

```bash
kubectl get all
```

The application consists of:

- Vote Frontend
- Result Frontend
- Worker
- Redis
- PostgreSQL

**Why?**

We need the application running before configuring monitoring.

# **PART 2 — Install Helm and Monitoring Stack**

## **13. What is Helm?**

Helm is a package manager for Kubernetes.

It helps install, upgrade, manage and uninstall Kubernetes applications using Helm Charts.

**What is a Helm Chart?**

A Helm Chart is a package containing Kubernetes configuration templates and files required to deploy an application.

**Why?**

Instead of manually managing multiple Kubernetes YAML files, we can use Helm to install and manage applications more easily.

## **14. Install Helm**

Install Helm 3 using the installation script.

```bash
chmod +x get_helm.sh
./get_helm.sh
```

Verify:

```bash
helm version
```

**Why?**

We need Helm to install Prometheus and Grafana using the Kubernetes monitoring Helm Chart.

## **15. Add Helm Repositories**

Add the Prometheus Community repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

Add the Stable repository used in the tutorial:

```bash
helm repo add stable https://charts.helm.sh/stable
```

Verify repositories:

```bash
helm repo list
```

Update repositories:

```bash
helm repo update
```

**Why?**

Helm repositories contain charts that we can download and install into Kubernetes.

## **16. Create Monitoring Namespace**

```bash
kubectl create namespace monitoring
```

Verify:

```bash
kubectl get namespaces
```

**Why?**

To keep Prometheus, Grafana and other monitoring resources separate from application resources.

## **17. Install Prometheus and Grafana using Helm**

The tutorial uses the `kube-prometheus-stack` Helm Chart.

It installs monitoring components such as:

- Prometheus
- Grafana
- Alertmanager
- Node Exporter
- Kube State Metrics

The tutorial configures the following NodePorts:

| Component    | NodePort |
| ------------ | -------- |
| Prometheus   | 30000    |
| Grafana      | 31002    |
| Alertmanager | 32000    |

Grafana uses port `31002` because the Vote application already uses NodePort `31000`.

**Why?**

To install the complete Kubernetes monitoring stack and expose the monitoring services.

## **18. Verify Monitoring Components**

```bash
kubectl get pods -n monitoring

kubectl get svc -n monitoring

kubectl get all -n monitoring
```

**Why?**

To confirm that Prometheus, Grafana, Alertmanager and the other monitoring components are deployed successfully.

## **19. What is Node Exporter?**

Node Exporter collects system-level metrics from Linux machines.

It collects information such as:

- CPU usage.
- Memory utilization.
- Disk utilization.
- Network statistics.
- System load.

**Why?**

To provide node-level metrics to Prometheus for monitoring.

## **20. What is Alertmanager?**

Alertmanager is a component of the Prometheus ecosystem that manages alerts generated by Prometheus.

It can send notifications through configured channels such as email or Slack.

**Why?**

To notify the DevOps team when monitoring conditions indicate a problem.

# **PART 3 — Prometheus Configuration and Monitoring**

## **21. Access Prometheus Dashboard**

Check the monitoring Services:

```bash
kubectl get svc -n monitoring
```

Find the Prometheus Service:

```plaintext
kind-prometheus-kube-prometheus-prometheus
```

Access it using port forwarding:

```bash
kubectl port-forward svc/kind-prometheus-kube-prometheus-prometheus \
-n monitoring 9090:9090 --address=0.0.0.0
```

Open:

```plaintext
http://EC2_PUBLIC_IP:9090
```

**Why?**

To access the Prometheus web interface and query collected metrics.

## **22. Verify Prometheus Targets**

In Prometheus UI:

1. Navigate to Status.
2. Click Targets.
3. Check the available monitoring endpoints.
4. Verify their status.

- UP: Prometheus is successfully scraping the target.
- DOWN: Prometheus cannot successfully scrape the target.

**Why?**

To confirm that Prometheus is successfully collecting metrics from configured endpoints.

## **23. What is PromQL?**

PromQL stands for Prometheus Query Language.

It is used to retrieve and analyze metrics stored in Prometheus.

**Why?**

To query CPU, memory, network and other monitoring metrics.

## **24. Monitor Container CPU Usage**

Example PromQL query:

```promql
sum(
  rate(container_cpu_usage_seconds_total{
    namespace="default",
    container!=""
  }[5m])
)
```

**Explanation:**

- `container_cpu_usage_seconds_total`: Cumulative CPU time used by containers.
- `namespace="default"`: Selects containers in the default namespace.
- `rate()`: Calculates the average increase per second.
- `sum()`: Adds the matching container CPU usage.

**Why?**

To understand how much CPU resources application containers are consuming.

## **25. Monitor Container Network Traffic**

Example PromQL query:

```promql
sum(
  rate(container_network_receive_bytes_total{
    namespace="default"
  }[5m])
)
```

**Explanation:**

- `container_network_receive_bytes_total`: Total incoming network bytes.
- `namespace="default"`: Selects the default namespace.
- `rate()`: Calculates incoming traffic per second.
- `sum()`: Adds traffic from matching containers.

**Why?**

To monitor incoming network traffic and understand application network activity.

## **26. Generate Application Traffic**

Check the Vote Service:

```bash
kubectl get svc
```

Expose the application:

```bash
kubectl port-forward svc/vote 5000:5000 --address=0.0.0.0
```

Open:

```plaintext
http://EC2_PUBLIC_IP:5000
```

Generate some application requests and check the Prometheus CPU and network metrics again.

**Why?**

To observe how application traffic can affect CPU and network utilization.

# **PART 4 — Grafana Configuration and Dashboard**

## **27. Access Grafana Dashboard**

Check Grafana Service:

```bash
kubectl get svc -n monitoring
```

Find:

```plaintext
kind-prometheus-grafana
```

Access Grafana using port forwarding:

```bash
kubectl port-forward svc/kind-prometheus-grafana \
-n monitoring 3000:80 --address=0.0.0.0
```

Open:

```plaintext
http://EC2_PUBLIC_IP:3000
```

Login credentials used in the tutorial:

```plaintext
Username: admin
Password: prom-operator
```

**Why?**

To access the Grafana web interface and create monitoring dashboards.

## **28. Grafana User Management**

Grafana allows administrators to create users and assign different permissions.

Example user:

| Field    | Value                 |
| -------- | --------------------- |
| Name     | Demo                  |
| Username | demo                  |
| Email    | demo\@example.com     |
| Password | Set a secure password |

Grafana provides three common roles:

| Role   | Permission                    |
| ------ | ----------------------------- |
| Viewer | View dashboards               |
| Editor | Create and modify dashboards  |
| Admin  | Manage Grafana administration |

**Why?**

To manage dashboard access and provide different permissions to different users.

## **29. Configure Prometheus as Grafana Data Source**

Grafana uses data sources to retrieve information.

In our project, Prometheus is the data source.

Steps:

1. Open Grafana.
2. Navigate to Connections.
3. Select Data Sources.
4. Check whether Prometheus is already configured.

The Prometheus data source may already be configured automatically by the Helm Chart.

**Why?**

Grafana needs a data source to retrieve monitoring metrics and display them in dashboards.

## **30. Create Grafana Dashboard**

Steps:

1. Open Grafana.
2. Navigate to Dashboards.
3. Select New Dashboard.
4. Click Add Visualization.
5. Select Prometheus as the data source.
6. Enter a PromQL query.
7. Select a visualization type.
8. Click Apply.
9. Save the dashboard.

Example CPU query:

```promql
sum(
  rate(container_cpu_usage_seconds_total{
    namespace="default",
    container!=""
  }[5m])
)
```

Example network query:

```promql
sum(
  rate(container_network_receive_bytes_total{
    namespace="default"
  }[5m])
)
```

**Why?**

To visualize multiple monitoring metrics through a centralized dashboard.

## **31. Import an Existing Kubernetes Dashboard**

Instead of creating dashboards manually, we can import an existing dashboard from the Grafana dashboard library.

Steps:

1. Open the Grafana dashboard library.
2. Search for Kubernetes dashboards.
3. Select a suitable dashboard.
4. Copy its Dashboard ID.
5. Open Grafana.
6. Navigate to Dashboards.
7. Select New and Import.
8. Paste the Dashboard ID.
9. Click Load.
10. Select Prometheus as the data source.
11. Click Import.

**Why?**

To quickly create a Kubernetes monitoring dashboard using preconfigured panels and queries.

## **32. Monitor Kubernetes Cluster**

After importing the dashboard, we can monitor:

- Cluster CPU utilization.
- Cluster memory utilization.
- Node CPU usage.
- Node memory usage.
- Pod information.
- Container network traffic.
- Kubernetes resource information.

We can also change the dashboard time range, such as the last 15 minutes or last 6 hours.

**Why?**

To get a centralized view of Kubernetes cluster health and application performance.

# **PART 5 — Interview Preparation**

## **33. Important Interview Questions**

**Q1. What is Observability?**

Observability is the ability to understand application and infrastructure health by analyzing metrics, logs and traces.

**Q2. What is Prometheus?**

Prometheus is an open-source monitoring system and time-series database used to collect and store metrics.

**Q3. What is Grafana?**

Grafana is a visualization tool used to create dashboards from metrics collected by systems such as Prometheus.

**Q4. What is PromQL?**

PromQL is the query language used to retrieve and analyze metrics stored in Prometheus.

**Q5. What is a Prometheus Target?**

A target is an endpoint from which Prometheus collects metrics.

**Q6. What is Node Exporter?**

Node Exporter collects Linux system metrics such as CPU, memory, disk and network utilization.

**Q7. What is Alertmanager?**

Alertmanager manages Prometheus alerts and sends notifications through configured notification channels.

**Q8. What is Helm?**

Helm is a package manager for Kubernetes used to install, upgrade and manage applications using Helm Charts.

**Q9. What is a Grafana Data Source?**

A data source is where Grafana retrieves information. In our project, Prometheus is the data source.

**Q10. What is a Grafana Dashboard?**

A dashboard is a collection of panels that display metrics using graphs, charts and visualizations.

**Q11. What is the difference between NodePort and Port Forwarding?**

NodePort exposes a Kubernetes Service through a port on cluster nodes. Port forwarding creates a temporary connection between a local port and a Kubernetes Service or Pod.

**Q12. How do you monitor CPU usage in Prometheus?**

We use PromQL queries with metrics such as `container_cpu_usage_seconds_total` and the `rate()` function.

**Q13. How do you monitor network traffic?**

We use metrics such as `container_network_receive_bytes_total` and `container_network_transmit_bytes_total` with PromQL.

**Q14. How do you import a Kubernetes dashboard into Grafana?**

We copy the dashboard ID from the Grafana dashboard library, select Import in Grafana, paste the ID, select Prometheus as the data source and import the dashboard.

## **34. Interview Explanation**

I implemented Kubernetes monitoring using Prometheus, Grafana and Helm on an AWS EC2 Ubuntu server.

First, I installed Docker, Kind and kubectl and created a three-node Kubernetes cluster consisting of one control-plane node and two worker nodes. Then I deployed the Cats & Dogs Voting Application, which consists of Vote, Result, Worker, Redis and PostgreSQL components.

After that, I installed Helm, added the Prometheus Community repository and deployed the kube-prometheus-stack Helm Chart in a separate monitoring namespace. This installed monitoring components such as Prometheus, Grafana, Alertmanager, Node Exporter and Kube State Metrics.

Next, I accessed Prometheus using port forwarding and verified the monitoring targets. I used PromQL queries to monitor container CPU utilization and network traffic. I also generated requests to the Vote application to observe changes in the collected metrics.

Then I accessed Grafana, verified Prometheus as the data source, and explored user management and role-based access. I created monitoring visualizations and imported an existing Kubernetes dashboard using its Dashboard ID.

Finally, I used Grafana to visualize Kubernetes metrics such as CPU utilization, memory usage, network traffic and cluster resource information.

This project helped me understand Kubernetes observability, metrics collection, monitoring, visualization and Helm-based deployment.

# **35. Command Gist — Quick Revision**

### **Docker Installation**

```bash
sudo apt-get update
sudo apt-get install docker.io -y

sudo systemctl start docker
sudo systemctl enable docker

sudo usermod -aG docker $USER
newgrp docker

docker ps
```

### **Clone Repository**

```bash
git clone <GITHUB_REPOSITORY_URL>
cd cats-voting-app
ls
```

### **Install Kind**

```bash
chmod +x install-kind.sh
./install-kind.sh

kind version
```

### **Create Kind Cluster**

```bash
kind create cluster --name my-cluster --config config.yml

kind get clusters
kubectl get nodes
```

### **Install kubectl**

```bash
chmod +x install-kubectl.sh
./install-kubectl.sh

kubectl version --client
```

### **Deploy Application**

```bash
cd k8s-specifications

kubectl apply -f .

kubectl get all
```

### **Install Helm**

```bash
chmod +x get_helm.sh
./get_helm.sh

helm version
```

### **Add Helm Repositories**

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo add stable https://charts.helm.sh/stable

helm repo list
helm repo update
```

### **Create Monitoring Namespace**

```bash
kubectl create namespace monitoring

kubectl get namespaces
```

### **Verify Monitoring Components**

```bash
kubectl get pods -n monitoring

kubectl get svc -n monitoring

kubectl get all -n monitoring
```

### **Access Prometheus**

```bash
kubectl port-forward svc/kind-prometheus-kube-prometheus-prometheus \
-n monitoring 9090:9090 --address=0.0.0.0
```

Browser:

```plaintext
http://EC2_PUBLIC_IP:9090
```

### **Access Grafana**

```bash
kubectl port-forward svc/kind-prometheus-grafana \
-n monitoring 3000:80 --address=0.0.0.0
```

Browser:

```plaintext
http://EC2_PUBLIC_IP:3000
```

### **Access Vote Application**

```bash
kubectl port-forward svc/vote 5000:5000 --address=0.0.0.0
```

### **Useful Helm Commands**

```bash
helm version
helm repo list
helm repo update
helm list -A
```

### **Useful Kubernetes Commands**

```bash
kubectl get nodes
kubectl get pods -A
kubectl get services -A
kubectl get deployments -A
kubectl get namespaces
kubectl get all -n monitoring
```

## **36. Important Ports**

| Component             | Port  |
| --------------------- | ----- |
| Prometheus internal   | 9090  |
| Prometheus NodePort   | 30000 |
| Grafana internal      | 3000  |
| Grafana NodePort      | 31002 |
| Alertmanager NodePort | 32000 |
| Vote Application      | 5000  |
| Result Application    | 5001  |
