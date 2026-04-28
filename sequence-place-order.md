# Place Order Sequence (Reserve -> Pay -> Ship)

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Order as Order Service
    participant Catalog as Catalog Service
    participant Inventory as Inventory Service
    participant Payment as Payment Service
    participant Shipping as Shipping Service
    participant Notification as Notification Service

    Client->>Order: POST /v1/orders (Idempotency-Key, customer_id, items)
    Note over Order: Validate request + idempotency check

    Order->>Catalog: POST /v1/products/pricing/resolve (items)
    Catalog-->>Order: unit_price per SKU + active flags

    Order->>Inventory: POST /v1/inventory/reserve (Idempotency-Key, order_id, items, ttl=900)
    Inventory-->>Order: reservation status + allocations + expires_at

    alt Reservation rejected/partial (policy=reject)
        Order-->>Client: 409 Unable to reserve all items
    else Reservation successful
        Order->>Order: Compute totals = Σ(unit_price*qty) + tax + shipping - discounts
        Note over Order: Banker’s rounding to 2 decimals + totals_signature hash

        Order->>Payment: POST /v1/payments/charge (Idempotency-Key, order_id, amount)

        alt Payment FAILED
            Payment-->>Order: status=FAILED
            Order->>Inventory: POST /v1/inventory/release (order_id, reason=PAYMENT_FAILED)
            Order->>Notification: POST /v1/notifications/events (PAYMENT_FAILED)
            Order-->>Client: Order pending/cancelled with payment failure
        else Payment SUCCESS
            Payment-->>Order: status=SUCCESS, payment_id
            Order->>Order: Set order_status=CONFIRMED, payment_status=SUCCESS

            opt Shipment creation at confirmation
                Order->>Shipping: POST /v1/shipments (Idempotency-Key, order_id, carrier)
                Shipping-->>Order: shipment_id, tracking_no, status=PENDING
            end

            Order->>Notification: POST /v1/notifications/events (ORDER_CONFIRMED)
            Order-->>Client: 201 CONFIRMED order response
        end
    end

    rect rgba(230, 240, 255, 0.5)
    Note over Inventory: Reservation TTL reaper runs periodically
    Inventory->>Inventory: Auto-release expired reservations after ttl
    Inventory->>Notification: Optional low-stock alert events
    end

    rect rgba(235, 255, 235, 0.5)
    Note over Shipping,Order: Fulfillment updates
    Shipping->>Order: POST /v1/orders/{orderId}/events/shipment (SHIPPED/DELIVERED/CANCELLED)
    Order->>Notification: POST /v1/notifications/events (SHIPMENT_SHIPPED / SHIPMENT_DELIVERED)
    end
```

## Notes for Assignment Mapping
- Idempotency enforced at Order create, Inventory reserve, Payment charge/refund, and Shipment create.
- Reservation release occurs on payment failure and cancellation paths.
- Strict DB-per-service maintained; service-to-service communication via APIs/events.
- Supports partial shipment outcomes through shipment event aggregation in Order service.
