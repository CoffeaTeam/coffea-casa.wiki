# Coffea-casa Kubernetes dependencies

## Kubeseal (for secrets)

We use kubeseal for encrypting secrets (tokens and others) used while deploying coffea-casa AF in K8s.

Sealed Secrets consists of two components:
* Client-side CLI tool to encrypt secrets and create sealed secrets
* Server-side controller used to decrypt sealed secrets and create secrets

For client side (to install CLI tool) please check latest tag here https://github.com/bitnami-labs/sealed-secrets/tags:

```
wget https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.16.0/kubeseal-linux-amd64 -O kubeseal
sudo install -m 755 kubeseal /usr/local/bin/kubeseal
```

Check a link with information how to install Sealed Secret helm chart (server side): https://github.com/bitnami-labs/sealed-secrets#helm-chart.

Also it is possible to install SealedSecret CRD, server-side controller into kube-system namespace using:

$ kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.16.0/controller.yaml


## Rook and storageClass

## Cert-manager



## Traefik