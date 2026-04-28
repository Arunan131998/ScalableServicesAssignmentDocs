# ECI Microservices Architecture (Mermaid)

```mermaid
flowchart LR
  C[Client Apps]

  subgraph SVC[Microservices Layer]
    CAT[Catalog Service\n:3001]
    INV[Inventory Service\n:3002]
    ORD[Order Service\n:3003]
    PAY[Payment Service\n:3004]
    SHP[Shipping Service\n:3005]
    NOTI[Notification Service\n:3006]
  end

  subgraph DB[Database-per-Service Layer]
    CATDB[(Catalog DB\nProducts)]
    INVDB[(Inventory DB\nInventory + Movements)]
    ORDDB[(Order DB\nOrders + Order_Items)]
    PAYDB[(Payment DB\nPayments + Idempotency)]
    SHPDB[(Shipping DB\nShipments)]
    NOTIDB[(Notification DB\nnotifications_log)]
  end

  C --> ORD
  C --> CAT
  C --> PAY
  C --> SHP

  ORD -->|Resolve pricing| CAT
  ORD -->|Reserve / Release / Ship| INV
  ORD -->|Charge / Refund| PAY
  ORD -->|Create shipment| SHP

  PAY -->|Payment callback| ORD
  SHP -->|Shipment callback| ORD

  ORD -->|Business events| NOTI
  PAY -->|Payment events| NOTI
  SHP -->|Shipment events| NOTI

  CAT --> CATDB
  INV --> INVDB
  ORD --> ORDDB
  PAY --> PAYDB
  SHP --> SHPDB
  NOTI --> NOTIDB

  INV -->|Low-stock alerts| NOTI

  classDef svc fill:#eef6ff,stroke:#2563eb,stroke-width:1px;
  classDef db fill:#f5f3ff,stroke:#7c3aed,stroke-width:1px;

  class CAT,INV,ORD,PAY,SHP,NOTI svc;
  class CATDB,INVDB,ORDDB,PAYDB,SHPDB,NOTIDB db;
```

## Workflow Notes
- `POST /v1/orders` is the orchestration entrypoint.
- Order totals are computed in Order Service using Catalog pricing + tax + shipping (+ optional promotions).
- Inventory reservations are idempotent and TTL-based.
- Payment `charge` and `refund` are idempotent.
- Shipment lifecycle: `PENDING -> SHIPPED -> DELIVERED` (or `CANCELLED`).
- Standard error format across services: `code`, `message`, `correlationId`.
