# Core Entities

Source: CLAUDE.md §4, §11, §12, §13, §17. Companion to `domain-model.md`.

> **Consistency update:** This document has been revised to align with `docs/domain/bounded-contexts.md`'s corrected ownership split. Lot/Batch and Serial *instance* entities (previously listed under Master Data) have moved to §4 (Inventory Entities), since Master Data owns only Product-level tracking configuration, not physical instances. LPN/HU (previously listed under Inbound) has moved to §4 as well, since Inbound only *requests* LPN/HU creation via Inventory's command API — Inventory owns the instance.

## 1. Purpose

This document defines the attribute-level shape of the most critical entities as a conceptual reference — not a database schema (see `docs/data/data-architecture.md`) and not an API contract (see `docs/api/api-principles.md`). Fields marked "assumption" are not stated in CLAUDE.md and require confirmation. Ownership assignments here follow `docs/domain/bounded-contexts.md`, which is authoritative.

## 2. Master Data Entities

### Tenant (3PL Organization)
- id, name, status
- platform-level configuration reference

### Customer
- id, tenant_id, name, status
- billing contact, portal access configuration
- customer-specific rule/config references (per CLAUDE.md §6 — configuration, not code)

### Warehouse
- id, tenant_id, (customer_id — *assumption, see domain-model.md open question*)
- address, timezone, operating hours
- supported temperature zones (reference to Cold Chain zone config)

### Zone
- id, warehouse_id, type (e.g., ambient/chilled/frozen — *assumption of exact taxonomy, configurable per CLAUDE.md §13*)

### Location
- id, zone_id, code, type (pick-face/reserve/staging/dock/quarantine — assumption of taxonomy), capacity constraints

### Dock / Door
- id, warehouse_id, code, type (inbound/outbound/both)

### Equipment
- id, warehouse_id, type, status (assumption: forklifts, RF devices, automation equipment references)

### Product
- id, customer_id, tenant_id, SKU, description
- lot-trackable (bool), serial-trackable (bool), shelf-life days, temperature class, hazmat flag (assumption of exact attribute set)
- base UOM

### UOM / Packaging
- product_id, uom_code, conversion factor to base UOM, packaging level (each/inner/case/pallet)

**Note (revised):** Lot/Batch and Serial *instance* entities are not Master Data — they are owned by Inventory and are defined in §4. Master Data's role with respect to lots/serials is limited to the `lot-trackable`/`serial-trackable`/`shelf-life days` configuration flags on Product above.

## 3. Inbound Entities

### Purchase Order
- id, customer_id, supplier_id, status, expected_date
- lines: product_id, expected_qty, uom

### ASN (Advance Shipment Notice)
- id, po_id (optional — ASN may be ad hoc), customer_id, carrier, expected_arrival
- lines: product_id, lot_ref (optional), expected_qty

### Appointment
- id, warehouse_id, type (inbound/outbound), scheduled_window, status
- references ASN or Shipment

### GRN (Goods Receipt Note)
- id, asn_id, warehouse_id, received_by, received_at, status
- lines: product_id, lot_ref (as declared on the ASN/received document — resolved to an Inventory-owned Lot instance via `Inventory.RecordReceipt`), received_qty, uom, quality_status

**Note (revised):** LPN/HU is not an Inbound entity — Inbound's GRN completion only *requests* LPN/HU creation, by calling `Inventory.RecordReceipt`. The LPN/HU instance is owned by Inventory and is defined in §4.

## 4. Inventory Entities

**Ownership and mutation path (revised, see `docs/domain/bounded-contexts.md` §5, §6):** Every entity in this section is created and mutated exclusively through Inventory's own command/application API (`RecordReceipt`, `RecordPutaway`, `AllocateForOrderLine`, `ReleaseReservation`, `RecordPick`, `MoveInventory`, `ApplyQuarantine`, `ReleaseQuarantine`, `AdjustInventory`, `TransferInventory`, `RecordCycleCount`). No other bounded context writes to these entities directly or via a subscribed event.

### Inventory Balance (derived/materialized — never written directly)
- product_id, lot_id, serial_id (optional), location_id, lpn_id, customer_id, warehouse_id
- status (available/allocated/on-hold/quarantined)
- quantity, uom

