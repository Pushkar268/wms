# Domain Model

Source: CLAUDE.md §4, §11, §12, §13. Companion to `bounded-contexts.md` and `core-entities.md`.

> **Consistency update:** This document has been revised to align with the corrected inventory-integration model in `docs/domain/bounded-contexts.md` (§5–§11 of that document): Inventory is the sole authoritative owner of inventory state, reached only through synchronous commands/application APIs from other contexts; events are published only after a successful commit. References to "events" as the mechanism by which Inventory learns about and applies a mutation have been corrected below.

## 1. Purpose

This document describes the conceptual domain model: the major aggregates/entities per bounded context and how they relate. It does not define database schemas (see `docs/data/data-architecture.md`) or API contracts (see `docs/api/api-principles.md`). Ownership and integration-pattern statements here are subordinate to `docs/domain/bounded-contexts.md`, which is authoritative; this document elaborates the entity/relationship detail within that ownership model.

## 2. Tenancy Hierarchy (foundation for all models)

```
Platform
 └─ 3PL Organization
     └─ Customer
         └─ Warehouse
             └─ Zone
                 └─ Location
```

Every domain entity below is implicitly scoped by Tenant (3PL Organization) and, where applicable, Customer and Warehouse. See `docs/architecture/multi-tenancy.md` for enforcement details. This hierarchy is stated directly in CLAUDE.md §5 and is treated as authoritative, not an assumption.

**Assumption:** A Warehouse belongs to exactly one 3PL Organization but may service multiple Customers within it (shared or dedicated warehouse model). CLAUDE.md does not state whether warehouses can be shared across customers or are dedicated per customer — this is marked as an open question in "Unresolved Decisions" below.

## 3. Master Data Model

```
Organization (Platform-level)
  └─ Tenant (3PL Organization)
       └─ Customer
            └─ Warehouse ──────┬── Zone ── Location
                                ├── Dock ── Door
                                └── Equipment

Product (owned by Customer, scoped to Tenant)
  ├─ UOM (unit of measure, with conversion rules)
  ├─ Packaging hierarchy (each/inner/case/pallet)
  └─ Inventory attributes (lot-trackable, serial-trackable, shelf-life days, temperature class, hazmat, etc.)

Supplier (owned by Customer or Tenant — see Unresolved Decisions)
```

**Ownership boundary (revised, see `docs/domain/bounded-contexts.md` §6):** Master Data's "Inventory attributes" above are Product-level *tracking configuration* (a rule about the Product: is it lot-trackable? serial-trackable? what's its shelf-life-days rule?) — not physical instances. Actual Lot/Batch/Serial/LPN/HU/Pallet instances are owned by Inventory and are modeled in §5 below, not here. Master Data is referenced by ID as the system of record by other contexts; other contexts may additionally hold their own read-only projections of Master Data attributes for performance/resilience/reporting/integration purposes, but Master Data itself remains the sole authoritative owner — see `docs/domain/bounded-contexts.md` §7 for the rules governing those projections.

Relationships:
- `Warehouse (1) —— (N) Zone —— (N) Location`
- `Warehouse (1) —— (N) Dock —— (N) Door`
- `Product (1) —— (N) UOM conversion`
- `Product (1) —— (N) Packaging level`
- `Customer (1) —— (N) Product` (a product belongs to a customer, since customers own the goods being warehoused in a 3PL model)

## 4. Inbound Model

```
Purchase Order (Customer-owned, from ERP or manual)
  └─ PO Line (Product, expected qty, UOM)

ASN (Advance Shipment Notice; references PO, may be partial)
  └─ ASN Line

Appointment (Yard-owned — see `docs/domain/domain-decisions.md` A6; Inbound references it, does not own it) references ASN
  Vehicle Arrival and Dock Assignment are Yard-owned events referenced by Inbound, not Inbound entities — see §7 (Yard Model) for their correct ownership and ordering

Receiving Session (references Appointment/ASN)
  ├─ Pre-tally (physical count before formal receipt)
  ├─ Quality Inspection (per lot/product, pass/fail/hold outcome)
  └─ GRN (Goods Receipt Note; the formal receipt record)
       └─ LPN/HU creation request → Inventory.RecordReceipt (command)
            └─ Putaway request → Inventory.RecordPutaway (command)
```

