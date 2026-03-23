# Kubernetes Health Monitor

> System health monitor deployed on a Kubernetes cluster

## Author
Andrick Diatilo

## What it does
Deploys the system health monitor Docker image to a Kubernetes cluster
using a Deployment with 2 replicas.

## Requirements
- kubectl installed
- minikube installed
- Docker image: andrick18/system-health-monitor

## Usage

### Start cluster
```bash
minikube start
```

### Deploy
```bash
kubectl apply -f deployment.yaml
```

### Check pods
```bash
kubectl get pods
```

### View logs
```bash
kubectl logs deployment/health-monitor
```

### Stop cluster
```bash
minikube stop
```
