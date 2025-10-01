# Install Minikube
## reference
```
https://minikube.sigs.k8s.io/docs/start/?arch=%2Flinux%2Fx86-64%2Fstable%2Fbinary+download

curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64

```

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
# Start Minikube at startup

```
# vi /usr/lib/systemd/system/minikube.service
[Unit]
Description=minikube

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/root
ExecStart=/usr/bin/minikube start --embed-certs --driver=none --force
ExecStop=/usr/bin/minikube stop

[Install]
WantedBy=multi-user.target
```
```
# daemon reload
systemctl daemon-reload 
systemctl enable minikube
systemctl start minikube
```

```
# minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured

```


# Install Rancher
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
## Start Minikube
```
    minikube start --driver docker
```
## Start Rancher
## Change Rancher Server URL to IP
```
Global Settings/Settings/server-url
https://192.168.68.230
```
## Delete Corrupted Namespaces (if existing)
```
#pre
kubectl get ns
kubectl delete ns cattle-system # remove  cattle* namespace

```
## Import Existing Minikube/Generic Cluster 
```
#Registration
curl --insecure -sfL https://192.168.68.230/v3/import/ldvq2tr8j6wqgnpdqhk9d7jq9mkz8cf2p5w4fmj648pgjwjrzn9q58_c-m-f9dw9rt6.yaml | kubectl apply -f -

```
## Successfully Created cattle-* Namespaces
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
## Warning: Do not register the same cluster twice
