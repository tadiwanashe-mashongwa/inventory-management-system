# Architecture Decision Records

This directory records decisions that materially affect StockFlow's
architecture or business model.

## ADR-001: Start with a modular monolith

**Status:** Accepted

**Decision:** Build one Spring Boot deployable application with clearly
separated business modules.

**Reason:** The initial system and team do not justify microservice
operational complexity. Module boundaries preserve maintainability and
allow future evolution.

## ADR-002: MVP supports one operational warehouse

**Status:** Accepted

**Decision:** The first release operates one warehouse. The schema
includes warehouse references, but multi-warehouse workflows are
deferred.

**Reason:** Deliver a useful, testable inventory core before adding
allocation and transfer complexity.

## ADR-003: Track inventory at warehouse level

**Status:** Accepted

**Decision:** Do not model aisles, shelves, bins, or storage locations
in the MVP.

**Reason:** Warehouse-level stock is sufficient for the initial
operational scope.

## ADR-004: Separate inventory balance from stock movement history

**Status:** Accepted

**Decision:** Store current stock in `inventory_balances` and physical
stock changes in `stock_movements`.

**Reason:** Efficient current-state queries and auditable history serve
different purposes.

## ADR-005: Defer product media and scanning

**Status:** Accepted

**Decision:** Product images, barcode, and QR-code features are
post-MVP.

**Reason:** They do not establish the core inventory correctness
required for the first release.

## ADR-006: Use PostgreSQL as the source of truth

**Status:** Accepted

**Decision:** PostgreSQL stores operational inventory state and business
transactions.

**Reason:** Relational constraints and transactional behaviour are
central to inventory integrity.
