# Bounded Contexts

Source: CLAUDE.md §3 (Architecture Philosophy), §4 (WMS Core Bounded Contexts), §11 (Inventory Integrity)

> **Revision note:** This document was revised to correct the inventory integration model, clarify Master Data vs. Inventory ownership, formalize Returns/Reverse Logistics, and reclassify the Customer Portal. See the end of this document for a summary of what changed and why.

## 1. Approach

The system is organized as a modular, clean-architecture application structured around clear business-capability bounded contexts, per CLAUDE.md §3. Microservice extraction is deferred until justified by independent scaling, deployment independence, fault isolation, integration boundaries, workload characteristics, or organizational ownership (§3). At the current architecture-initialization stage, no extraction decision has been made — see `docs/adr/architecture-decisions-pending.md`. **This document preserves a modular-monolith-first architecture**: the command/API boundary between Inventory and other contexts described in §5 below is an in-process, dependency-inverted contract by default, not a network call or a mandate to extract Inventory as a separate service.

Each bounded context owns its own domain model, application services, and persistence concerns. Contexts communicate through two distinct mechanisms, which are **not interchangeable**:

- **Commands / application APIs**, for operations that must authoritatively mutate another context's state (see §5 — this is now the required mechanism for all inventory-affecting operations).
- **Domain/integration events** (see `docs/architecture/event-architecture.md`), for notifying other contexts *after* an authoritative state change has already happened, so they can react (e.g., trigger billing, update a report projection, request a label print).

No context writes directly to another context's persistence, and no context relies on shared mutable state.

## 2. Context Map

```
                         ┌────────────────────┐
                         │     Master Data     │
                         │ (Org/Tenant/Customer │
                         │ Warehouse/Product     │
                         │ tracking config…)     │
                         └──────────┬───────────┘
                                    │ referenced by all contexts
        ┌───────────────┬──────────┼──────────┬───────────────┐
        ▼               ▼          ▼          ▼               ▼
   ┌─────────┐    ┌───────────┐ ┌───────┐ ┌────────┐    ┌──────────┐
   │ Inbound │═══▶│ Inventory │◀│ Yard  │ │Outbound│═══▶│Cold Chain│
   └─────────┘    │(AUTHORITY  │═══┘   └───┘         │    └────┬─────┘
                   │ over all   │◀════════════════════┘         │
                   │ inventory  │  (═▶ = command/API,             │
                   │ state)     │   ◀ = allocation/reservation     │
                   └─────┬──────┘    request, both synchronous)   │
                         │ (domain events emitted AFTER             │
                         │  successful state change)                │
                         ▼                                          ▼
                   ┌───────────────────────────────────────────────┐
                   │        Automation (AGV/AMR/Conveyor/WCS)        │
                   └───────────────────────────────────────────────┘

   ┌─────┐   ┌───────────┐   ┌───────────┐   ┌────────┐   ┌─────────┐
   │ 3PL │   │Integration │   │ Reporting │   │Documents│   │ Labels  │
   └──┬──┘   └─────┬─────┘   └─────┬─────┘   └────┬────┘   └────┬────┘
      │             │               │              │              │
      ▼             │               └──────┬───────┴──────┬───────┘
   ┌─────────┐       │                       ▼               ▼
   │ Billing │       │              (read models/projections, consumed
   └─────────┘       ▼               from Inventory's post-change events
              (adapters to external   and other contexts — never written back)
               ERP/EDI/SFTP systems)

   Customer Portal: a presentation/channel (see §8) that calls into Outbound,
   Inventory (read), Reporting, Documents, and Billing through their existing
   APIs — it is not shown as a box because it is not a bounded context.
```

Legend: `═▶` denotes a synchronous command/API call that authoritatively mutates the target context's state. `▶` (thin) denotes a subscribed domain/integration event, published only after the state change that produced it has already committed.

## 3. Context Inventory

