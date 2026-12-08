# StockFlow Roadmap

The roadmap is a planning document, not a claim that listed features are
already implemented.

## Milestone 0 --- Design baseline

-   [x] Define single-warehouse MVP scope.
-   [x] Establish core domain concepts.
-   [x] Draft requirements and business rules.
-   [x] Draft database and architecture direction.
-   [ ] Validate final schema and transaction details.

## Milestone 1 --- Project foundation

-   [ ] Create Spring Boot application.
-   [ ] Configure Maven and supported JDK.
-   [ ] Configure PostgreSQL and Flyway.
-   [ ] Establish module/package boundaries.
-   [ ] Add consistent error handling and validation.
-   [ ] Add CI build and test workflow.

## Milestone 2 --- Catalogue and warehouse

-   [ ] Categories and units of measure.
-   [ ] Product create/read/update/deactivate.
-   [ ] Configure the single operational warehouse.
-   [ ] Add repository and API tests.

## Milestone 3 --- Inventory core

-   [ ] Inventory balance creation and retrieval.
-   [ ] Stock receipt and issue operations.
-   [ ] Inventory adjustments.
-   [ ] Immutable stock movement history.
-   [ ] Database integrity constraints.
-   [ ] PostgreSQL concurrency tests.

## Milestone 4 --- Procurement

-   [ ] Supplier management.
-   [ ] Purchase orders and lines.
-   [ ] Partial goods receipts.
-   [ ] Idempotent receipt confirmation.

## Milestone 5 --- Sales and reservations

-   [ ] Customer management.
-   [ ] Sales orders and lines.
-   [ ] Reservation lifecycle.
-   [ ] Concurrency-safe reservation.
-   [ ] Partial fulfilment and dispatch.

## Milestone 6 --- Security and reporting

-   [ ] Authentication.
-   [ ] Role and permission model.
-   [ ] Restrict inventory operations.
-   [ ] Stock and movement reports.
-   [ ] Operational logging and health checks.

## Milestone 7 --- Release readiness

-   [ ] End-to-end test suite.
-   [ ] Docker Compose local environment.
-   [ ] Deployment documentation.
-   [ ] Backup and restore procedure.
-   [ ] API documentation.
-   [ ] MVP release tag.

## Post-MVP

-   Multiple operational warehouses.
-   Inter-warehouse transfers and in-transit tracking.
-   Cross-warehouse allocation and hybrid allocation workflow.
-   Product images.
-   Barcode and QR-code workflows.
-   Advanced reporting and analytics.
-   Evaluate caching and asynchronous messaging only when justified by
    requirements.
