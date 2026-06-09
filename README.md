# Backend Microservices

Production microservices built with FastAPI — event-driven, async, and cloud-native on Azure.

---

## Projects

| Project | Description |
|---|---|
| [customer-ordering](./customer-ordering/) | Order lifecycle management with third-party autonomous retail integration |
| [vendor-procurement](./vendor-procurement/) | Vendor catalog, purchase requests, and procurement workflow engine |

---

## Tech Stack

| Category | Technologies |
|---|---|
| API Framework | FastAPI, Pydantic v2 |
| Database | PostgreSQL, SQLAlchemy 2.0 |
| Caching | Redis |
| Messaging | Azure Service Bus |
| Async Workers | Background consumers, Outbox pattern |
| Auth | JWT, Azure Key Vault |
| Observability | Prometheus metrics, structlog |
| Infra | Docker, Azure Container Apps |
| Language | Python 3.11 |

---

## Architecture Patterns

**Event-Driven with Outbox**
Services publish domain events to an outbox table first (transactional), then a worker reads and publishes to Azure Service Bus. Guarantees at-least-once delivery even if the bus is temporarily unavailable.

```
API Request
    │
    ▼
Database Write + Outbox Entry  (single transaction)
    │
    ▼
Outbox Worker (background)
    │
    ▼
Azure Service Bus Topic
    │
    ▼
Consuming Services (fan-out)
```

**Multi-Service Communication**
Services communicate exclusively via events — no direct HTTP calls between services. Each service owns its own data store.

**Read/Write Separation**
Heavy read queries use dedicated query helpers; all writes go through service layer with validation.
