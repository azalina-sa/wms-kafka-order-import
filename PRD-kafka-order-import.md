# Functional Specification: Inbound Order Import via Kafka

## 1. User Story
**As a** Warehouse Operations Manager,  
**I want** customer orders created in the ERP system to be automatically imported into the WMS in real time,  
**So that** warehouse staff can start picking items immediately without manual data entry or batch delays.

---

## 2. Acceptance Criteria
1. **Valid Order Ingestion:** When a valid JSON event is published to `wms.orders.inbound.v1`, the system parses the payload and creates records in `ORDERS` and `ORDER_ITEMS` within a single database transaction.
2. **Duplicate Prevention:** If an order with the same `external_order_id` already exists in `ORDERS`, the system skips creation, logs a warning, and acknowledges the message without throwing an error.
3. **Invalid Data Isolation:** If required fields are missing or invalid (e.g., `quantity <= 0`), the message is rejected and sent to the Dead Letter Queue (`wms.orders.dlq.v1`) for manual review.

---

## 3. Data Mapping & Validation Rules

| JSON Field | Target DB Table.Column | Mandatory | Validation & Transformation Rules |
| :--- | :--- | :---: | :--- |
| `order.external_order_id` | `ORDERS.external_order_id` | Yes | Unique string (max 50 chars). Used for duplicate check. |
| `order.warehouse_id` | `ORDERS.warehouse_id` | Yes | String (max 20 chars). Must match an active warehouse code. |
| `order.priority` | `ORDERS.priority` | Yes | Allowed values: `STANDARD`, `EXPRESS`. Defaults to `STANDARD`. |
| `order.items[].sku` | `ORDER_ITEMS.sku` | Yes | String (max 32 chars). Must exist in the WMS product catalog. |
| `order.items[].quantity` | `ORDER_ITEMS.quantity` | Yes | Integer. Must be greater than `0`. |
| `order.items[].uom` | `ORDER_ITEMS.uom` | Yes | Allowed values: `PCS`, `BOX`, `KG`. |

---

## 4. Edge Cases & Error Handling
* **Duplicate Order (`external_order_id` already exists):** Ignore the duplicate payload, commit the Kafka offset, and log an informational event (`Duplicate order skipped`).
* **Unknown SKU (`sku` not found in WMS catalog):** Do not save a partial order. Route the full raw message with the error reason (`ERR_UNKNOWN_SKU`) to `wms.orders.dlq.v1`.
* **Database Temporarily Unavailable:** Retry the database transaction up to 3 times with a 5-second interval before pausing message consumption.

---

## 5. Non-Functional Requirements (NFR)
* **Processing Time:** End-to-end order import latency must not exceed **2 seconds** under normal load.
* **Throughput:** The service must handle peak loads of up to **100 orders per minute**.
* **Data Integrity:** Order header (`ORDERS`) and line items (`ORDER_ITEMS`) must be saved atomically (all or nothing).
