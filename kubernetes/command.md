### Update Ubuntu & Install Docker
sudo apt-get update

sudo apt-get install docker.io -y

sudo usermod -aG docker $USER

newgrp docker

docker ps

docker --version


