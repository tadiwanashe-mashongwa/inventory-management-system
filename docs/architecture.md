# StockFlow Architecture

**Status:** Proposed architecture\
**Release:** Single-warehouse MVP

## 1. Architectural style

StockFlow will begin as a **modular monolith**: one deployable Spring
Boot application, one PostgreSQL database, and clearly separated
business modules.

This avoids the operational overhead of microservices while preserving
module boundaries that can evolve as the system grows.

## 2. High-level request flow

``` mermaid
flowchart TD
    C[Client] --> API[REST API]
    API --> SEC[Authentication and Authorization]
    SEC --> APP[Application Services]
    APP --> DOM[Domain Rules]
    APP --> REP[Repositories]
    REP --> DB[(PostgreSQL)]
```

## 3. Proposed modules

  Module        Responsibility
  ------------- ------------------------------------------------
  catalogue     Products, categories, units of measure
  warehouse     Operational warehouse identity
  inventory     Balances, reservations, movements, adjustments
  procurement   Suppliers, purchase orders, goods receipts
  sales         Customers, sales orders, fulfilment
  identity      Users, roles, permissions
  reporting     Read-oriented inventory and movement queries

Modules should expose application-level interfaces rather than allowing
unrestricted access to each other's persistence internals.

## 4. Suggested package structure

``` text
com.stockflow
├── StockFlowApplication.java
├── shared
│   ├── exception
│   ├── validation
│   └── audit
├── catalogue
│   ├── api
│   ├── application
│   ├── domain
│   └── infrastructure
├── warehouse
│   ├── api
│   ├── application
│   ├── domain
│   └── infrastructure
├── inventory
│   ├── api
│   ├── application
│   ├── domain
│   └── infrastructure
├── procurement
├── sales
├── identity
└── reporting
```

Each business module may use the same internal layers:

-   `api`: controllers and request/response DTOs.
-   `application`: use cases and transaction orchestration.
-   `domain`: business concepts, policies, and invariants.
-   `infrastructure`: JPA entities, repositories, and external adapters.

The exact package layout may be adjusted to fit the chosen Spring Boot
version and implementation complexity.

## 5. Transaction ownership

Application services own transaction boundaries for business use cases.

Examples:

-   Confirm goods receipt: update balance, write movement, and confirm
    receipt in one transaction.
-   Reserve stock: lock or atomically update the balance, create
    reservation, and update reserved quantity in one transaction.
-   Dispatch fulfilment: consume reservation, update on-hand and
    reserved quantities, create movement, and record dispatch in one
    transaction.

Do not perform slow external network calls inside these database
transactions.

## 6. Inventory consistency strategy

PostgreSQL is the source of truth for inventory state.

The implementation will combine:

-   Foreign keys, unique constraints, and check constraints.
-   Transactional application services.
-   Row-level locking or a carefully designed conditional update for
    reservation concurrency.
-   `@Version` optimistic locking where useful.
-   Idempotency keys for retryable commands.
-   Append-only stock movement history.

The exact locking strategy will be validated with integration tests
against PostgreSQL.

## 7. Future evolution

Multi-warehouse support is a planned evolution, not an MVP feature. The
inventory balance includes a warehouse reference from the beginning.
Cross-warehouse allocation, transfers, and in-transit accounting will be
designed and delivered in a later release.

Kafka, Redis, distributed services, and a separate frontend are not
required for the initial MVP.