| Context | Responsibility | Owns | Depends on |
|---|---|---|---|
| Master Data | Organizational, product, and location reference data; **product-level tracking/configuration definitions** | Organization, Tenant, Customer, Supplier, Warehouse, Zone, Location, Dock, Door, Equipment, Product, UOM, Packaging, Inventory attributes, and Lot/Batch/Serial **tracking configuration** (e.g., is this Product lot-tracked? serial-tracked? shelf-life rule?) | None (foundational) |
| Inbound | Receiving lifecycle | PO, ASN, Receiving, Pre-tally, Quality inspection, GRN, LPN/HU **creation request** | Master Data; Yard (**references**, does not own, Appointment and Dock Assignment — see §10a); **calls Inventory via command/API** to record receipt and putaway (see §5) |
| Inventory | **Authoritative owner of all inventory state and inventory mutations** | Inventory balance, Inventory transaction (ledger), LPN/HU **instances**, Pallet, Lot/Batch **instances**, Serial **instances**, Allocation, Reservation, Holds, Quarantine, Adjustment, Cycle count, Transfer, Replenishment, FEFO/FIFO/LIFO strategy execution, Expiry tracking | Master Data (for product tracking config and location/warehouse reference data) |
| Outbound | Order fulfillment lifecycle and **fulfillment intent** | Sales/customer order, Wave, Pick task, Picking, Packing, Cartonization, Shipping, Dispatch, Manifest, Replenishment **request** | Master Data; Yard (**references**, does not own, Loading/Unloading — see §10a); **calls Inventory via command/API** for allocation/reservation and to record pick/pack/ship movements (see §5) |
| Yard | Yard and dock movement | Yard, Gate, Vehicle, Trailer, **Appointment**, **Dock Assignment**, Loading/unloading, Yard movement | Master Data (references the Dock/Door physical resource — see §10a) |
| 3PL | Customer commercial relationship | Customer account, Contracts, SLA, Service rules, VAS, Customer-specific configuration, Billing rules, Rate cards | Master Data |
| Cold Chain | Temperature compliance business rules and response | Temperature ranges/rules, Excursions, Alerts, Impact analysis | Master Data, Inventory (read, for impact analysis; command/API for quarantine — see §6); Integration (for normalized telemetry — device identity/telemetry are not owned here, see §6) |
| Automation | Physical automation orchestration interface | Automation tasks, Device status, Device events (AGV/AMR/Conveyor/Sorter/WCS/PLC as external adapters) | Inventory, Outbound, Inbound (task-level integration only) |
| Integration | External system connectivity | ERP adapters, EDI, SFTP, protocol handling, retry/dead-letter/idempotency infrastructure, **IoT/sensor and automation protocol adapters** | All contexts (as a supporting/generic context) |
| Reporting | Report generation and delivery | Customer/operational/management reports, scheduling, subscriptions, exports | Read models/projections from all contexts (see §7) |
| Documents | Operational document generation | Pre-tally, picking slip, putaway sheet, GRN, packing slip, loading sheet, dispatch manifest, cycle count sheet, repository, versioning | Read models/projections from Inbound/Outbound/Inventory/Yard |
| Labels | Label templating and print routing | Pallet/LPN/carton/shipping/product labels, SSCC/GS1/barcode/QR/DataMatrix/ZPL, print queues | Read models/projections from Inventory/Outbound/Master Data |
| Billing | 3PL invoicing | Storage/receiving/putaway/picking/packing/dispatch/VAS/returns/cold-storage billing, rate cards, invoice generation | 3PL, Inventory, Inbound, Outbound (post-change usage events — see §5) |
| Returns / Reverse Logistics | Cross-context return capability (see §9) | No new owned aggregates beyond those already owned by Inbound/Outbound/Inventory | Inbound, Outbound, Inventory, Master Data |

Customer Portal is intentionally **not** listed as a bounded context — see §8.

## 4. Context Classification (Domain-Driven Design)

| Classification | Contexts |
|---|---|
| Core domain (competitive differentiation) | Inventory, Outbound, Inbound, Cold Chain, 3PL/Billing |
| Supporting domain | Yard, Master Data, Automation |
| Generic domain | Integration, Reporting, Documents, Labels |

