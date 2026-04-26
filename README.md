# Kubernetes Minikube Project - Week 1

## Project: Deploy Nginx Web App on Minikube

## Project Structure
kubernetes-minikube-project/
├── k8s/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── deployment.yaml
│   └── service.yaml
└── README.md

## What this project covers
- Kubernetes Namespace
- Deployment with resource limits (CPU + Memory)
- NodePort Service
- ConfigMap for environment variables
- kubectl commands

## How to run
1. minikube start --driver=docker
2. kubectl apply -f k8s/namespace.yaml
3. kubectl apply -f k8s/configmap.yaml
4. kubectl apply -f k8s/deployment.yaml
5. kubectl apply -f k8s/service.yaml
6. minikube service nginx-service -n webapp --url

## Tech Stack
- Kubernetes
- Minikube
- Nginx
- Docker