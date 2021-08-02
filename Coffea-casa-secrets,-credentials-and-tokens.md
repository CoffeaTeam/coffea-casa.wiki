# Coffea-casa secrets, credentials and tokens
There are numerous secrets and tokens that should be in place in the deployment, either created by hand or sealed and stored in your flux repo. If these are not present the user's servers will fail to launch unable to find the needed secrets.
Required secrets, along with the jhub client_id/secret you'll need:
a) a condor token
b) a servicex token
c) an xcache_token

Example: Creating and sealing the condor 'token'.

Although the secret is called a 'token', the actual value placed in the secret is the POOL PASSWORD for the condor pool.  The logic of the hub creation script creates actual condor tokens from the POOL PASSWORD.  So do not generate a condor token and attempt to use that as your condor token in kubernetes.

Building a sealed secret for the POOL PASSWORD: IAmNotARealPoolPassword

First the POOL PASSWORD has to be base64 encoded to be a k8s secret:

> echo "IAmNotARealPoolPassword" | base64

SUFtTm90QVJlYWxQb29sUGFzc3dvcmQK

now create a yaml file with the base64 version of the POOL PASSWORD:

```---
apiVersion: v1
kind: Secret
metadata:
  name: condor-token
stringData:
  token:SUFtTm90QVJlYWxQb29sUGFzc3dvcmQK
```

## CMS instance

## Opendata instance


***
