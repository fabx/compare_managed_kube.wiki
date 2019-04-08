1. Common.

* Create account
* Install CLI
* Login
* Create cluster
* Configure kubectl
* Delete cluster

2. GKE.

```bash
gcloud config set compute/zone europe-west1-b
gcloud container clusters create fab-lab --image-type=ubuntu —num-nodes=3
gcloud container clusters get-credentials fab-lab
gcloud container clusters delete fab-lab
```

3. EKSCTL

https://eksctl.io

https://github.com/weaveworks/eksctl/issues/365

https://github.com/weaveworks/eksctl/issues/204

EC2 full access

```bash
eksctl create cluster -f cluster.yaml --verbose 5
eksctl utils write-kubeconfig --name=<name>
eksctl delete cluster -f cluster.yaml --verbose 5
```

```yaml
# A simple example of ClusterConfig object:
--- 
apiVersion: eksctl.io/v1alpha4
kind: ClusterConfig

metadata:
  name: cluster-fab
  region: eu-west-2

nodeGroups:
  - name: ng-1
    instanceType: m5.large
    desiredCapacity: 3

```


4. OVH

OVH / Cloud / Kubernetes

Adding nodes in UI

Copy kubectl config by hands

No CLI found

5. AKS

```bash
az group create --name aks-resource-group --location westeurope
az aks create --name aks-cluster --resource-group aks-resource-group --node-count 2 --generate-ssh-keys
az aks get-credentials --name aks-cluster --resource-group aks-resource-group
az aks delete --name aks-cluster --resource-group aks-resource-group
```