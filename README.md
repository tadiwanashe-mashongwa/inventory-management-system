# StockFlow

**Inventory Management System**

> Control your inventory. Simplify your operations.

StockFlow is a backend-focused inventory management system built with
Java and Spring Boot. It is designed to manage products, stock balances,
inventory movements, procurement, sales orders, reservations, and
fulfilment.

The initial release (MVP) supports **one warehouse**. The domain and
database are designed to allow a future multi-warehouse expansion
without introducing multi-warehouse allocation complexity into the first
release.

## Project status

**Status:** Design and documentation baseline\
**Release target:** Single-warehouse MVP

Features described as planned are not considered implemented until they
are delivered and tested.

## MVP capabilities

-   Product and category management
-   One active warehouse
-   Inventory balance tracking
-   Goods receiving
-   Stock issuing and adjustments
-   Stock reservations
-   Purchase orders and goods receipts
-   Sales orders and fulfilment
-   Inventory movement history
-   Authentication and role-based authorization
-   Basic inventory reporting

## Deferred features

-   Multiple operational warehouses and inter-warehouse transfers
-   Cross-warehouse allocation and hybrid allocation workflow
-   Product image uploads
-   Barcode and QR-code workflows
-   Advanced analytics and forecasting
-   Kafka-based event distribution and Redis caching

## Technology direction

  Area             Technology
  ---------------- ----------------------------------------
  Language         Java
  Backend          Spring Boot
  Database         PostgreSQL
  Persistence      Spring Data JPA / Hibernate
  Migrations       Flyway
  Security         Spring Security
  Authentication   JWT (subject to final security design)
  Testing          JUnit 5, Mockito, Testcontainers
  Packaging        Maven
  Runtime          Docker

Exact framework and JDK versions will be pinned in the implementation
repository.

## Documentation

-   [Requirements](docs/requirements.md)
-   [Architecture](docs/architecture.md)
-   [Domain model](docs/domain-model.md)
-   [Database design](docs/database-design.md)
-   [Business rules](docs/business-rules.md)
-   [API specification](docs/api-specification.md)
-   [Testing strategy](docs/testing-strategy.md)
-   [Deployment guide](docs/deployment.md)
-   [Roadmap](docs/roadmap.md)
-   [Architecture decisions](docs/decisions/README.md)

## Local development

The setup instructions will be completed alongside the first runnable
application and Docker Compose configuration. Do not copy secrets into
source control. Use environment variables or a local, ignored
environment file.

## Engineering principles

1.  Preserve inventory integrity.
2.  Keep stock changes transactional.
3.  Record an auditable movement for every physical stock change.
4.  Prevent duplicate processing of retried commands where idempotency
    is required.
5.  Enforce simple invariants in PostgreSQL as well as in application
    logic.
6.  Keep the MVP small while preserving a clear extension path.

## License

The project license has not yet been selected. Until a license is added,
all rights are reserved by the copyright holder.
