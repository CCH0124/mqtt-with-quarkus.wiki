[bare-metal-clusters](https://kubernetes.github.io/ingress-nginx/deploy/#bare-metal-clusters)

```bash=
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/baremetal/deploy.yaml
```

[L4 Load balancer](https://kubernetes.github.io/ingress-nginx/user-guide/exposing-tcp-udp-services/)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: tcp-services
  namespace: ingress-nginx
data:
  1883: "default/emqx-listeners:1883"
```

edit svc to `LoabBalancer` type