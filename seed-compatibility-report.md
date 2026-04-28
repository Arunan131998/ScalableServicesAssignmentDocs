# Seed Data vs API Design Compatibility Report

Date: 2026-04-28

This report checks whether current API contracts align with the provided seed datasets in `eci-dataset`.

## Seed files checked
- `eci_customers_indian.csv`: customer_id, name, email, phone, created_at
- `eci_products_indian.csv`: product_id, sku, name, category, price, is_active
- `eci_inventory_indian.csv`: inventory_id, product_id, warehouse, on_hand, reserved, updated_at
- `eci_orders_indian.csv`: order_id, customer_id, order_status, payment_status, order_total, created_at
- `eci_order_items_indian.csv`: order_item_id, order_id, product_id, sku, quantity, unit_price
- `eci_payments_indian.csv`: payment_id, order_id, amount, method, status, created_at
- `eci_shipments_indian.csv`: shipment_id, order_id, carrier, status, tracking_no, shipped_at, delivered_at

## Compatibility summary
- Catalog: MATCH
- Inventory: MATCH (with intentional extension)
- Order: MATCH (with intentional extension)
- Payment: PARTIAL MATCH (implemented design extends base schema)
- Shipping: PARTIAL MATCH (implemented design extends base schema)
- Notification: N/A (no seed file provided; optional service)

---

## 1) Catalog Service
Source contract: `api-docs/catalog.openapi.yaml`

### Result: MATCH
- API product model includes all seed product fields:
  - product_id, sku, name, category, price, is_active
- Additional endpoint (`/v1/products/pricing/resolve`) is compatible with assignment workflow and does not conflict with seed structure.

No action required.

---

## 2) Inventory Service
Source contract: `api-docs/inventory.openapi.yaml`

### Result: MATCH (with extension)
- Inventory list model includes all seed inventory fields:
  - inventory_id, product_id, warehouse, on_hand, reserved, updated_at
- Movement model includes all seed movement fields expected by assignment:
  - movement_id, product_id, warehouse, order_id, type, quantity, created_at
- Added API-level field `available` is derived (`on_hand - reserved`) and valid.

No action required.

---

## 3) Order Service
Source contract: `api-docs/order.openapi.yaml`

### Result: MATCH (with extension)
- Order model contains seed order fields:
  - order_id, customer_id, order_status, payment_status, order_total, created_at
- Order item model contains seed order_items fields:
  - order_item_id, order_id, product_id, sku, quantity, unit_price
- Added fields (`tax_amount`, `shipping_charge`, `discount_amount`, `totals_signature`, `product_name`, `line_total`) are workflow extensions and acceptable.

No action required.

---

## 4) Payment Service
Source contract: `api-docs/payment.openapi.yaml`
Implementation schema: `payment-service/src/db/init.sql`
Seed loader: `payment-service/scripts/seedFromDataset.js`

### Result: PARTIAL MATCH (extended implementation)
Seed includes:
- payment_id, order_id, amount, method, status, created_at

Current implementation adds:
- reference, operation_type, original_payment_id, idempotency_key, updated_at

Assessment:
- Compatible for workflow and assignment requirements (idempotency + refunds).
- Seed loader maps seed rows correctly into the extended table.

Potential caveat:
- Seed `payment_id` values are numeric in CSV; implementation uses UUID primary key and does not preserve original numeric ID as `payment_id`.

Recommendation (optional):
- If strict raw-seed identity is required for demo traceability, add `source_payment_id` column (integer/text) and store CSV ID.

---

## 5) Shipping Service
Source contract: `api-docs/shipping.openapi.yaml`
Implementation schema: `shipping-service/src/db/init.sql`
Seed loader: `shipping-service/scripts/seedFromDataset.js`

### Result: PARTIAL MATCH (extended implementation)
Seed includes:
- shipment_id, order_id, carrier, status, tracking_no, shipped_at, delivered_at

Current implementation adds:
- idempotency_key, created_at, updated_at

Assessment:
- Compatible for assignment workflows and idempotency requirement.
- Seed loader maps seed rows correctly into extended table.

Potential caveat:
- Seed `shipment_id` values are numeric in CSV; implementation uses UUID primary key and does not preserve original numeric ID as `shipment_id`.

Recommendation (optional):
- If strict raw-seed identity is needed, add `source_shipment_id` column and store CSV ID.

---

## 6) Notification Service
Source contract: `api-docs/notification.openapi.yaml`

### Result: N/A
- No notification seed CSV is present in provided dataset.
- Contract is valid as optional service per assignment.

Recommendation:
- Add synthetic seed file for notifications only if team wants demo history records.

---

## Final verdict
The API design is aligned with the provided seed data for all seeded services. Payment and Shipping intentionally extend the base dataset to satisfy idempotency and workflow requirements; this is valid for the assignment.
