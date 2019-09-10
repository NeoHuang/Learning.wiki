[source 1](https://medium.com/containermind/how-to-create-a-kubernetes-cluster-on-aws-in-few-minutes-89dda10354f4)
[source 2](https://medium.com/faun/how-to-setup-a-perfect-kubernetes-cluster-using-kops-in-aws-b616bdfae013)

```
brew install awscli
brew install kops
```

create s3 bucket for kops

kops create cluster --node-count=2 --node-size=t2.micro --zones=eu-central-1b --name=neohuang.k8s.local

(this will create 3 EC2 instances 1 master(m3.medium) with 2 slaves(t2.micro)