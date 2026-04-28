# Fulfillment Sequence (Pack -> Ship -> Deliver)

```mermaid
sequenceDiagram
    autonumber
    participant Warehouse
    participant Inventory as Inventory Service
    participant Shipping as Shipping Service
    participant Order as Order Service
    participant Notification as Notification Service
    participant Client

    Note over Warehouse,Inventory: Packing starts for confirmed order
    Warehouse->>Inventory: Mark items PACKED for order allocations
    Inventory->>Inventory: Validate reserved qty and prepare ship movement

    Inventory->>Shipping: POST /v1/shipments (or existing shipment update)
    Shipping-->>Inventory: shipment_id, tracking_no, status=PENDING

    Warehouse->>Inventory: Confirm handover to carrier
    Inventory->>Inventory: Apply SHIP movement (reserved -= qty, on_hand -= qty)

    Inventory->>Shipping: PATCH /v1/shipments/{shipmentId}/status {SHIPPED}
    Shipping-->>Order: POST /v1/orders/{orderId}/events/shipment (SHIPPED)
    Order->>Order: order_status=PARTIALLY_SHIPPED or CONFIRMED->SHIPPED
    Order->>Notification: POST /v1/notifications/events (SHIPMENT_SHIPPED)
    Notification-->>Client: Shipment shipped update

    alt Partial shipment scenario
        Note over Order,Shipping: Remaining items await next shipment
        Shipping-->>Order: Additional shipment events per split package
        Order->>Order: Track delivered quantity per order item
    end

    Shipping->>Shipping: Carrier update status DELIVERED
    Shipping-->>Order: POST /v1/orders/{orderId}/events/shipment (DELIVERED)

    alt All order items delivered or resolved
        Order->>Order: order_status=DELIVERED
        Order->>Notification: POST /v1/notifications/events (SHIPMENT_DELIVERED)
        Notification-->>Client: Order delivered notification
    else Not all items delivered
        Order->>Order: Keep order_status=PARTIALLY_SHIPPED
    end

    alt Shipment cancelled after packing
        Shipping-->>Order: shipment_status=CANCELLED
        Order->>Inventory: release/restock packed items
        Inventory->>Inventory: Reverse movement as per policy
        Order->>Notification: cancellation/update event
    end
```

## Notes for Assignment Mapping
- Inventory converts reserved stock to shipped stock during handover.
- Shipping status transitions follow `PENDING -> SHIPPED -> DELIVERED` (or `CANCELLED`).
- Order becomes `DELIVERED` only after all items are delivered/resolved.
- Partial shipments are explicitly supported through repeated shipment events.
