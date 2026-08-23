# Domain Decision Register

Source: CLAUDE.md (all sections), `docs/domain/bounded-contexts.md`, `docs/domain/domain-model.md`, `docs/domain/core-entities.md`, and the domain-model review conducted prior to this register. This register is the authoritative index of domain-modeling decisions — architecturally settled, pending business input, still open, or deliberately deferred. Individual architecture documents should point here rather than restate a decision's rationale.

This register does not select any technology, write application code, or define database schema. Where a decision implies a future schema change, that is noted conceptually only.

**Companion documents added in the lifecycle/invariant/catalogue refinement pass:** `docs/domain/lifecycle-specifications.md`, `docs/domain/domain-invariants.md`, `docs/api/command-catalogue.md`, `docs/architecture/event-catalogue.md`, `docs/architecture/integration-contracts.md`, `docs/architecture/document-catalogue.md`, `docs/architecture/label-catalogue.md`. These elaborate the decisions below into state models, invariants, commands, events, and catalogues; they do not introduce new business decisions and are cross-referenced from the relevant entries below where applicable.

---

## 1. Approved Architectural Decisions

These are settled for the current architecture stage. They do not require product-owner input because they follow directly from already-approved principles (CLAUDE.md, `bounded-contexts.md`) or resolve internal documentation contradictions without changing product behavior. Each remains revisable if a concrete business requirement later justifies revisiting it.

### A1 — LPN/HU: Unified Concept

- **Decision ID:** A1
- **Decision:** LPN (License Plate Number) and Handling Unit (HU) are treated as one unified concept in the current architecture. No separate LPN and HU entities are introduced.
- **Current state:** Already written as "LPN/HU" throughout `domain-model.md` and `core-entities.md`; this decision confirms that convention as intentional rather than an unexamined conflation.
- **Rationale:** No concrete business requirement has been identified that needs the two distinguished. Introducing a split without a driving requirement would add schema and workflow complexity for no proven benefit (CLAUDE.md §28, anti-overengineering).
- **Impacted bounded contexts:** Inventory (owner), Inbound (creation request), Outbound (pick/pack reference), Labels, Documents.
- **Impacted entities:** LPN/HU (`core-entities.md` §4).
- **API/event implications:** Commands (`RecordReceipt`, `RecordPutaway`, etc.) and events (`LPNCreated`, `InventoryReceived`, etc.) use a single identifier type; no `unit_type` discriminator required yet.
- **Preserved extensibility:** A `type`/discriminator field may be added later without breaking the unified model if a concrete requirement emerges (see A3 for the analogous Carton treatment).
- **Requires ADR:** Yes — see `docs/adr/003-container-model-lpn-hu.md`.
- **Status:** Approved.

### A2 — Pallet: Physical Asset and Level-2 Aggregator

- **Decision ID:** A2
- **Decision:** Pallet is both a physical asset and a Level-2 handling-unit aggregator. The containment relationship is `Pallet → contains → LPN/HU` (Pallet is the parent; LPN/HU is the child). The reverse direction is not modeled.
- **Current state:** `core-entities.md` §4 already defines Pallet with `lpn_ids` (contains LPNs) — consistent with this decision. `domain-model.md` §5 previously contained contradictory nesting text ("LPN → Pallet → multiple LPNs"), corrected in Phase 3 of this pass (see Part 3 report).
- **Rationale:** Matches the already-approved Pallet entity shape; resolves an internal documentation contradiction without introducing new structure.
- **Impacted bounded contexts:** Inventory (owner of both Pallet and LPN/HU instances).
- **Impacted entities:** Pallet, LPN/HU.
- **API/event implications:** None beyond ensuring `MoveInventory`/`RecordPutaway` commands that operate on a Pallet cascade consistently to its contained LPN/HUs.
- **Requires ADR:** Yes — folded into `docs/adr/003-container-model-lpn-hu.md`.
- **Status:** Approved.

### A3 — Carton: Operational Alias of LPN/HU

- **Decision ID:** A3
- **Decision:** Carton is treated as an operational alias/type of LPN/HU for the current architecture — not a separate aggregate/entity.
- **Current state:** Previously undefined as an entity; only referenced as `carton_ids` on Shipment.
- **Rationale:** Avoids premature entity proliferation (CLAUDE.md §28). Carton-specific attributes (dimensions, weight, cartonization data, shipping characteristics) are a plausible future need but not yet a confirmed requirement.
- **Impacted bounded contexts:** Outbound (Packing/Cartonization), Inventory (owner of the underlying LPN/HU), Labels, Documents.
- **Impacted entities:** LPN/HU (no new entity introduced).
- **API/event implications:** None now. If carton-specific attributes are approved later, a `type` discriminator or attribute-extension mechanism will be needed on LPN/HU without breaking existing consumers.
- **Documented future extension point:** Cartonization data (dimensions, weight, packing-optimization output) is *not yet modeled anywhere* — this is a genuine gap, tracked as Open Domain Question (Part 3).
- **Requires ADR:** Yes — folded into `docs/adr/003-container-model-lpn-hu.md`.
- **Status:** Approved (for the current architecture); extension point documented, not built.

### A4 — Loose Inventory (No LPN/HU Required)

