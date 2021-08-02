# Network requirements for coffea-casa installation


##  Missing IngressRouteTCP object

See more for information: https://github.com/CoffeaTeam/coffea-casa-config/issues/16

For quick and dirty solution, please apply `ingressroutetcpfoo.yaml`  kubectl create -f jhub-secrets.yaml -n coffea-casa

```
apiVersion: traefik.containo.us/v1alpha1
kind: IngressRouteTCP
metadata:
  name: ingressroutetcpfoo
spec:
  entryPoints:
  - dask
  - daskworker
  tls:
    passthrough: true

```