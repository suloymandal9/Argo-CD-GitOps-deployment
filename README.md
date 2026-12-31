#  App Deployment using Kind, Argo CD and Kubernetes Dashboard**

## **1. Project Overview**

The objective of this project is to deploy a Cats & Dogs Voting Application on a Kubernetes cluster using Kind, Docker, Argo CD and Kubernetes Dashboard.

The project demonstrates how to create a multi-node Kubernetes cluster on an AWS EC2 Ubuntu server, deploy an application using Kubernetes YAML manifests, implement GitOps using Argo CD, and monitor cluster resources using Kubernetes Dashboard.

**Project Flow:** Create Kubernetes Cluster → Deploy Application → Configure Argo CD → Implement GitOps → Access Application → Monitor Cluster

## **2. Technologies Used**

| Technology           | Purpose                                  |
| -------------------- | ---------------------------------------- |
| AWS EC2              | Hosting the Kubernetes environment       |
| Ubuntu               | Operating system                         |
| Docker               | Container runtime for Kind nodes         |
| Kind                 | Creating Kubernetes cluster using Docker |
| Kubernetes           | Container orchestration                  |
| kubectl              | Managing Kubernetes resources            |
| Argo CD              | GitOps-based application deployment      |
| GitHub               | Source code and Kubernetes manifests     |
| Kubernetes Dashboard | Cluster monitoring                       |
| YAML                 | Kubernetes resource configuration        |

## **3. Project Architecture**

```plaintext
AWS EC2 Ubuntu Server
        |
        v
      Docker
        |
        v
 Kind Kubernetes Cluster
        |
        |-- Control Plane Node
        |
        |-- Worker Node 1
        |
        |-- Worker Node 2
        |
        v
 Application Components
        |
        |-- Vote Frontend
        |-- Result Frontend
        |-- Worker
        |-- Redis
        |-- PostgreSQL
        |
        v
      Argo CD
        |
        v
 GitHub Repository
 (Kubernetes Manifests)
```

**Application Flow:**

```plaintext
Vote Frontend
      |
      v
     Redis
      |
      v
    Worker
      |
      v
  PostgreSQL
      |
      v
 Result Frontend
```

# **PART 1 — Infrastructure Setup**

## **4. Launch AWS EC2 Instance**

Launch an Ubuntu EC2 instance to host the Kubernetes environment.

| Configuration    | Value     |
| ---------------- | --------- |
| Instance Type    | t2.medium |
| Operating System | Ubuntu    |
| Storage          | 15 GB     |
| Cluster Tool     | Kind      |

**Why?**

To create a Kubernetes lab environment using Docker containers instead of launching multiple EC2 instances.

**Important:** Kind creates Kubernetes nodes as Docker containers running on the same EC2 instance.

## **5. Install Docker**

Install Docker on the Ubuntu server.

```bash
sudo apt update
sudo apt install docker.io -y
```

Start and enable Docker:

```bash
sudo systemctl start docker
sudo systemctl enable docker
```

Add the current user to the Docker group:

```bash
sudo usermod -aG docker $USER
```

Reconnect to the EC2 instance and verify:

```bash
docker ps
docker version
```

**Why?**

Kind uses Docker containers to create Kubernetes control-plane and worker nodes.

## **6. Install Kind**

Download and install Kind using the installation script from the project repository.

Verify the installation:

```bash
kind version
```

**Why?**

Kind allows us to create and manage Kubernetes clusters locally using Docker containers.

## **7. Create Kind Kubernetes Cluster**

Create a configuration file named `config.yml`.

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: my-cluster

nodes:
  - role: control-plane
    image: kindest/node:v1.30.0

  - role: worker
    image: kindest/node:v1.30.0

  - role: worker
    image: kindest/node:v1.30.0
