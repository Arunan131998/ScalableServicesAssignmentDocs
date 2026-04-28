# ECI API Contracts (All Services)

This folder contains integration-ready OpenAPI 3.0 contracts for all Problem Statement 4 services.

## Service Specs
- `catalog.openapi.yaml`
- `inventory.openapi.yaml`
- `order.openapi.yaml`
- `payment.openapi.yaml` (aligned with implemented service)
- `shipping.openapi.yaml` (aligned with implemented service)
- `notification.openapi.yaml`

## Architecture Diagram
- `architecture-diagram.md` (Mermaid diagram for report/PDF)
- `sequence-place-order.md` (Reserve -> Pay -> Ship sequence diagram)
- `sequence-cancellation-refund.md` (Pre/post-confirmation cancellation and refund flow)
- `sequence-fulfillment.md` (Pack -> Ship -> Deliver with partial shipments)

## Submission Pack
- `submission-evidence-map.md` (rubric-to-evidence checklist for PDF + video)
- `containerization-and-deployment-guide.md` (all-6-services Docker + Minikube guide)
- `service-repo-checklist.md` (copy/paste implementation checklist for each service repo)
- `seed-compatibility-report.md` (dataset-to-contract compatibility audit)

## Contract Conventions
- Versioned endpoints under `/v1`
- Standard error shape for failures:
  - `code`
  - `message`
  - `correlationId`
- Pagination shape for list endpoints:
  - `page`, `limit`, `total`, `items`
- Idempotent operations require `Idempotency-Key` header

## Database-Per-Service Boundary
- Catalog DB: Products
- Inventory DB: Inventory, Inventory_Movements
- Order DB: Orders, Order_Items
- Payment DB: Payments, idempotency keys
- Shipping DB: Shipments
- Notification DB: notifications_log (optional)

## Implemented vs Planned
- **Implemented in this workspace:** Payment, Shipping
- **Contract-only for team implementation:** Catalog, Inventory, Order, Notification

## Inter-Service Integration (Recommended)
1. Client -> Order: `POST /v1/orders` (idempotent)
2. Order -> Catalog: resolve SKU pricing
3. Order -> Inventory: reserve stock (idempotent)
4. Order -> Payment: charge payment (idempotent)
5. On charge success: Order confirmed; optionally call Shipping create shipment
6. Shipping/Payment callbacks -> Order events endpoints
7. Order/Shipping/Payment -> Notification events endpoint

## Workflow Notes
- Release reservation on payment failure or order cancellation
- Reservation TTL and cleanup reaper run in Inventory service
- Use banker’s rounding to 2 decimals for totals
- Persist totals signature in Order service to prevent tampering
