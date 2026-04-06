# Minikube installation in Ubuntu

## Install minikube
Download the binary:
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```
Install it to `/usr/local/bin/`:
```bash
install minikube-linux-amd64 /usr/local/bin/minikube
```

## Add your user to _docker_ group
```bash
usermod -a -G docker <user>
```
> bash needs to be restarted if this has applied changes

## Install kubectl
Download the binary:
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```
Install it to `/usr/local/bin/`:
```bash
install kubectl /usr/local/bin/kubectl
```

## Install k9s
Download and install 1 liner:
```bash
wget https://github.com/derailed/k9s/releases/latest/download/k9s_linux_amd64.deb && sudo apt install ./k9s_linux_amd64.deb && rm k9s_linux_amd64.deb
```
