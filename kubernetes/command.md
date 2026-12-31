### Update Ubuntu & Install Docker
sudo apt-get update

sudo apt-get install docker.io -y

sudo usermod -aG docker $USER

newgrp docker

docker ps

docker --version

### install kind
vim install-kind.sh

chmod +x install-kind.sh

./install-kind.sh

kind version

### Create 3-Node Kubernetes Cluster
kind create cluster --config=config.yml --name=my-cluster

kubectl get nodes

kubectl cluster-info

### Install kubectl
chmod +x install-kubectl.sh

./install-kubectl.sh

kubectl version --client

kubectl get nodes

### install argocd
Create a namespace for Argo CD:

kubectl create namespace argocd

Apply the Argo CD manifest:

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

Check services in Argo CD namespace:

kubectl get pods -n argocd

kubectl get svc -n argocd

Expose Argo CD server using NodePort:

kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'

Forward ports to access Argo CD server:

kubectl port-forward svc/argocd-server -n argocd 8080:443 --address=0.0.0.0

### Get Argo CD Admin Password

kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 -d

### Create Argo CD Application
Dashboard steps — no CLI command required in the lecture
1. Click New App
2. Application Name: voting-app
3. Project: default
4. Enable Auto Sync
5. Enable Prune
6. Enable Self Heal
7. Repository URL: <GITHUB-REPOSITORY-URL>
8. Revision: main
9. Path: k8s-specifications
10. Destination: https://kubernetes.default.svc
11. Namespace: default
12. Click Create
13. Click Sync


### Verify Application Deployment
kubectl get pods

kubectl get deployments

kubectl get svc

### Access Voting & Result Apps
kubectl get svc


Vote App — Port 5000

kubectl port-forward svc/vote 5000:5000 --address=0.0.0.0


### Create Dashboard Admin User and RBAC:
vim dashboard-admin.yaml

Apply:

kubectl apply -f dashboard-admin.yaml

Generate login token:

kubectl create token admin-user -n kubernetes-dashboard

Port forward Dashboard:

kubectl port-forward svc/kubernetes-dashboard 8080:443 -n kubernetes-dashboard --address=0.0.0.0

### Complete Project Flow

AWS EC2 Ubuntu
    ↓
Docker
    ↓
Kind Installation
    ↓
3-Node Kubernetes Cluster
    ↓
kubectl
    ↓
Argo CD Installation
    ↓
Argo CD Application
    ↓
GitHub Repository (k8s-specifications)
    ↓
Argo CD Sync
    ↓
Voting App Deployment
    ↓
Vote + Result + Worker + Redis + PostgreSQL
    ↓
GitOps (GitHub Changes → Argo CD Sync → Kubernetes)
    ↓
Port Forwarding → Browser Access
    ↓
Kubernetes Dashboard
