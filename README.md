# IT360 Kubernetes Web App (Sprint)

## Goal
Deploy a web app to a Kubernetes cluster (GKE) and provide a GitHub/Jenkins link as the sprint report.

## What I Deployed
- Flask web app containerized with Docker
- Kubernetes Deployment (2 replicas) + LoadBalancer Service

## Live Endpoint
- http://34.72.144.108/
- http://34.72.144.108/health

## Kubernetes Commands Used
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods
kubectl get svc it360-webapp-svc
