# install Minikube
    sudo apt-get update
sudo apt-get install -y curl apt-transport-https virtualbox virtualbox-ext-pack
# download Minikube binary
    curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
# start a local cluster 
    minikube start --nodes 2 --cpus 2 --memory 4096

# install helm charts locally 
helm install jambonz ./jambonz-custom --namespace jambonz --create-namespace
