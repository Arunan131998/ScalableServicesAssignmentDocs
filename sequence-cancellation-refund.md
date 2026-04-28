# Cancellation and Refund Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Order as Order Service
    participant Inventory as Inventory Service
    participant Payment as Payment Service
    participant Notification as Notification Service

    Client->>Order: POST /v1/orders/{orderId}/cancel
    Note over Order: Fetch current order state

    alt Case A: Before confirmation (payment_status=PENDING)
        Order->>Inventory: POST /v1/inventory/release (order_id, reason=CANCELLED_PRE_CONFIRM)
        Inventory-->>Order: Release success
        Order->>Order: order_status=CANCELLED
        Order->>Notification: POST /v1/notifications/events (ORDER_CANCELLED)
        Order-->>Client: 200 Cancelled
    else Case B: After confirmation, before shipment
        Order->>Payment: POST /v1/payments/{paymentId}/refund (Idempotency-Key)
        alt Refund success or idempotent replay
            Payment-->>Order: status=REFUNDED
            Order->>Inventory: POST /v1/inventory/release (order_id, reason=REFUND_AFTER_CONFIRM)
            Inventory-->>Order: Release success
            Order->>Order: order_status=CANCELLED, payment_status=REFUNDED
            Order->>Notification: POST /v1/notifications/events (ORDER_CANCELLED_REFUNDED)
            Order-->>Client: 200 Cancelled + Refunded
        else Refund failed/transient
            Payment-->>Order: error
            Note over Order: Retry with jitter using same Idempotency-Key
            Order-->>Client: 202 Cancellation in progress
        end
    else Case C: Shipment already shipped/delivered
        Note over Order: Apply business rule (deny or partial return flow)
        Order-->>Client: 409 Cannot cancel shipped order
    end
```

## Notes for Assignment Mapping
- Pre-confirmation cancellation only releases reservations.
- Post-confirmation (pre-shipment) cancellation triggers idempotent refund and stock release.
- Refund retries use jitter and same idempotency key to prevent duplicate credits.
- Standard error format remains `code`, `message`, `correlationId`.