**Assumption:** This classification informs where the most design investment should go (core domains warrant richer modeling; generic domains favor reuse/off-the-shelf where possible). Not stated explicitly in CLAUDE.md; marked as an assumption for review. Returns/Reverse Logistics is not separately classified because it is a cross-context capability, not its own context (§9).

## 5. Inventory Integrity: Command-Based Integration (Revised)

**Correction applied:** Ordinary domain events are no longer the mechanism by which Inventory learns about and applies inventory-affecting operations. Modeling critical inventory mutations as "Inbound/Outbound/Yard publish an event, Inventory eventually consumes it and updates balances" made Inventory's state **eventually consistent with, and causally dependent on, contexts that do not own inventory correctness** — inconsistent with CLAUDE.md §11's requirement that inventory transactions be atomic, auditable, traceable, and concurrency-safe, and that inventory balances never be modified without a proper transaction/audit record.

The corrected model:

- **Inventory is the sole authoritative owner of inventory state.** No other context may derive, cache-as-truth, or independently mutate an inventory balance, LPN/HU instance, Lot/Batch/Serial instance, allocation, reservation, hold, or quarantine record.
- Inbound, Outbound, Yard, and any other context that needs an inventory-affecting operation to happen (receipt, putaway, allocation, reservation, pick, pack, ship, adjustment, transfer, count variance, hold, release, disposition) **issues a synchronous command / application-API call to Inventory** — e.g., `RecordReceipt`, `RecordPutaway`, `AllocateForOrderLine`, `RecordPick`, `AdjustInventory`, `ApplyQuarantine`. Inventory validates, applies the transaction, and returns success/failure to the caller within the same request — this is not a fire-and-forget event.
- Every such command is:
  - **Atomic** — the Inventory Transaction and the resulting Inventory Balance change succeed or fail together (CLAUDE.md §11).
  - **Concurrency-safe** — correct under concurrent callers and competing allocations (CLAUDE.md §11, §20).
  - **Auditable and traceable** — every command produces an Inventory Transaction record carrying actor, source document, correlation ID, and the full traceability chain (Product → Lot/Batch → Serial → LPN/HU → Pallet → Location → Warehouse → Customer/Tenant, per CLAUDE.md §11).
  - **Idempotent where applicable** — a retried or duplicated command (e.g., a retried `RecordReceipt` after a timeout) must not double-apply, per CLAUDE.md §10.
