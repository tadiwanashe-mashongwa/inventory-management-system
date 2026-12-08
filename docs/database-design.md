# StockFlow Database Design

**Database:** PostgreSQL\
**Migration tool:** Flyway\
**Status:** Logical schema baseline; final DDL is to be validated during
implementation.

## 1. Conventions

-   Primary keys: UUID.
-   Timestamps: `TIMESTAMPTZ`.
-   Monetary values: `NUMERIC(19,4)` with an explicit currency code
    where amounts are stored.
-   Quantities: `NUMERIC(19,4)` to support fractional units.
-   Foreign keys use restrictive deletion for records referenced by
    business history.
-   Database changes are delivered through versioned Flyway migrations.

## 2. Catalogue tables

### `categories`

  Column        Type           Constraints
  ------------- -------------- ------------------
  id            UUID           PK
  name          VARCHAR(100)   NOT NULL, UNIQUE
  description   TEXT           NULL
  active        BOOLEAN        NOT NULL
  created_at    TIMESTAMPTZ    NOT NULL

### `units_of_measure`

  Column   Type          Constraints
  -------- ------------- ------------------
  id       UUID          PK
  code     VARCHAR(20)   NOT NULL, UNIQUE
  name     VARCHAR(50)   NOT NULL

### `products`

  Column               Type            Constraints
  -------------------- --------------- -----------------------
  id                   UUID            PK
  sku                  VARCHAR(50)     NOT NULL, UNIQUE
  name                 VARCHAR(150)    NOT NULL
  description          TEXT            NULL
  category_id          UUID            FK
  unit_of_measure_id   UUID            FK
  cost_price           NUMERIC(19,4)   NOT NULL, CHECK \>= 0
  selling_price        NUMERIC(19,4)   NOT NULL, CHECK \>= 0
  active               BOOLEAN         NOT NULL
  created_at           TIMESTAMPTZ     NOT NULL
  updated_at           TIMESTAMPTZ     NOT NULL

## 3. Warehouse table

### `warehouses`

  Column       Type           Constraints
  ------------ -------------- ------------------
  id           UUID           PK
  code         VARCHAR(30)    NOT NULL, UNIQUE
  name         VARCHAR(120)   NOT NULL
  address      TEXT           NULL
  city         VARCHAR(100)   NULL
  active       BOOLEAN        NOT NULL
  created_at   TIMESTAMPTZ    NOT NULL

The MVP should have one configured operational warehouse. The
application should validate this configuration; a generic database
constraint is not sufficient to enforce all business meaning of "one
operational warehouse."

## 4. Inventory tables

### `inventory_balances`

  Column              Type            Constraints
  ------------------- --------------- -----------------------
  id                  UUID            PK
  product_id          UUID            FK, NOT NULL
  warehouse_id        UUID            FK, NOT NULL
  quantity_on_hand    NUMERIC(19,4)   NOT NULL, CHECK \>= 0
  quantity_reserved   NUMERIC(19,4)   NOT NULL, CHECK \>= 0
  version             BIGINT          NOT NULL, DEFAULT 0
  created_at          TIMESTAMPTZ     NOT NULL
  updated_at          TIMESTAMPTZ     NOT NULL

Constraints:

-   `UNIQUE (product_id, warehouse_id)`
-   `quantity_on_hand >= 0`
-   `quantity_reserved >= 0`
-   `quantity_reserved <= quantity_on_hand`

### `stock_movements`

  Column                 Type            Constraints
  ---------------------- --------------- --------------------
  id                     UUID            PK
  inventory_balance_id   UUID            FK, NOT NULL
  movement_type          VARCHAR(30)     NOT NULL
  quantity_delta         NUMERIC(19,4)   NOT NULL, non-zero
  balance_before         NUMERIC(19,4)   NOT NULL
  balance_after          NUMERIC(19,4)   NOT NULL
  reference_type         VARCHAR(30)     NOT NULL
  reference_id           UUID            NOT NULL
  idempotency_key        VARCHAR(100)    UNIQUE, nullable
  performed_by           UUID            FK to users
  created_at             TIMESTAMPTZ     NOT NULL

