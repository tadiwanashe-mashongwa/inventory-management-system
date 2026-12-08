# StockFlow Testing Strategy

## 1. Objectives

Testing must verify business behaviour, database constraints,
transaction boundaries, and concurrency---not only whether controller
methods return successful responses.

## 2. Test layers

### Unit tests

Use JUnit 5 and Mockito for isolated business policies and application
services where dependencies can be cleanly mocked.

Examples:

-   Available quantity calculation.
-   Reservation validation.
-   Purchase order state transitions.
-   Fulfilment quantity validation.
-   Adjustment reason validation.

### Repository and persistence tests

Use PostgreSQL-backed integration tests for:

-   Unique SKU constraint.
-   Unique product/warehouse balance.
-   Quantity check constraints.
-   Foreign-key restrictions.
-   Query correctness.
-   Flyway migration execution.

An in-memory database may be useful for quick tests, but it is not a
substitute for PostgreSQL-specific behaviour.

### Application integration tests

Verify complete use cases:

-   Confirm goods receipt updates balance and writes movement.
-   Failed receipt confirmation rolls back all changes.
-   Reservation creates reservation and updates reserved quantity.
-   Release affects reserved quantity once.
-   Dispatch consumes reservation, decreases on-hand, and writes
    movement.
-   Duplicate idempotency key does not repeat stock effect.

### API tests

Verify authentication, authorization, request validation, response
status, error format, and pagination.

## 3. Concurrency tests

Use real PostgreSQL and coordinated concurrent transactions.

Important scenarios:

1.  Available stock is 10. Two transactions each attempt to reserve 7.
    Only one should succeed.
2.  Two requests attempt to confirm the same receipt. Stock must
    increase once.
3.  Two requests attempt to consume the same reservation. Only one
    should succeed.
4.  Concurrent adjustments and reservations must preserve all quantity
    invariants.

Tests should coordinate transaction start and completion with
synchronization primitives rather than relying on arbitrary sleeps.

## 4. Test data

Use deterministic fixtures and isolate database state between tests.
Avoid tests that depend on execution order.

## 5. Definition of done

A business operation is not complete until it has:

-   A successful-path test.
-   Relevant validation and failure-path tests.
-   Persistence/transaction coverage where state changes.
-   Authorization coverage for restricted operations.
-   Concurrency and idempotency tests where applicable.
