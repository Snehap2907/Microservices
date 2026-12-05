# Kubernetes Microservices Deployment (Minikube)

## 1. Minikube Setup
Start a local Kubernetes cluster and enable the NGINX Ingress controller:
```bash
minikube start --cpus=2 --memory=4096
minikube addons enable ingress
```
*(Optional)* If using locally built Docker images rather than Docker Hub, load them into Minikube:
```bash
eval $(minikube docker-env)
```

## 2. Deployment Process
Apply all Kubernetes Deployment, Service, and Ingress manifests:
```bash
kubectl apply -f k8s/
```
Verify all pods and services are running:
```bash
kubectl get pods
kubectl get svc
kubectl get ingress
```

## 3. Service Testing Instructions

### Option A: Using `kubectl port-forward`
Forward the Gateway Service port to your local machine:
```bash
kubectl port-forward svc/gateway-service 3003:3003
```
Test endpoints in another terminal:
```bash
curl http://localhost:3003/
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
```

### Option B: Internal Service Discovery Validation
Spin up a temporary curl pod inside the cluster to verify DNS resolution between services:
```bash
kubectl run curl-test --image=curlimages/curl -i --tty --rm -- sh
# Inside the pod:
curl http://user-service:3000/api/users
curl http://product-service:3001/api/products
curl http://order-service:3002/api/orders
```

### Option C: Testing via Ingress (Bonus)
1. Get your Minikube IP (`minikube ip`) and add it to `/etc/hosts` (or `C:\Windows\System32\drivers\etc\hosts`):
   ```text
   <MINIKUBE_IP> microservices.local
   ```
   *(Note: If using Docker Desktop on Mac/Windows, run `minikube tunnel` in a separate terminal and map `127.0.0.1 microservices.local`.)*
2. Test the routes:
   ```bash
   curl http://microservices.local/
   curl http://microservices.local/api/users
   curl http://microservices.local/api/products
   curl http://microservices.local/api/orders
   ```

## 4. Troubleshooting Tips
* **`ImagePullBackOff` / `ErrImagePull`**: Verify the image name/tag in the YAML matches Docker Hub, or run `minikube image load <image-name>` if testing local images.
* **`CrashLoopBackOff`**: Check application logs using `kubectl logs <pod-name>` to ensure required environment variables (`PORT`, service URLs) match what the Node.js code expects.
* **Probes Failing (`Unhealthy`)**: Run `kubectl describe pod <pod-name>`. If your Node.js app does not have a `/health` endpoint, update `livenessProbe` and `readinessProbe` paths to `/`.
* **Ingress `404` or Connection Refused**: Ensure the Ingress pod is ready (`kubectl get pods -n ingress-nginx`) and that `minikube tunnel` is running if on macOS/Windows.
