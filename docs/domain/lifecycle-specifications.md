# Domain Lifecycle Specifications

Source: CLAUDE.md, `docs/domain/bounded-contexts.md`, `docs/domain/domain-model.md`, `docs/domain/core-entities.md`, `docs/domain/domain-decisions.md`. This document defines the state/lifecycle model for the seven core workflows. It is conceptual — no database schema, state-machine library, or workflow engine is chosen here.

**Conventions used throughout:**
- **Owner context** — the bounded context authoritative for this lifecycle's state (per `docs/domain/bounded-contexts.md`).
- **Authoritative vs. projection** — whether the state described is the source of truth (only Inventory's own lifecycle is authoritative for inventory state; others are business-process lifecycles authoritative for their own workflow, but must call Inventory's command API for any inventory-affecting step, per `docs/domain/bounded-contexts.md` §5).
- **Tenant/customer/warehouse scope** — every entity in every lifecycle below is scoped by `tenant_id` and, where applicable, `customer_id`/`warehouse_id`, per CLAUDE.md §5 and `docs/domain/domain-decisions.md` A5. This is not repeated per-state below except where scope changes mid-lifecycle (e.g., RTV).
- **Audit requirements** — every state transition on an authoritative lifecycle produces an Audit Record (who/what/when/tenant/warehouse/previous-new value/source/correlation ID/reason) per CLAUDE.md §17; this is stated once per lifecycle rather than repeated per transition, except where a transition has a distinct audit requirement (e.g., adjustments require `reason`).
- **B1–B10 dependency** — flagged inline wherever a lifecycle's detail depends on a pending business decision from `docs/domain/domain-decisions.md`. Where flagged, the described lifecycle is the working model under the *current* single-content, single-stage assumptions and may change if the referenced decision resolves differently.

---

## 1. Inbound

**Owner context:** Inbound (workflow); Inventory (authoritative for any inventory-affecting sub-step, per `docs/domain/bounded-contexts.md` §5). Yard (authoritative for Appointment/Dock Assignment/Loading-Unloading, per A6/A7).
**Authoritative vs. projection:** Inbound's own workflow state (PO/ASN/GRN status) is authoritative for Inbound. Any inventory state produced along the way (LPN/HU creation, Location assignment) is authoritative only within Inventory, reached via command calls — Inbound never owns that state.
**Tenant/customer/warehouse scope:** PO/ASN scoped to `customer_id` (goods owner) and `tenant_id`; Receiving Session/GRN additionally scoped to `warehouse_id` once a receiving warehouse is determined.

### States

| Entity | States |
|---|---|
| PO | Draft → Open → Partially Received → Received → Closed \| Cancelled |
| ASN | Created → Expected → In Transit (optional) → Arrived → Closed \| Cancelled |
| Appointment (Yard-owned, referenced) | Requested → Scheduled → Confirmed → Checked-In → Completed \| No-Show \| Cancelled |
| Receiving Session | Opened → In Progress → Completed → Closed |
| GRN | Draft → Completed → Closed |
| LPN/HU (Inventory-owned, referenced) | Created → Putaway → (see Inventory lifecycle) |

### Transitions

