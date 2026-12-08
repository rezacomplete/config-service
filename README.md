# config-service


Load docker image into minikube:

```bash
docker save config-service:latest | minikube -p polar image load -
minikube -p polar image ls | grep config-service
```
