使用 Vmware 平台，建至 Kubernetes Cluster。1 個 master，3 個 node。
|Role|IP|hostname| CPU| Memory|
|---|---|---|---|---|
|master|192.168.153.130| master.cch.dev|4 vCPU|4 GB|
|node|192.168.153.131| node01.cch.dev|4 vCPU|4 GB|
|node|192.168.153.132| node02.cch.dev|4 vCPU|4 GB|
|node|192.168.153.133| node02.cch.dev|4 vCPU|4 GB|

基本上，在 Vmware 上建立好一個 VM 後，剩餘都是使用 full clone 方式建至，但是這樣導致了 CM 中 machine-id 會都一樣影響到了 IP 分配。可以透過以下進行消除，並同時為 VM 建立自己的靜態 IP。

重新建立 machine-id

```bash
sudo rm -f /etc/machine-id
sudo rm /var/lib/dbus/machine-id
sudo dbus-uuidgen --ensure=/etc/machine-id
```

配置靜態 IP

```bash
sudo vim /etc/netplan/00-installer-config.yaml
# This is the network config written by 'subiquity'
network:
  ethernets:s
    ens33:
      dhcp4: no
      addresses: [192.168.153.130/24]
      routes:
        - to: default
          via: 192.168.153.2
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
  version: 2

sudo netplan apply
```
> 每個節點都需要分配，每個 VMWare 預設網路配置可能不同須注意

變更 `hostname`

```bash=
sudo hostnamectl hostname master
```

為每個節點在 `hosts` 中新增 `dns`

```bash=
192.168.153.130 master.cch.dev master
192.168.153.131 node01.cch.dev node01
192.168.153.132 node02.cch.dev node02
192.168.153.133 node03.cch.dev node03
```

## Step 1: Install Kubernetes Servers
```bash
sudo apt update && sudo apt -y full-upgrade
```
## Step 2: Install kubelet, kubeadm and kubectl

```bash
sudo apt install curl apt-transport-https -y
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmour -o /etc/apt/trusted.gpg.d/cgoogle.gpg
sudo tee /etc/apt/sources.list.d/kubernetes.list<<EOF
deb http://apt.kubernetes.io/ kubernetes-xenial main
# deb-src http://apt.kubernetes.io/ kubernetes-xenial main
EOF
sudo apt update
sudo apt -y install vim git curl wget kubelet=1.27.0-00 kubeadm=1.27.0-00 kubectl=1.27.0-00
sudo apt-mark hold kubelet kubeadm kubectl
```

```bash
$ kubectl version --client && kubeadm version
WARNING: This version information is deprecated and will be replaced with the output from kubectl version --short.  Use --output=yaml|json to get the full version.
Client Version: version.Info{Major:"1", Minor:"27", GitVersion:"v1.27.0", GitCommit:"1b4df30b3cdfeaba6024e81e559a6cd09a089d65", GitTreeState:"clean", BuildDate:"2023-04-11T17:10:18Z", GoVersion:"go1.20.3", Compiler:"gc", Platform:"linux/amd64"}
Kustomize Version: v5.0.1
kubeadm version: &version.Info{Major:"1", Minor:"27", GitVersion:"v1.27.0", GitCommit:"1b4df30b3cdfeaba6024e81e559a6cd09a089d65", GitTreeState:"clean", BuildDate:"2023-04-11T17:09:06Z", GoVersion:"go1.20.3", Compiler:"gc", Platform:"linux/amd64"}
```
## Step 3: Disable Swap
```bash
sudo sed -ri '/\sswap\s/s/^#?/#/' /etc/fstab
sudo swapoff -a
```

Enable kernel modules and configure sysctl.

```bash
# Enable kernel modules
sudo modprobe overlay
sudo modprobe br_netfilter

# Add some settings to sysctl
sudo tee /etc/sysctl.d/kubernetes.conf<<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

# Reload sysctl
sudo sysctl --system
```


