# YPP Fiber Broadband Frontend

Static broadband website served by Nginx. The Nginx configuration proxies `/api` requests to a Kubernetes Service named `backend` on port `3000`; deploy this frontend in the same namespace as the backend.

## Build and publish for EKS from Apple silicon

Create the ECR repository and authenticate Docker to ECR first. A multi-platform image supports both Apple silicon builds and common AMD64/ARM64 EKS nodes:

```sh
docker buildx build --platform linux/amd64,linux/arm64 \
  -t <account>.dkr.ecr.<region>.amazonaws.com/ypp-telecom-frontend:latest \
  --push .
```

Replace `YOUR_ECR_REGISTRY` in `k8s/frontend.yaml` with the ECR registry hostname, then deploy into the namespace created by the backend project:

```sh
kubectl apply -f k8s/frontend.yaml
kubectl get service frontend -n ypp-telecom
```

The LoadBalancer address is provisioned by the EKS cluster's AWS networking setup. The customer login and payment screens are demo-only.