- **Only after** an Inventory command has been successfully applied does Inventory publish a domain/application event (e.g., `InventoryReceived`, `InventoryAllocated`, `InventoryAdjusted`, `PickCompleted` — naming to be reconciled with `docs/architecture/event-architecture.md`) reporting the fact that already happened. Other contexts (Billing, Reporting, Documents, Labels, Cold Chain's impact analysis) subscribe to these **post-change** events for their own downstream, non-authoritative purposes.

This preserves event-driven integration where it is appropriate (CLAUDE.md §9's "use domain events... where they provide clear value") while removing events from the critical path of anything that must be authoritative, atomic, and immediately consistent. It also preserves the modular-monolith-first architecture (§1): in a single deployable unit, the "command/API" is an in-process call through a dependency-inverted interface, not a network hop — the correction is about *causality and authority*, not about introducing distributed calls.

**Non-authoritative exception:** Automation's Device Status/Device Event telemetry, and Integration's inbound message ingestion, still use events/async patterns for their own concerns (task assignment, telemetry) — but the moment a physical operation needs to be *recorded against inventory*, the same command-based rule in this section applies; the Automation/Integration layer calls Inventory's command API just as Inbound/Outbound do.

## 6. Master Data vs. Inventory: Ownership of Lot, Batch, Serial, LPN/HU, and Pallet (Revised)

**Correction applied:** CLAUDE.md §4 lists "Lot, Batch, Serial number" under both Master Data and Inventory, and lists "LPN/HU, Pallet" only under Inventory. The previous version of this document assigned Lot/Batch/Serial to Master Data without qualification, which conflated two distinct concerns.

The corrected split:

| Concern | Owned by | Nature |
|---|---|---|
| Whether a Product **is** lot-trackable, serial-trackable; shelf-life-days rule; expiry-tracking requirement | **Master Data** | Product-level configuration/definition — static, describes a rule about the Product, not a physical instance |
| A specific Lot/Batch instance (e.g., Lot `L12345` of Product `SKU-001`, its manufacture/expiry date, its quality status) | **Inventory** | A physical/traceability instance that exists because goods were actually received — created and mutated only through Inventory's command API (§5) |
| A specific Serial instance (a physical unit's serial number and its status) | **Inventory** | Same reasoning as Lot/Batch — an instance, not a definition |
| LPN/HU and Pallet instances | **Inventory** | Always instance-level; never a Master Data concern |

In short: **Master Data owns the rules that say "this Product is tracked this way"; Inventory owns the actual tracked things.** Inbound's "LPN/HU creation" (§3 table) is a *request* — the LPN/HU instance itself, once created, is owned and life-cycled by Inventory via the command API in §5.

## 7. Master Data Replication (Revised)

**Correction applied:** The previous statement that Master Data "is never duplicated as owned state elsewhere" was too strong and conflated *ownership* with *the existence of any copy at all*.

Corrected statement: **Master Data remains the single authoritative owner and system of record** for Organization, Tenant, Customer, Supplier, Warehouse, Zone, Location, Dock, Door, Equipment, Product, UOM, Packaging, and Product tracking configuration. Other contexts (Inventory, Outbound, Reporting, Documents, Labels, Billing, etc.) **may maintain their own read models/projections** of Master Data attributes they need — for performance (avoiding a synchronous cross-context call on every operation), resilience (continuing to function briefly if Master Data is temporarily unavailable), reporting (denormalized views), and integration (canonical models handed to external systems). The rule that must hold regardless of how many projections exist:

- A projection is refreshed from Master Data (directly or via Master Data's own post-change events) and is never itself treated as authoritative or written back to.
- No context makes a Master Data-altering decision based on its own projection without going back to Master Data as the system of record for the write.
- Projections are expected to be eventually consistent with Master Data; nothing that requires strong consistency with live Master Data state (e.g., "is this Product currently active") should rely solely on a stale projection without a freshness/staleness policy — left as an implementation detail per consuming context, not specified further here.

## 8. Customer Portal: Presentation/Channel, Not a Bounded Context (Revised)

**Correction applied:** The Customer Portal is a **presentation/channel capability**, not a domain bounded context. It has no domain model, owns no aggregates, and enforces no business rules of its own. It is a UI/API-consuming client — architecturally analogous to the operational warehouse UI — that authenticates as a Customer-scoped principal and calls into the existing bounded contexts' APIs:

- Inventory (read-only queries: balances, holds)
- Outbound (order visibility; order creation/editing only if that write capability is approved — see `docs/product/functional-scope.md` §14, still unresolved)
- Reporting (report access/subscriptions)
- Documents (document access)
- Billing (invoice visibility)

Because it is not a bounded context, the Customer Portal does not appear as a box in the context map (§2) and does not get a row in the Context Inventory (§3). It is addressed architecturally in `docs/architecture/system-architecture.md` (presentation layer) and `docs/architecture/security-architecture.md` (tenant/customer-scoped authentication for portal principals), not here.

## 9. Returns / Reverse Logistics (New — Cross-Context Capability)

**Addition:** Returns/Reverse Logistics is a logical business capability that CLAUDE.md's context list (§4) does not separately name but that is implied by the product's general 3PL/retail/FMCG scope (CLAUDE.md §1). It is **not modeled as a new bounded context or a new deployable unit** — per this correction's explicit instruction, and consistent with CLAUDE.md §3/§28's anti-overengineering guidance. Instead, it is a workflow that spans the existing contexts, each owning the piece that already matches its responsibility:

| Return activity | Owning context | Notes |
|---|---|---|
| Return authorization (customer return) | Outbound | Modeled as a variant of order intent — a "negative" order/RMA referencing the original Shipment/Order |
| Customer return receipt | Inbound | Reuses the existing Receiving/GRN flow; the "supplier" is effectively the end customer's carrier/return |
| Supplier return authorization and Return-to-Vendor (RTV) | Inbound (and Outbound-style dispatch for the outbound RTV shipment) | RTV is effectively an outbound shipment of previously-received goods back to a Supplier |
| Inspection | Inbound (reuses Quality Inspection) | Same inspection capability used for standard receiving |
| Disposition decision (restock / quarantine / scrap / repair / return-to-vendor) | Application-layer workflow that, based on the decision, issues the corresponding **Inventory command** (§5): `RecordPutaway` (restock), `ApplyQuarantine`, `RecordAdjustment` (scrap), or a hold pending `Repair` | Inventory remains the sole authority for the resulting inventory state change, regardless of which context initiated the workflow |
| Repair (physical process tracking, if modeled beyond a hold state) | Outer-layer/operational concern, not yet assigned an owning context | See Unresolved Decisions |

This table is the authoritative reference for returns ownership; it is not duplicated as a new "Returns context" row with its own aggregates in §3 — the §3 table instead points here.

## 10. Cold Chain: Separation of Concerns (Revised)

**Correction applied:** Cold Chain previously owned "Temperature zones/ranges/sensors/readings" as an undifferentiated list. This conflated business-rule concepts (owned by the Cold Chain domain) with device/telemetry concepts (which must remain adapter/integration concerns per CLAUDE.md §2 and §8) and with configuration concepts (arguably Master Data/Warehouse configuration). The corrected separation:

| Concern | Owned by | Rationale |
|---|---|---|
| Temperature Zone configuration (which Zones exist, their type: Ambient/Chilled/Frozen/etc.) | Master Data (as Zone attributes) | A configuration fact about a Warehouse's Zone, same category as other Zone/Location master data |
| Temperature Range / business rule (min/max/warning/critical/duration thresholds) | **Cold Chain** | This is the compliance rule the domain is responsible for — not a device concern |
| Device/equipment identity (which physical sensor exists, its ID, its mapped Location/Zone) | **Cold Chain**, as a thin registration record — *not* the sensor's vendor protocol, firmware, or communication details | Needed to correlate telemetry to a Location for business purposes, but is not itself telemetry |
| Telemetry / Temperature Readings (the time-series values) | **Integration/Automation adapter layer** produces normalized readings; **Cold Chain** consumes them as input, it does not own sensor communication | Vendor-specific IoT protocols (CLAUDE.md §8) must never reach the Cold Chain domain model directly |
| Excursion detection (Reading breaches Range beyond duration threshold) | **Cold Chain** | Core business rule evaluation |
| Alerts (notification of an Excursion) | **Cold Chain** initiates, via a generic notification port (vendor-neutral, per CLAUDE.md §2) | Email/SMS/etc. provider is an adapter concern, not owned here |
| Inventory impact analysis (which Product/Lot/LPN/Pallet were affected) | **Cold Chain** performs the analysis (correlating Reading time/location against Inventory's data); **Inventory** is the command-API target if the outcome requires a Quarantine | Reinforces §5 and §6: Cold Chain never mutates Inventory state directly, it calls Inventory's `ApplyQuarantine` command |

**IoT protocols and vendor-specific implementations (device drivers, MQTT/vendor-proprietary payloads, gateway communication) remain entirely within Integration/Automation adapters and never appear in the Cold Chain domain model** — this is a direct, now-explicit restatement of CLAUDE.md §2 and §8 applied specifically to Cold Chain, correcting the prior version's implicit bundling of "sensors" into the Cold Chain context's owned list without this separation.

This refines, but does not replace, `docs/architecture/cold-chain-architecture.md`, which should be updated to reflect this same separation in a follow-up pass (see Unresolved Decisions — that document was explicitly out of scope for this revision).

## 10a. Yard Boundary Ownership: Appointment, Dock, Loading/Unloading (New — Corrects Dual Ownership)

**Correction applied:** §3's Context Inventory table previously listed Appointment and Dock assignment under both Inbound's and Yard's owned columns, and Loading under both Outbound's and Yard's owned columns — a direct ownership contradiction. `docs/domain/domain-model.md` §4 and §7 also previously disagreed with each other on whether Appointment is the parent or child of Vehicle Arrival. This is now resolved, per `docs/domain/domain-decisions.md` A6–A8:

| Concern | Owned by | Referenced (not owned) by |
|---|---|---|
| Appointment (yard/dock booking) | **Yard** | Inbound (for receiving), Outbound (for shipping) |
| Dock/Door (physical resource) | **Master Data** | Yard, Inbound, Outbound |
| Dock Assignment (time-bound utilization of a Dock/Door for a given Appointment) | **Yard** | Inbound, Outbound |
| Loading/Unloading (physical dock/vehicle-side activity) | **Yard** | Outbound (Dispatch workflow), Inbound (Receiving workflow) |

Rationale: Appointment, Dock Assignment, and Loading/Unloading are all physical, dock/vehicle-side activities independent of whether they relate to an inbound receipt or an outbound shipment — a single owning context (Yard) avoids duplicated booking/assignment state and the resulting risk of the two "copies" drifting out of sync. This mirrors the pattern already established for Inventory (§5): the context that owns the physical/operational resource is authoritative; other contexts express *intent to use it*, not competing ownership.

`docs/domain/domain-model.md` §7 (Yard Model) is the authoritative diagram for the ordering of these entities; §4 (Inbound Model) has been corrected to reference it rather than restate a conflicting order.

## 11. Allocation and Reservation: Intent vs. Authority (Revised)

**Correction applied:** Allocation/Reservation appeared only under Inventory's owned list before, without stating how Outbound's fulfillment process relates to it. This is now explicit:

- **Outbound owns fulfillment intent**: which Order Lines exist, how they are grouped into Waves, wave release strategy/timing, and the sequencing of Pick/Pack/Ship tasks. This is planning and orchestration, not authoritative inventory state.
- **Inventory owns authoritative allocation, reservation, and physical inventory state**: when Outbound needs stock committed to an Order Line, it calls Inventory's command API (§5) — e.g., `AllocateForOrderLine` — supplying the configured strategy context (FIFO/FEFO/LIFO/customer-specific rules, per CLAUDE.md §12). Inventory decides *which* Lot/LPN/Location satisfies the request, creates the Allocation/Reservation record, and is the only context that can later release, consume (via pick), or expire that reservation.
- Outbound never guesses at or caches its own view of "what's available" as a basis for committing an order — it always asks Inventory synchronously at allocation time, and receives success/failure/partial-allocation back in the same call. Outbound may hold a **read-only, explicitly-stale-tolerant projection** of availability (per §7's projection rules) purely for UX purposes (e.g., showing an estimated available-to-promise figure before attempting allocation) — but the actual allocation decision is never made against that projection.

This distinction — intent (Outbound) vs. authority (Inventory) — is the same pattern applied throughout this revision (§5, §6, §9, §10): exactly one context is authoritative for inventory-affecting state, and every other context expresses *what it needs*, not *what happened*.

## 12. Unresolved Decisions

**See `docs/domain/domain-decisions.md` for the authoritative, actively-maintained register of domain decisions (approved, business-pending, open, and deferred), and `docs/adr/` for the associated ADRs.** The items below are retained for local context.

- Whether Inventory and Inbound/Outbound are separate deployable modules or a single module with internal package boundaries — deferred per CLAUDE.md §3 (no premature microservices); the command/API boundary in §5 is designed to work identically either way.
- Exact API/event contract shapes and versioning process between contexts, now split into two distinct contract types (commands and post-change events) — see `docs/api/api-principles.md` and `docs/architecture/event-architecture.md`, both of which need a follow-up revision to reflect §5's command/event split (out of scope for this revision).
- Whether Automation is one context or split further (e.g., separate contexts per equipment class) once real automation vendors are scoped.
- Exact idempotency-key mechanism for Inventory's command API (per-command-type key derivation) — conceptually required by §5 but not yet specified at the contract level.
- Device/equipment identity ownership for Cold Chain sensors (§10): whether this thin registration record belongs in Cold Chain (as stated here) or should instead live in Master Data's existing Equipment entity with a Cold-Chain-specific attribute — both are defensible; Cold Chain was chosen here because sensor-to-zone mapping is primarily consumed by Cold Chain's own excursion logic, but this should be confirmed.
- Whether Repair (in Returns/Reverse Logistics, §9) needs its own tracked workflow/state beyond an Inventory hold, and if so, which context owns it.
- Whether Customer Portal order write-access is approved (§8) — carried over as unresolved from `docs/product/functional-scope.md` §14, unaffected by this revision.
- `docs/architecture/cold-chain-architecture.md`, `docs/architecture/event-architecture.md`, `docs/architecture/application-architecture.md`, `docs/api/api-principles.md`, and `docs/domain/domain-model.md` / `docs/domain/core-entities.md` were **not** updated in this pass and now lag behind the corrections in §5–§11 above (e.g., `domain-model.md` still describes Inbound/Outbound "raising events" that Inventory consumes, and lists Lot/Batch/Serial under a single undifferentiated Inventory section). These should be reconciled in a follow-up pass so the document set is internally consistent again.

---

## Summary of Changes Made in This Revision

1. **Inventory integrity model corrected**: replaced "Inbound/Outbound/Yard raise domain events, Inventory eventually consumes them" with "Inbound/Outbound/Yard/Automation/Cold Chain call Inventory's command/application API synchronously; Inventory is sole authority; Inventory emits events only after a successful state change." (§1, §2, §5)
2. **Master Data vs. Inventory ownership clarified** for Lot, Batch, Serial (tracking *configuration* → Master Data; tracking *instances* → Inventory), and confirmed LPN/HU and Pallet as Inventory-only instance concerns. (§3 table, §6)
3. **Allocation/Reservation clarified** as Outbound-owned *intent* vs. Inventory-owned *authority*, with the allocation call modeled as a synchronous command. (§11)
4. **Master Data replication statement corrected**: removed "never duplicated"; replaced with "authoritative owner, others may hold read models/projections" and the rules governing those projections. (§7)
5. **Cold Chain decomposed** into equipment/device identity, telemetry/readings, business rules, excursions, alerts, and inventory impact analysis, with an explicit statement that IoT protocols/vendor implementations stay in Integration/Automation adapters. (§10)
6. **Returns/Reverse Logistics added** as a cross-context logical capability table (not a new bounded context or deployable), covering customer returns, supplier returns, return authorization, receipt, inspection, disposition, restock, quarantine, scrap, repair, and RTV. (§9)
7. **Customer Portal reclassified** from an implied context to an explicit presentation/channel capability, removed from the context map and context inventory table, with a note on where it belongs instead. (§8)
8. **Modular-monolith-first architecture preserved and made explicit**: the command/API mechanism introduced in §5 is stated to be an in-process, dependency-inverted call by default, not a network/service-extraction decision. (§1, §5)
9. Context Inventory table (§3) updated throughout to reflect all of the above; Context Map diagram (§2) redrawn to distinguish command/API calls from post-change events and to remove Customer Portal as a box.
10. Added this Summary section and a `Revision note` banner at the top of the document for traceability.
11. **Yard boundary ownership corrected** (this pass): resolved the dual-ownership contradiction for Appointment (Inbound vs. Yard), Dock/Dock Assignment (Inbound vs. Yard vs. Master Data), and Loading/Unloading (Outbound vs. Yard) — Yard is now the sole owner of Appointment, Dock Assignment, and Loading/Unloading; Master Data remains the owner of the physical Dock/Door resource; Inbound and Outbound reference rather than own these entities. See §10a and `docs/domain/domain-decisions.md` A6–A8.
