# StockFlow Requirements Specification

**Status:** Baseline draft\
**Scope:** Single-warehouse MVP

## 1. Purpose

StockFlow provides a reliable system of record for a business's products
and inventory. It records stock received, reserved, issued, and
adjusted, and links those changes to procurement and sales operations.

The MVP is deliberately limited to one operational warehouse. The data
model retains a warehouse relationship so that future multi-warehouse
support can be introduced deliberately.

## 2. Goals

-   Maintain an accurate current stock position.
-   Record the reason and source of every physical stock change.
-   Prevent negative available or on-hand stock.
-   Support purchase-to-receipt and order-to-fulfilment workflows.
-   Protect inventory operations against concurrent requests and
    duplicate retries.
-   Provide basic operational visibility through queries and reports.

## 3. Out of scope for the MVP

-   Multiple operational warehouses and inter-warehouse transfers.
-   Cross-warehouse allocation or optimization.
-   Bin, aisle, shelf, or location-level tracking.
-   Product image storage and upload.
-   Barcode and QR-code scanning.
-   Forecasting, replenishment optimization, and advanced analytics.
-   Multi-company tenancy.
-   Accounting, invoicing, tax calculation, and payment processing.
-   External event streaming infrastructure.

## 4. Stakeholders and users

  -----------------------------------------------------------------------
  User                                Responsibility
  ----------------------------------- -----------------------------------
  Administrator                       Manage users, roles, catalogue, and
                                      system configuration

  Inventory clerk                     Receive goods, issue stock, and
                                      record adjustments

  Sales operator                      Create customer orders and request
                                      reservations

  Procurement operator                Manage suppliers and purchase
                                      orders

  Manager                             Review inventory, approve
                                      restricted actions, and view
                                      reports
  -----------------------------------------------------------------------

The exact permission matrix will be finalized before security
implementation.

## 5. Functional requirements

### Catalogue

-   **FR-001:** The system shall allow authorized users to create
    products.
-   **FR-002:** The system shall assign each product a unique SKU.
-   **FR-003:** The system shall allow products to be categorized.
-   **FR-004:** The system shall support a unit of measure for each
    product.
-   **FR-005:** The system shall allow products to be deactivated
    without deleting historical references.

### Warehouse

-   **FR-006:** The system shall maintain one operational warehouse in
    the MVP.
-   **FR-007:** Inventory records shall reference a warehouse.
-   **FR-008:** The system shall prevent deactivation of the warehouse
    while unresolved inventory operations exist, unless a controlled
    administrative procedure is provided.

### Inventory

-   **FR-009:** The system shall provide the current on-hand, reserved,
    and available quantity for a product.
-   **FR-010:** The system shall increase stock when an authorized goods
    receipt is confirmed.
-   **FR-011:** The system shall decrease stock when an authorized
    fulfilment is dispatched.
-   **FR-012:** The system shall support authorized positive and
    negative inventory adjustments with a reason.
-   **FR-013:** The system shall maintain a historical record of stock
    movements.
-   **FR-014:** The system shall prevent on-hand stock from becoming
    negative.
-   **FR-015:** The system shall prevent reserved quantity from
    exceeding on-hand quantity.

### Reservations

-   **FR-016:** The system shall reserve available stock for a sales
    order line.
-   **FR-017:** The system shall support release and consumption of
    reservations.
-   **FR-018:** The system shall prevent a reservation from being
    consumed or released more than once.
-   **FR-019:** The system shall revalidate availability at the time a
    reservation is committed.
-   **FR-020:** The MVP shall reserve stock against its single
    operational warehouse; cross-warehouse allocation is deferred.

### Procurement

-   **FR-021:** The system shall maintain supplier records.
-   **FR-022:** The system shall allow users to create purchase orders
    containing product lines.
-   **FR-023:** The system shall support partial goods receipts against
    a purchase order.
-   **FR-024:** Only a confirmed goods receipt shall increase on-hand
    stock.
-   **FR-025:** The system shall prevent cumulative received quantity
    from exceeding the ordered quantity unless an explicit over-receipt
    policy is approved.

### Sales and fulfilment

-   **FR-026:** The system shall maintain customer records.
-   **FR-027:** The system shall allow users to create sales orders
    containing product lines.
-   **FR-028:** The system shall support reservations against sales
    order lines.
-   **FR-029:** The system shall support partial fulfilment.
-   **FR-030:** The system shall prevent cumulative fulfilled quantity
    from exceeding ordered quantity.
-   **FR-031:** Dispatch shall update inventory and record its
    corresponding stock movement atomically.

### Security and reporting

-   **FR-032:** The system shall authenticate users.
-   **FR-033:** The system shall authorize operations according to
    assigned permissions.
-   **FR-034:** The system shall record the actor responsible for
    controlled inventory operations.
-   **FR-035:** The system shall provide product stock lookup.
-   **FR-036:** The system shall provide movement history for a product.
-   **FR-037:** The system shall provide a low-stock report based on
    configurable reorder thresholds (threshold design to be finalized).

## 6. Non-functional requirements

-   **NFR-001 --- Integrity:** Database constraints and transactional
    application logic shall protect critical inventory invariants.
-   **NFR-002 --- Atomicity:** A stock change and its movement record
    shall commit or roll back together.
-   **NFR-003 --- Concurrency:** Concurrent reservation and fulfilment
    attempts shall not oversell stock.
-   **NFR-004 --- Idempotency:** Commands that may be retried shall
    support duplicate detection where appropriate.
-   **NFR-005 --- Auditability:** Completed stock movements shall be
    immutable through normal application operations.
-   **NFR-006 --- Security:** Passwords shall be stored using a modern
    adaptive password hash; secrets shall not be committed.
-   **NFR-007 --- Maintainability:** Business logic shall be separated
    from web and persistence concerns.
-   **NFR-008 --- Testability:** Critical business rules shall have
    automated tests.
-   **NFR-009 --- Observability:** Application failures and important
    operational events shall be logged without exposing credentials or
    sensitive data.
-   **NFR-010 --- Portability:** The application and database shall be
    runnable in a documented local environment.

Numeric performance and availability targets will be added after
workload assumptions are agreed.

## 7. MVP acceptance criteria

The MVP is acceptable when:

1.  An authorized user can create and retrieve products.
2.  A confirmed goods receipt increases stock exactly once.
3.  A stock issue cannot make on-hand stock negative.
4.  A reservation cannot exceed available stock.
5.  Two concurrent requests cannot reserve the same available units.
6.  Repeating an idempotent command does not duplicate its stock effect.
7.  A dispatched fulfilment decreases on-hand stock and creates a
    movement in one transaction.
8.  Movement history can explain the current physical stock balance.
9.  Unauthorized users cannot execute restricted inventory operations.
10. Automated tests cover normal, invalid, duplicate, and concurrent
    operation paths.

## 8. Assumptions requiring validation

-   Whether products can be fractional quantities depends on unit of
    measure.
-   Whether stock is lot-, batch-, or serial-number tracked is not
    included in the MVP.
-   Whether negative adjustments require approval will be finalized in
    the permission matrix.
-   Whether reservations expire automatically and how expiry is
    scheduled will be finalized before reservation implementation.
-   Currency and tax handling are not part of inventory valuation or
    accounting in the MVP.
