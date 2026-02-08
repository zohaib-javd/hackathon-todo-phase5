# Quick Deployment Guide - Phase 5

## Prerequisites
- Kubernetes cluster (DigitalOcean DOKS / GKE / AKS)
- kubectl configured
- Helm 3 installed
- Dapr CLI installed

## Step 1: Install Dapr on Kubernetes
```bash
dapr init -k
```

## Step 2: Install Strimzi Operator (for Kafka)
```bash
kubectl create namespace kafka
kubectl apply -f 'https://strimzi.io/install/latest?namespace=kafka' -n kafka
```

## Step 3: Deploy Kafka Cluster
```bash
kubectl apply -f kafka/strimzi/kafka-cluster.yaml
```

## Step 4: Create Kafka Topics
```bash
kubectl apply -f kafka/topics/
```

## Step 5: Deploy Dapr Components
```bash
kubectl apply -f dapr/components/
kubectl apply -f dapr/config/
```

## Step 6: Deploy Application Services
```bash
kubectl apply -f k8s/cloud/
```

## Step 7: Verify Deployment
```bash
kubectl get pods
kubectl get services
kubectl logs -l app=todo-backend -c daprd
```

## Step 8: Access Application
```bash
# Get LoadBalancer IP
kubectl get service frontend-service

# Or use port-forward for testing
kubectl port-forward service/frontend-service 8080:80
```

## Monitoring
```bash
# Check Dapr dashboard
dapr dashboard -k

# Check Kafka topics
kubectl exec -it kafka-cluster-kafka-0 -n kafka -- bin/kafka-topics.sh --list --bootstrap-server localhost:9092
```

## Cleanup
```bash
kubectl delete -f k8s/cloud/
kubectl delete -f dapr/components/
kubectl delete -f kafka/topics/
kubectl delete -f kafka/strimzi/
dapr uninstall -k
```

## Cloud-Specific Commands

### DigitalOcean DOKS
```bash
doctl kubernetes cluster kubeconfig save <cluster-id>
kubectl apply -f k8s/cloud/
```

### Google GKE
```bash
gcloud container clusters get-credentials <cluster-name>
kubectl apply -f k8s/cloud/
```

### Azure AKS
```bash
az aks get-credentials --resource-group <rg> --name <cluster-name>
kubectl apply -f k8s/cloud/
```
