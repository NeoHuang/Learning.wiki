create a project `test-k8s-252821` on google cloud

Dockerfile
```
FROM alpine:3.4

RUN apk -U add ca-certificates

EXPOSE 1234

ADD test-docker /bin/test-docker

CMD ["test-docker"]
```

```
docker build -t eu.gcr.io/test-k8s-252821/test-docker:055a3cc 
```

config gcloud for `docker pull`
```
gcloud auth configure-docker 
```

docker push
```
docker push eu.gcr.io/test-k8s-252821/test-docker:055a3cc
```

create deployment
```
kubectl create deployment test-k8s --image=eu.gcr.io/test-k8s-252821/test-docker:055a3cc
```

create service
```
kubectl expose deployment test-k8s --type=LoadBalancer --port=1234
```

```shell
~/workspace/sandbox/play(master*) » kubectl get services               
NAME         TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
kubernetes   ClusterIP      10.96.0.1       <none>        443/TCP          217d
test-k8s     LoadBalancer   10.99.152.232   <pending>     1234:30151/TCP   8m
```

```shell
~/workspace/sandbox/play(master*) » minikube ip                        
192.168.99.100
```

```shell
~/workspace/sandbox/play(master*) » curl 192.168.99.100:30151         
Hello World% 
```
