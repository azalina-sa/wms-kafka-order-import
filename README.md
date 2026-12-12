# Order Import via Apache Kafka (ERP -> WMS)

**Domain:** Retail & Logistics, Warehouse Management System (WMS), Event-Driven Architecture

## 📌 Project Overview
This repository contains system analysis artifacts for an asynchronous integration between an External ERP/OMS and a Core WMS. The solution replaces legacy batch file exchanges with real-time event streaming via **Apache Kafka**, ensuring message idempotency, strict data validation, and fault-tolerant error handling.

## 📂 Repository Artifacts
1. **System Sequence Diagram (UML):** [`UML-Sequence-Diagram.png`](./UML-Sequence-Diagram.png) — End-to-end message consumption, schema validation, idempotency check, and transactional DB persistence.
2. **Database Entity-Relationship Diagram (ERD):** [`ER-Diagram.png`](./ER-Diagram.png) — Relational schema (`IMPORT_AUDIT`, `ORDERS`, `ORDER_ITEMS`) with PK, FK, and composite unique constraints.
3. **Kafka Message Example:** [`sample-order-event.json`](./sample-order-event.json) — JSON payload published to the `wms.orders.inbound.v1` topic.
4. **Functional Specification (PRD):** [`PRD-kafka-order-import.md`](./PRD-kafka-order-import.md) — User Story, Acceptance Criteria, Field Mapping table, Edge Cases, and NFRs.

## 🔄 System Sequence Diagram
![Order Import Sequence Diagram](./UML-Sequence-Diagram.png)

### Processing Flow:
1. **Consume:** `Order Import Service` reads events from the `wms.orders.inbound.v1` Kafka topic.
2. **Schema Validation:** Validates incoming JSON structure. Malformed payloads are routed immediately to `wms.orders.dlq.v1` (Dead Letter Queue).
3. **Idempotency Check:** Queries `IMPORT_AUDIT` by `event_id` to skip duplicate messages caused by network retries.
4. **Data Enrichment & Parsing:** Maps external fields to the internal WMS domain model (fetching supplementary item attributes from external master data when required).
5. **Transactional Persistence:** Inserts records into `IMPORT_AUDIT`, `ORDERS`, and `ORDER_ITEMS` within a single atomic database transaction before committing the Kafka offset.

## 🗄 Database Schema (ERD)
![Database ERD](./ER-Diagram.png)

## 📨 Kafka Contract Specification
* **Topic Name:** `wms.orders.inbound.v1`
* **Partition Key:** `warehouse_id` (guarantees sequential processing per warehouse)
* **Delivery Guarantee:** At-least-once (handled via consumer-side idempotency)

### Sample Payload
Full JSON payload example is available in [`sample-order-event.json`](./sample-order-event.json)
```json
{
  "event_id": "550e8400-e29b-41d4-a716-446655440000",
  "event_timestamp": "2026-10-15T10:30:00Z",
  "order": {
    "external_order_id": "ORD-987654",
    "warehouse_id": "WAW-01",
    "priority": "EXPRESS",
    "items": [
      {
        "sku": "ITEM-1002",
        "quantity": 5,
        "uom": "PCS"
      }
    ]
  }
}
```

## 🛠 Key Architectural & Analytical Decisions
* **Self-Contained Event vs. Split Topics:** Designed the contract as a single aggregated JSON payload (Header + Items) rather than separate topics to eliminate out-of-order delivery issues and avoid staging incomplete orders in WMS.
* **Inbox Pattern (`IMPORT_AUDIT`):** Separated technical message deduplication (`event_id`) from business tables (`ORDERS`) to guarantee atomic transactions and simplify incident troubleshooting.
