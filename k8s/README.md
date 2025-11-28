# Kubernetes deployment for ecommerce backend

This directory contains example Kubernetes manifests and step-by-step instructions to deploy the Java Spring Boot backend that's bundled in this repository.

What is included:
- `namespace.yaml` — namespace `ecommerce`
- `mysql-secret.yaml` — secret with MySQL credentials (stringData for convenience)
- `mysql-service.yaml`, `mysql-statefulset.yaml` — MySQL StatefulSet + headless service and PVC
- `backend-pvc.yaml` — PersistentVolumeClaim for `uploads/` directory
- `backend-deployment.yaml` — Deployment for the backend, uses environment variables and PVC for uploads
- `backend-service.yaml` — ClusterIP Service exposing port 8081
- `ingress.yaml` — example Ingress (assumes an ingress controller like NGINX)

Notes about the application
- The Spring Boot app listens on port 8081 (configured in `application.properties`).
- The default `application.properties` expects a MySQL server at `jdbc:mysql://localhost:3306/travel` and credentials `root`/`2005`. 
  The manifests wire the backend app to the MySQL StatefulSet using a Kubernetes Secret.
- Static files are served from the `uploads/` directory — the backend Deployment mounts a persistent volume at `/app/uploads` which matches the app's working directory in the container.

# Quick-start: build image and deploy

1. Build the Docker image and push to your registry. Replace YOUR_REGISTRY and YOUR_USERNAME with your values and make sure the tag matches the one in `backend-deployment.yaml`.

```powershell
# from the docker-ecommerce-backend folder
docker build -t YOUR_REGISTRY/YOUR_USERNAME/ecommerce-backend:latest .
docker push YOUR_REGISTRY/YOUR_USERNAME/ecommerce-backend:latest
```

2. (Optional) If you're using Minikube and want to load the image into the cluster instead of pushing:

```powershell
minikube image load YOUR_REGISTRY/YOUR_USERNAME/ecommerce-backend:latest
```

3. Apply the manifests (use your cluster context/kubeconfig for the target cluster):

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

4. Verify pods and services

```powershell
kubectl -n ecommerce get pods,svc,sts,pvc
kubectl -n ecommerce get ingress
```

# Customisation and notes
- Replace the placeholder image name in `backend-deployment.yaml` with your actual image path.
- If you prefer an external (managed) database, edit `backend-deployment.yaml` to point `SPRING_DATASOURCE_URL` to your external host and either remove or skip creating the MySQL StatefulSet.
- You may want to secure secrets using tools like SealedSecrets or HashiCorp Vault in production.

If you'd like, I can also:
- Add a Helm chart for this app
- Convert the manifests into kustomize overlays
- Configure resource requests/limits and HPA/autoscaling
