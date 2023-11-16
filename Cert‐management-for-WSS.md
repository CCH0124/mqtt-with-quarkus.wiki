## Install Cert Manager
```bash
$ helm repo add jetstack https://charts.jetstack.io
$ helm repo update
$ helm install \
    cert-manager jetstack/cert-manager \
    --namespace cert-manager \
    --create-namespace \
    --version vx.xx.0 \
    --set installCRDs=true
```

## Create CA
建立 self-signed certificate

```yaml=
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: selfsigned-issuer
  namespace: default
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: wss-ca
  namespace: default
spec:
  isCA: true
  commonName: emqx-wss
  subject:
    organizations:
      - ACME Inc.
    organizationalUnits:
      - WS Center
  secretName: wss-ca-secret
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    name: selfsigned-issuer
    kind: Issuer
    group: cert-manager.io
---
# binding namespace
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: wss-ca-issuer
  namespace: default
spec:
  ca:
    secretName: wss-ca-secret
```