| Step | From → To | Command | Owner | Events Emitted (after commit) | Notes |
|---|---|---|---|---|---|
| PO/expected receipt | (none) → Draft/Open | `CreatePurchaseOrder` (Master Data/Inbound intake, from ERP or manual) | Inbound | `PurchaseOrderCreated` | Not inventory-affecting; no Inventory command involved |
| ASN | Open PO → ASN Created | `CreateASN` | Inbound | `ASNCreated` | May reference PO or be ad hoc; partial-PO ASN is an existing assumption (`domain-model.md` §4) |
| Appointment | ASN Created → Appointment Requested/Scheduled | `ScheduleAppointment` | **Yard** (Inbound calls Yard's API — A6) | `AppointmentScheduled` (Yard-owned event) | Inbound references, does not own |
| Vehicle arrival | Appointment Confirmed → Checked-In | `RegisterVehicleArrival` (Yard) | Yard | `VehicleArrived` | See Yard lifecycle (§4) for full detail |
| Dock assignment | Checked-In → Dock Assigned | `AssignDock` (Yard) | Yard | `DockAssigned` | References Master-Data-owned Dock/Door resource (A7) |
| Unloading | Dock Assigned → Unloading In Progress → Unloading Complete | `RecordUnloading` (Yard) | Yard | `UnloadingCompleted` | Physical activity; precedes Pre-Tally |
| Pre-tally | Unloading Complete → Pre-Tally In Progress → Pre-Tally Complete | `RecordPreTally` | Inbound | `PreTallyCompleted` | Physical count before formal receipt; not yet an Inventory Transaction |
| Receiving | Pre-Tally Complete → Receiving Session In Progress | `RecordReceipt` **(Inventory command, called by Inbound)** | **Inventory** (authoritative) | `InventoryReceived` (Inventory post-commit) + `ReceivingRecorded` (Inbound workflow event, optional) | This is the first inventory-affecting step; Inbound's Receiving Session status remains In Progress until GRN completion |
| Inspection | Receiving recorded → Quality Inspection In Progress → Passed/Failed/Hold | `RecordQualityInspection` | Inbound | `QualityInspectionCompleted` | Failed/Hold outcome may trigger `ApplyQuarantine` (Inventory command) before GRN completes |
| GRN | Inspection Passed (or Hold-with-partial-accept) → GRN Draft → GRN Completed | `CompleteGRN` | Inbound | `GRNCompleted` (Inbound workflow event) | Per A13/event-authority rule: `GRNCompleted` and `InventoryReceived` are two distinct, causally-linked facts — see `docs/architecture/event-catalogue.md` |
| LPN/HU creation | (part of `RecordReceipt`) | `CreateLPN` (Inventory, invoked as part of/alongside `RecordReceipt`) | **Inventory** | `LPNCreated` | LPN/HU instance is Inventory-owned from creation (A1) |
| Putaway | LPN Created/Staged → Putaway In Progress → Putaway Complete | `RecordPutaway` **(Inventory command)** | **Inventory** | `InventoryPutAway` (Inventory) + `PutawayCompleted` (Inbound workflow event) | Location assignment committed by Inventory only |
| Completion | Putaway Complete (all GRN lines) → Receiving Session Closed → PO Closed/Partially Received | (workflow completion, no new command) | Inbound | `ReceivingSessionClosed` | PO remains Open if partial |

### Exceptions

| Exception | Handling |
|---|---|
| ASN no-show / vehicle never arrives | Appointment → No-Show (Yard); ASN remains Expected or is manually cancelled; no inventory impact |
| Quantity discrepancy at pre-tally vs. ASN | Recorded on Pre-Tally record; does not block `RecordReceipt` but is carried into GRN as a discrepancy note — discrepancy reporting detail is in `docs/architecture/document-catalogue.md` |
| Quality inspection failure | Received quantity still recorded via `RecordReceipt` (goods physically exist), but `ApplyQuarantine` is called before/at GRN completion so the inventory is never allocatable |
| Partial GRN / multiple GRNs per ASN | Existing assumption (`domain-model.md` §4) — each GRN independently calls `RecordReceipt`/`RecordPutaway` for its own lines |
| `RecordReceipt` command failure (validation, concurrency) | Receiving Session remains In Progress; GRN cannot complete; per CLAUDE.md §22, error is logged/classified/surfaced, not silently retried blindly |

### Audit

Every `RecordReceipt`, `RecordPutaway`, `ApplyQuarantine`, and GRN completion produces an Audit Record (CLAUDE.md §17). Receiving Session/GRN status changes are audited at the Inbound level; Inventory Transactions are separately audited at the Inventory level (see §2 below) — the two audit trails are correlated via `correlation_id`/`causation_id` (`docs/architecture/event-catalogue.md`).

---

## 2. Inventory

**Owner context:** Inventory — this is the one lifecycle in this document that is fully **authoritative**, not a workflow projection. Every state described here is Inventory's own state, reached only through Inventory's command API (`docs/domain/bounded-contexts.md` §5).
**Aggregate boundary note:** Per `docs/domain/domain-decisions.md` A9, the exact consistency/concurrency boundary for these transitions is explicitly deferred (`docs/adr/002-inventory-consistency-boundary.md`); the lifecycle below describes business-observable states and transitions, not a committed technical aggregate design.

### States (Inventory Balance status, per unit of stock)

| State | Meaning |
|---|---|
| Available | Unallocated, unheld, in a putaway-complete Location; eligible for allocation |
| Allocated | Committed to an Order Line via `AllocateInventory`; not yet picked |
| On Hold | Blocked by a non-quarantine Hold (e.g., manual investigation) |
| Quarantined | Blocked by `ApplyQuarantine` (quality, cold-chain, or returns disposition) |
| In Transit (internal) | Mid-`MoveInventory`/`TransferInventory`, between a from-Location and a to-Location |
| Consumed | Picked/shipped/scrapped — no longer an active Balance |

### Transitions

| Step | From → To | Command | Events Emitted | Idempotency | Notes |
|---|---|---|---|---|---|
| Receipt | (none) → Available (post-putaway) | `RecordReceipt` | `InventoryReceived` | Idempotency key derived from GRN line + correlation_id | Creates Lot/Batch/Serial instances per A5/A9 |
| Putaway | Received/staged → Available (at final Location) | `RecordPutaway` | `InventoryPutAway` | Keyed on LPN + target Location + correlation_id | — |
| Move | Available → In Transit → Available (new Location) | `MoveInventory` | `InventoryMoved` | Keyed on LPN + from/to Location + correlation_id | Used for putaway, replenishment, and general relocation |
| Allocation/Reservation | Available → Allocated | `AllocateInventory` (formerly documented as `AllocateForOrderLine`; see `docs/api/command-catalogue.md` for the reconciled name) | `InventoryAllocated` | Keyed on order_line_id + correlation_id | **Depends on B4** — current model is single-stage (Allocated is the only commitment state); if B4 resolves to two-stage, a Reserved state and `ReserveInventory` command precede this |
| Release (allocation) | Allocated → Available | `ReleaseAllocation` | `InventoryAllocationReleased` | Keyed on allocation_id | E.g., order cancellation before pick |
| Pick | Allocated → Consumed (debited from source Location) | `RecordPick` | `InventoryPicked` | Keyed on pick_task_id + correlation_id | — |
| Pack | (post-pick, Outbound-owned staging state; not an Inventory Balance transition) | `RecordPack` (Outbound-initiated; may call `MoveInventory` if repacking into shipping cartons) | `InventoryPacked` (if a Move occurred) | — | Packing itself is largely an Outbound workflow concern (see §3); only inventory-affecting sub-steps use Inventory commands |
| Hold | Available/Allocated → On Hold | `ApplyHold` | `InventoryHeld` | Keyed on hold scope + reason | Reason required per CLAUDE.md §17 |
| Quarantine | Available/Allocated/On Hold → Quarantined | `ApplyQuarantine` | `InventoryQuarantined` | Keyed on hold scope + reason | Callable directly (Inventory Controller) or by Cold Chain (A14) |
| Release (hold/quarantine) | On Hold/Quarantined → Available | `ReleaseHold` / `ReleaseQuarantine` | `InventoryHoldReleased` / `InventoryQuarantineReleased` | Keyed on hold_id | Requires the releasing actor/reason per audit rules |
| Adjustment | Available (or any state) → adjusted quantity | `AdjustInventory` | `InventoryAdjusted` | Keyed on adjustment reference + correlation_id | Reason mandatory (CLAUDE.md §17); sub-classification (cycle-count variance vs. damage vs. found-stock) is an open modeling question (`domain-decisions.md` Open Questions) |
| Cycle count | Available → Count In Progress → variance → Adjustment | `PerformCycleCount` then `RecordCountAdjustment` (= `AdjustInventory` with a count-specific reference) | `CycleCountCompleted`, `InventoryAdjusted` | Keyed on count session + Location | Count itself doesn't mutate Balance; only the resulting adjustment does |
| Replenishment | Reserve/bulk Location → Pick-face Location | `ReplenishInventory` (= `MoveInventory` with a replenishment trigger reference) | `InventoryMoved` (or a distinct `ReplenishmentCompleted` if tracked separately) | Keyed on replenishment task | Triggered by pick-face minimum threshold configuration |
| Split | One source LPN → multiple target LPNs | `RecordSplit` | `InventorySplit` | Keyed on source LPN + correlation_id | **Conceptual, schema deferred** — A10/A11; genealogy link is `reverses_transaction_id`-adjacent but distinct (see `docs/adr/006-inventory-split-merge-genealogy.md`) |
| Merge | Multiple source LPNs → one target LPN | `RecordMerge` | `InventoryMerged` | Keyed on target LPN + correlation_id | Same deferred-schema status as Split |
| Reversal/correction | Any committed transaction → a new transaction with `reverses_transaction_id` set | `ReverseTransaction` | `InventoryTransactionReversed` | Keyed on the transaction being reversed (idempotent: reversing the same transaction twice is rejected, not double-applied) | Conceptual only — A10 |
| Transfer | Available (Warehouse A) → In Transit → Available (Warehouse B) | `TransferInventory` | `InventoryTransferred` | Keyed on transfer reference + correlation_id | Cross-warehouse; see `docs/domain/domain-invariants.md` for the cross-warehouse invariant |
| Expiry | Available/Allocated (past expiry_date) → Quarantined (expired) | System-triggered `ApplyQuarantine` (reason: expired) — **not** a distinct command, reuses the quarantine mechanism | `InventoryQuarantined` (reason=expired) | Keyed on Lot + expiry check run | Expiry monitoring/scheduling mechanism is an infrastructure/background-job concern, not specified here |
| Disposal | Quarantined (scrap disposition) → Consumed | `AdjustInventory` (reason: scrap/disposal) | `InventoryAdjusted` (reason=scrap) | Keyed on disposal reference | Shares the Adjustment mechanism; sub-classification open question applies here too |

### Failure/Exception Behavior

Per CLAUDE.md §11/§22: every command above is atomic (transaction + balance change succeed or fail together), and a failure never leaves a partially-applied state. Concurrency conflicts (e.g., two concurrent `AllocateInventory` calls against the last unit) must resolve with exactly one succeeding and the other receiving an explicit failure — never silently over-allocating (this is the primary invariant `docs/domain/domain-invariants.md` formalizes).

### Audit

Every transition above produces an immutable Inventory Transaction (already the audit record for inventory state, per `docs/domain/core-entities.md` §4) plus a general Audit Record where the action is business-critical per CLAUDE.md §17 (adjustments, holds, reversals always; routine receipt/putaway/pick are captured via the Transaction ledger itself, which already satisfies the audit fields).

---

## 3. Outbound

**Owner context:** Outbound (fulfillment intent/workflow); Inventory (authoritative for allocation and physical movement, per `docs/domain/bounded-contexts.md` §11). Yard (authoritative for Loading, per A6).
**Authoritative vs. projection:** Outbound's Order/Wave/Pick Task state is authoritative for Outbound's own workflow. Allocation and all physical inventory movement are Inventory-authoritative, reached via command calls.

### States

| Entity | States |
|---|---|
| Customer Order | Draft → Released → Allocated (partially/fully) → Picking → Packed → Shipped → Closed \| Cancelled |
| Wave | Planned → Released → In Progress → Completed |
| Pick Task | Created → Assigned → In Progress → Confirmed → Exception |
| Shipment | Staged → Loading → Loaded → Dispatched → Completed |

### Transitions

| Step | From → To | Command | Owner | Events Emitted | Notes |
|---|---|---|---|---|---|
| Customer order | (intake) → Draft/Released | `CreateOrder`, `ReleaseOrder` | Outbound | `OrderCreated`, `OrderReleased` | Not inventory-affecting by itself |
| Reservation/Allocation | Released → Allocated | `AllocateOrder` (Outbound) → **calls** `Inventory.AllocateInventory` | Outbound (intent) / **Inventory (authority)** | `InventoryAllocated` (Inventory) | **Depends on B4** — see Inventory lifecycle §2; if two-stage is adopted, a `ReserveOrder`/`ReserveInventory` step precedes this at order-release time rather than wave-release time |
| Wave | Allocated Order Lines → Wave Planned → Released | `CreateWave` | Outbound | `WaveReleased` | Groups Order Lines per strategy (time/carrier/zone/priority) |
| Task creation | Wave Released → Pick Tasks Created | `CreatePickTasks` | Outbound | `PickTaskCreated` | One task per Location/LPN/Order Line combination, per Inventory's allocation decision |
| Picking | Pick Task Created → Assigned → In Progress → Confirmed | `ConfirmPick` (Outbound) → **calls** `Inventory.RecordPick` | Outbound (task) / **Inventory (authority)** | `InventoryPicked` (Inventory) + `PickCompleted` (Outbound workflow event) | — |
| Consolidation | Multiple confirmed picks → staged for packing | (workflow state, may involve `Inventory.MoveInventory` if physically consolidating LPNs) | Outbound | `InventoryMoved` (if applicable) | — |
| Packing | Picks Confirmed → Packing In Progress → Packed | `CompletePacking` (Outbound) | Outbound | `PackingCompleted` | May call `Inventory.RecordPack`/`MoveInventory` if repacking into shipping cartons/LPNs |
| Cartonization | (part of Packing) | (Cartonization is an optimization concern within Packing, per A3 — Carton is an LPN/HU alias, not a separate lifecycle) | Outbound | — | Cartonization algorithm/logic is out of scope for this document (an open question per `domain-decisions.md`) |
| Staging | Packed → Staged (at outbound dock/staging Location) | `StageShipment` (may call `Inventory.MoveInventory`) | Outbound | `ShipmentStaged` | — |
| Loading | Staged → Loading → Loaded | `LoadShipment` (Outbound) → **references** Yard's `RecordLoading` (A6) | Outbound (reference) / **Yard (authority)** | `LoadingCompleted` (Yard-owned, per §10a of `bounded-contexts.md`) | Outbound does not own a competing Loading entity |
| Dispatch | Loaded → Dispatched | `DispatchShipment` | Outbound | `ShipmentDispatched` | Departure confirmation |
| Manifest | (generated at/after Dispatch) | (Documents context, read-only projection — see `docs/architecture/document-catalogue.md`) | Documents | — | Manifest is a document, not a lifecycle state |
| Completion | Dispatched → Completed; Order → Closed | (workflow completion) | Outbound | `ShipmentCompleted`, `OrderClosed` | — |

### Exceptions

| Exception | Handling |
|---|---|
| Partial allocation (insufficient stock) | `AllocateInventory` returns partial success; Outbound's Order Line remains partially Allocated; re-allocation attempted on next Wave or on replenishment completion |
| Pick short (less than expected found at Location) | `RecordPick` records actual quantity; a discrepancy triggers `AdjustInventory` (Inventory) separately — pick lifecycle itself doesn't silently absorb the variance |
| Damaged goods found during pick/pack | `ApplyHold`/`ApplyQuarantine` called against the affected LPN before it can proceed to Ship |
| Loading rejected (carrier refuses load) | Shipment reverts to Staged; Yard's Loading record reflects the failed attempt; no Inventory state change (goods remain Consumed-pending-ship, not re-added to Available without an explicit reversal) |

### Audit

Order/Wave/Pick Task/Shipment status changes are audited at the Outbound level; every Inventory-affecting sub-step is separately audited at the Inventory level (§2), correlated via `correlation_id`.

---

## 4. Yard

**Owner context:** Yard — authoritative for Appointment, Dock Assignment, Loading/Unloading (A6). Master Data — authoritative for the physical Dock/Door resource (A7).
**Authoritative vs. projection:** Fully authoritative for its own entities; Inbound/Outbound reference these, never own competing copies (per `docs/domain/bounded-contexts.md` §10a).

### States

| Entity | States |
|---|---|
| Appointment | Requested → Scheduled → Confirmed → Checked-In → Completed \| No-Show \| Cancelled |
| Vehicle/Trailer | Expected → Arrived → At Dock → Departed |
| Dock Assignment | Requested → Assigned → In Use → Released |

### Transitions

| Step | From → To | Command | Events Emitted | Notes |
|---|---|---|---|---|
| Appointment | (request, from Inbound/Outbound) → Scheduled | `CreateAppointment` | `AppointmentScheduled` | References the requesting ASN or Shipment |
| Gate-in / Check-in | Appointment Confirmed → Vehicle Checked-In | `CheckInVehicle` | `VehicleCheckedIn` | Gate is the physical check-in point |
| Dock assignment | Checked-In → Dock Assigned | `AssignDock` | `DockAssigned` | References Master-Data Dock/Door resource |
| Loading/Unloading | Dock Assigned → In Use (loading or unloading) → Released | `RecordLoading` / `RecordUnloading` | `LoadingCompleted` / `UnloadingCompleted` | Referenced by Outbound (Loading) and Inbound (Unloading) respectively |
| Gate-out | Dock Released → Departed | `GateOut` | `VehicleDeparted`, `AppointmentCompleted` | Closes the Appointment |

### Exceptions

| Exception | Handling |
|---|---|
| No-show | Appointment → No-Show after a configured grace window (window length not specified — open question) |
| Dock conflict (double-booking) | `AssignDock` must reject a conflicting assignment — an invariant, not merely a UX validation (see `docs/domain/domain-invariants.md`) |
| Vehicle departs without completing loading/unloading | Recorded as an exception on the Appointment; does not auto-complete Loading/Unloading — requires manual reconciliation |

### Audit

Appointment/Dock Assignment/Loading-Unloading state changes are audited per CLAUDE.md §17; Yard Movement (trailer repositioning) is audited at a lighter level (operational log) since it's not typically a compliance-critical event — flagged as an open question if a customer requires full audit on yard movements specifically.

---

## 5. Cold Chain

**Owner context:** Cold Chain (business rules, excursion, alert, impact analysis); Integration/Automation adapter (telemetry, out of domain scope); Inventory (authoritative for the resulting Quarantine, per A14/A2 in the prior decisions register).
**Authoritative vs. projection:** Cold Chain is authoritative for Excursion/Alert/Impact Analysis records; it is never authoritative for Inventory state — quarantine/release always go through Inventory's command API.

### States

| Entity | States |
|---|---|
| Zone monitoring | Normal → Warning → Excursion → Resolved |
| Excursion | Detected → Acknowledged → Impact Analysis In Progress → Impact Analysis Complete → Disposition Pending → Closed |
| Impact Analysis (persisted record, per A15 in the prior register) | Run → Completed |

### Transitions

| Step | From → To | Command | Owner | Events Emitted | Notes |
|---|---|---|---|---|---|
| Monitoring / normal state | Reading within Range → Normal | (no command — passive state derived from Temperature Reading vs. Range) | Cold Chain | — | — |
| Warning | Normal → Warning | (derived; may or may not have a dedicated command depending on whether "Warning" is materialized) | Cold Chain | `TemperatureWarningRaised` (optional, not in the original event catalog — flagged as a gap, see final report) | Warning threshold breach, below the critical/duration threshold that defines a full Excursion |
| Excursion | Warning/Normal → Excursion Detected | `EvaluateTemperature` (produces the detection) → `CreateExcursion` | Cold Chain | `TemperatureExcursionDetected` | Business-rule evaluation: Reading breaches Range beyond duration threshold |
| Alert | Excursion Detected → Alert sent | `AcknowledgeExcursion` triggers/accompanies alerting (or a separate implicit alert step) | Cold Chain | `ExcursionAlertSent` | Via generic notification port, no vendor specified |
| Impact analysis | Excursion Detected/Acknowledged → Impact Analysis In Progress → Complete | `RunImpactAnalysis` | Cold Chain | `ImpactAnalysisCompleted` | Persisted per A15; correlates Reading window against Inventory's spatial/temporal data |
| Quarantine | Impact Analysis Complete (affected entities identified) → Quarantine Applied | `QuarantineAffectedInventory` (Cold Chain) → **calls** `Inventory.ApplyQuarantine` | Cold Chain (trigger) / **Inventory (authority)** | `InventoryQuarantined` (Inventory) | Cold Chain never mutates Inventory directly |
| Disposition | Quarantined → Disposition Pending → decision made | (business decision, likely a manual review step — no dedicated command beyond calling the appropriate Inventory command for the outcome, e.g., `AdjustInventory` for scrap, `ReleaseQuarantine` for cleared) | Cold Chain (workflow) / Inventory (authority for outcome) | Varies by outcome | Disposition outcome mirrors Returns' disposition pattern (§6) |
| Release/closure | Quarantine Released → Excursion Closed | `ReleaseAffectedInventory` (Cold Chain) → **calls** `Inventory.ReleaseQuarantine` | Cold Chain (trigger) / **Inventory (authority)** | `InventoryQuarantineReleased` (Inventory), `ExcursionClosed` (Cold Chain) | — |

### Exceptions

| Exception | Handling |
|---|---|
| Telemetry gap (sensor stops reporting) | Not itself an Excursion (no Reading to evaluate against Range) — should raise a distinct "sensor offline" concern, not modeled here; flagged as a gap in the final report |
| Impact Analysis finds new inventory arrived in the affected Location after the excursion window | Known limitation (documented in the prior domain review) — static entity-list quarantine does not automatically cover it; requires re-running Impact Analysis or manual review |
| Quarantine applied but goods already shipped | `ApplyQuarantine` on Consumed inventory is a no-op/rejected state — the exception must instead be handled as a post-shipment recall process, not modeled in this lifecycle |

### Audit

Excursion detection, Impact Analysis results, and all quarantine/release actions are audited per CLAUDE.md §13/§17; Impact Analysis itself is retained as a persisted record (A15), separate from but correlated to the general Audit Record.

---

## 6. Returns

**Owner context:** Outbound (Return Authorization, per A8); Inbound (Return Receipt, reusing GRN flow); Inventory (authoritative for disposition outcomes).
**Authoritative vs. projection:** Return Authorization is Outbound-authoritative. Disposition outcomes are Inventory-authoritative (same rule as everywhere else — the owning workflow context expresses intent, Inventory commits the inventory-affecting result).
**Depends on B7 (Repair depth)** — the Repair step below reflects the default recommendation (Hold/Quarantine reason, no dedicated workflow) unless B7 resolves otherwise.

### States

| Entity | States |
|---|---|
| Return Authorization | Requested → Approved → Awaiting Receipt → Received → Inspected → Disposed → Closed \| Rejected \| Expired |

### Transitions

| Step | From → To | Command | Owner | Events Emitted | Notes |
|---|---|---|---|---|---|
| Return Authorization | (request) → Requested | `CreateReturnAuthorization` | Outbound | `ReturnAuthorizationCreated` | First-class entity per A8; not a "negative order" |
| Approval | Requested → Approved \| Rejected | `ApproveReturn` | Outbound | `ReturnAuthorizationApproved` \| `ReturnAuthorizationRejected` | — |
| Appointment/arrival | Approved → Awaiting Receipt | (references Yard's Appointment lifecycle, §4, if a scheduled return delivery) | Yard (if applicable) | `AppointmentScheduled` | Not all returns require a scheduled appointment (e.g., parcel returns) |
| Receipt | Awaiting Receipt → Received | `ReceiveReturn` (reuses Inbound's `RecordReceipt` flow — see §1) → **calls** `Inventory.RecordReceipt` | Inbound (workflow) / **Inventory (authority)** | `InventoryReceived` (Inventory), `ReturnReceived` (Outbound/Returns workflow event) | The received transaction should be tagged as return-originated — see `docs/domain/domain-decisions.md` (missing return-specific transaction sub-type, an open item) |
| Inspection | Received → Inspected | `InspectReturn` (reuses Inbound's Quality Inspection) | Inbound (workflow) | `ReturnInspectionCompleted` | — |
| Disposition | Inspected → Disposed | `ApplyDisposition` | Outbound/Returns workflow (trigger) | `ReturnDispositionApplied` | Records the decision (restock/quarantine/scrap/repair/RTV); triggers the corresponding Inventory command below |
| Restock | Disposed (restock) → Available | `RestockReturn` → **calls** `Inventory.RecordPutaway` | **Inventory (authority)** | `InventoryPutAway` | — |
| Quarantine | Disposed (hold pending further review) → Quarantined | `QuarantineReturn` → **calls** `Inventory.ApplyQuarantine` | **Inventory (authority)** | `InventoryQuarantined` | — |
| Scrap | Disposed (scrap) → Consumed | `ScrapReturn` → **calls** `Inventory.AdjustInventory` (reason=scrap) | **Inventory (authority)** | `InventoryAdjusted` | — |
| Repair | Disposed (repair) → Repair In Progress → Repaired → (re-disposed: restock/scrap) | `StartRepair` / `CompleteRepair` | Inventory (Hold/Quarantine reason, per B7 default) or a dedicated Repair workflow if B7 resolves otherwise | `InventoryHeld` (reason=repair) | **Depends on B7** — default model shown; no dedicated Repair entity/state machine exists unless B7 confirms one is needed |
| Return-to-Vendor | Disposed (RTV) → (see §7 RTV lifecycle) | — | Outbound (RTV Shipment) | — | See §7 |
| Closure | Disposition applied and its outcome committed → Closed | (workflow completion) | Outbound | `ReturnAuthorizationClosed` | — |

### Exceptions

| Exception | Handling |
|---|---|
| Goods never arrive (Return Authorization approved but no receipt) | Return Authorization → Expired after a configured window (window not specified) |
| Received quantity/condition doesn't match Return Authorization | Recorded as a discrepancy on Inspection; does not block receipt (goods physically exist) but affects the disposition decision |
| Disposition reversed after commitment (e.g., restocked item later found damaged) | Requires a new Inventory command (`ApplyQuarantine` or `AdjustInventory` with `reverses_transaction_id` — A11) rather than mutating the original disposition record |

### Audit

Every disposition decision and its resulting Inventory command are audited per CLAUDE.md §17, including the actor and reason for the disposition itself (not just the resulting inventory transaction).

---

## 7. RTV (Return-to-Vendor)

**Owner context:** Inbound (originating receipt reference); Outbound (RTV Shipment mechanics, reusing Shipment/Loading/Dispatch/Manifest — per the preferred-but-unfinalized direction in `docs/adr/... `, B8).
**Depends on B8** — this entire lifecycle assumes Shipment gains a generic destination Party (Customer or Supplier); until B8 is resolved, this is the *working* model, not a committed schema.
**Tenant/customer/warehouse scope note:** Unlike every other lifecycle, RTV's "destination" is a Supplier, not a Customer — the `customer_id` on the underlying inventory remains the original goods owner throughout (RTV does not transfer customer ownership, only physical location/custody).

### States

| Entity | States |
|---|---|
| RTV Request | Requested → Approved → Allocated → Picking → Staged → Loaded → Dispatched → Completed \| Rejected |

### Transitions

| Step | From → To | Command | Owner | Events Emitted | Notes |
|---|---|---|---|---|---|
| Request | (from disposition, §6, or a direct quality/vendor-agreement decision) → Requested | `CreateRTVRequest` (conceptually reuses/extends `CreateReturnAuthorization` or a dedicated RTV-specific creation command — not finalized, see B8) | Inbound/Outbound | `RTVRequested` | — |
| Approval | Requested → Approved \| Rejected | `ApproveRTV` (or reuse `ApproveReturn`) | Outbound | `RTVApproved` \| `RTVRejected` | — |
| Allocation | Approved → Allocated | `AllocateOrder`-equivalent, targeting the specific Lot/LPN already identified for RTV (not a general FEFO/FIFO allocation, since the exact returned/rejected goods must be the ones shipped back) → **calls** `Inventory.AllocateInventory` | Outbound (intent) / **Inventory (authority)** | `InventoryAllocated` | Allocation strategy here is "this specific Lot," not FEFO/FIFO |
| Picking | Allocated → Picking → Confirmed | `ConfirmPick` → **calls** `Inventory.RecordPick` | Outbound (task) / **Inventory (authority)** | `InventoryPicked` | Reuses Outbound's picking mechanics (§3) |
| Staging | Confirmed → Staged | `StageShipment` | Outbound | `ShipmentStaged` | — |
| Loading | Staged → Loaded | `LoadShipment` → references Yard's `RecordLoading` (A6) | Outbound (reference) / **Yard (authority)** | `LoadingCompleted` | Same mechanics as customer Shipment Loading (§3) |
| Dispatch | Loaded → Dispatched | `DispatchShipment` | Outbound | `ShipmentDispatched` (with destination party = Supplier — see B8 note) | — |
| Completion | Dispatched → Completed | (workflow completion, may require Supplier confirmation of receipt — out of WMS scope) | Outbound | `RTVCompleted` | — |

### Exceptions

| Exception | Handling |
|---|---|
| Supplier rejects the RTV shipment | Recorded as an exception; goods may need to be re-received (a new `RecordReceipt`) or re-dispositioned |
| RTV request for goods that were already consumed/shipped elsewhere | `AllocateInventory` for the specific Lot/LPN fails — RTV Request cannot proceed to Allocated; must be rejected or resolved manually |

### Audit

Same requirements as Outbound Shipment (§3), plus explicit tracking of the Supplier as destination party — this is the specific point flagged in B8 as needing a generalized-Party model on Shipment; until resolved, RTV audit records must still capture the Supplier destination even if the underlying Shipment schema doesn't yet formally support it as a first-class field.

---

## Cross-Lifecycle Summary Table

| Lifecycle | Owner | Authoritative? | Depends on pending decision |
|---|---|---|---|
| Inbound | Inbound (workflow) | No — projection over Inventory/Yard authoritative state | — |
| Inventory | Inventory | **Yes** | B4 (Reservation/Allocation staging) |
| Outbound | Outbound (workflow) | No — projection over Inventory/Yard authoritative state | B4 |
| Yard | Yard | Yes (for its own entities) | — |
| Cold Chain | Cold Chain (for Excursion/Impact Analysis); Inventory (for Quarantine) | Mixed — Cold Chain authoritative for its own records, not for Inventory state | B10 (retention) |
| Returns | Outbound (Return Authorization); Inventory (disposition outcomes) | Mixed | B7 (Repair depth) |
| RTV | Outbound/Inbound (workflow); Inventory (allocation/pick) | Mixed — and structurally provisional | B8 (destination Party model) |
