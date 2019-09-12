[source 1](https://medium.com/containermind/how-to-create-a-kubernetes-cluster-on-aws-in-few-minutes-89dda10354f4)
[source 2](https://medium.com/faun/how-to-setup-a-perfect-kubernetes-cluster-using-kops-in-aws-b616bdfae013)

```
brew install awscli
brew install kops
```

create s3 bucket for kops

### start a cluster
kops create cluster --node-count=2 --node-size=t2.micro --zones=eu-central-1b --name=neohuang.k8s.local

(this will create 3 EC2 instances 1 master(m3.medium) with 2 slaves(t2.micro)

### shutdown cluster
```
kops edit ig nodes
```
and set maxSize and minSize to 0

to change config for master
```
> kops get ig                                              
NAME                    ROLE    MACHINETYPE     MIN     MAX     ZONES
**master-eu-central-1b**    Master  m3.medium       1       1       eu-central-1b
nodes                   Node    t2.micro        0       0       eu-central-1b
> kops edit ig master-us-west-2a
```
and set maxSize and minSize to 0

# Second try on local machine (mac)

- [minikube](https://kubernetes.io/docs/setup/learning-environment/minikube/#quickstart)
- [k8s docker go](https://medium.com/google-cloud/deploy-go-application-to-kubernetes-in-30-seconds-ebff0f51d67b)
- [play k8s](https://labs.play-with-k8s.com/)
- [workshop](https://training.play-with-kubernetes.com/kubernetes-workshop/)
- [best practice to map external service](https://cloud.google.com/blog/products/gcp/kubernetes-best-practices-mapping-external-services)