- **Decision ID:** A4
- **Decision:** Inventory may exist without an LPN/HU. The LPN/HU reference on Inventory Balance and Inventory Transaction is nullable for applicable inventory states (e.g., floor-loaded/bulk, non-palletized stock). No artificial pseudo-LPN is created merely to avoid nulls.
- **Current state:** Previously unspecified nullability; this decision makes it explicit.
- **Rationale:** Forcing a system-generated pseudo-LPN for every unit of stock adds record volume and lifecycle overhead with no traceability benefit for genuinely loose inventory; a nullable reference is the simpler, more honest model (CLAUDE.md §28).
- **Impacted bounded contexts:** Inventory (owner).
- **Impacted entities:** Inventory Balance, Inventory Transaction (`lpn_id` becomes explicitly nullable).
- **API/event implications:** Commands that currently assume an LPN context (`RecordPutaway`, `MoveInventory`) must define behavior for the loose-inventory case (e.g., putaway directly to a Location without an LPN). Not specified further here — implementation-level detail deferred.
- **Business confirmation still useful:** Whether loose inventory is actually common across target warehouse types remains an Open Domain Question (Part 3) — this decision establishes the architecture *can* support it, not that it *will* be exercised by every warehouse.
- **Requires ADR:** No — small enough in scope to be captured here and in `core-entities.md` directly.
- **Status:** Approved.

### A5 — Tenant Isolation Fields on Instance-Level Inventory Entities

- **Decision ID:** A5
- **Decision:** Instance-level inventory entities carry explicit tenant-isolation fields where the ownership semantics justify them, reviewed individually rather than added uniformly:

