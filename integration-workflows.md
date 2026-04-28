# ECI Integration Workflows (Team Implementation Guide)

## 1) Place Order (Reserve -> Pay -> Ship)
1. `Order Service`: `POST /v1/orders` with `Idempotency-Key` and items
2. `Order -> Catalog`: `POST /v1/products/pricing/resolve`
3. `Order -> Inventory`: `POST /v1/inventory/reserve` with reservation TTL
4. `Order`: compute totals = sum(line totals) + tax + shipping - discount
5. `Order -> Payment`: `POST /v1/payments/charge`
6. On payment success:
   - `order_status=CONFIRMED`, `payment_status=SUCCESS`
   - optional `Order -> Shipping`: `POST /v1/shipments`
7. On payment failure:
   - `Order -> Inventory`: `POST /v1/inventory/release`
   - `order_status=CANCELLED or PENDING`, `payment_status=FAILED`

## 2) Reservation Policy
- Prefer single warehouse allocation when possible.
- Split across warehouses if needed.
- Enforce atomic check: `(on_hand - reserved) >= requested quantity`.
- Reservation expires after TTL (e.g., 900 sec) and is auto-released by reaper.

## 3) Shipment Lifecycle
- Shipping status flow: `PENDING -> SHIPPED -> DELIVERED` (`CANCELLED` allowed)
- Shipping callback to Order: `POST /v1/orders/{orderId}/events/shipment`
- On cancellation after packing, Inventory restocks/releases accordingly.

## 4) Cancellation Rules
- Pre-confirmation: cancel + release reservation.
- Post-confirmation pre-shipment: refund + release stock.
- Use idempotent refund endpoint in Payment service.

## 5) Notification Hooks
- Publish events to Notification service:
  - `ORDER_CONFIRMED`
  - `PAYMENT_FAILED`
  - `SHIPMENT_SHIPPED`
  - `SHIPMENT_DELIVERED`

## 6) Reliability Guidelines
- Propagate `x-correlation-id` across all service calls.
- Retries with jitter only for transient failures.
- Keep retries idempotent using same idempotency keys.
