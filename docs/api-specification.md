# StockFlow API Specification

**Status:** Proposed API contract outline\
**Base path:** `/api/v1`

This document describes intended REST resources. Exact request/response
DTOs, status codes, validation messages, and pagination conventions will
be finalized alongside implementation.

## 1. API conventions

-   JSON request and response bodies.
-   UUID resource identifiers.
-   ISO-8601 timestamps with timezone.
-   Decimal quantities represented as JSON numbers with documented
    precision, or strings if exact decimal serialization is required by
    the client contract.
-   Consistent error response format.
-   Pagination for collection endpoints.
-   Authentication required except for explicitly public endpoints.

## 2. Catalogue

  Method   Endpoint                  Purpose
  -------- ------------------------- ----------------------
  POST     `/products`               Create product
  GET      `/products`               Search/list products
  GET      `/products/{productId}`   Retrieve product
  PATCH    `/products/{productId}`   Update product
  POST     `/categories`             Create category
  GET      `/categories`             List categories

SKU uniqueness must be enforced by PostgreSQL and translated into a
useful API conflict response.

## 3. Inventory

  ---------------------------------------------------------------------------------------------------
  Method                  Endpoint                                            Purpose
  ----------------------- --------------------------------------------------- -----------------------
  GET                     `/inventory`                                        Query stock balances

  GET                     `/inventory/products/{productId}`                   Retrieve product stock
                                                                              position

  POST                    `/inventory/receipts`                               Confirm a goods receipt
                                                                              through the procurement
                                                                              workflow

  POST                    `/inventory/issues`                                 Record an authorized
                                                                              stock issue

  POST                    `/inventory/adjustments`                            Record a stock
                                                                              adjustment

  GET                     `/inventory/movements`                              Search movement history

  POST                    `/inventory/reservations`                           Create a reservation

  POST                    `/inventory/reservations/{reservationId}/release`   Release reservation
  ---------------------------------------------------------------------------------------------------

Prefer domain-specific commands such as confirming a goods receipt over
a generic endpoint that directly sets an inventory quantity.

## 4. Procurement

  ---------------------------------------------------------------------------------------------
  Method                  Endpoint                                      Purpose
  ----------------------- --------------------------------------------- -----------------------
  POST                    `/suppliers`                                  Create supplier

  GET                     `/suppliers`                                  List suppliers

  POST                    `/purchase-orders`                            Create purchase order

  GET                     `/purchase-orders/{purchaseOrderId}`          Retrieve purchase order

  POST                    `/purchase-orders/{purchaseOrderId}/submit`   Submit purchase order

  POST                    `/goods-receipts`                             Record a receipt

  POST                    `/goods-receipts/{receiptId}/confirm`         Confirm receipt and
                                                                        increase stock
  ---------------------------------------------------------------------------------------------

## 5. Sales

  --------------------------------------------------------------------------------------------
  Method                  Endpoint                                     Purpose
  ----------------------- -------------------------------------------- -----------------------
  POST                    `/customers`                                 Create customer

  POST                    `/sales-orders`                              Create sales order

  GET                     `/sales-orders/{salesOrderId}`               Retrieve order

  POST                    `/sales-orders/{salesOrderId}/confirm`       Confirm order and
                                                                       initiate reservation

  POST                    `/sales-orders/{salesOrderId}/fulfilments`   Create fulfilment

  POST                    `/fulfilments/{fulfilmentId}/dispatch`       Dispatch fulfilment
  --------------------------------------------------------------------------------------------

The MVP has one operational warehouse, so there is no cross-warehouse
allocation endpoint.

## 6. Idempotency

Commands that can be retried after timeouts or network failures should
accept an `Idempotency-Key` header. The server must persist enough
information to recognize a replay and return a consistent result without
repeating the stock effect.

## 7. Error model

Use a consistent error representation, for example:

``` json
{
  "type": "https://example.invalid/problems/insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "The requested quantity is not available.",
  "code": "INSUFFICIENT_STOCK",
  "traceId": "server-generated-correlation-id"
}
```

The example host is illustrative and must be replaced with the project's
actual problem-type URI if one is published.

Expected categories include validation errors, not found, conflict,
unauthorized, forbidden, and unexpected server errors. Do not expose
SQL, stack traces, secrets, or internal implementation details.