| Entity | Fields added | Semantics |
|---|---|---|
| Lot/Batch | `tenant_id`, `customer_id`, `warehouse_id` | Tenant = the 3PL Organization operating the warehouse where the lot was received. Customer = the goods' owner (from the receiving Product/Order). Warehouse = physical location of the receiving event. All three are set at creation (`RecordReceipt`) and are immutable thereafter, since a Lot instance represents a specific physical receipt event. |
| Serial | `tenant_id`, `customer_id`, `warehouse_id` | Same semantics as Lot/Batch; a Serial may outlive its originating Lot's active status but retains its original ownership/scope for traceability. |
| Allocation/Reservation | `tenant_id`, `customer_id`, `warehouse_id` | Tenant/warehouse = where the allocation is being fulfilled from. Customer = the demand owner (from the Order Line) — must match the Customer of the Product/Lot being allocated; a mismatch is an invariant violation, not a valid cross-customer allocation. |
| Hold/Quarantine | `tenant_id`, `customer_id`, `warehouse_id` | Scoped to whatever entity (Lot/LPN/Location/Balance) the Hold targets; Customer may be absent only for a Location-scoped Hold that is not yet tied to specific inventory (e.g., a preemptive Location-level Hold ahead of a cold-chain excursion's full Impact Analysis). |

- **Current state:** These fields were absent or only indirectly derivable via `product_id`/`lpn_id` joins.
- **Rationale:** CLAUDE.md §5 requires every data access path to consider tenant context, and `multi-tenancy.md` §3 requires database-layer enforcement "where appropriate" as one of several independent enforcement layers — deriving tenant scope only via a join chain is not defense-in-depth and is inconsistent with `data-architecture.md` §5's tenant-aware-indexing principle.
- **Impacted bounded contexts:** Inventory (owner of all four entities).
- **Impacted entities:** Lot/Batch, Serial, Allocation/Reservation, Hold/Quarantine.
- **API/event implications:** `RecordReceipt`, `AllocateForOrderLine`, and `ApplyQuarantine` command handlers must populate these fields at creation; no external contract change (the fields are internal to Inventory's own persistence, not necessarily exposed on every API response).
- **Requires ADR:** No — captured in `core-entities.md` directly (Phase 3 correction).
- **Status:** Approved.

### A6 — Appointment: Owned by Yard

- **Decision ID:** A6
- **Decision:** Yard owns the Appointment entity. Inbound and Outbound reference the Yard-owned Appointment by ID rather than owning competing Appointment concepts.
- **Current state:** `bounded-contexts.md` §3's Context Inventory table previously listed "Appointment" under both Inbound's and Yard's owned columns — a direct contradiction, compounded by `domain-model.md` §4 and §7 disagreeing on Appointment/Vehicle-Arrival parent-child order.
- **Rationale:** Appointment is fundamentally a yard/dock resource booking, independent of whether it relates to an inbound receipt or an outbound shipment — a single owning context avoids duplicated booking state and resolves the documentation contradiction.
- **Impacted bounded contexts:** Yard (owner), Inbound (reference), Outbound (reference).
- **Impacted entities:** Appointment.
- **API/event implications:** Inbound/Outbound workflows call Yard's Appointment query/reference API rather than maintaining their own Appointment records; no new command needed beyond referencing by ID.
- **Requires ADR:** No — corrected directly in `bounded-contexts.md` and `domain-model.md` (Phase 3).
- **Status:** Approved.

### A7 — Dock: Master Data Owns the Resource, Yard Owns the Assignment

- **Decision ID:** A7
- **Decision:** Master Data owns the physical Dock/Door resource (the master-data record of a dock's existence and attributes). Yard owns Dock Assignment — the reservation/utilization of that resource for a given Appointment. Inbound and Outbound reference the Yard-owned assignment.
- **Current state:** Previously triple-touched: Master Data owns Dock/Door (`core-entities.md` §2), but "Dock assignment" appeared in Inbound's owned list and "Dock" in Yard's owned list in `bounded-contexts.md` §3.
- **Rationale:** Separates the physical resource (rarely changes, Master Data's natural concern) from its time-bound utilization (an operational, Yard-context concern) — mirrors the existing Zone/Location vs. Inventory Balance separation pattern used elsewhere in the model.
- **Impacted bounded contexts:** Master Data (resource owner), Yard (assignment owner), Inbound (reference), Outbound (reference).
- **Impacted entities:** Dock/Door (Master Data, unchanged), Dock Assignment (new Yard-owned entity, previously undefined — see Open Domain Questions for attribute-level detail).
- **API/event implications:** Yard exposes a Dock Assignment command/query surface; Inbound/Outbound reference assignment records rather than creating their own.
- **Requires ADR:** No — corrected directly in `bounded-contexts.md` (Phase 3).
- **Status:** Approved.

### A8 — Loading/Unloading: Owned by Yard

- **Decision ID:** A8
- **Decision:** Yard owns the physical loading/unloading activity associated with a vehicle/dock. Outbound references the Yard-owned activity as part of its shipment/dispatch workflow rather than owning a competing "Loading" concept.
- **Current state:** `bounded-contexts.md` §3 previously listed "Loading" under Outbound's owned column and "Loading/unloading" under Yard's owned column — the same dual-ownership pattern as Appointment (A6) and Dock (A7), on the Outbound/Yard boundary instead of the Inbound/Yard boundary.
- **Rationale:** Consistent with A6/A7 — Yard owns all physical, dock/vehicle-side activity; Inbound and Outbound own the business workflows that depend on it.
- **Impacted bounded contexts:** Yard (owner), Outbound (reference), Inbound (reference, for unloading during receipt).
- **Impacted entities:** Loading/Unloading (Yard-owned; previously undefined in `core-entities.md` — see Open Domain Questions).
- **API/event implications:** Outbound's Dispatch workflow calls/references Yard's Loading completion rather than recording its own Loading event as authoritative.
- **Requires ADR:** No — corrected directly in `bounded-contexts.md` (Phase 3).
- **Status:** Approved.

### A9 — Return Authorization: First-Class Entity

- **Decision ID:** A9
- **Decision:** Return Authorization is a first-class domain entity, not represented as a "negative order." Initial ownership is Outbound, subject to revision once the final return workflow is designed.
- **Current state:** Previously only described in prose (`bounded-contexts.md` §9); no entity definition existed.
- **Rationale:** A "negative order" overload would conflate two different lifecycles (forward fulfillment vs. reverse logistics) inside one entity's state machine, increasing ambiguity rather than reducing entity count — the same anti-overengineering principle (CLAUDE.md §28) cuts the other way here, favoring clarity over reuse.
- **Impacted bounded contexts:** Outbound (initial owner), Inbound (Return Receipt, reusing GRN), Inventory (disposition-driven commands).
- **Impacted entities:** Return Authorization (new).
- **API/event implications:** A new command surface for creating/approving a Return Authorization; its completion references the original Shipment/Order, and downstream Return Receipt (Inbound) references the Return Authorization by ID.
- **Requires ADR:** No — the entity's existence is approved; its detailed lifecycle is a Business Decision (see B-section) and remains partially open.
- **Status:** Approved (entity exists, owned by Outbound); lifecycle detail pending business input.

### A10 — Inventory Ledger: Transaction Is Authoritative, Balance Is a Projection

- **Decision ID:** A10
- **Decision:** Inventory Transaction is the authoritative, immutable inventory ledger. Inventory Balance is a derived projection/read model, never written directly. **This decision explicitly does not state that Inventory Transaction is automatically the aggregate root.** Aggregate boundaries for Inventory mutation (i.e., what unit of consistency a single command must enforce atomically — per-LPN, per-Product+Location+Lot stream, or some other partitioning) remain an open DDD decision and must be determined from command consistency, concurrency, and invariant requirements during detailed design.
- **Current state:** The Transaction-is-source-of-truth / Balance-is-derived relationship is already consistently stated across `domain-model.md`, `core-entities.md`, and `data-architecture.md`. What was previously missing (and is corrected by this decision) is an unwarranted implicit assumption that Transaction is automatically "the aggregate" in the DDD sense.
- **Rationale:** Declaring an aggregate boundary prematurely, before command-level concurrency and invariant analysis, risks locking in a partitioning scheme (e.g., "one aggregate per LPN") that doesn't actually hold once real command patterns are analyzed (e.g., a single Adjustment command might need to atomically touch multiple LPNs in one Location during a cycle count).
- **Impacted bounded contexts:** Inventory.
- **Impacted entities:** Inventory Transaction, Inventory Balance.
- **API/event implications:** None yet — aggregate boundary is an internal design concern that does not change the external command/event contracts already documented.
- **Requires ADR:** Yes — see `docs/adr/002-inventory-consistency-boundary.md`.
- **Status:** Approved (ledger-vs-projection relationship); aggregate-boundary determination itself is Deferred (see Part 4).

### A11 — Inventory Reversal: Conceptual Relationship Only

- **Decision ID:** A11
- **Decision:** Inventory Transaction conceptually supports an explicit relationship to the transaction it reverses or corrects, using terminology such as `reverses_transaction_id`. No database schema is implemented at this stage.
- **Current state:** No such relationship previously existed even conceptually; corrections/reversals were only reconstructable informally.
- **Rationale:** CLAUDE.md §17 requires audit records to be traceable and not casually alterable; without an explicit link, an auditor cannot programmatically prove two transactions are related as error-and-correction, only infer it manually.
- **Impacted bounded contexts:** Inventory.
- **Impacted entities:** Inventory Transaction (conceptual field addition, not yet a schema commitment).
- **API/event implications:** A future `ReverseTransaction`-style command (or a `reverses_transaction_id` parameter on `AdjustInventory`) will need this relationship; not specified further at this stage.
- **Requires ADR:** No — conceptual only; a schema-level ADR would be premature before physical database design begins.
- **Status:** Approved at the conceptual level; physical schema is Deferred (see Part 4).

### A12 — Split/Merge: Conceptual Domain Operations

- **Decision ID:** A12
- **Decision:** The inventory model conceptually supports explicit split and merge operations, needed to preserve genealogy through repacking, case-break, consolidation, deconsolidation, cross-docking, and other handling-unit transformations. These are documented as domain operations and transaction concepts; physical schema fields (e.g., an exact linkage field shape) are not finalized at this stage.
- **Current state:** No split/merge concept previously existed; the Inventory Transaction type set (`receipt|putaway|pick|pack|ship|adjustment|transfer|count|hold|release`) had no representation for these operations, meaning genealogy silently broke for any repack/cross-dock scenario.
- **Rationale:** These operations are common in 3PL warehousing (explicitly in CLAUDE.md's Inbound/Outbound scope via cross-docking-adjacent flows) and without them, the traceability chain required by CLAUDE.md §11 cannot be honored across a split/merge event.
- **Impacted bounded contexts:** Inventory (owner of the resulting transactions), Inbound/Outbound (initiators, e.g., a cross-dock split during receiving, a consolidation during packing).
- **Impacted entities:** Inventory Transaction (conceptually gains `split`/`merge` as recognized operation types, with source/target LPN or Lot linkage), LPN/HU (parent/child or lineage relationship already partially present via `parent_lpn_id`, needs reconciling with A2's Pallet-containment direction — see `docs/adr/006-inventory-split-merge-genealogy.md`).
- **API/event implications:** New conceptual commands, e.g., `SplitInventory`, `MergeInventory`; corresponding post-commit events (e.g., `InventorySplit`, `InventoryMerged`) following the same command-then-event pattern as all other Inventory mutations (`bounded-contexts.md` §5).
- **Requires ADR:** Yes — see `docs/adr/006-inventory-split-merge-genealogy.md`.
- **Status:** Approved at the conceptual/domain-operation level; physical schema is Deferred (see Part 4).

### A13 — Event Authority: One Authoritative Source Per Business Fact

- **Decision ID:** A13
- **Decision:** Downstream consumers must not independently derive the same business fact from two event streams. For each business fact, exactly one event source is authoritative for a given consumer purpose. This rule applies generally; the specific mapping for Billing (the highest-risk consumer) is addressed separately under B9, since it requires business input on the billable-event-type list.
- **Current state:** Previously, Inventory's post-commit events (e.g., `InventoryReceived`) and the initiating context's workflow-completion events (e.g., `GRNCompleted`) could both be consumed for the same underlying fact with no documented routing rule — risking double-derivation (most acutely in Billing).
- **Rationale:** Without this rule, nothing prevents a future consumer from subscribing to both streams and double-counting or double-triggering side effects for one physical occurrence.
- **Impacted bounded contexts:** All — this is a platform-wide integration rule, most consequential for Billing, Reporting, Documents, and Labels.
- **Impacted entities:** None directly (a rule about event consumption, not a data model change).
- **API/event implications:** Every new event-consuming integration must document which event stream (Inventory's post-commit events, or the initiating context's workflow-completion events) it treats as authoritative for its purpose, at design time — not left to consumer discretion at implementation time.
- **Requires ADR:** Yes — see `docs/adr/007-event-authority-and-billing.md`.
- **Status:** Approved as a general rule; the concrete per-fact mapping for Billing is a Business Decision (B9).

### A14 — Event Causation: Conceptual Envelope Fields

- **Decision ID:** A14
- **Decision:** Event envelopes conceptually support `event_id`, `correlation_id`, and `causation_id` — the latter establishing the causal link between a command/event and the downstream event(s) it triggers. No implementation technology is chosen.
- **Current state:** `correlation_id` was already required per CLAUDE.md §21's observability requirement; `causation_id` did not exist, leaving no way to prove that, e.g., an `InventoryReceived` event and a `GRNCompleted` event both trace back to the same originating `RecordReceipt` command.
- **Rationale:** Directly supports A13 — without a causation link, "one authoritative source per fact" is a documentation-only rule with no way to verify it was followed after the fact; with it, an auditor or a debugging engineer can reconstruct the causal chain.
- **Impacted bounded contexts:** All contexts that publish events.
- **Impacted entities:** None (an event-envelope concern, not a domain entity).
- **API/event implications:** Every event and, where applicable, every command carries these three conceptual fields; exact serialization/transport is a technology decision, not made here.
- **Requires ADR:** No — captured as an amendment to `docs/architecture/event-architecture.md` (Phase 3).
- **Status:** Approved.

### A15 — Cold Chain Impact Analysis: Persistable Record

- **Decision ID:** A15
- **Decision:** Impact Analysis (the correlation of a Temperature Reading/Excursion against affected Inventory) is a persistable/retrievable business record, not only an ephemeral calculation. Retention requirements remain a business/compliance decision (see B10).
- **Current state:** Previously described only as an activity; no persisted record existed.
- **Rationale:** CLAUDE.md §13 and §17 require cold-chain audit trail and general auditability; a compliance audit (e.g., for a pharma customer) needs to retrieve *what was determined affected and when*, not just the current Excursion/Hold state.
- **Impacted bounded contexts:** Cold Chain (owner), Inventory (referenced entities within the record).
- **Impacted entities:** Impact Analysis (new persisted entity, previously only conceptual).
- **API/event implications:** No new command beyond persisting the result of the existing Impact Analysis activity; no new event required beyond what already exists for Excursion handling.
- **Requires ADR:** No — captured directly in `cold-chain-architecture.md` and `core-entities.md` (Phase 3).
- **Status:** Approved (that it must be persisted); retention duration is Business Decision B10.

### A16 — Warning-Level Cold Chain Event

- **Decision ID:** A16
- **Decision:** A distinct `TemperatureWarningRaised` event is added to the event catalogue for a Warning-threshold breach that has not yet escalated to a full Excursion.
- **Current state:** Temperature Range already includes a `warning_threshold` field (present since the original Cold Chain modeling pass), but no corresponding event existed to signal that threshold's breach — a documentation gap surfaced while building `docs/architecture/event-catalogue.md`.
- **Rationale:** This is a non-controversial, additive completion of an already-approved field's intended purpose (a warning threshold implies a warning signal), not a new business rule — it introduces no new business behavior, only names the event that the existing `warning_threshold` field was always meant to support.
- **Impacted bounded contexts:** Cold Chain.
- **Impacted entities:** None (event-only addition).
- **API/event implications:** New event `TemperatureWarningRaised`, documented in `docs/architecture/event-catalogue.md` §D.
- **Requires ADR:** No.
- **Status:** Approved.

---

## 2. Business Decisions Required

These cannot be made architecturally. Each includes the question, the material options, and the contexts/entities affected. **None of these has been decided by this pass** — they are documented for product-owner review, not resolved.

### B1 — Mixed-SKU LPN/HU

- **Decision ID:** B1
- **Question:** Can a single LPN/HU contain multiple SKUs?
- **Current state:** LPN/HU today has single `product_id`/`lot_id`/`qty` fields, implicitly disallowing mixed content — but this was never stated as a deliberate rule.
- **Option A — Single-SKU LPN/HU:** Current shape. Simpler schema, simpler Inventory Balance aggregation, simpler label content (one SKU per label). Cannot represent a mixed pallet or a consolidated multi-SKU carton without decomposing it into multiple child LPN/HUs under a Pallet (per A2) — which works, provided every "container" that must hold mixed content is modeled at the Pallet level, never at the LPN/HU level.
- **Option B — Container header + content lines:** LPN/HU becomes a header entity with one or more content lines (Product, Lot/Batch, Serial(s), Quantity). Supports mixed-SKU cartons/pallets directly at the LPN/HU level, matching how some parcel-consolidation and retail-distribution operations pack goods. Materially larger schema change — Inventory Balance, Inventory Transaction, and every command referencing "the LPN's product/lot/qty" must be reworked to reference a content line instead.
- **Business impact:** Determines whether mixed-content cartons/pallets are representable at all without Pallet-level workarounds, and what customers/warehouses can actually be onboarded without a follow-on schema migration.
- **Technical impact:** This decision **materially affects Inventory, Outbound, Packing, Labels, Documents, Reporting, and Billing** — the content-line shape (if chosen) propagates into every downstream read model and label/document template that currently assumes one product per LPN.
- **Impacted bounded contexts:** Inventory (owner), Outbound (Packing/Cartonization), Labels, Documents, Reporting, 3PL/Billing.
- **Impacted entities:** LPN/HU, Inventory Balance, Inventory Transaction.
- **Requires ADR:** Yes — `docs/adr/003-container-model-lpn-hu.md` documents the options; decision is PENDING business input.
- **Status:** Pending business decision.

### B2 — Mixed-Lot LPN/HU

- **Decision ID:** B2
- **Question:** Can one LPN/HU contain inventory from multiple lots/batches?
- **Relationship to B1:** This is the same structural question as B1 applied to Lot/Batch instead of Product — if Option B (content lines) is adopted for B1, mixed-lot support is essentially free (a content line already carries its own `lot_id`); if Option A (single-SKU) is retained, mixed-lot content within one LPN/HU is equally disallowed, for the same reason. **These two decisions should be made together, not independently**, since a "yes" to B2 without a "yes" to B1 (or vice versa) produces an inconsistent content-line design.
- **Business impact:** Affects replenishment top-off (adding newer stock to a partially-picked pick-face LPN) and damaged-goods consolidation scenarios.
- **Technical impact:** Same content-line schema change as B1; FEFO/FIFO allocation logic must also account for multiple lots coexisting in one container if approved.
- **Impacted bounded contexts:** Same as B1.
- **Impacted entities:** Same as B1.
- **Requires ADR:** Yes — same ADR as B1 (`003-container-model-lpn-hu.md`).
- **Status:** Pending business decision (bundled with B1).

### B3 — Lot vs. Batch

- **Decision ID:** B3
- **Question:** Are Lot and Batch one traceability concept with configurable per-tenant terminology, or genuinely distinct concepts that must be tracked separately (e.g., a supplier-assigned Lot vs. an internally-assigned Batch from a repack)?
- **Current state:** Modeled as one hyphenated concept ("Lot/Batch") with no configurable terminology and no possibility of tracking both simultaneously for one physical instance.
- **Option A — One concept, configurable label:** Simplest; a per-tenant display-label setting ("Lot" vs. "Batch") with no schema change. Cannot represent "this internal Batch was repacked from these two supplier Lots" as a first-class relationship.
- **Option B — Two distinct, linked concepts:** A Batch entity that references one or more source Lots (or vice versa, depending on which industry's terminology is "outer"). Needed if any target customer requires this two-level traceability (common in food/pharma manufacturing-adjacent 3PL).
- **Business impact:** Determines whether the platform can serve manufacturing-adjacent or heavy-repack customers without a follow-on data model change.
- **Technical impact:** Option B requires a new relationship (and possibly a new entity) in Inventory; Option A is a configuration-layer change only.
- **Explicit instruction honored:** This decision is **not** collapsed permanently by this pass — Lot/Batch remains modeled as today (one concept) only provisionally, pending this decision.
- **Impacted bounded contexts:** Inventory, Master Data (terminology configuration), Reporting, Documents.
- **Impacted entities:** Lot/Batch.
- **Requires ADR:** Yes — see `docs/adr/004-lot-batch-traceability.md`.
- **Status:** Pending business decision.

### B4 — Reservation vs. Allocation

- **Decision ID:** B4
- **Question:** Does the business require a two-stage `Order → soft Reservation → hard Allocation → Pick` lifecycle, or is direct allocation at wave/release time sufficient?
- **Current state:** Combined into one "Allocation/Reservation" entity and one command (`AllocateForOrderLine`), executed at wave-release time.
- **ATP (Available-to-Promise) implications:** Without an early Reservation stage, order-entry-time availability checks can only read a stale, non-binding projection (per `bounded-contexts.md` §11's explicit rule that Outbound's availability projection is never authoritative for commitment) — meaning the system cannot *promise* stock at order-entry time, only estimate it. If the business model requires a firm promise before wave release (e.g., e-commerce same-day-ship guarantees), a two-stage model is likely necessary.
- **Customer-promise implications:** A two-stage model lets a CSR or e-commerce checkout flow hold stock against an order immediately, reducing the risk of accepting an order that can't be fulfilled; a single-stage model defers that risk-check to wave-release time, which may be hours later.
- **Concurrency implications:** Two stages introduce a window between soft Reservation and hard Allocation where reserved-but-not-yet-allocated stock must still be excluded from other orders' availability calculations, adding a state (and a release/expiry mechanism for abandoned Reservations) that a single-stage model avoids entirely.
- **Operational implications:** A two-stage model needs an explicit Reservation-expiry/cancellation policy (what happens to a Reservation that's never converted to an Allocation); a single-stage model has no such lifecycle to manage.
- **Business impact:** Directly affects customer-facing order-acceptance behavior and the accuracy of any "in stock" signal shown before wave release.
- **Technical impact:** A second command and state (`ReserveForOrderLine` distinct from `AllocateForOrderLine`) and a transition/expiry mechanism between them.
- **Impacted bounded contexts:** Outbound (intent), Inventory (authoritative state for both stages).
- **Impacted entities:** Allocation/Reservation (would split into two related entities/states if Option B is chosen).
- **Requires ADR:** Yes — see `docs/adr/005-reservation-vs-allocation.md`.
- **Status:** Pending business decision.

### B5 — Shared Warehouses

- **Decision ID:** B5
- **Question:** Confirm shared-warehouse operation (one Warehouse serving multiple Customers) as the product model, given the stated 3PL scope.
- **Current state:** Unresolved in the documentation, flagged repeatedly across `multi-tenancy.md` §6, `domain-model.md` §2/§12, and prior review passes.
- **Recommended and documented product model:** Shared warehouses — one Warehouse may serve multiple Customers. Customer ownership therefore cannot be represented solely by a `customer_id` on Warehouse; it must be expressed at the Location and/or Inventory-instance level (already partially true, per A5 and the existing `customer_id` fields on Inventory Balance/Transaction/LPN/Pallet). Inventory, Locations, Zones, and operational policies must all support customer segregation where required (see B6).
- **Business impact:** This is the foundational assumption behind the entire 3PL product positioning (CLAUDE.md §1). A "dedicated-only" model would materially narrow the addressable market described in CLAUDE.md.
- **Technical impact:** Affects Warehouse schema (`customer_id` nullability), every Location/Zone-level segregation rule (B6), and any report/query that might otherwise assume one Warehouse = one Customer.
- **Marked as:** Documented as the recommended product model per this instruction; **final customer/business confirmation is pending** — this is not treated as fully approved despite being the clear architectural recommendation, because it is ultimately a product-positioning decision, not a purely technical one.
- **Impacted bounded contexts:** Master Data, Inventory, all operational contexts.
- **Impacted entities:** Warehouse, Zone, Location.
- **Requires ADR:** Yes — see `docs/adr/001-shared-warehouse-model.md`.
- **Status:** Pending final business confirmation (architecturally recommended).

### B6 — Location Segregation

- **Decision ID:** B6
- **Question:** Can inventory belonging to different Customers coexist in the same Location?
- **Option A — Always segregated:** Simpler enforcement, lower storage density/efficiency. Likely required by some regulated customers (pharma/food) regardless of the general policy.
- **Option B — Always commingled:** Higher storage efficiency, weaker segregation guarantee — likely unacceptable for at least some target customer segments.
- **Option C — Configurable by warehouse/zone/location (recommended):** A policy flag at Warehouse/Zone/Location level, enforced by Inventory's `RecordPutaway`/`MoveInventory` commands, with a platform-level hard safety constraint (e.g., a Location flagged "segregated" can never be violated regardless of any other configuration) as a backstop.
- **Business impact:** Affects storage density/efficiency trade-offs and contractual compliance for customers requiring guaranteed segregation.
- **Technical impact:** A configuration flag plus a validation rule in the relevant Inventory commands; low technical cost regardless of which option is chosen, but the *default* value of the flag and which customer segments require it is a business call.
- **Impacted bounded contexts:** Master Data (Location/Zone configuration), Inventory (enforcement).
- **Impacted entities:** Location, Zone (new configuration attribute), Inventory Balance/Transaction (validation point).
- **Requires ADR:** No — a configuration decision, not an architectural structure decision; captured in `domain-decisions.md` and cross-referenced from `multi-tenancy.md`.
- **Status:** Pending business decision (architecture recommends Option C).

### B7 — Repair

- **Decision ID:** B7
- **Question:** Is Repair simply an Inventory Hold/Quarantine reason, or does the business require a multi-step repair workflow (e.g., sent to a third-party vendor, partial-quantity repair, repair cost tracking)?
- **Default recommendation:** Hold/Quarantine reason (no new entity) until a concrete workflow requirement exists.
- **Business impact:** Affects whether repair is a simple "off-limits until resolved" state or a trackable operational process with its own SLA/cost/vendor implications.
- **Technical impact:** Minimal if a Hold reason; a full workflow entity would need its own owning-context decision (currently unassigned even conceptually).
- **Impacted bounded contexts:** Inventory (Hold/Quarantine, either way); Returns workflow (Outbound/Inbound) if a full workflow is required.
- **Impacted entities:** Hold/Quarantine (no change if default is kept); a new Repair entity if a workflow is required.
- **Requires ADR:** No — the default recommendation is documented and adopted as the working assumption; revisit if a concrete requirement surfaces.
- **Status:** Pending business decision (default: Hold/Quarantine reason, no new entity, until proven otherwise).

### B8 — RTV (Return-to-Vendor)

- **Decision ID:** B8
- **Question:** Should Shipment support a generic destination Party type (Customer, Supplier, Other authorized destination) to represent RTV, reusing the existing Outbound Shipment/Loading/Dispatch/Manifest mechanics — or should RTV be a parallel structure?
- **Current state:** The Outbound model is Customer-shaped; RTV (an outbound movement of previously-received goods back to a Supplier) cannot currently be expressed without either overloading Order or introducing a new concept.
- **Preferred direction (not yet finalized):** Reuse via a generic destination Party on Shipment, rather than a parallel RTV architecture — consistent with avoiding unnecessary duplication (CLAUDE.md §28). Consequences to weigh: if Shipment's destination becomes generic, every downstream consumer of Shipment (Billing, Reporting, Documents, Labels) must be able to distinguish RTV shipments from customer shipments via a type/party field, or risk misclassifying them (e.g., in a report or an invoice line).
- **Business impact:** Affects whether RTV shipments appear in the same operational views as customer shipments, and how RTV is billed/reported (3PL contracts commonly bill RTV differently from customer dispatch).
- **Technical impact:** Generalizing Shipment's destination field is lower effort than a parallel entity, but requires every consumer to be updated to branch on party type where the distinction matters.
- **Impacted bounded contexts:** Outbound (Shipment), Inbound (originating receipt reference), 3PL/Billing (differentiated billing).
- **Impacted entities:** Shipment.
- **Requires ADR:** No stand-alone ADR requested by name for RTV specifically; it is addressed within the general container/returns discussion where relevant, and remains tracked here as its own line item since it was not assigned one of the seven named ADRs.
- **Status:** Pending business decision (architecture prefers reuse over a parallel structure, not yet finalized).

### B9 — Billing Event Definitions

- **Decision ID:** B9
- **Question:** For each billable operational fact (receiving, putaway, storage, picking, packing, dispatch, returns, VAS, cold storage, and other contractual services), what is the authoritative operational event Billing consumes?
- **Current state:** `event-architecture.md` shows Billing consuming both Inventory's post-commit events and the initiating contexts' workflow-completion events without a documented per-fact mapping — the exact risk A13 warns against.
- **Business impact:** Directly affects invoice accuracy; an unresolved mapping risks double-billing or under-billing a customer.
- **Technical impact:** A per-billable-event-type mapping table is a small design artifact once the business defines the list, but the list itself — and which operational fact each item is billed against — is a 3PL commercial/contractual decision, not derivable from the domain model alone.
- **Impacted bounded contexts:** 3PL/Billing (consumer), all operational contexts (event sources).
- **Impacted entities:** Billable Event.
- **Requires ADR:** Yes — see `docs/adr/007-event-authority-and-billing.md` (shared with A13's general rule).
- **Specific sub-item surfaced while drafting `docs/architecture/event-catalogue.md` §H:** Packing does not cleanly fit either the "Inventory post-commit event" or "workflow-completion event" default heuristic — some packing operations produce an Inventory Transaction (a repack), others do not. This ambiguity is documented in the event catalogue's mapping table as an explicit open cell, not silently resolved either way; B9's eventual resolution must address it specifically.
- **Status:** Pending business decision.

### B10 — Cold Chain Retention

- **Decision ID:** B10
- **Question:** How long must temperature readings, excursions, alerts, impact analyses, quarantine decisions, and related audit evidence remain retrievable?
- **Current state:** No retention period is specified anywhere; `data-architecture.md` §6 and `cold-chain-architecture.md` §9 both flag this as open.
- **Business impact:** Directly affects regulatory defensibility for pharma/food customers subject to specific retention mandates (which vary by jurisdiction and product class) and affects storage cost/volume planning.
- **Technical impact:** Retention period informs (but does not by itself require choosing) storage technology and archival/purge job design — no technology is selected here.
- **Explicit instruction honored:** No regulatory retention period is invented by this pass.
- **Impacted bounded contexts:** Cold Chain, Inventory (Hold/Quarantine audit trail), platform-wide audit infrastructure.
- **Impacted entities:** Temperature Reading, Excursion, Alert, Impact Analysis, Hold/Quarantine, Audit Record.
- **Requires ADR:** No — a compliance parameter, not a structural decision; once supplied, it constrains (but doesn't itself decide) a future data-lifecycle/archival ADR.
- **Status:** Pending business/compliance decision.

---

## 3. Open Domain Questions

These cannot yet be resolved — either because they require business input not yet captured above as a discrete decision, or because they require further analysis (e.g., `docs/domain/container-model.md`) before a recommendation can even be formed. **None of these is to be treated as an assumed requirement.**

- Maximum practical LPN/HU nesting depth (bounded vs. unbounded — see `docs/domain/container-model.md`).
- Whether mixed-SKU and mixed-lot containers are allowed (formalized as B1/B2 above, but the *degree* — e.g., mixed-SKU only within a Pallet vs. within a single LPN/HU — needs further scenario analysis).
- Whether loose inventory (A4 enables it architecturally) is actually common in target warehouse types, or a rarely-used edge case.
- Whether LPN/HU terminology needs tenant-specific display configuration (independent of the A1 unified-concept decision — a labeling question, not a structural one).
- Whether Lot and Batch must be independently traceable (formalized as B3, pending the deeper "how many customers actually need this" analysis).
- Whether Serial must directly reference its current LPN/HU (a modeling gap identified in the prior domain review — not yet decided whether to add a direct pointer or continue deriving it from the Transaction ledger).
- Whether Warehouse has customer scope, facility-only scope, or both depending on deployment (related to B5 but distinct — B5 is the product-model recommendation; this question is about whether the *field* should be a hard constraint or a soft/nullable one even after B5 is confirmed).
- Customer segregation at Zone/Location level — the *default* policy value and which customer segments require it (B6 covers the mechanism; this is the policy content).
- Reservation lifecycle detail (expiry, cancellation, conversion rules) — contingent on B4's outcome.
- Allocation lifecycle detail (partial allocation handling, re-allocation on failure) — contingent on B4's outcome and not fully specified even for the current single-stage model.
- RTV lifecycle detail (approval steps, carrier/manifest handling parity with customer shipments) — contingent on B8's outcome.
- Return inspection/disposition workflow detail (who approves a disposition decision, what evidence is captured) — A9 establishes Return Authorization as an entity; the full workflow around it is not yet specified.
- Repair workflow detail — contingent on B7's outcome.
- Cartonization requirements (dimensional/weight optimization logic, packing algorithms) — not modeled at all yet; flagged as a genuine gap under A3.
- Palletization requirements (build-pallet rules, mixed-pallet construction logic) — related to B1/B2 and `docs/domain/container-model.md`.
- Cross-docking requirements (direct inbound-to-outbound flow bypassing putaway) — referenced narratively (A12, Returns/RTV) but not modeled as its own workflow.
- Repacking/case-break requirements (the operational triggers and rules for when a split/merge, per A12, is initiated) — A12 establishes the *capability* conceptually; the *business rules* for when/how it's triggered are not yet defined.
- **SLA and VAS entity definitions** (surfaced in the domain-model review and restated while building `docs/architecture/document-catalogue.md`'s SLA report entry): CLAUDE.md §4 names both under the 3PL context, but neither has an attribute-level entity definition anywhere in `docs/domain/core-entities.md`. Not resolved by this pass.
- **Sensor telemetry-gap detection** (surfaced while building `docs/domain/lifecycle-specifications.md` §5 Cold Chain exceptions): a sensor that stops reporting entirely (as opposed to reporting an out-of-range value) is not itself an Excursion and has no defined detection/alerting mechanism. Not resolved by this pass.
- **Cross-customer inventory ownership-transfer command** (surfaced while drafting `docs/domain/domain-invariants.md` Invariant 21): no command in `docs/api/command-catalogue.md` currently allows an authorized, explicit transfer of inventory ownership from one Customer to another (as distinct from the prohibition on *unauthorized* transfer, which is settled). Whether such a command should exist at all — and if so, under what business circumstances (e.g., a customer-to-customer sale of goods stored in the same warehouse) — is not resolved by this pass and is not assumed to be a requirement.
- **Return-originated receipt sub-typing** (restated from the prior domain review while building `docs/domain/lifecycle-specifications.md` §6): a return receipt currently reuses the standard `receipt` Inventory Transaction type with no sub-type tag distinguishing it from an ordinary inbound receipt, weakening returns-specific reporting/billing. Not resolved by this pass.

---

## 4. Deferred Decisions

These are consciously postponed — not because they are unimportant, but because they depend on decisions above being resolved first, or because they are physical/technology-level details explicitly out of scope for the current architecture-discovery stage (per this task's instructions).

- **Physical schema for Inventory Transaction reversal (A11):** The conceptual `reverses_transaction_id` relationship is approved; exact field type, nullability constraints, and index strategy are deferred to database design.
- **Physical schema for split/merge (A12):** The conceptual domain operations are approved; exact transaction-type enum values, linkage field shape (single parent vs. multi-source array), and whether split/merge produce one transaction or a paired set are deferred to database design.
- **Aggregate boundary determination for Inventory (A10):** Explicitly deferred pending command-level concurrency and invariant analysis — see `docs/adr/002-inventory-consistency-boundary.md`.
- **Content-line schema shape for LPN/HU (B1/B2), if approved:** Exact field-level design deferred until the business decision itself is made — see `docs/domain/container-model.md`.
- **Dock Assignment and Loading/Unloading entity attribute-level definitions (A7, A8):** Ownership is resolved; the entities themselves still need attribute-level definitions in `core-entities.md`, deferred to a follow-up documentation pass since it is additive, not corrective.
- **Event envelope serialization/transport for `causation_id` (A14):** Conceptual field is approved; transport-level implementation is a technology decision, out of scope here.
- **Cold-chain data archival/purge mechanism:** Depends on B10's retention period; the mechanism itself is a technology/infrastructure decision, out of scope here.
- **Database-layer tenant isolation mechanism** (row-level security vs. schema-per-tenant vs. application-only): Already tracked in `docs/adr/architecture-decisions-pending.md` (database decision) — not duplicated here, cross-referenced only.
- **All technology selections** (database, broker, cache, reporting engine, label engine, IoT platform, frontend/backend frameworks): Out of scope for this entire documentation pass, per instruction; tracked in `docs/adr/architecture-decisions-pending.md`.