**Ownership note (revised):** Inbound owns the PO/ASN/Appointment/Receiving Session/GRN workflow and the *request* to create an LPN/HU and put it away. The LPN/HU instance itself, and the Location assignment it results in, are created and owned by Inventory (see `docs/domain/bounded-contexts.md` §5, §6) — Inbound's GRN completion calls Inventory's `RecordReceipt` and `RecordPutaway` commands synchronously; it does not create the LPN/HU or mutate any Location/Inventory Balance state directly.

Relationships:
- `PO (1) —— (N) ASN` (an ASN may fulfill one or more PO lines; partial shipments supported)
- `ASN (1) —— (N) Receiving Session line`
- `GRN (1) —— (N) LPN/HU` (LPN/HU instances are Inventory-owned; the GRN references them by ID)
- `LPN/HU (1) —— (1) Putaway Task —— (1) Location` (at a point in time; Location assignment is committed by Inventory's `RecordPutaway` command)

**Assumption:** A GRN can close against multiple ASNs/POs and can be partial (multiple GRNs per ASN for split receipts). Not explicitly stated in CLAUDE.md; marked as an assumption pending confirmation of receiving business rules.

## 5. Inventory Model

```
Inventory Balance (Product + Lot/Batch + Serial [opt] + Location + LPN/HU + Customer + Warehouse + Status)
  ↑ maintained exclusively by ↓
Inventory Transaction (immutable, append-only ledger entry)
  - type: receipt | putaway | pick | pack | ship | adjustment | transfer | count | hold | release | split | merge (split/merge are approved conceptual operation types — see `docs/domain/domain-decisions.md` A12 and `docs/adr/006-inventory-split-merge-genealogy.md`; exact schema representation deferred)
  - references: source document, LPN/HU, Lot, Location(s), quantity, UOM, actor, timestamp, correlation ID, reason
  - conceptually supports a `reverses_transaction_id`-style relationship to a prior transaction it corrects/reverses (approved conceptually — see `docs/domain/domain-decisions.md` A11; no schema committed yet)

LPN/HU (License Plate / Handling Unit) — unified concept, LPN and HU are not modeled separately (see `docs/domain/domain-decisions.md` A1)
  Contained by: Pallet → contains → LPN/HU (Pallet is the parent/aggregator; the reverse direction is not modeled — see `docs/domain/domain-decisions.md` A2)
  Content shape: single Product/Lot/Quantity per LPN/HU is the current model; whether multi-content (mixed-SKU/mixed-lot) LPN/HUs are required is an open business decision — see `docs/domain/domain-decisions.md` B1/B2 and `docs/domain/container-model.md`
  Carton is treated as an operational alias/type of LPN/HU, not a separate entity (see `docs/domain/domain-decisions.md` A3)

Pallet (physical asset and Level-2 handling-unit aggregator; contains LPN/HU instances — see `docs/domain/domain-decisions.md` A2)

Lot/Batch (Product + Supplier lot ref + manufacture/expiry date + quality status; tenant_id/customer_id/warehouse_id fields per `docs/domain/domain-decisions.md` A5)
  └─ Serial (optional, per-unit, for serialized products; tenant_id/customer_id/warehouse_id fields per `docs/domain/domain-decisions.md` A5)

Allocation / Reservation (references Outbound demand; soft-commits Inventory Balance without moving stock)

Hold / Quarantine (references Inventory Balance or Lot; blocks allocation/movement until released)

Cycle Count (scheduled or ad hoc; produces variance → triggers Inventory Adjustment)

Stock Transfer (Location→Location or Warehouse→Warehouse movement)

Replenishment (Reserve/bulk Location → Pick-face Location movement, triggered by pick-face minimum thresholds)
```

**Core invariant (CLAUDE.md §11):** Inventory Balance is a derived/materialized view; it must never be mutated directly — only through an Inventory Transaction that is atomic, auditable, traceable, and concurrency-safe. Inventory Transaction is the authoritative ledger and Inventory Balance is not its peer — Balance is strictly downstream and derived. **This does not, by itself, establish Inventory Transaction as the DDD aggregate root for Inventory mutation** — the actual consistency/concurrency boundary is a separate, deliberately deferred decision; see `docs/domain/domain-decisions.md` A10 and `docs/adr/002-inventory-consistency-boundary.md`.

**Integration invariant (revised, see `docs/domain/bounded-contexts.md` §5):** Every entity in this section — Inventory Balance, Inventory Transaction, LPN/HU, Lot/Batch and Serial *instances*, Allocation/Reservation, Hold/Quarantine — is created and mutated exclusively through Inventory's own command/application API (`RecordReceipt`, `RecordPutaway`, `AllocateForOrderLine`, `ReleaseReservation`, `RecordPick`, `MoveInventory`, `ApplyQuarantine`, `ReleaseQuarantine`, `AdjustInventory`, `TransferInventory`, `RecordCycleCount`). Other contexts (Inbound, Outbound, Yard, Cold Chain, Automation) call these commands synchronously; they never write to this model directly, and Inventory never learns of a required mutation via a subscribed event. Inventory publishes a domain/integration event only *after* the corresponding command has committed successfully.

Traceability chain (CLAUDE.md §11, verbatim):
```
Product → Lot/Batch → Serial (where applicable) → LPN/HU → Pallet → Location → Warehouse → Customer/Tenant
```

Allocation strategy (CLAUDE.md §12): configurable per Product/Customer/Warehouse — FIFO, FEFO, LIFO (explicit only), with lot restrictions, expiry rules, shelf-life requirements, quality status, and quarantine status all considered as allocation constraints, not just FIFO/FEFO ordering.

## 6. Outbound Model

```
Sales Order / Customer Order (from ERP, EDI, or portal)
  └─ Order Line (Product, qty, UOM, requested ship date)

Wave (grouping of Order Lines released together for picking, by strategy: time/carrier/zone/priority)
  └─ Allocation request → Inventory.AllocateForOrderLine (command; strategy context supplied: FIFO/FEFO/LIFO/customer-specific)
       └─ Pick Task (Location → LPN/HU → Staging, by picker or automation)
            └─ Pick recorded → Inventory.RecordPick (command)
            └─ Replenishment Task (triggered if pick-face insufficient) → Inventory.MoveInventory (command)

Packing (consolidates picked units into Cartons/Pallets; may involve Cartonization optimization)
  └─ Shipment
       └─ Loading reference (Carton/Pallet → Vehicle, at Dock — the Loading/Unloading event itself is Yard-owned, see §7 and `docs/domain/domain-decisions.md` A8; Outbound references it as part of Dispatch readiness, it does not own a competing Loading entity)
            └─ Dispatch (departure confirmation)
                 └─ Manifest (carrier-facing shipment summary/document)
```

Relationships:
- `Order (1) —— (N) Order Line —— (1) Wave` (a line belongs to at most one active wave)
- `Wave (1) —— (N) Allocation —— (N) Pick Task`
- `Shipment (1) —— (N) Order` (multi-order consolidation) or `(1) —— (1)` depending on shipping strategy
- `Shipment (1) —— (1) Manifest`

**Assumption:** Multiple orders can consolidate into a single Shipment (typical 3PL LTL/parcel consolidation). Not stated explicitly; marked assumption.

**Ownership note (revised, see `docs/domain/bounded-contexts.md` §11):** Outbound owns fulfillment *intent* — the Order, Order Line, Wave, and task sequencing shown above. It does not own the Allocation/Reservation record or the resulting physical inventory state; those are Inventory's authoritative data, created only via the `AllocateForOrderLine` command. Outbound may hold a read-only, staleness-tolerant projection of available-to-promise quantity for UX purposes, but never uses that projection as the basis for committing an order — the actual commitment always goes through Inventory's command API.

## 7. Yard Model (Revised — Authoritative Ownership and Ordering)

**Correction applied:** This diagram previously conflicted with §4 (Inbound Model) on whether Appointment is parent or child of Vehicle Arrival. Per `docs/domain/domain-decisions.md` A6–A8, Yard is the sole owner of Appointment, Dock Assignment, and Loading/Unloading; the ordering below is now authoritative and §4 has been corrected to reference it rather than restate it.

```
Yard (part of Warehouse)
  └─ Appointment (Yard-owned; references Inbound ASN or Outbound Shipment as the reason for the booking)
       └─ Gate (check-in/check-out point)
            └─ Vehicle / Trailer arrival (references Appointment)
                 └─ Dock Assignment (Yard-owned; references the Master-Data-owned Dock/Door resource — see `docs/domain/domain-decisions.md` A7)
                      └─ Loading/Unloading event (Yard-owned — see `docs/domain/domain-decisions.md` A8)
                           └─ Yard Movement (trailer repositioning within yard)
```

Relationship: Appointment, Vehicle/Trailer, Dock Assignment, and Loading/Unloading are owned exclusively by Yard. Inbound (Receiving) and Outbound (Loading/Dispatch) reference these Yard-owned entities by ID; they do not own competing entities of the same name (corrected in `docs/domain/bounded-contexts.md` §3 — see Phase 3 report). Dock/Door as a physical resource remains Master-Data-owned (`docs/domain/core-entities.md` §2); Dock Assignment is the Yard-owned time-bound utilization record referencing that resource.

## 8. Cold Chain Model

```
Temperature Zone (Zone attribute, owned by Master Data; Ambient/Chilled/Frozen/Deep Frozen/Pharma/Custom)
  └─ Temperature Range (business rule owned by Cold Chain: min, max, warning threshold, critical threshold, duration threshold)

Sensor device identity (thin registration owned by Cold Chain: sensor ID ↔ Zone/Location mapping —
  NOT the vendor protocol/telemetry pipeline, which lives entirely in Integration/Automation adapters)
  └─ Temperature Reading (normalized time-series, produced by the Integration/Automation adapter layer,
       consumed by Cold Chain — sensor + timestamp + value)
       └─ Excursion (raised when Reading breaches Range beyond duration threshold — Cold Chain business rule)
            ├─ Alert (notification, via a generic notification port)
            ├─ Impact Analysis → identifies affected Warehouse/Zone/Location/LPN/Pallet/Product/Lot/Inventory
            └─ Quarantine request → Inventory.ApplyQuarantine (command; Inventory commits the Hold)
```

This model is described fully in CLAUDE.md §13, decomposed further in `docs/domain/bounded-contexts.md` §10, and expanded in `docs/architecture/cold-chain-architecture.md`. Vendor-specific IoT protocols (MQTT, HTTP, Modbus, OPC-UA, or other proprietary formats) never appear in this model — they are normalized to the Temperature Reading shape entirely within Integration/Automation adapters before reaching Cold Chain.

## 9. 3PL / Billing Model

```
Customer Account (commercial entity, distinct from operational Customer master data — see note)
  └─ Contract
       └─ SLA (service rules, e.g., pick-by time, accuracy targets)
       └─ Rate Card
            └─ Billing Rule (per billable event type: storage, receiving, putaway, picking, packing, dispatch, VAS, returns, cold storage)

Billable Event (derived from operational transactions: GRN completed, Putaway completed, Pick completed, Pack completed, Dispatch completed, VAS performed, storage duration snapshot)
  └─ Invoice Line → Invoice
```

**Note:** "Customer account" (commercial/contract entity in the 3PL context) and "Customer" (master data / tenancy entity) are related but distinct concepts — the 3PL context's Customer Account references the Master Data Customer by ID. This distinction is an interpretation of CLAUDE.md §4's separate listing of "Customer" (Master Data) and "Customer account" (3PL); flagged for confirmation.

## 10. Automation Model

```
Automation Task (references a WMS Task: e.g., a Pick Task or Putaway Task requiring physical execution)
  └─ Device Assignment (routed to AGV/AMR/Conveyor/Sorter via adapter — see automation-architecture.md)
       └─ Device Status / Device Event (telemetry from equipment, normalized by adapter)
```

The domain model deliberately does not include AGV-, PLC-, or WCS-vendor-specific entities. These live entirely in the Integration/Automation adapter layer, never in core domain model. (CLAUDE.md §2, §8.)

## 11. Cross-Context Relationship Summary (Revised)

**Correction applied:** The rows below previously described Inventory as reacting to events raised by Inbound/Outbound/Cold Chain ("Inbound raises `GRNCompleted`; Inventory context creates the receipt transaction", etc.). That is no longer the model. Per `docs/domain/bounded-contexts.md` §5, Inventory is the authoritative owner and is only ever reached through a synchronous command; events are published by Inventory *after* its own commit, and separately by the originating context to describe its own business-process completion.

| Relationship | Type | Notes |
|---|---|---|
| Inbound → Inventory (receipt/putaway) | **Command, then event** | Inbound's GRN-completion use case calls `Inventory.RecordReceipt` / `Inventory.RecordPutaway` synchronously; on success, Inventory publishes its own post-commit event (e.g., `InventoryReceived`) and Inbound separately publishes `GRNCompleted`/`PutawayCompleted` to describe its own workflow completion |
| Outbound → Inventory (allocation/pick) | **Command, then event** | Outbound calls `Inventory.AllocateForOrderLine` at wave-release/allocation time and `Inventory.RecordPick` at pick confirmation; Inventory publishes its own post-commit events, Outbound publishes `WaveReleased`/`PickCompleted` for its own process |
| Inventory → Billing | Event-driven (correct as-is) | Billing consumes Inventory's and other contexts' post-commit events asynchronously to derive Billable Events; this is a non-authoritative, downstream consumer relationship and remains event-driven |
| Cold Chain → Inventory (quarantine) | **Command, then event** | Cold Chain detects an Excursion (its own business-rule evaluation) and calls `Inventory.ApplyQuarantine` synchronously; Inventory commits the Hold and publishes its own post-commit event; Cold Chain separately publishes `TemperatureExcursionDetected` to describe the compliance fact |
| Automation → Inbound/Outbound Task, then → Inventory | **Command, then event** | Automation executes a task created by Inbound/Outbound and reports physical completion back to the owning context (event or callback); that owning context then calls the relevant Inventory command (`RecordPick`, `RecordPutaway`, etc.) exactly as it would for a manually-executed task — Automation itself never calls Inventory's commands directly on Inventory's behalf without going through the owning context's use case |
| Reporting/Documents/Labels → all contexts | Read model/projection, built from post-commit events | Never write back into owning context's model (see `docs/domain/bounded-contexts.md` §7 for projection rules) |

## 12. Unresolved Decisions

**See `docs/domain/domain-decisions.md` for the authoritative, actively-maintained register of domain decisions (approved, business-pending, open, and deferred).** The items below are retained here for local context but should be read as pointers into that register, not as a duplicate source of truth.

- Whether Warehouses can be shared across multiple Customers or are strictly dedicated per Customer — see `docs/domain/domain-decisions.md` B5 / `docs/adr/001-shared-warehouse-model.md` (architecturally recommended: shared; pending final business confirmation).
- Whether Supplier master data is owned at Tenant level (shared across customers) or per-Customer.
- Maximum LPN/HU nesting depth, and mixed-SKU/mixed-lot content — see `docs/domain/domain-decisions.md` B1/B2 and `docs/domain/container-model.md`.
- Whether "Customer Account" (3PL/billing) is a separate aggregate from "Customer" (Master Data) or the same entity with additional attributes.
- Whether Sales/Customer Order is ingested as a single unified aggregate or kept as distinct ERP-order vs. WMS-order representations (canonical integration model vs. domain model separation — see `docs/architecture/integration-architecture.md`).
- Exact naming/shape of Inventory's post-commit event set (`InventoryReceived`, `InventoryAllocated`, `InventoryPicked`, `InventoryQuarantined`, etc.) versus the owning context's own workflow-completion events (`GRNCompleted`, `PickCompleted`, `TemperatureExcursionDetected`) — both now exist per §11's correction; the full catalog needs reconciliation with `docs/architecture/event-architecture.md`.
- Cold Chain sensor device-identity ownership (Cold Chain vs. Master Data's Equipment entity) — carried over from `docs/domain/bounded-contexts.md` §12, unresolved.
