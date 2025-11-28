# Local cluster deployment notes (minikube / kind)

These notes show quick ways to get the sample manifests running on a local cluster for dev and testing.

1) Using Minikube

- Start minikube (if not already):

```powershell
minikube start --driver=virtualbox
# or using hyperv, docker, etc.
```

- Optional: If you want to use an image built locally (no push) then build it and load into minikube:

```powershell
docker build -t ecommerce-backend:local .
minikube image load ecommerce-backend:local
# update k8s/backend-deployment.yaml to use image: ecommerce-backend:local
```

- Enable the NGINX ingress controller in Minikube if you plan to use the example Ingress:

```powershell
minikube addons enable ingress
```

- Apply the manifests (namespace + resources):

```powershell
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/mysql-secret.yaml
kubectl apply -f k8s/mysql-service.yaml
kubectl apply -f k8s/mysql-statefulset.yaml
kubectl apply -f k8s/backend-pvc.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-service.yaml
kubectl apply -f k8s/ingress.yaml
```

- To check logs and the IP for ingress:

```powershell
kubectl -n ecommerce get pods,svc,sts,pvc
kubectl -n ecommerce describe ing ecommerce-backend-ingress
kubectl -n ecommerce logs deploy/ecommerce-backend -c backend
```

If ingress IP is internal to minikube, you can run `minikube tunnel` or check `minikube ip` and add a host entry `ecommerce.local` -> minikube ip.

2) Using kind (Kubernetes in Docker)

- Build the image locally and load into kind cluster:

```powershell
kind create cluster --name ecommerce-test
docker build -t ecommerce-backend:kind .
kind load docker-image ecommerce-backend:kind --name ecommerce-test
# update k8s/backend-deployment.yaml to use image: ecommerce-backend:kind
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/mysql-secret.yaml
kubectl apply -f k8s/mysql-service.yaml
kubectl apply -f k8s/mysql-statefulset.yaml
kubectl apply -f k8s/backend-pvc.yaml
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/backend-service.yaml
```

NOTE: kind doesn't set up an ingress controller by default. You can add an ingress controller or use `kubectl port-forward svc/ecommerce-backend 8081:8081 -n ecommerce` to access the service from your host.

3) Replacing image or credentials in an existing cluster

- To change the image used by the deployment after pushing to a registry:

```powershell
kubectl -n ecommerce set image deployment/ecommerce-backend backend=YOUR_REGISTRY/YOUR_USERNAME/ecommerce-backend:latest
```

- To change the DB user/password:

```powershell
kubectl -n ecommerce delete secret mysql-secret
kubectl -n ecommerce create secret generic mysql-secret --from-literal=mysql-root-password=NEW_ROOT_PW --from-literal=mysql-user=NEW_USER --from-literal=mysql-password=NEW_PW
kubectl -n ecommerce rollout restart deployment/ecommerce-backend
```

If you want a Helm chart or kustomize overlays for different environments (dev/staging/prod) I can add them next.
