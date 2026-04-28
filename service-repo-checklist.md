# Service Repo Checklist (Use for Every Microservice)

Copy this checklist into each service repository and mark items as done.

## A) Repository Basics
- [ ] README with setup, run, test, API docs, and troubleshooting
- [ ] .gitignore includes node_modules, .env, logs, temp files
- [ ] .env.example with all required variables
- [ ] package.json scripts: start, dev, seed (if applicable)
- [ ] License/ownership details as per team policy

## B) API Contract and Standards
- [ ] Versioned routes under /v1
- [ ] OpenAPI 3.0 spec in openapi/<service>.openapi.yaml
- [ ] Standard error response: code, message, correlationId
- [ ] Pagination/filtering for list endpoints
- [ ] Idempotency support for write endpoints where needed
- [ ] Correlation ID propagation (x-correlation-id)

## C) Service Implementation
- [ ] Health endpoint (/health)
- [ ] Core CRUD/workflow endpoints implemented
- [ ] Input validation and clear 4xx/5xx handling
- [ ] Structured JSON logging
- [ ] Sensitive field masking (email, phone, address)
- [ ] Metrics endpoint (/metrics)

## D) Database Per Service
- [ ] Dedicated DB/schema only for this service
- [ ] DB init script (src/db/init.sql or migration scripts)
- [ ] No cross-database joins
- [ ] Minimal replicated fields/API-based data access for dependencies
- [ ] Seed strategy documented and runnable

## E) Local Testing Assets
- [ ] Postman collection in postman/<service>.postman_collection.json
- [ ] Postman environment in postman/<service>.postman_environment.json
- [ ] Positive and negative API test cases
- [ ] Idempotency replay test case

## F) Containerization
- [ ] Dockerfile builds and runs service successfully
- [ ] Service can run with environment variables only
- [ ] docker-compose snippet/service block validated
- [ ] Health checks pass in container

## G) Kubernetes (Minikube-ready)
- [ ] k8s/<service>-config.yaml (ConfigMap + Secret)
- [ ] k8s/<service>-db.yaml (DB + PVC)
- [ ] k8s/<service>.yaml (Deployment + Service)
- [ ] Readiness and liveness probes configured
- [ ] Resource requests and limits configured
- [ ] NodePort/Ingress exposure documented

## H) Integration Readiness
- [ ] Upstream/downstream API dependencies documented
- [ ] Callback/event contracts documented (if any)
- [ ] Retry + jitter policy documented for transient failures
- [ ] Workflow mapping aligned to assignment sequence diagrams

## I) Evidence for Submission
- [ ] Screenshots of health/API calls
- [ ] docker ps and container logs screenshots
- [ ] kubectl get pods,svc,pvc screenshots
- [ ] Metrics and masked-log screenshots
- [ ] GitHub repository link added to final PDF

## J) Definition of Done (Per Service)
- [ ] Runs locally
- [ ] Runs in Docker
- [ ] Deploys in Minikube
- [ ] API contract published
- [ ] Postman tests pass
- [ ] Evidence captured for report/video
