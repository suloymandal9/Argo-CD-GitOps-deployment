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

