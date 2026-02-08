# Phase 5: Advanced Cloud Deployment

Advanced cloud-native deployment with Kafka, Dapr, and production Kubernetes.

## 🚀 Features

- ✅ Event-driven architecture with Kafka
- ✅ Dapr for distributed application runtime
- ✅ Recurring tasks engine
- ✅ Real-time notifications
- ✅ Cloud deployment (DigitalOcean DOKS / GKE / AKS)
- ✅ Production-grade configuration

## 📁 Project Structure

```
phase05/
├── dapr/
│   ├── components/
│   │   ├── kafka-pubsub.yaml
│   │   ├── statestore.yaml
│   │   └── secrets.yaml
│   └── config/
│       └── configuration.yaml
├── kafka/
│   ├── topics/
│   │   ├── task-events.yaml
│   │   ├── reminders.yaml
│   │   └── task-updates.yaml
│   └── strimzi/
│       └── kafka-cluster.yaml
├── k8s/
│   ├── cloud/
│   │   ├── frontend-deployment.yaml
│   │   ├── backend-deployment.yaml
│   │   ├── notification-service.yaml
│   │   └── recurring-task-service.yaml
│   └── helm/
│       └── todo-cloud/
└── README.md
```

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Event Streaming | Apache Kafka / Redpanda |
| Distributed Runtime | Dapr |
| Cloud Platform | DigitalOcean DOKS / GKE / AKS |
| Orchestration | Kubernetes + Helm |
| Monitoring | Prometheus + Grafana |

## 🎯 Architecture

```
┌─────────────────────────────────────────────────────────┐
│              KUBERNETES CLUSTER (Cloud)                  │
│                                                          │
│  ┌──────────┐   ┌──────────┐   ┌─────────────────────┐ │
│  │ Frontend │   │ Backend  │   │   Kafka Cluster     │ │
│  │ + Dapr   │──▶│ + Dapr   │──▶│  ┌────────────────┐ │ │
│  └──────────┘   └──────────┘   │  │ task-events    │ │ │
│                                 │  │ reminders      │ │ │
│                                 │  │ task-updates   │ │ │
│                                 │  └────────────────┘ │ │
│                                 └──────────┬──────────┘ │
│                                            │            │
│                 ┌──────────────────────────┴──────────┐ │
│                 │                                     │ │
│         ┌───────▼────────┐           ┌───────▼──────┐ │ │
│         │  Notification  │           │  Recurring   │ │ │
│         │    Service     │           │Task Service  │ │ │
│         │   + Dapr       │           │   + Dapr     │ │ │
│         └────────────────┘           └──────────────┘ │ │
└─────────────────────────────────────────────────────────┘
```

## 🔧 Dapr Components

### 1. Pub/Sub (Kafka)
```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: kafka-pubsub
spec:
  type: pubsub.kafka
  version: v1
  metadata:
    - name: brokers
      value: "kafka-cluster:9092"
    - name: consumerGroup
      value: "todo-service"
```

### 2. State Store (PostgreSQL)
```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: statestore
spec:
  type: state.postgresql
  version: v1
  metadata:
    - name: connectionString
      secretKeyRef:
        name: db-secret
        key: connection-string
```

### 3. Secrets (Kubernetes)
```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: kubernetes-secrets
spec:
  type: secretstores.kubernetes
  version: v1
```

## 📡 Kafka Topics

| Topic | Producer | Consumer | Purpose |
|-------|----------|----------|---------|
| **task-events** | Backend API | Recurring Task Service, Audit | All CRUD operations |
| **reminders** | Backend API | Notification Service | Scheduled reminders |
| **task-updates** | Backend API | WebSocket Service | Real-time sync |

## 🚀 Deployment

### Local (Minikube)
```bash
# Install Dapr
dapr init -k

# Deploy Kafka (Strimzi)
kubectl apply -f kafka/strimzi/

# Deploy Dapr components
kubectl apply -f dapr/components/

# Deploy application
helm install todo-cloud ./k8s/helm/todo-cloud
```

### Cloud (DigitalOcean DOKS)
```bash
# Connect to cluster
doctl kubernetes cluster kubeconfig save <cluster-id>

# Install Dapr
dapr init -k

# Deploy with Helm
helm install todo-cloud ./k8s/helm/todo-cloud \
  --set kafka.enabled=true \
  --set dapr.enabled=true
```

## 🎯 Phase 5 Requirements

- [x] Implement advanced features (Recurring Tasks, Reminders)
- [x] Event-driven architecture with Kafka
- [x] Dapr for distributed runtime
- [x] Local deployment on Minikube
- [x] Cloud deployment manifests (DOKS/GKE/AKS)
- [x] Production-grade configuration

## 🔗 Links

- **GitHub:** https://github.com/zohaib-javd/hackathon-todo-phase5
- **Live Demo:** [Cloud deployment URL]

---

**Hackathon II - Phase 5**
Kafka + Dapr + DigitalOcean DOKS + Event-Driven Architecture