```

Create the cluster:

```bash
kind create cluster --config config.yml
```

Verify the cluster:

```bash
kind get clusters
kubectl get nodes
```

**Why?**

To create a Kubernetes cluster with one control-plane node and two worker nodes for application deployment and testing.

## **8. Install kubectl**

Install kubectl using the installation script from the project repository.

Verify:

```bash
kubectl version --client
kubectl get nodes
```

**Why?**

kubectl is the command-line tool used to communicate with the Kubernetes API server and manage Kubernetes resources.

# **PART 2 — Argo CD Installation and GitOps**

## **9. Create Argo CD Namespace**

Create a dedicated namespace for Argo CD.

```bash
kubectl create namespace argocd
```

**Why?**

To keep Argo CD resources separate from application resources and organize them within the Kubernetes cluster.

## **10. Install Argo CD**

Install Argo CD using the official Kubernetes manifest.

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Verify the Pods:

```bash
kubectl get pods -n argocd
```

**Why?**

Argo CD is a GitOps continuous delivery tool that monitors a Git repository and synchronizes Kubernetes resources with the desired configuration stored in Git.

## **11. Access Argo CD UI**

Expose the Argo CD server using port forwarding:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Retrieve the initial admin password:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d
```

Access Argo CD using the browser:

```plaintext
https://localhost:8080
```

Login credentials:

```plaintext
Username: admin
Password: Initial admin password
```

**Why?**

To access the Argo CD dashboard and configure applications for GitOps deployment.

## **12. Configure Argo CD Application**

Create a new Application in the Argo CD UI.

