# Kubernetes Application Deployment

## Project Overview
A containerized web application deployed on a local Kubernetes cluster using Docker, Minikube and kubectl.

## Technologies Used
- Docker
- Kubernetes
- Minikube
- kubectl
- Nginx
- YAML
- Windows PowerShell

## Architecture
Browser -> Kubernetes NodePort Service -> Kubernetes Deployment -> 5 Nginx Pods

## Features
- Docker image creation
- Kubernetes Deployment with 3 initial replicas
- Scaled application to 5 replicas
- NodePort Service for application access
- Readiness and liveness probes
- Self-healing tested by deleting pods
- Automatic pod recreation by Kubernetes

## Run Locally
```bash
docker build -t sakshi-k8s-app:v1 .
minikube start --driver=docker
minikube image load sakshi-k8s-app:v1
kubectl apply -f k8s/
kubectl get pods
kubectl port-forward service/cloud-app-service 8080:80
```

Open http://localhost:8080

## Project Structure
```text
Kubernetes-Application-Deployment/
├── app/
│   └── index.html
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── screenshots/
├── Dockerfile
└── README.md
```

## Author
Sakshi Dabhade