Check: `balance_after = balance_before + quantity_delta`.

The `(reference_type, reference_id)` pair is a polymorphic business
reference and cannot be enforced with a normal foreign key. Application
validation is required. An alternative is to use nullable typed foreign
keys or separate movement source tables if stronger referential
integrity is required.

Movement records are append-only through the application. Corrections
use compensating movements.

### `stock_reservations`

  Column                 Type            Constraints
  ---------------------- --------------- ----------------------
  id                     UUID            PK
  sales_order_line_id    UUID            FK, NOT NULL
  inventory_balance_id   UUID            FK, NOT NULL
  quantity               NUMERIC(19,4)   NOT NULL, CHECK \> 0
  status                 VARCHAR(20)     NOT NULL
  created_at             TIMESTAMPTZ     NOT NULL
  expires_at             TIMESTAMPTZ     NULL
  updated_at             TIMESTAMPTZ     NOT NULL
  allocated_by           UUID            FK to users

The active reservation total must agree with
`inventory_balances.quantity_reserved`. This cross-row invariant is
maintained transactionally and verified through reconciliation tests; a
normal row-level CHECK constraint cannot enforce it.

## 5. Procurement tables

-   `suppliers`: supplier identity and contact information.
-   `purchase_orders`: order number, supplier, status, currency, dates,
    creator.
-   `purchase_order_lines`: purchase order, product, ordered quantity,
    unit cost.
-   `goods_receipts`: receipt number, purchase order, destination
    warehouse, status, receiver, receipt timestamp.
-   `goods_receipt_lines`: goods receipt, purchase order line, received
    quantity.

A purchase order can have multiple goods receipts. Each receipt line
identifies the purchase order line it satisfies. Cumulative confirmed
quantity must not exceed the ordered quantity unless an approved
over-receipt policy exists.

## 6. Sales tables

-   `customers`: customer identity and contact information.
-   `sales_orders`: order number, customer, status, currency, date,
    creator.
-   `sales_order_lines`: order, product, ordered quantity, unit price.
-   `fulfilments`: sales order, warehouse, status, dispatch date,
    dispatcher.
-   `fulfilment_lines`: fulfilment, sales order line, dispatched
    quantity.

Cumulative fulfilled quantity must not exceed ordered quantity. This is
a transactional business rule, not a simple row-level CHECK constraint.

## 7. Identity tables

-   `users`
-   `roles`
-   `permissions`
-   `user_roles`
-   `role_permissions`

Use composite primary keys for join tables where appropriate. Password
hashes must never be exposed in API responses or logs.

## 8. Important indexes

Initial candidates:

``` sql
CREATE INDEX idx_inventory_balances_warehouse_product
    ON inventory_balances (warehouse_id, product_id);

CREATE INDEX idx_stock_movements_balance_created
    ON stock_movements (inventory_balance_id, created_at DESC);

CREATE INDEX idx_stock_reservations_active_balance
    ON stock_reservations (inventory_balance_id)
    WHERE status = 'ACTIVE';

CREATE INDEX idx_sales_orders_customer_created
    ON sales_orders (customer_id, created_at DESC);

CREATE INDEX idx_purchase_orders_supplier_created
    ON purchase_orders (supplier_id, created_at DESC);
```

Unique constraints on SKU, warehouse code, order numbers, receipt
numbers, and product/warehouse balance pairs create their own indexes.

Validate additional indexes using realistic queries and
`EXPLAIN ANALYZE`.

## 9. Migration strategy

-   Never edit a migration that has already been applied in a shared
    environment.
-   Add a new migration for schema changes.
-   Keep migrations small and reviewable.
-   Test migrations against PostgreSQL, not only an in-memory database.
-   Use explicit constraints and names.
