# Customer Ordering Service

A FastAPI microservice managing the complete order lifecycle — from cart creation through fulfilment — with integrated autonomous retail store support.

---

## Overview

Handles order creation, status tracking, vendor assignment, and payment processing. Integrates with autonomous retail systems for cashierless store transactions.

---

## Architecture

```
                        ┌──────────────────────────────────┐
                        │      Customer Ordering API        │
                        │         (FastAPI)                 │
                        └───────────────┬──────────────────┘
                                        │
              ┌─────────────────────────┼─────────────────────────┐
              ▼                         ▼                         ▼
   ┌──────────────────┐    ┌─────────────────────┐   ┌─────────────────────┐
   │   Orders Routes  │    │   Vendor Routes      │   │ Autonomous Retail   │
   │                  │    │                      │   │   Integration       │
   │  POST /orders    │    │  GET /vendors        │   │                     │
   │  GET  /orders    │    │  POST /assign-vendor │   │  Customer sync      │
   │  PATCH /status   │    │                      │   │  Payment capture    │
   └────────┬─────────┘    └──────────┬──────────┘   │  Store events       │
            │                         │               └──────────┬──────────┘
            └─────────────────────────┼──────────────────────────┘
                                      │
                    ┌─────────────────┼──────────────────┐
                    ▼                 ▼                   ▼
             ┌────────────┐   ┌─────────────┐   ┌──────────────────┐
             │ PostgreSQL  │   │    Redis    │   │ Azure Service Bus │
             │  (orders,  │   │  (sessions, │   │  (order events)   │
             │   vendors) │   │   cache)    │   └──────────────────┘
             └────────────┘   └─────────────┘
```

---

## Key Features

- **Order lifecycle management** — create, track, update, complete, cancel
- **Vendor assignment** — match orders to vendors based on availability and catalog
- **Autonomous retail integration** — sync customers, capture payments, handle store-level events from third-party cashierless retail APIs
- **Event publishing** — order state changes published via outbox → Azure Service Bus
- **Background workers** — notification worker handles async order confirmations

---

## API Endpoints

**Orders**
```
POST   /orders                  Create new order
GET    /orders                  List orders (filterable)
GET    /orders/{id}             Get order detail
PATCH  /orders/{id}/status      Update order status
DELETE /orders/{id}             Cancel order
```

**Vendors**
```
GET    /vendors                 List available vendors
POST   /orders/{id}/vendor      Assign vendor to order
```

**Autonomous Retail**
```
POST   /aifi/customers          Sync customer profile
POST   /aifi/payments           Capture store payment
GET    /aifi/stores             List connected stores
POST   /aifi/push               Handle inbound store events
```

---

## Data Models

```python
Order:
  order_id: UUID
  status: OrderStatus          # pending | confirmed | in_progress | completed | cancelled
  created_at: datetime
  updated_at: datetime

Vendor:
  vendor_id: UUID
  name: str
  status: VendorStatus
  catalog_ref: str
```

---

## Event Flow

```
Order Created
    │
    ├──▶ Outbox entry written (same DB transaction)
    │
    └──▶ Outbox worker reads → publishes to Azure Service Bus
                                        │
                              ┌─────────┴──────────┐
                              ▼                     ▼
                    Notification Worker    Other Services
                    (sends confirmation)   (react to order)
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| API | FastAPI, Pydantic v2 |
| Database | PostgreSQL, SQLAlchemy 2.0 |
| Cache | Redis |
| Messaging | Azure Service Bus |
| Auth | JWT (python-jose) |
| Monitoring | Prometheus, structlog |
| Container | Docker |

---

## Running Locally

```bash
pip install -r requirements.txt

export DATABASE_URL=postgresql://user:pass@localhost/orders
export REDIS_URL=redis://localhost:6379
export AZURE_SERVICE_BUS_CONNECTION_STRING=...
export JWT_SECRET=...

uvicorn src.main:app --reload --port 8001
```

---

## Project Structure

```
customer-ordering/
├── README.md
├── requirements.txt
├── Dockerfile
└── src/
    ├── main.py                        # FastAPI app, router registration
    ├── Models.py                      # SQLAlchemy ORM models
    ├── Schemas.py                     # Pydantic request/response schemas
    ├── core/
    │   ├── config.py                  # Settings
    │   ├── sb_client.py               # Azure Service Bus client
    │   └── helpers/
    │       └── outbox_helpers.py      # Outbox write helpers
    ├── services/
    │   ├── orders_routes.py           # Order CRUD + lifecycle
    │   ├── vendor_routes.py           # Vendor assignment
    │   ├── aifi_customer_routes.py    # Autonomous retail — customers
    │   ├── aifi_store_routes.py       # Autonomous retail — stores
    │   ├── aifi_push_routes.py        # Inbound store event webhook
    │   └── aifi_admin_routes.py       # Admin operations
    └── workers/
        └── notification_worker.py     # Async order notification processor
```