| Parameter        | Value                                                                                   |
| ---------------- | --------------------------------------------------------------------------------------- |
| Application Name | voting-app                                                                              |
| Project          | default                                                                                 |
| Repository URL   | GitHub Repository URL                                                                   |
| Revision         | main                                                                                    |
| Path             | k8s-specifications                                                                      |
| Destination      | [https://kubernetes.default.svc](https://kubernetes.default.svc?utm_source=chatgpt.com) |
| Namespace        | default                                                                                 |

Enable the following options:

- Auto-Sync
- Prune
- Self-Heal

**Why?**

To allow Argo CD to automatically monitor the GitHub repository and synchronize Kubernetes resources whenever the desired configuration changes.

## **13. Deploy Application using Kubernetes Manifests**

The GitHub repository contains Kubernetes YAML manifests for the application components.

```plaintext
k8s-specifications/
    |
    |-- vote-deployment.yaml
    |-- vote-service.yaml
    |-- result-deployment.yaml
    |-- result-service.yaml
    |-- worker-deployment.yaml
    |-- redis-deployment.yaml
    |-- postgres-deployment.yaml
```

Argo CD reads these manifests and deploys the application components into the Kubernetes cluster.

Verify the deployment:

```bash
kubectl get pods
kubectl get deployments
kubectl get services
```

**Why?**

To deploy the complete voting application using declarative Kubernetes configuration files.

## **14. Implement GitOps using Argo CD**

GitOps is an approach where Git acts as the single source of truth for the desired application configuration.

For testing GitOps:

1. Open the Kubernetes Deployment YAML file in GitHub.
2. Modify the replica count of the Vote or Result Deployment.
3. Commit and push the changes.
4. Open the Argo CD dashboard.
5. Refresh and synchronize the application.
6. Verify the updated replica count in Kubernetes.

Example:

Before:

```yaml
replicas: 2
```

After:

```yaml
replicas: 1
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

**Why?**

To demonstrate how changes made in GitHub can automatically synchronize with the Kubernetes cluster through Argo CD.

## **15. Install Argo CD CLI**

Install the Argo CD CLI on the Bootstrap Server to interact with the Argo CD API and manage Argo CD resources using commands.

Verify:

```bash
argocd version --client
```

**Why?**

The Argo CD CLI allows us to manage applications, check synchronization status, log in to Argo CD, and perform application operations from the terminal.

## **16. Verify Argo CD Application**

Check the application status from the Argo CD CLI:

```bash
argocd app list
argocd app get voting-app
```

Check Kubernetes resources:

```bash
kubectl get pods -A
kubectl get deployments
kubectl get services
```

**Why?**

To verify whether Argo CD successfully deployed the application and synchronized the Kubernetes resources.

# **PART 3 — Application Access and Monitoring**

## **17. Access Vote Application**

Expose the Vote frontend using port forwarding.

```bash
kubectl port-forward svc/vote 5000:5000 --address=0.0.0.0
```

Access the application:

```plaintext
http://EC2_PUBLIC_IP:5000
```

**Why?**

To access the Vote frontend from a browser and submit votes.

## **18. Access Result Application**

Expose the Result frontend.

```bash
kubectl port-forward svc/result 5001:5001 --address=0.0.0.0
```

Access the application:

```plaintext
http://EC2_PUBLIC_IP:5001
```

**Why?**

To view the voting results through the Result frontend.

**Note:** Configure EC2 Security Group inbound rules for ports 5000 and 5001, restricted to your own public IP.

## **19. Install Kubernetes Dashboard**

Install Kubernetes Dashboard using the Dashboard deployment manifest.

Verify the resources:

```bash
kubectl get pods -n kubernetes-dashboard
kubectl get services -n kubernetes-dashboard
```

**Why?**

To provide a graphical interface for monitoring and managing Kubernetes cluster resources.

## **20. Configure Dashboard Authentication**

Create an Admin ServiceAccount and configure the required RBAC permissions using the Dashboard admin manifest.

Generate the authentication token:

```bash
kubectl create token admin-user -n kubernetes-dashboard
```

Access the Dashboard using port forwarding:

```bash
kubectl port-forward svc/kubernetes-dashboard -n kubernetes-dashboard 8080:443
```

Open:

```plaintext
https://localhost:8080
```

Select token authentication and enter the generated token.

**Why?**

To authenticate with the Kubernetes Dashboard and monitor Pods, Deployments, Services, and other cluster resources.

# **PART 4 — Verification and Project Benefits**

## **21. Verify Complete Project**

Verify the Kind cluster:

```bash
kind get clusters
kubectl get nodes
```

Verify application resources:

```bash
kubectl get pods -A
kubectl get deployments
kubectl get services
```

Verify Argo CD:

```bash
kubectl get pods -n argocd
argocd app list
argocd app get voting-app
```

Verify Dashboard:

```bash
kubectl get pods -n kubernetes-dashboard
```

**Why?**

To confirm that the Kubernetes cluster, Argo CD, application components, and Dashboard are running correctly.

## **22. Project Benefits**

- Created a multi-node Kubernetes cluster using Kind.
- Deployed a containerized application using Kubernetes.
- Implemented GitOps using Argo CD.
- Automated application synchronization from GitHub.
- Demonstrated application scaling through Git-based changes.
- Used Kubernetes Dashboard for cluster monitoring.
- Practiced Kubernetes resource management.
- Reduced manual application deployment operations.

## **23. Important Commands**

| Command                                   | Purpose                                       |
| ----------------------------------------- | --------------------------------------------- |
| `kind create cluster --config config.yml` | Create Kind cluster                           |
| `kind get clusters`                       | List Kind clusters                            |
| `kubectl get nodes`                       | View Kubernetes nodes                         |
| `kubectl get pods -A`                     | View Pods across namespaces                   |
| `kubectl get deployments`                 | View Deployments                              |
| `kubectl get services`                    | View Services                                 |
| `kubectl get pods -n argocd`              | Check Argo CD Pods                            |
| `argocd app list`                         | List Argo CD applications                     |
| `argocd app get voting-app`               | Check application status                      |
| `kubectl port-forward`                    | Access services through local port forwarding |
| `kind delete cluster --name my-cluster`   | Delete Kind cluster                           |

## **24. Interview Explanation**

I created a Kubernetes cluster on an AWS EC2 Ubuntu server using Kind. First, I installed Docker because Kind uses Docker containers to create Kubernetes nodes. Then I installed Kind and kubectl and created a three-node cluster consisting of one control-plane node and two worker nodes.

After that, I installed Argo CD in a separate namespace and accessed its dashboard. I configured an Argo CD Application by connecting it to my GitHub repository, where the Kubernetes manifests were stored. I enabled automatic synchronization, pruning, and self-healing.

Argo CD deployed the Cats & Dogs Voting Application, which consists of Vote frontend, Result frontend, Worker, Redis, and PostgreSQL components. To demonstrate GitOps, I modified the replica count in the GitHub Deployment manifest and synchronized the changes through Argo CD. Kubernetes updated the application according to the desired configuration stored in GitHub.

Finally, I installed Kubernetes Dashboard to monitor cluster resources and used port forwarding to access the Vote and Result applications through a browser.

This project helped me understand Kubernetes cluster creation, application deployment, GitOps implementation, application scaling, and cluster monitoring using Kind, Argo CD, and Kubernetes Dashboard.

