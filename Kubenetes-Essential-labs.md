### install docker in all machines
```sh
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
"deb [arch=amd64] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) \
stable"
sudo apt-get update
sudo apt-get install -y docker-ce=18.06.1~ce~3-0~ubuntu
sudo apt-mark hold docker-ce
```

### install kubelet kubeadm kubectl in all machines
```sh
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
cat << EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF
sudo apt-get update
sudo apt-get install -y kubelet=1.12.7-00 kubeadm=1.12.7-00 kubectl=1.12.7-00
sudo apt-mark hold kubelet kubeadm kubectl
```

### initialize on master node
```
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

.....
kubeadm join 10.0.1.101:6443 --token 3dumw1.1yupc8a5heawajgo --discovery-token-ca-cert-hash sha256:59a6555a9393d5903d75efa63932e6af9691d851c66711281e3e003e95b092ab
```

### nodes join cluster
```
kubeadm join 10.0.1.101:6443 --token 3dumw1.1yupc8a5heawajgo --discovery-token-ca-cert-hash sha256:59a6555a9393d5903d75efa63932e6af9691d851c66711281e3e003e95b092ab
```

### use flannel to enable networking

#### enable bridge iptable
```
echo "net.bridge.bridge-nf-call-iptables=1" | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```
#### enable flannel
```
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/bc79dd1505b0c8681ece4de4c0d86c5cd2643275/Documentation/kube-flannel.yml
```