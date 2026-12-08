# StockFlow Domain Model

**Status:** Baseline domain model\
**Scope:** Single-warehouse MVP

## 1. Core concepts

### Product

A sellable or storable item identified by a unique SKU.

Proposed attributes: `id`, `sku`, `name`, `description`, `category`,
`unitOfMeasure`, `costPrice`, `sellingPrice`, `active`.

Product images, barcodes, and QR codes are deferred.

### Category

Groups products for browsing and reporting.

### UnitOfMeasure

Defines how quantity is represented, such as `EACH`, `KG`, `L`, or `M`.

Quantity precision and allowed units must be validated consistently.

### Warehouse

Represents a physical warehouse. The MVP has one operational warehouse,
but inventory balances reference a warehouse so additional warehouses
can be supported later.

### InventoryBalance

Represents the current stock position of one product at one warehouse.

Key fields:

-   `productId`
-   `warehouseId`
-   `quantityOnHand`
-   `quantityReserved`
-   `version`

Derived quantity:

`available = quantityOnHand - quantityReserved`

There must be at most one balance for each product/warehouse pair.

### StockMovement

An immutable record of a physical quantity change, such as receipt,
issue, or adjustment.

A movement records the balance before and after the change, quantity
delta, movement type, business reference, actor, and timestamp.

### StockReservation

Represents quantity temporarily allocated to a sales order line. It
references the inventory balance from which stock is reserved.

Statuses: `ACTIVE`, `RELEASED`, `CONSUMED`, `EXPIRED`.

### Supplier and procurement concepts

-   `Supplier`: vendor supplying products.
-   `PurchaseOrder`: purchasing request/document.
-   `PurchaseOrderLine`: product and ordered quantity.
-   `GoodsReceipt`: a confirmed or pending delivery against a purchase
    order.
-   `GoodsReceiptLine`: quantity received against a purchase order line.

A purchase order may be received in multiple deliveries.

### Customer and sales concepts

-   `Customer`: buyer.
-   `SalesOrder`: customer order header.
-   `SalesOrderLine`: product and ordered quantity.
-   `Fulfilment`: dispatch operation from the operational warehouse.
-   `FulfilmentLine`: quantity dispatched for a sales order line.

A sales order may be fulfilled partially.

## 2. Relationships

``` mermaid
erDiagram
    CATEGORY ||--o{ PRODUCT : classifies
    UNIT_OF_MEASURE ||--o{ PRODUCT : measures
    PRODUCT ||--o{ INVENTORY_BALANCE : tracked_as
    WAREHOUSE ||--o{ INVENTORY_BALANCE : stores
    INVENTORY_BALANCE ||--o{ STOCK_MOVEMENT : records
    INVENTORY_BALANCE ||--o{ STOCK_RESERVATION : reserves

    SUPPLIER ||--o{ PURCHASE_ORDER : receives
    PURCHASE_ORDER ||--|{ PURCHASE_ORDER_LINE : contains
    PURCHASE_ORDER ||--o{ GOODS_RECEIPT : received_through
    GOODS_RECEIPT ||--|{ GOODS_RECEIPT_LINE : contains
    PURCHASE_ORDER_LINE ||--o{ GOODS_RECEIPT_LINE : received_against

    CUSTOMER ||--o{ SALES_ORDER : places
    SALES_ORDER ||--|{ SALES_ORDER_LINE : contains
    SALES_ORDER_LINE ||--o{ STOCK_RESERVATION : allocated_by
    SALES_ORDER ||--o{ FULFILMENT : fulfilled_through
    FULFILMENT ||--|{ FULFILMENT_LINE : contains
    SALES_ORDER_LINE ||--o{ FULFILMENT_LINE : fulfilled_against
```

## 3. Important distinctions

### Balance versus movement

`InventoryBalance` is the current state. `StockMovement` is the history
of physical stock changes. Both are needed: the balance supports
efficient operational queries; the movement ledger supports audit and
reconciliation.

### Reservation versus issue

Reserving stock does not remove it from physical on-hand quantity. It
reduces available quantity. Physical on-hand decreases only when goods
are dispatched or otherwise issued.

### Purchase order versus goods receipt

A purchase order records what the business ordered. A goods receipt
records what physically arrived. Only confirmation of a goods receipt
changes on-hand stock.

### Sales order versus fulfilment

A sales order records demand. A fulfilment records what was physically
dispatched. Creating an order must not automatically reduce physical
stock.

## 4. MVP versus future concepts

MVP includes one warehouse, balances, movements, reservations,
procurement, sales, and fulfilment.

Future multi-warehouse concepts include stock transfers, cross-warehouse
allocation, and in-transit stock. They should not be implemented as fake
warehouses or implied by MVP workflows.