## Step 4: Install Container runtime (CRI-O)
```bash=
# Ensure you load modules
sudo modprobe overlay
sudo modprobe br_netfilter

# Set up required sysctl params
sudo tee /etc/sysctl.d/kubernetes.conf<<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF

# Reload sysctl
sudo sysctl --system
```
```bash=
# Add CRI-O Repo
sudo su -
root@master:~# lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 22.04.3 LTS
Release:        22.04
Codename:       jammy

$ export OS=xUbuntu_22.04
$ export VERSION=1.27
$ echo "deb https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/$OS/ /" > /etc/apt/sources.list.d/devel:kubic:libcontainers:stable.list
$ echo "deb http://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable:/cri-o:/$VERSION/$OS/ /" > /etc/apt/sources.list.d/devel:kubic:libcontainers:stable:cri-o:$VERSION.list
$ curl -L https://download.opensuse.org/repositories/devel:kubic:libcontainers:stable:cri-o:$VERSION/$OS/Release.key | apt-key add -
$ curl -L https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/$OS/Release.key | apt-key add -
```

```bash
# Install CRI-O
$ sudo apt update
$ sudo apt install cri-o cri-o-runc -y
```

```bash
# Start and enable Service
$ sudo systemctl daemon-reload
$ sudo systemctl restart crio
$ sudo systemctl enable crio
$ sudo systemctl status crio
```

每個節點，進行以下變更，讓節點的 IP 都是匹配每個主機的 IP，node01 就配置 node01 的 IP
```bash
$ echo "Environment=\"KUBELET_EXTRA_ARGS=--node-ip=192.168.153.130\"" | sudo tee -a /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
$ sudo systemctl daemon-reload
```

上述的步驟都是每個節點都要。


## Step 5: Initialize master node

```bash
# Ensure br_netfilter module is loaded
lsmod | grep br_netfilter
br_netfilter           32768  0
bridge                307200  1 br_netfilter
```

```bash
sudo systemctl enable kubelet
```


```bash
# Pull container images
sudo kubeadm config images pull --cri-socket unix:///var/run/crio/crio.sock
```

```bash
sudo sysctl -p
sudo kubeadm init \
  --skip-phases=addon/kube-proxy \
  --apiserver-advertise-address=192.168.153.130 \
  --pod-network-cidr=172.24.0.0/16 \
  --cri-socket=unix:///var/run/crio/crio.sock \
  --v=5
```

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config  sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

在做 `init` 時最後會給予期限限制的 token，該 token 是用來 Join 其它節點。類似如下:

```bash
# Join Token
kubeadm join 192.168.153.130:6443 --token ov3rtc.6h4lqlu0085f9khv \
        --discovery-token-ca-cert-hash sha256:05a9339eaa309f8507fac4aacc3ae0612c9e1d24d822e41377463364bd4b8c4b
```

## Step 6: Install Cilium CNI 

在 master 節點執行以下

安裝 Helm
```bash
# Install Helm
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
sudo apt-get install apt-transport-https --yes
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

透過 helm 安裝 cilium
```bash
helm repo add cilium https://helm.cilium.io/
helm install cilium cilium/cilium --version 1.14.3 --namespace kube-system --set kubeProxyReplacement=strict --set k8sServiceHost=192.168.153.130 --set ingressController.enabled=true --set ingressController.loadbalancerMode=dedicated --set k8sServicePort=6443 --set hubble.relay.enabled=true --set hubble.ui.enabled=true
```

其中 `ingressController.enabled` 要用於實作 `Ingress` 用。更多配置細節可參考[官方](https://docs.cilium.io/en/stable/network/servicemesh/ingress/#installation)。

## Step 7: Install metallb
用於裸機上的 LB 實作方案

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.12/config/manifests/metallb-native.yaml
```

```yaml
# lb-ip-pool.yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: lb-ip-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.153.160-192.168.153.190
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: lb-ip-pool
  namespace: metallb-system
spec:
  ipAddressPools:
  - lb-ip-pool
```

```bash
kubectl apply -f lb-ip-pool.yaml
```

- https://cloud-atlas.readthedocs.io/zh-cn/latest/kubernetes/network/metallb/metallb_with_cilium.html#metallb-with-cilium