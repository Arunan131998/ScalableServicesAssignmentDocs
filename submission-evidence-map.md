# ECI Submission Evidence Map (Rubric 1–7)

Use this as a checklist while preparing your final PDF/video submission.

## 1) Microservices (6 Marks)

### Evidence to show
- Separate repositories for each service (GitHub links in PDF)
- API coverage (CRUD/workflows)
- Independent run capability

### Proof artifacts
- API contracts:
  - `api-docs/catalog.openapi.yaml`
  - `api-docs/inventory.openapi.yaml`
  - `api-docs/order.openapi.yaml`
  - `api-docs/payment.openapi.yaml`
  - `api-docs/shipping.openapi.yaml`
  - `api-docs/notification.openapi.yaml`
- Implemented services:
  - `payment-service/src/routes/payments.js`
  - `shipping-service/src/routes/shipments.js`
- Per-service Postman collections:
  - `payment-service/postman/payment-service.postman_collection.json`
  - `shipping-service/postman/shipping-service.postman_collection.json`

### Screenshots to capture
- GitHub repo home page for each service
- Payment and Shipping API docs pages (`/docs`)
- Postman successful request/response for major endpoints

---

## 2) Database-Per-Service Design (1.5 Marks)

### Evidence to show
- No shared tables/cross-DB joins
- Service-specific schemas

### Proof artifacts
- Payment schema: `payment-service/src/db/init.sql`
- Shipping schema: `shipping-service/src/db/init.sql`
- Architecture: `api-docs/architecture-diagram.md`
- Contract boundary section: `api-docs/README.md`

### Screenshots to capture
- ER/table snapshots of each service DB
- SQL shell output showing isolated tables per DB

---

## 3) Inter-Service Workflows (2.5 Marks)

### Evidence to show
- Place order orchestration (Reserve -> Pay -> Ship)
- Cancellations/refunds and stock release logic
- Fulfillment lifecycle and partial shipment handling

### Proof artifacts
- Integration guide: `api-docs/integration-workflows.md`
- Sequence diagrams:
  - `api-docs/sequence-place-order.md`
  - `api-docs/sequence-cancellation-refund.md`
  - `api-docs/sequence-fulfillment.md`
- Payment idempotency + refund implementation:
  - `payment-service/src/routes/payments.js`
- Shipping status transitions:
  - `shipping-service/src/routes/shipments.js`

### Screenshots to capture
- Diagram screenshots in PDF
- Postman calls for charge/refund/shipment/status update
- Failure-path screenshot (`402` payment or `400` validation) + recovery call

---

## 4) Containerization using Docker (2 Marks)

### Evidence to show
- Dockerfile per service
- Compose runs services + DBs and networking works

### Proof artifacts
- `payment-service/Dockerfile`
- `shipping-service/Dockerfile`
- Root compose: `docker-compose.yml`
- Per-service compose:
  - `payment-service/docker-compose.yml`
  - `shipping-service/docker-compose.yml`

### Screenshots to capture (on teammate machine with Docker)
- `docker ps`
- `docker compose up --build -d` output
- Health endpoint responses from running containers

---

## 5) Deployment on Minikube (2 Marks)

### Evidence to show
- Deployments, Services, ConfigMap/Secret, PVCs
- Probes and resource limits configured

### Proof artifacts
- Payment manifests:
  - `payment-service/k8s/payment-config.yaml`
  - `payment-service/k8s/payment-db.yaml`
  - `payment-service/k8s/payment-service.yaml`
- Shipping manifests:
  - `shipping-service/k8s/shipping-config.yaml`
  - `shipping-service/k8s/shipping-db.yaml`
  - `shipping-service/k8s/shipping-service.yaml`

### Screenshots to capture (on teammate machine)
- `kubectl get pods,svc,pvc`
- `kubectl describe deployment payment-service`
- `kubectl describe deployment shipping-service`
- API calls via NodePort / ingress

---

## 6) Monitoring Tasks (2 Marks)

### Evidence to show
- Metrics endpoint and business metrics
- Structured logs with sensitive field masking

### Proof artifacts
- Metrics setup:
  - `payment-service/src/metrics.js` (`payments_failed_total`)
  - `shipping-service/src/metrics.js`
- Logging/masking:
  - `payment-service/src/middleware/logger.js`
  - `shipping-service/src/middleware/logger.js`

### Screenshots to capture
- `/metrics` output for payment and shipping
- Log output showing JSON structure
- Proof that sensitive fields are redacted/masked

---

## 7) Documentation (2 Marks)

### Evidence to show
- Group details and contribution split
- Architecture + run instructions + screenshots
- GitHub links for all services

### Proof artifacts
- Root guide: `README.md`
- Service guides:
  - `payment-service/README.md`
  - `shipping-service/README.md`
- API docs index: `api-docs/README.md`
- Architecture diagram: `api-docs/architecture-diagram.md`

### PDF structure recommendation
1. Title + group members + contribution %
2. Problem statement summary
3. Architecture diagrams
4. Service-wise API + DB design
5. Docker evidence
6. Kubernetes evidence
7. Monitoring evidence
8. GitHub links + conclusion

---

## Demo Video (Max 15 min) – Shot List
1. Quick architecture view (30–45 sec)
2. Payment flow demo (charge -> list -> refund)
3. Shipping flow demo (create -> shipped -> list)
4. Logs + metrics endpoints
5. Docker/Minikube proof clips
6. Final recap of independent repos and DB-per-service

---

## Final Pre-Submission Checklist
- [ ] All service repo links added in PDF
- [ ] ZIP name format correct: `<GroupNumber>_<ApplicationName>.zip`
- [ ] PDF includes screenshots for Docker + K8s + API calls + logs + metrics
- [ ] Video within 15 minutes
- [ ] Google Drive links shared by email with correct subject line
