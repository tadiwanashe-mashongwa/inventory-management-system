# StockFlow Business Rules

**Status:** Baseline rules for the single-warehouse MVP

## 1. Quantity definitions

-   **On-hand:** Physical quantity currently recorded in the warehouse.
-   **Reserved:** Portion of on-hand stock allocated to active orders.
-   **Available:** Quantity that may be newly reserved.

`available = quantity_on_hand - quantity_reserved`

All quantities must use the product's unit of measure and supported
precision.

## 2. Inventory invariants

-   **BR-001:** On-hand quantity must never be negative.
-   **BR-002:** Reserved quantity must never be negative.
-   **BR-003:** Reserved quantity must never exceed on-hand quantity.
-   **BR-004:** Available quantity must never be negative.
-   **BR-005:** There is at most one inventory balance per product and
    warehouse.
-   **BR-006:** Every physical stock change must have a corresponding
    stock movement.
-   **BR-007:** Balance change and movement insertion must commit in the
    same transaction.
-   **BR-008:** Completed movement records are immutable through normal
    application operations.

## 3. Receiving

-   **BR-009:** A goods receipt must reference a valid purchase order.
-   **BR-010:** A receipt line must reference a line belonging to the
    receipt's purchase order.
-   **BR-011:** Only a confirmed receipt changes on-hand quantity.
-   **BR-012:** Confirmed receipt quantity must be positive.
-   **BR-013:** Cumulative confirmed received quantity cannot exceed
    ordered quantity unless an explicit policy allows it.
-   **BR-014:** Confirming the same receipt twice must not add stock
    twice.

## 4. Reservations

-   **BR-015:** A reservation quantity must be greater than zero.
-   **BR-016:** A reservation cannot exceed available quantity at commit
    time.
-   **BR-017:** Creating an active reservation increases reserved
    quantity but does not reduce on-hand quantity.
-   **BR-018:** Releasing an active reservation decreases reserved
    quantity exactly once.
-   **BR-019:** Consuming an active reservation decreases both on-hand
    and reserved quantity exactly once.
-   **BR-020:** A released, expired, or consumed reservation cannot be
    consumed again.
-   **BR-021:** Reservation expiry, if enabled, must use the same
    guarded state transition as release.

## 5. Issuing and fulfilment

-   **BR-022:** A physical issue decreases on-hand quantity.
-   **BR-023:** A fulfilment cannot dispatch more than the remaining
    unfulfilled order quantity.
-   **BR-024:** A fulfilment using a reservation must consume that
    reservation exactly once.
-   **BR-025:** Dispatch, balance update, reservation consumption,
    movement creation, and fulfilment state change must be atomic.

## 6. Adjustments

-   **BR-026:** Every adjustment must have a reason code and explanatory
    note.
-   **BR-027:** A negative adjustment cannot reduce on-hand below
    reserved quantity.
-   **BR-028:** Restricted adjustments require the appropriate
    permission.
-   **BR-029:** An adjustment creates a movement record and cannot
    rewrite historical movements.

## 7. Concurrency and idempotency

-   **BR-030:** Reservation confirmation must revalidate stock inside
    the committing transaction.
-   **BR-031:** Concurrent reservations cannot allocate the same
    available quantity.
-   **BR-032:** Multi-row locks, if used, must be acquired in a
    deterministic order to reduce deadlock risk.
-   **BR-033:** Retryable commands must use an idempotency mechanism
    appropriate to the operation.
-   **BR-034:** A repeated idempotency key with a different request
    payload must be rejected.

## 8. MVP boundaries

The MVP has one operational warehouse. Cross-warehouse transfers and
allocation are not active workflows. The database retains warehouse
references for future extension.

## 9. Reconciliation

A reconciliation process or administrative report should compare:

-   Inventory balance on-hand against the sum of movement deltas from
    the opening balance.
-   Inventory balance reserved against active reservation totals.

Discrepancies must be investigated and corrected through authorized
adjustment operations, not by silently editing balances or historical
movements.
