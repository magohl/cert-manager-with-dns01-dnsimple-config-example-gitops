```sh
# webhook dns01 solver required the key to be in both namespaces... 
kubectl create secret generic dnsimple-token --namespace cert-manager --from-literal=apitoken=<not-here>
kubectl create secret generic dnsimple-token --namespace traefik --from-literal=apitoken=<not-here>
```