# Vendor Procurement Service

A FastAPI microservice for end-to-end procurement workflows — vendor management, purchase orders, invoicing, fulfilment tracking, and dispute resolution.

---

## Overview

Manages the procurement lifecycle from vendor onboarding through purchase order creation, fulfilment, invoicing, and dispute handling. Designed for multi-tenant B2B procurement scenarios.

---

## Architecture

```
                    ┌───────────────────────────────────────┐
                    │       Vendor Procurement API           │
                    │           (FastAPI)                    │
                    └──────────────────┬────────────────────┘
                                       │
        ┌──────────────────────────────┼───────────────────────────┐
        ▼                              ▼                            ▼
┌──────────────┐            ┌──────────────────┐         ┌─────────────────┐
│   Vendor     │            │    Purchase       │         │   Fulfilment &  │
│  Management  │            │    Orders         │         │    Invoicing    │
│              │            │                  │         │                 │
│ Onboarding   │            │ Raise PO          │         │ Track delivery  │
│ Catalog mgmt │            │ Approval flow     │         │ Invoice match   │
│ Integration  │            │ Status tracking   │         │ Dispute mgmt    │
└──────┬───────┘            └───────┬──────────┘         └────────┬────────┘
       │                            │                              │
       └────────────────────────────┼──────────────────────────────┘
                                    │
               ┌────────────────────┼────────────────────┐
               ▼                    ▼                     ▼
        ┌────────────┐       ┌─────────────┐    ┌──────────────────┐
        │ PostgreSQL  │       │   Runtime   │    │ Azure Service Bus │
        │  (orders,  │       │  Container  │    │  (domain events) │
        │  vendors,  │       │  (DI layer) │    └──────────────────┘
        │  invoices) │       └─────────────┘
        └────────────┘
```

---

## Key Features

- **Vendor management** — onboard vendors, manage catalogs, vendor integrations
- **Purchase order workflow** — raise POs, multi-step approval flow, status tracking
- **Fulfilment tracking** — delivery confirmation, partial fulfilment handling
- **Invoicing** — invoice receipt, three-way match (PO / receipt / invoice)
- **Dispute resolution** — raise, track, and resolve procurement disputes
- **Ops tooling** — internal admin and operations endpoints

---

## API Endpoints

**Vendors**
```
GET    /vendors                    List vendors
POST   /vendors                    Onboard new vendor
GET    /vendors/{id}               Vendor detail
PATCH  /vendors/{id}               Update vendor
POST   /vendors/{id}/integrate     Set up vendor integration
```

**Purchase Orders**
```
POST   /procurement/orders         Raise purchase order
GET    /procurement/orders         List orders
GET    /procurement/orders/{id}    Order detail
PATCH  /procurement/orders/{id}    Update order
```

**Fulfilment**
```
POST   /fulfilment/{order_id}      Record fulfilment
GET    /fulfilment/{order_id}      Fulfilment status
```

**Invoices**
```
POST   /invoices                   Submit invoice
GET    /invoices/{id}              Invoice detail
POST   /invoices/{id}/approve      Approve invoice
```

**Disputes**
```
POST   /disputes                   Raise dispute
GET    /disputes/{id}              Dispute status
POST   /disputes/{id}/resolve      Resolve dispute
```

---

## Data Models

```python
PurchaseOrder:
  order_id: UUID
  vendor_id: UUID
  status: POStatus         # draft | submitted | approved | fulfilled | invoiced | closed
  line_items: List[LineItem]
  created_at: datetime

Invoice:
  invoice_id: UUID
  order_id: UUID
  amount: Decimal
  status: InvoiceStatus    # pending | matched | approved | paid | disputed

Dispute:
  dispute_id: UUID
  order_id: UUID
  reason: str
  status: DisputeStatus    # open | under_review | resolved | escalated
```

---

## Dependency Injection

The service uses a `Runtime Container` pattern — all service dependencies (DB session, message clients, external integrations) are wired at startup via a container and injected into route handlers. Enables clean unit testing with mock substitution.

```python
# At startup
container = get_container()  # builds all dependencies

# In route handlers
def create_order(container: Container = Depends(get_container)):
    return container.order_service.create(...)
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| API | FastAPI, Pydantic v2 |
| Database | PostgreSQL, SQLAlchemy 2.0 |
| DI | Runtime container pattern |
| Messaging | Azure Service Bus |
| Monitoring | structlog, request tracing |
| Container | Docker |

---

## Running Locally

```bash
pip install -r requirements.txt

export DATABASE_URL=postgresql://user:pass@localhost/procurement
export AZURE_SERVICE_BUS_CONNECTION_STRING=...

uvicorn src.main:app --reload --port 8002
```

---

## Project Structure

```
vendor-procurement/
├── README.md
├── requirements.txt
└── src/
    ├── main.py                          # FastAPI app, lifespan, routers
    ├── Models.py                        # SQLAlchemy ORM models
    ├── Schemas.py                       # Pydantic schemas
    ├── core/
    │   ├── config.py                    # Settings
    │   ├── db_config.py                 # DB init
    │   └── runtime.py                   # DI container
    ├── services/
    │   ├── vendor_routes.py             # Vendor CRUD
    │   ├── procurement_routes.py        # Purchase order management
    │   ├── order_routes.py              # Order operations
    │   ├── fulfilment_routes.py         # Delivery & fulfilment
    │   ├── invoice_routes.py            # Invoice processing
    │   ├── dispute_routes.py            # Dispute management
    │   ├── vendor_integration_routes.py # External vendor integrations
    │   └── ops_routes.py               # Internal ops endpoints
    └── utils/
        └── logger.py                    # Structured logging
```