### Inventory Transaction (immutable ledger — the single source of truth; authoritative, not a peer of Inventory Balance — see `docs/domain/domain-decisions.md` A10)
- id, type (receipt/putaway/pick/pack/ship/adjustment/transfer/count/hold/release/**split**/**merge** — split/merge are approved conceptual types, see `docs/domain/domain-decisions.md` A12; exact enum/linkage schema deferred)
- product_id, lot_id, serial_id, from_location_id, to_location_id, lpn_id
- quantity, uom
- source_document_type, source_document_id
- actor (user or system account), timestamp
- correlation_id, reason (required for adjustments/holds per CLAUDE.md §17)
- **reverses_transaction_id** (conceptual, nullable — approved per `docs/domain/domain-decisions.md` A11; links a correcting/reversing transaction to the transaction it corrects; no schema commitment yet beyond the concept)
- tenant_id, customer_id, warehouse_id (mandatory on every record — CLAUDE.md §5, §11)

### Lot / Batch (moved from Master Data — see §2 note; an Inventory-owned instance)
- id, product_id, supplier_lot_ref, manufacture_date, expiry_date, quality_status
- **tenant_id, customer_id, warehouse_id** (approved per `docs/domain/domain-decisions.md` A5 — set at creation from the receiving event's context, immutable thereafter; not previously present, corrected here)
- created via `Inventory.RecordReceipt`; the Product's `lot-trackable` configuration flag (Master Data) determines whether a Lot instance is required
- whether Lot and Batch are one concept or two distinct, linked concepts is a pending business decision — see `docs/domain/domain-decisions.md` B3 / `docs/adr/004-lot-batch-traceability.md`

### Serial (moved from Master Data — see §2 note; an Inventory-owned instance)
- id, lot_id (optional), product_id, serial_number, status
- **tenant_id, customer_id, warehouse_id** (approved per `docs/domain/domain-decisions.md` A5)
- created via `Inventory.RecordReceipt`; the Product's `serial-trackable` configuration flag (Master Data) determines whether Serial instances are required
- direct reference to the Serial's current LPN/HU (as opposed to deriving it from the Transaction ledger) is an open modeling question, not yet added — see `docs/domain/domain-decisions.md` Open Domain Questions

### LPN / HU (License Plate / Handling Unit) (moved from Inbound — see §3 note; an Inventory-owned instance; LPN and HU are one unified concept — see `docs/domain/domain-decisions.md` A1; Carton is an operational alias of this entity — see A3)
- id, warehouse_id, customer_id, status (created/putaway/staged/shipped/consumed)
- contents: product_id, lot_id, serial_ids (optional), qty — this single-content shape is the current model; whether multi-content (mixed-SKU/mixed-lot, via content lines) is required is a pending business decision, see `docs/domain/domain-decisions.md` B1/B2 and `docs/domain/container-model.md`
- current_location_id
- parent_lpn_id — **structural containment only** (i.e., "which Pallet contains this LPN/HU," per `docs/domain/domain-decisions.md` A2); this is distinct from, and must not be conflated with, a future genealogical split/merge source relationship (see `docs/adr/006-inventory-split-merge-genealogy.md`)
- created via `Inventory.RecordReceipt`, mutated via `Inventory.RecordPutaway`/`MoveInventory`/`RecordPick`/`TransferInventory`/(future) `SplitInventory`/`MergeInventory`

### Pallet (physical asset and Level-2 handling-unit aggregator — see `docs/domain/domain-decisions.md` A2)
- id, warehouse_id, customer_id, lpn_ids (contained LPN/HUs — Pallet is always the parent/aggregator; the reverse direction is not modeled), current_location_id, status
- same instance-ownership and command-mutation rules as LPN/HU

### Allocation / Reservation
- id, order_line_id (references Outbound's fulfillment intent — see `docs/domain/bounded-contexts.md` §11), product_id, lot_id (if lot-constrained), quantity, status, strategy_used (FIFO/FEFO/LIFO/custom)
- **tenant_id, customer_id, warehouse_id** (approved per `docs/domain/domain-decisions.md` A5 — customer_id must match the Customer of the Product/Lot being allocated; a mismatch is an invariant violation)
- created via `Inventory.AllocateForOrderLine`; Outbound supplies the order_line_id and strategy context, Inventory decides and owns the resulting record
- whether this single combined stage is sufficient, or a separate earlier soft-Reservation stage is required, is a pending business decision — see `docs/domain/domain-decisions.md` B4 / `docs/adr/005-reservation-vs-allocation.md`

### Hold / Quarantine
- id, scope (lot/lpn/location/inventory_balance), reason, created_by, released_by, released_at
- **tenant_id, customer_id (nullable — see note), warehouse_id** (approved per `docs/domain/domain-decisions.md` A5; customer_id may be absent only for a Location-scoped Hold not yet tied to specific inventory, e.g., a preemptive Location-level Hold ahead of a full Cold Chain Impact Analysis)
- created via `Inventory.ApplyQuarantine` (callable by Inventory Controller users directly, or by Cold Chain on excursion detection), released via `Inventory.ReleaseQuarantine`

## 5. Outbound Entities

### Sales Order / Customer Order
- id, customer_id, source (ERP/EDI/portal/manual), status, requested_ship_date
- lines: product_id, quantity, uom

### Wave
- id, warehouse_id, strategy, status, released_at
- order_line_ids

### Pick Task
- id, wave_id, location_id, lpn_id, product_id, quantity, assigned_to (user or automation device), status

### Shipment / Manifest
- id, warehouse_id, carrier, dispatched_at
- order_ids, lpn_ids/carton_ids
- manifest_document_ref

## 6. Cold Chain Entities

**Ownership split (revised, see `docs/domain/bounded-contexts.md` §10):** Temperature Zone *configuration* (which Zones exist, their type) is a Master Data (Zone) attribute, not listed separately here. Sensor device identity is a thin Cold Chain registration record, distinct from telemetry. Telemetry normalization (vendor protocol handling — MQTT/HTTP/Modbus/OPC-UA/proprietary) happens entirely in the Integration/Automation adapter layer and produces the normalized Temperature Reading shape below; no vendor-specific fields appear in the Cold Chain domain model.

### Sensor Device (Cold Chain-owned registration, not telemetry)
- id, warehouse_id, zone_id/location_id, status (active/inactive), installed_at
- explicitly excludes vendor/protocol/firmware fields — those remain in the Integration/Automation adapter's own device-management data, if any

### Temperature Range
- zone_id, product_class (optional), min_temp, max_temp, warning_threshold, critical_threshold, duration_threshold_minutes

### Temperature Reading (normalized shape; produced by Integration/Automation adapter, consumed by Cold Chain)
- sensor_id, location_id/zone_id, value, unit, recorded_at (time-series)

### Excursion
- id, sensor_id, zone_id, started_at, ended_at, severity, status
- affected_entities: warehouse_id, zone_id, location_ids, lpn_ids, product_ids, lot_ids (CLAUDE.md §13, verbatim list)
- when disposition requires it, Cold Chain calls `Inventory.ApplyQuarantine` (command) against the affected entities — Cold Chain never mutates Inventory Balance/Hold records directly

## 7. 3PL / Billing Entities

### Contract / Rate Card
- id, customer_id, effective_dates, billing_rules (per event type)

### Billable Event
- id, customer_id, warehouse_id, event_type, source_transaction_ref, quantity/duration, rate_applied, timestamp

### Invoice
- id, customer_id, period, lines (billable event aggregates), status

## 8. Audit Entity (cross-cutting, CLAUDE.md §17)

### Audit Record
- who (actor/user/system account), what (action/entity), when (timestamp)
- tenant_id, warehouse_id
- previous_value, new_value
- source, correlation_id, reason

Applies to: inventory adjustments, receiving changes, allocation, picking, shipment changes, master data changes, billing changes, configuration changes, user/role changes, integration activity (CLAUDE.md §17, verbatim).

**Principle:** Audit records must not be casually deletable — this is a data-architecture and access-control constraint, addressed in `docs/data/data-architecture.md` and `docs/architecture/security-architecture.md`.

## 9. Field-Level Notes and Assumptions

- Every entity above is implicitly scoped by `tenant_id`, and where applicable `customer_id` and `warehouse_id` — mandatory, not optional, per CLAUDE.md §5.
- Exact field lists, data types, and constraints are **not** specified in CLAUDE.md and are marked as assumptions throughout this document. They are intended as a starting reference for schema design, not a final specification.
- Status/state taxonomies (e.g., LPN status, Quality status, Order status) are assumptions and require confirmation with business stakeholders before implementation.

## 10. Unresolved Decisions

**See `docs/domain/domain-decisions.md` for the authoritative, actively-maintained register of domain decisions.** The items below are retained for local context.

- Final attribute lists and validation rules per entity (requires business/product input).
- Status/state machine definitions for each lifecycle entity (GRN, LPN, Order, Wave, Pick Task, Shipment, Excursion) — referenced conceptually here, formal state machines not yet defined.
- Whether Equipment (forklifts, RF devices) is modeled in Master Data or purely in an operational/automation context.
- Whether Cold Chain's Sensor Device registration (§6) should instead live in Master Data's Equipment entity — carried over from `docs/domain/bounded-contexts.md` §12, unresolved.
- Exact command-level idempotency-key shape for Inventory's command API (§4) — required in principle per `docs/domain/bounded-contexts.md` §5, not yet specified at the field level.
