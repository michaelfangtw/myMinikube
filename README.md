# install minikube
```

reference:https://minikube.sigs.k8s.io/docs/start/?arch=%2Flinux%2Fx86-64%2Fstable%2Fbinary+download

curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64

```

set alias to your .bashrc
```
alias kubectl="minikube kubectl --"
kubectl get pods --all-namespaces

NAMESPACE             NAME                                    READY   STATUS      RESTARTS      AGE
kube-system           coredns-66bc5c9577-j4mt5                1/1     Running     0             62m
kube-system           etcd-minikube                           1/1     Running     0             62m
kube-system           kube-apiserver-minikube                 1/1     Running     0             62m
kube-system           kube-controller-manager-minikube        1/1     Running     0             62m
kube-system           kube-proxy-42jz8                        1/1     Running     0             62m
kube-system           kube-scheduler-minikube                 1/1     Running     0             62m
kube-system           storage-provisioner                     1/1     Running     1 (61m ago)   62m
```

## install rancher
```
services:
  rancher:
    image: rancher/rancher:v2.8.5 # FIX 1: Use a specific stable version
    container_name: rancher
    restart: always
    volumes:
    - ./rancher-data:/var/lib/rancher
    ports:
    - "80:80"
    - "443:443"
    privileged: true
    #network_mode: host # FIX 2: Use the standard Docker Compose syntax

and testing rancher dashboard
https://localhost

```
## start minikube
```
    minikube start --driver docker
```
## start rancher
# change rancher server url to ip
```
Global Settings/Settings/server-url
https://192.168.68.230
```
## delete currpted  ns(if existing)
```
#pre
kubectl get ns
kubectl delete ns cattle-system # remove  cattle* namespace

```
## import existing minikue/Generic 
```
#Registration
curl --insecure -sfL https://192.168.68.230/v3/import/ldvq2tr8j6wqgnpdqhk9d7jq9mkz8cf2p5w4fmj648pgjwjrzn9q58_c-m-f9dw9rt6.yaml | kubectl apply -f -

```
## successfuly created 3 cattle* namespace
```
kubectl get ns
#cattle-* namespace are all active.


NAME                          STATUS   AGE
cattle-fleet-system           Active   6m56s
cattle-impersonation-system   Active   7m12s
cattle-system                 Active   7m15s
default                       Active   56m
kube-node-lease               Active   56m
kube-public                   Active   56m
kube-system                   Active   56m
local                         Active   41m
```
## Don't register the same cluster in rancher twice, it will corrupt. 


