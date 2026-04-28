# Containerization and Deployment Guide (All 6 Services)

This document explains how to containerize and deploy the full ECI platform with all six microservices, aligned to assignment requirements.

## Services in Scope
1. Catalog Service
2. Inventory Service
3. Order Service
4. Payment Service
5. Shipping Service
6. Notification Service

## Architecture Assumption
Each service has:
- its own source repository
- its own Dockerfile
- its own database (database-per-service)
- versioned API under `/v1`

DB mapping:
- Catalog DB -> Products
- Inventory DB -> Inventory, Inventory_Movements
- Order DB -> Orders, Order_Items
- Payment DB -> Payments, idempotency keys
- Shipping DB -> Shipments
- Notification DB -> notifications_log

---

## 1) Containerization (Per Service)

### Required file in each repo
- `Dockerfile`
- `.env.example`
- `README.md`

### Standard Dockerfile pattern
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
COPY . .
EXPOSE <service-port>
CMD ["npm", "start"]
```

### Recommended service ports
- Catalog: `3001`
- Inventory: `3002`
- Order: `3003`
- Payment: `3004`
- Shipping: `3005`
- Notification: `3006`

### Build all service images
```bash
docker build -t catalog-service:latest ./catalog-service
docker build -t inventory-service:latest ./inventory-service
docker build -t order-service:latest ./order-service
docker build -t payment-service:latest ./payment-service
docker build -t shipping-service:latest ./shipping-service
docker build -t notification-service:latest ./notification-service
```

---

## 2) Local Orchestration with Docker Compose

Create a root `docker-compose.yml` that includes:
- 6 app services
- 6 DB services (or one DB engine with separate DBs if policy allows, but no shared tables)
- network + volumes

Ready template available in this workspace:
- `docker-compose.all-services.template.yml`
- `.env.all-services.template`

Suggested setup:
1. Copy `.env.all-services.template` to `.env`
2. Adjust ports/passwords/URLs if needed
3. Run compose using the all-services template

### Required checks
1. Start stack:
```bash
docker compose up --build -d
```
2. Validate running containers:
```bash
docker ps
```
3. Validate health endpoints:
```bash
curl http://localhost:3001/health
curl http://localhost:3002/health
curl http://localhost:3003/health
curl http://localhost:3004/health
curl http://localhost:3005/health
curl http://localhost:3006/health
```
4. Validate sample API flows (Reserve -> Pay -> Ship):
- Place order via Order service
- Confirm reservation via Inventory logs/response
- Confirm payment via Payment response
- Create/update shipment via Shipping response
- Confirm notification event/log

---

## 3) Kubernetes Deployment on Minikube

For each service, include:
- Deployment (with readiness/liveness probes + resource limits)
- Service (ClusterIP + NodePort/Ingress)
- ConfigMap
- Secret
- PVC (for DB storage)

### Step A: Start cluster
```bash
minikube start
```

### Step B: Build images inside Minikube runtime
Linux/macOS:
```bash
eval $(minikube docker-env)
```
Windows PowerShell:
```powershell
minikube -p minikube docker-env --shell powershell | Invoke-Expression
```

Then build all images:
```bash
docker build -t catalog-service:latest ./catalog-service
docker build -t inventory-service:latest ./inventory-service
docker build -t order-service:latest ./order-service
docker build -t payment-service:latest ./payment-service
docker build -t shipping-service:latest ./shipping-service
docker build -t notification-service:latest ./notification-service
```

### Step C: Apply manifests service-by-service
```bash
kubectl apply -f catalog-service/k8s/
kubectl apply -f inventory-service/k8s/
kubectl apply -f order-service/k8s/
kubectl apply -f payment-service/k8s/
kubectl apply -f shipping-service/k8s/
kubectl apply -f notification-service/k8s/
```

### Step D: Verify deployments
```bash
kubectl get pods,svc,pvc
kubectl get deployments
kubectl describe deployment order-service
kubectl describe deployment payment-service
kubectl describe deployment shipping-service
```

### Step E: Access via NodePort/Ingress
```bash
minikube ip
```
Use NodePort URLs in your tests/documentation.

---

## 4) Inter-Service Connectivity Validation

Validate these service-to-service calls:
1. `Order -> Catalog` pricing resolve
2. `Order -> Inventory` reserve/release
3. `Order -> Payment` charge/refund
4. `Order -> Shipping` shipment create/update aggregation
5. `Order/Payment/Shipping -> Notification` event publishing

Validate idempotent endpoints with same key replay:
- `POST /v1/orders`
- `POST /v1/inventory/reserve`
- `POST /v1/payments/charge`
- `POST /v1/payments/{id}/refund`
- `POST /v1/shipments`

---

## 5) Monitoring & Logging Checks

Required metrics to demonstrate:
- `orders_placed_total`
- `payments_failed_total`
- `inventory_reserve_latency_ms`
- `stockouts_total`

Check endpoints:
```bash
curl http://localhost:3003/metrics
curl http://localhost:3004/metrics
curl http://localhost:3002/metrics
```

Logging requirements:
- JSON structured logs
- PII masked (email, phone, address)

Evidence commands:
```bash
docker logs order-service --tail 200
docker logs payment-service --tail 200
docker logs shipping-service --tail 200
```

---

## 6) Mandatory Evidence for Assignment PDF/Video

Capture screenshots/output for:
1. Docker image build commands for all services
2. `docker compose up --build -d`
3. `docker ps`
4. Health checks for all six services
5. CRUD/workflow API calls
6. `kubectl get pods,svc,pvc`
7. Readiness/liveness and resource limits from deployment describe
8. Metrics and logs
9. Postman collection run summary

---

## 7) Team Execution Plan (If one member lacks Docker)

- Member A/B (with Docker): run Compose + Minikube, capture infra screenshots
- Member C/D/E: implement service APIs, tests, docs, contracts
- Merge all evidence into one final PDF/video

This is valid as long as group submission clearly states individual contribution and the integrated system proof is complete.

---

## 8) Current Workspace Status

Implemented and documented here:
- Payment service
- Shipping service

Contracts prepared for team implementation:
- Catalog, Inventory, Order, Notification

Use `api-docs/*.openapi.yaml` and sequence diagrams for consistent integration across independent repos.
