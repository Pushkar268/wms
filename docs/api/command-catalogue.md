# Command Catalogue

Source: `docs/domain/bounded-contexts.md` §5, `docs/domain/lifecycle-specifications.md`, `docs/domain/domain-invariants.md`. Conceptual application commands grouped by bounded context — not programming-language classes, not an API wire format (see `docs/api/api-principles.md` for API contract principles).

**Conventions:**
- **Tenant/customer/warehouse scope** — every command implicitly requires a validated tenant context (Invariant 1); this column states what *additional* scope (customer/warehouse) is required.
- **Idempotency requirement** — per CLAUDE.md §10 and Invariant 19/20; states the conceptual idempotency key basis, not a storage mechanism.
- **Authorization requirement** — references the role model in `docs/product/product-vision.md` §3 and the authorization model in `docs/architecture/security-architecture.md` §3; exact role-to-command mapping is not finalized (open item).
- Commands marked **(pending B#)** have a shape that may change once the referenced business decision resolves.

---

## Master Data

### CreateCustomer
- **Owning context:** Master Data
- **Purpose:** Register a new Customer under a Tenant.
- **Actor:** Platform Administrator / 3PL Operations Manager
- **Scope:** Tenant
- **Input concept:** Customer name, billing contact, portal access configuration
- **Authoritative aggregate/entity:** Customer
- **Expected state change:** New Customer record created
- **Resulting event(s):** `CustomerCreated`
- **Idempotency requirement:** Keyed on a client-supplied request ID (creation commands are not naturally re-derivable from content alone)
- **Authorization requirement:** Platform Administrator or 3PL Operations Manager role, Tenant-scoped
- **Audit requirement:** Full audit record (master data change, CLAUDE.md §17)
- **Possible failure conditions:** Duplicate customer identifier within Tenant; invalid billing contact

### CreateWarehouse
- **Owning context:** Master Data
- **Purpose:** Register a new Warehouse.
- **Actor:** 3PL Operations Manager
- **Scope:** Tenant (Customer scope intentionally not required at creation — see `docs/domain/domain-decisions.md` B5, shared-warehouse model)
- **Input concept:** Address, timezone, operating hours, supported temperature zones
- **Authoritative aggregate/entity:** Warehouse
- **Expected state change:** New Warehouse record created
- **Resulting event(s):** `WarehouseCreated`
- **Idempotency requirement:** Client-supplied request ID
- **Authorization requirement:** 3PL Operations Manager, Tenant-scoped
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Invalid address/timezone; duplicate warehouse code within Tenant

### CreateZone
- **Owning context:** Master Data
- **Purpose:** Define a Zone within a Warehouse, including its temperature class.
- **Actor:** Warehouse Manager
- **Scope:** Warehouse
- **Input concept:** Zone type (ambient/chilled/frozen/etc. — configurable per CLAUDE.md §13), parent Warehouse
- **Authoritative aggregate/entity:** Zone
- **Expected state change:** New Zone record created, associated with a Warehouse
- **Resulting event(s):** `ZoneCreated`
- **Idempotency requirement:** Client-supplied request ID
- **Authorization requirement:** Warehouse Manager, Warehouse-scoped
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Invalid Warehouse reference; unrecognized Zone type

### CreateLocation
- **Owning context:** Master Data
- **Purpose:** Define an addressable storage/staging Location within a Zone, including its customer-segregation policy (`docs/domain/domain-decisions.md` B6).
- **Actor:** Warehouse Manager
- **Scope:** Warehouse (via parent Zone)
- **Input concept:** Zone reference, Location code, type (pick-face/reserve/staging/quarantine), capacity constraints, segregation policy flag
- **Authoritative aggregate/entity:** Location
- **Expected state change:** New Location record created
- **Resulting event(s):** `LocationCreated`
- **Idempotency requirement:** Client-supplied request ID
- **Authorization requirement:** Warehouse Manager, Warehouse-scoped
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Invalid Zone reference; duplicate Location code within Zone

### CreateProduct
- **Owning context:** Master Data
- **Purpose:** Register a new Product for a Customer.
- **Actor:** Customer (via portal, if write access approved — pending) / Warehouse Manager / Inventory Controller
- **Scope:** Customer, Tenant
- **Input concept:** SKU, description, base UOM, packaging hierarchy
- **Authoritative aggregate/entity:** Product
- **Expected state change:** New Product record created, scoped to Customer
- **Resulting event(s):** `ProductCreated`
- **Idempotency requirement:** Client-supplied request ID, or SKU+Customer uniqueness as a natural key
- **Authorization requirement:** Customer-scoped write role
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Duplicate SKU within Customer

### ConfigureTrackingRules
- **Owning context:** Master Data
- **Purpose:** Set a Product's lot-trackable/serial-trackable/shelf-life/FEFO-FIFO configuration (`docs/domain/domain-decisions.md`, Product Chain).
- **Actor:** Warehouse Manager / Inventory Controller
- **Scope:** Customer, Tenant (Product-scoped)
- **Input concept:** lot-trackable (bool), serial-trackable (bool), shelf-life days, allocation strategy default
- **Authoritative aggregate/entity:** Product (tracking configuration attributes)
- **Expected state change:** Product's tracking configuration updated
- **Resulting event(s):** `ProductTrackingConfigured`
- **Idempotency requirement:** Not naturally idempotent by content (a configuration *change*, not a creation) — relies on standard update semantics plus a client-supplied request ID for retry-safety
- **Authorization requirement:** Warehouse Manager/Inventory Controller
- **Audit requirement:** Full audit record (configuration change, CLAUDE.md §17) — **critical**, since this configuration determines whether downstream Lot/Serial instances are required at receipt time
- **Possible failure conditions:** Attempting to disable lot-tracking on a Product that already has active Lot instances (must be rejected or handled via a defined migration path — not specified here)

---

## Inbound

### CreateASN
- **Owning context:** Inbound
- **Purpose:** Register an expected inbound shipment.
- **Actor:** Customer (via portal/EDI) / Warehouse Operator
- **Scope:** Customer, Tenant, (Warehouse if known at creation)
- **Input concept:** PO reference (optional), carrier, expected arrival, expected lines (Product, quantity)
- **Authoritative aggregate/entity:** ASN
- **Expected state change:** New ASN created, status Created/Expected
- **Resulting event(s):** `ASNCreated`
- **Idempotency requirement:** Keyed on external ASN reference (for EDI/ERP-originated ASNs) or client request ID
- **Authorization requirement:** Customer or integration account (ASN commonly ERP/EDI-originated)
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Invalid PO reference; duplicate external ASN reference

### ScheduleAppointment
- **Owning context:** Yard (called by Inbound — `docs/domain/domain-decisions.md` A6)
- **Purpose:** Book a dock/yard appointment for an ASN's arrival.
- **Actor:** Warehouse Supervisor / Yard-Dock Coordinator
- **Scope:** Warehouse
- **Input concept:** ASN reference, requested time window
- **Authoritative aggregate/entity:** Appointment (Yard-owned)
- **Expected state change:** New Appointment created, status Requested/Scheduled
- **Resulting event(s):** `AppointmentScheduled`
- **Idempotency requirement:** Client request ID
- **Authorization requirement:** Yard/Dock Coordinator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Dock capacity conflict at requested window (Invariant: dock double-booking must be rejected, `docs/domain/domain-invariants.md`)

### RegisterVehicleArrival
- **Owning context:** Yard
- **Purpose:** Record physical vehicle check-in against a scheduled Appointment.
- **Actor:** Warehouse Operator (gate staff)
- **Scope:** Warehouse
- **Input concept:** Appointment reference, vehicle/trailer identifier, arrival timestamp
- **Authoritative aggregate/entity:** Appointment, Vehicle/Trailer
- **Expected state change:** Appointment → Checked-In
- **Resulting event(s):** `VehicleArrived` (= `VehicleCheckedIn` in the Yard lifecycle naming)
- **Idempotency requirement:** Keyed on Appointment + arrival event
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** No matching Appointment (unscheduled arrival — must be handled as an exception path, not silently rejected)

### AssignDock
- **Owning context:** Yard
- **Purpose:** Assign a physical Dock/Door (Master-Data resource) to a Checked-In Appointment.
- **Actor:** Yard-Dock Coordinator
- **Scope:** Warehouse
- **Input concept:** Appointment reference, Dock/Door reference
- **Authoritative aggregate/entity:** Dock Assignment (Yard-owned), referencing Dock/Door (Master-Data-owned)
- **Expected state change:** Appointment → Dock Assigned; Dock Assignment created
- **Resulting event(s):** `DockAssigned`
- **Idempotency requirement:** Keyed on Appointment
- **Authorization requirement:** Yard-Dock Coordinator
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** Dock already assigned/occupied (Invariant 23-adjacent — dock conflict must be rejected)

### StartUnloading
- **Owning context:** Yard (executed as part of Inbound's receiving workflow)
- **Purpose:** Record the start of physical unloading at an assigned Dock.
- **Actor:** Warehouse Operator
- **Scope:** Warehouse
- **Input concept:** Dock Assignment reference
- **Authoritative aggregate/entity:** Loading/Unloading (Yard-owned)
- **Expected state change:** Dock Assignment → In Use (unloading)
- **Resulting event(s):** (no discrete "started" event required; `UnloadingCompleted` is the meaningful downstream event)
- **Idempotency requirement:** Keyed on Dock Assignment
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** Dock Assignment not in the correct state

### RecordPreTally
- **Owning context:** Inbound
- **Purpose:** Record a physical count of goods before formal receipt.
- **Actor:** Warehouse Operator
- **Scope:** Warehouse, Customer (via ASN)
- **Input concept:** ASN/Receiving Session reference, counted quantities per Product
- **Authoritative aggregate/entity:** Pre-Tally record
- **Expected state change:** Pre-Tally created/completed
- **Resulting event(s):** `PreTallyCompleted`
- **Idempotency requirement:** Keyed on Receiving Session + Product line
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Standard operational audit record; discrepancies vs. ASN are notable but not independently audited beyond the record itself
- **Possible failure conditions:** No open Receiving Session

### RecordReceipt
- **Owning context:** **Inventory** (called by Inbound)
- **Purpose:** Authoritatively record that goods were physically received, creating the Inventory Transaction, Lot/Batch/Serial instances (as required by Product tracking config), and the receiving LPN/HU.
- **Actor:** Warehouse Operator (via Inbound's Receiving Session workflow)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Product, quantity, UOM, supplier lot reference (if lot-trackable), serial numbers (if serial-trackable), source document (GRN line)
- **Authoritative aggregate/entity:** Inventory Transaction, Inventory Balance, Lot/Batch, Serial, LPN/HU
- **Expected state change:** New `receipt` Inventory Transaction committed; Balance updated to Available (pre-putaway) or directly reflects the received state
- **Resulting event(s):** `InventoryReceived`
- **Idempotency requirement:** Keyed on GRN line reference + correlation_id — a retried call for the same GRN line must not double-receive
- **Authorization requirement:** Warehouse Operator role, Warehouse-scoped; also callable by an integration account for ERP-originated receipts
- **Audit requirement:** Full audit record via the Inventory Transaction itself (CLAUDE.md §11, §17)
- **Possible failure conditions:** Tracking-configuration mismatch (e.g., no lot reference supplied for a lot-trackable Product); duplicate GRN line reference

### CompleteGRN
- **Owning context:** Inbound
- **Purpose:** Formally close the receiving record for a set of received/inspected lines.
- **Actor:** Warehouse Supervisor
- **Scope:** Customer, Warehouse
- **Input concept:** Receiving Session reference, GRN lines (each referencing a completed `RecordReceipt`)
- **Authoritative aggregate/entity:** GRN
- **Expected state change:** GRN → Completed
- **Resulting event(s):** `GRNCompleted`
- **Idempotency requirement:** Keyed on GRN reference
- **Authorization requirement:** Warehouse Supervisor
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Attempting to complete a GRN with lines that have not yet had a successful `RecordReceipt`

### CreateLPN
- **Owning context:** **Inventory** (invoked as part of/alongside `RecordReceipt`)
- **Purpose:** Create a new LPN/HU instance to hold received goods.
- **Actor:** System (invoked by the Inbound receiving workflow, not typically a direct human command)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Content (Product/Lot/Serial/Quantity — single-content per Model A, pending B1/B2), current Location (staging)
- **Authoritative aggregate/entity:** LPN/HU
- **Expected state change:** New LPN/HU created, status Created
- **Resulting event(s):** `LPNCreated`
- **Idempotency requirement:** Keyed on the triggering `RecordReceipt` call's correlation_id
- **Authorization requirement:** Same as `RecordReceipt` (typically invoked together)
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Content violates single-content constraint **(pending B1/B2)**

### CreatePutawayTask
- **Owning context:** Inbound
- **Purpose:** Direct an operator (or automation, per `docs/architecture/automation-architecture.md`) to move a newly-received LPN to a storage Location.
- **Actor:** Warehouse Supervisor (task assignment) / system (automated task eligibility)
- **Scope:** Warehouse
- **Input concept:** LPN reference, suggested target Location
- **Authoritative aggregate/entity:** Putaway Task (Inbound-workflow-owned; not an Inventory entity)
- **Expected state change:** Putaway Task created, status Created/Assigned
- **Resulting event(s):** `PutawayTaskCreated`
- **Idempotency requirement:** Keyed on LPN reference
- **Authorization requirement:** Warehouse Supervisor
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** Target Location invalid or at capacity

### ConfirmPutaway
- **Owning context:** Inbound (task confirmation) → **calls** Inventory's `RecordPutaway`
- **Purpose:** Confirm physical putaway completion, committing the Location assignment in Inventory.
- **Actor:** Warehouse Operator
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Putaway Task reference, actual target Location (may differ from suggested)
- **Authoritative aggregate/entity:** Inventory Transaction (`putaway` type), Inventory Balance (Location field)
- **Expected state change:** LPN's current_location_id updated; new `putaway` transaction committed
- **Resulting event(s):** `InventoryPutAway` (Inventory) + `PutawayCompleted` (Inbound)
- **Idempotency requirement:** Keyed on Putaway Task reference + correlation_id
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record via Inventory Transaction
- **Possible failure conditions:** Target Location invalid, at capacity, or segregation-policy-violating (Invariant 23)

---

## Inventory

*(Full command set; several of these are also invoked from Inbound/Outbound/Cold Chain/Returns as documented above and in `docs/domain/lifecycle-specifications.md`. Listed once here as the canonical Inventory-owned definitions.)*

### RecordReceipt — see Inbound section (canonical definition above).

### RecordPutaway — see Inbound section (`ConfirmPutaway` calls this; canonical definition above).

### MoveInventory
- **Owning context:** Inventory
- **Purpose:** Relocate inventory from one Location to another within the same Warehouse.
- **Actor:** Warehouse Operator / system (replenishment trigger)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** LPN or loose-inventory reference, source Location, target Location
- **Authoritative aggregate/entity:** Inventory Transaction (`transfer`/`move` type — naming TBD at schema level), Inventory Balance (Location field)
- **Expected state change:** Location updated on the referenced inventory
- **Resulting event(s):** `InventoryMoved`
- **Idempotency requirement:** Keyed on source+target+LPN+correlation_id
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Target Location invalid, at capacity, or segregation-policy-violating; source/target in different Warehouses (must use `TransferInventory` instead — Invariant 22)

### ReserveInventory **(pending B4)**
- **Owning context:** Inventory
- **Purpose:** Create a soft, cancelable commitment of stock to an Order Line, prior to hard allocation — **only exists if B4 resolves to the two-stage model**; not implemented in the current single-stage architecture.
- **Actor:** Outbound (on behalf of order acceptance)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Order Line reference, quantity, Product
- **Authoritative aggregate/entity:** Reservation (would be distinct from Allocation if B4 resolves this way)
- **Expected state change:** Reduces Available-to-Promise without resolving a specific Lot/LPN
- **Resulting event(s):** `InventoryReserved` (hypothetical, not yet in the event catalogue)
- **Idempotency requirement:** Keyed on Order Line reference
- **Authorization requirement:** Outbound system context
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Insufficient stock to reserve
- **Status:** Not active under the current architecture — documented for completeness per B4's pending status.

### AllocateInventory
- **Owning context:** Inventory
- **Purpose:** Authoritatively commit specific stock (Lot/LPN/Location, per configured FIFO/FEFO/LIFO/customer-specific strategy) to an Order Line.
- **Actor:** Outbound (wave-release workflow, or order-acceptance workflow if B4 resolves to two-stage)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Order Line reference, Product, quantity, strategy context (Product/Customer/Warehouse-configured)
- **Authoritative aggregate/entity:** Allocation/Reservation
- **Expected state change:** Balance status Available → Allocated for the selected quantity
- **Resulting event(s):** `InventoryAllocated`
- **Idempotency requirement:** Keyed on Order Line reference + correlation_id
- **Authorization requirement:** Outbound system context
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Insufficient available stock (partial or full failure); customer_id mismatch between Order Line and candidate stock (Invariant 2, rejected)

### ReleaseReservation **(pending B4)**
- **Owning context:** Inventory
- **Purpose:** Cancel a soft Reservation without it ever converting to a hard Allocation — only exists if B4 resolves to two-stage.
- **Status:** Not active under the current architecture.

### ReleaseAllocation
- **Owning context:** Inventory
- **Purpose:** Release a previously committed Allocation back to Available (e.g., order cancellation before pick).
- **Actor:** Outbound
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Allocation reference
- **Authoritative aggregate/entity:** Allocation/Reservation, Inventory Balance
- **Expected state change:** Balance status Allocated → Available
- **Resulting event(s):** `InventoryAllocationReleased`
- **Idempotency requirement:** Keyed on Allocation reference (releasing an already-released allocation is a no-op, not an error)
- **Authorization requirement:** Outbound system context
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Allocation already consumed via `RecordPick` (cannot release a picked allocation — must use `AdjustInventory`/`ReverseTransaction` instead)

### RecordPick
- **Owning context:** Inventory
- **Purpose:** Authoritatively debit inventory from a Location as the result of a confirmed pick.
- **Actor:** Outbound (pick confirmation workflow) / Automation (via the owning context's use case, not directly — `docs/domain/bounded-contexts.md` §5)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Pick Task reference, Allocation reference, actual picked quantity (may differ from allocated — short-pick handling)
- **Authoritative aggregate/entity:** Inventory Transaction (`pick` type), Inventory Balance
- **Expected state change:** Balance status Allocated → Consumed for the picked quantity
- **Resulting event(s):** `InventoryPicked`
- **Idempotency requirement:** Keyed on Pick Task reference + correlation_id
- **Authorization requirement:** Warehouse Operator (or Automation system context)
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Picked quantity exceeds allocated quantity; Allocation already consumed

### RecordPack
- **Owning context:** Inventory (called by Outbound, only when packing involves an inventory-affecting repack into shipping cartons/LPNs)
- **Purpose:** Record consolidation of picked units into shipping-ready containers, where that consolidation itself changes LPN/HU composition.
- **Actor:** Warehouse Operator
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Source LPN(s)/picked units, target shipping LPN/Carton
- **Authoritative aggregate/entity:** Inventory Transaction (may be a `split`/`merge`-adjacent operation, or a simple `move`, depending on the actual physical operation)
- **Expected state change:** New shipping-ready LPN content reflects packed goods
- **Resulting event(s):** `InventoryPacked` (if an inventory-affecting transaction occurred)
- **Idempotency requirement:** Keyed on Packing workflow reference
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Content mismatch with the expected pick

### RecordSplit
- **Owning context:** Inventory
- **Purpose:** Transform one source LPN/HU into multiple target LPN/HUs, preserving genealogy (Invariant 7).
- **Actor:** Warehouse Operator
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Source LPN reference, target LPN content specifications (quantities/products per target)
- **Authoritative aggregate/entity:** Inventory Transaction (`split` type — conceptual, schema deferred per A11/A12 in `docs/domain/domain-decisions.md`)
- **Expected state change:** Source LPN consumed or reduced; target LPN(s) created with genealogy link to source
- **Resulting event(s):** `InventorySplit`
- **Idempotency requirement:** Keyed on source LPN + correlation_id
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Target content sum doesn't reconcile with source content

### RecordMerge
- **Owning context:** Inventory
- **Purpose:** Combine multiple source LPN/HUs into one target LPN/HU, preserving genealogy.
- **Actor:** Warehouse Operator
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Source LPN references, target LPN reference (new or existing)
- **Authoritative aggregate/entity:** Inventory Transaction (`merge` type — conceptual, schema deferred)
- **Expected state change:** Source LPNs consumed; target LPN reflects combined content
- **Resulting event(s):** `InventoryMerged`
- **Idempotency requirement:** Keyed on target LPN + correlation_id
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Source LPNs have differing `customer_id` (rejected — Invariant 21); content constraint violation under Model A **(pending B1/B2)**

### ApplyHold
- **Owning context:** Inventory
- **Purpose:** Block allocation/movement of inventory pending investigation, for reasons other than quarantine.
- **Actor:** Inventory Controller
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Scope (Lot/LPN/Location/Balance), reason
- **Authoritative aggregate/entity:** Hold/Quarantine
- **Expected state change:** Balance status → On Hold
- **Resulting event(s):** `InventoryHeld`
- **Idempotency requirement:** Keyed on scope + reason + correlation_id
- **Authorization requirement:** Inventory Controller
- **Audit requirement:** Full audit record; reason mandatory (CLAUDE.md §17)
- **Possible failure conditions:** Scope already fully consumed (nothing to hold)

### ReleaseHold
- **Owning context:** Inventory
- **Purpose:** Lift a Hold, returning inventory to Available.
- **Actor:** Inventory Controller
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Hold reference
- **Authoritative aggregate/entity:** Hold/Quarantine, Inventory Balance
- **Expected state change:** Balance status On Hold → Available
- **Resulting event(s):** `InventoryHoldReleased`
- **Idempotency requirement:** Keyed on Hold reference (idempotent — releasing an already-released hold is a no-op)
- **Authorization requirement:** Inventory Controller (may require a different/higher authority than the one who applied it — open question)
- **Audit requirement:** Full audit record; releasing actor and reason mandatory
- **Possible failure conditions:** Hold already released

### ApplyQuarantine
- **Owning context:** Inventory
- **Purpose:** Block allocation/movement of inventory due to quality, cold-chain, or returns-disposition reasons.
- **Actor:** Inventory Controller / Quality-Compliance Officer / Cold Chain (system-triggered) / Returns disposition workflow (system-triggered)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Scope, reason (quality/cold-chain/returns), source reference (e.g., Excursion ID)
- **Authoritative aggregate/entity:** Hold/Quarantine
- **Expected state change:** Balance status → Quarantined
- **Resulting event(s):** `InventoryQuarantined`
- **Idempotency requirement:** Keyed on scope + reason + source reference + correlation_id
- **Authorization requirement:** Inventory Controller, Quality-Compliance Officer, or an authorized system context (Cold Chain, Returns)
- **Audit requirement:** Full audit record; reason and source mandatory
- **Possible failure conditions:** Scope already fully consumed/shipped (cannot quarantine goods no longer on hand — must be escalated as a post-shipment recall, out of this command's scope)

### ReleaseQuarantine
- **Owning context:** Inventory
- **Purpose:** Lift a Quarantine following a disposition decision.
- **Actor:** Inventory Controller / Quality-Compliance Officer
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Quarantine reference, disposition outcome reference
- **Authoritative aggregate/entity:** Hold/Quarantine, Inventory Balance
- **Expected state change:** Balance status Quarantined → Available (or → Consumed if disposition was scrap, via a subsequent `AdjustInventory`)
- **Resulting event(s):** `InventoryQuarantineReleased`
- **Idempotency requirement:** Keyed on Quarantine reference
- **Authorization requirement:** Quality-Compliance Officer (higher authority than the applying actor, typically)
- **Audit requirement:** Full audit record; releasing actor, reason, and disposition reference mandatory
- **Possible failure conditions:** Quarantine already released

### AdjustInventory
- **Owning context:** Inventory
- **Purpose:** Correct a quantity/quality discrepancy (cycle-count variance, damage, found-stock, scrap/disposal) not otherwise captured by a specific transaction type.
- **Actor:** Inventory Controller
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Scope, quantity delta, reason (mandatory), sub-classification (open question — not currently a distinct field)
- **Authoritative aggregate/entity:** Inventory Transaction (`adjustment` type), Inventory Balance
- **Expected state change:** Balance quantity adjusted
- **Resulting event(s):** `InventoryAdjusted`
- **Idempotency requirement:** Keyed on adjustment reference + correlation_id
- **Authorization requirement:** Inventory Controller
- **Audit requirement:** Full audit record; reason mandatory per CLAUDE.md §17
- **Possible failure conditions:** Resulting quantity would go negative

### ReverseTransaction
- **Owning context:** Inventory
- **Purpose:** Formally correct/reverse a previously committed Inventory Transaction, per Invariant 6.
- **Actor:** Inventory Controller
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Reference to the transaction being reversed, reason
- **Authoritative aggregate/entity:** Inventory Transaction (new record with `reverses_transaction_id` set — conceptual, per A10)
- **Expected state change:** Equal-and-opposite effect of the original transaction applied
- **Resulting event(s):** `InventoryTransactionReversed`
- **Idempotency requirement:** Keyed on the target transaction reference — reversing the same transaction twice must be rejected (Invariant 6), not silently no-op'd (distinct from most other idempotency cases, since a second reversal attempt is a genuine error, not a benign retry, unless the retry carries the same reversal-attempt correlation_id)
- **Authorization requirement:** Inventory Controller (likely requiring elevated privilege given the sensitivity of altering ledger interpretation)
- **Audit requirement:** Full audit record; reason mandatory
- **Possible failure conditions:** Target transaction already reversed; target transaction does not exist

### PerformCycleCount
- **Owning context:** Inventory
- **Purpose:** Record a scheduled or ad hoc physical count of a Location/Product, producing a variance for reconciliation.
- **Actor:** Warehouse Operator / Inventory Controller
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Location/Product scope, counted quantity
- **Authoritative aggregate/entity:** Cycle Count session (not itself a Balance mutation)
- **Expected state change:** Cycle Count record created with variance calculated (system count vs. physical count)
- **Resulting event(s):** `CycleCountCompleted`
- **Idempotency requirement:** Keyed on count session reference
- **Authorization requirement:** Warehouse Operator/Inventory Controller
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** Location/Product scope invalid

### RecordCountAdjustment
- **Owning context:** Inventory (= `AdjustInventory` with a count-specific source reference)
- **Purpose:** Apply the variance identified by `PerformCycleCount` as a committed Inventory Transaction.
- **Actor:** Inventory Controller
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Cycle Count reference, variance quantity
- **Authoritative aggregate/entity:** Inventory Transaction (`adjustment` type, source=cycle count)
- **Expected state change:** Balance corrected to match the physical count
- **Resulting event(s):** `InventoryAdjusted`
- **Idempotency requirement:** Keyed on Cycle Count reference
- **Authorization requirement:** Inventory Controller
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Cycle Count not yet completed

### ReplenishInventory
- **Owning context:** Inventory (= `MoveInventory` with a replenishment-trigger source reference)
- **Purpose:** Move stock from a reserve/bulk Location to a pick-face Location when the pick-face falls below its configured minimum threshold.
- **Actor:** System (threshold-triggered) / Warehouse Operator (manual trigger)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Pick-face Location, source reserve Location, quantity
- **Authoritative aggregate/entity:** Inventory Transaction (`transfer`/`move` type, source=replenishment)
- **Expected state change:** Pick-face Location quantity increased
- **Resulting event(s):** `InventoryMoved` (or a distinct `ReplenishmentCompleted`, naming not finalized)
- **Idempotency requirement:** Keyed on replenishment task reference
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Insufficient reserve stock

---

## Outbound

### CreateOrder
- **Owning context:** Outbound
- **Purpose:** Register a new Customer/Sales Order.
- **Actor:** Customer (portal/EDI) / Customer Service
- **Scope:** Customer, Tenant
- **Input concept:** Order lines (Product, quantity, requested ship date), source (ERP/EDI/portal/manual)
- **Authoritative aggregate/entity:** Customer Order
- **Expected state change:** New Order created, status Draft
- **Resulting event(s):** `OrderCreated`
- **Idempotency requirement:** Keyed on external order reference (ERP/EDI) or client request ID
- **Authorization requirement:** Customer or integration account
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Invalid Product references; duplicate external order reference

### ReleaseOrder
- **Owning context:** Outbound
- **Purpose:** Mark an Order ready for fulfillment planning (wave/allocation eligibility).
- **Actor:** Warehouse Supervisor / system (auto-release rules)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Order reference
- **Authoritative aggregate/entity:** Customer Order
- **Expected state change:** Order Draft → Released
- **Resulting event(s):** `OrderReleased`
- **Idempotency requirement:** Keyed on Order reference
- **Authorization requirement:** Warehouse Supervisor
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** Order missing required data (e.g., no shipping address)

### CreateWave
- **Owning context:** Outbound
- **Purpose:** Group released Order Lines for coordinated picking.
- **Actor:** Warehouse Supervisor
- **Scope:** Warehouse, Tenant
- **Input concept:** Selection criteria/strategy (time/carrier/zone/priority), candidate Order Lines
- **Authoritative aggregate/entity:** Wave
- **Expected state change:** New Wave created, status Planned/Released
- **Resulting event(s):** `WaveReleased`
- **Idempotency requirement:** Keyed on Wave reference
- **Authorization requirement:** Warehouse Supervisor
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** No eligible Order Lines match criteria

### AllocateOrder
- **Owning context:** Outbound (intent) → **calls** Inventory's `AllocateInventory`
- **Purpose:** Trigger authoritative stock commitment for a Wave's Order Lines.
- **Actor:** System (Wave release trigger)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Wave reference, Order Lines, strategy context
- **Authoritative aggregate/entity:** (Outbound: Wave status; **Inventory: Allocation** — see `AllocateInventory` above)
- **Expected state change:** Order Lines → Allocated (fully/partially)
- **Resulting event(s):** `InventoryAllocated` (Inventory)
- **Idempotency requirement:** Keyed on Order Line + Wave
- **Authorization requirement:** System context, Wave-triggered
- **Audit requirement:** Full audit record (via Inventory's Allocation)
- **Possible failure conditions:** Partial/failed allocation due to insufficient stock

### CreatePickTasks
- **Owning context:** Outbound
- **Purpose:** Generate directed pick instructions from a Wave's allocations.
- **Actor:** System (post-allocation) / Warehouse Supervisor
- **Scope:** Warehouse, Tenant
- **Input concept:** Wave reference, Allocation results (Location/LPN per Order Line)
- **Authoritative aggregate/entity:** Pick Task
- **Expected state change:** New Pick Task(s) created, status Created
- **Resulting event(s):** `PickTaskCreated`
- **Idempotency requirement:** Keyed on Allocation reference
- **Authorization requirement:** System context
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** Allocation result missing/invalid

### ConfirmPick
- **Owning context:** Outbound (task confirmation) → **calls** Inventory's `RecordPick`
- **Purpose:** Confirm a pick was physically completed.
- **Actor:** Warehouse Operator / Automation (via Outbound's use case)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Pick Task reference, actual picked quantity
- **Authoritative aggregate/entity:** (Outbound: Pick Task status; **Inventory: Inventory Transaction** — see `RecordPick` above)
- **Expected state change:** Pick Task → Confirmed; Inventory debited
- **Resulting event(s):** `InventoryPicked` (Inventory) + `PickCompleted` (Outbound)
- **Idempotency requirement:** Keyed on Pick Task reference + correlation_id
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record (via Inventory Transaction)
- **Possible failure conditions:** Short-pick (quantity less than allocated) — recorded, not necessarily an error

### CompletePacking
- **Owning context:** Outbound (may call Inventory's `RecordPack`/`MoveInventory` for inventory-affecting repack steps)
- **Purpose:** Consolidate picked units into shippable Cartons/Pallets.
- **Actor:** Warehouse Operator
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Confirmed picks, target Carton/Pallet assignments
- **Authoritative aggregate/entity:** Packing workflow state (Outbound); Inventory Transaction if a repack occurred
- **Expected state change:** Picks → Packed
- **Resulting event(s):** `PackingCompleted`
- **Idempotency requirement:** Keyed on Packing workflow reference
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Standard operational audit record; full audit if an Inventory Transaction resulted
- **Possible failure conditions:** Content mismatch with expected picks

### StageShipment
- **Owning context:** Outbound (may call Inventory's `MoveInventory`)
- **Purpose:** Move packed goods to an outbound staging Location ahead of loading.
- **Actor:** Warehouse Operator
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Packed Cartons/Pallets, staging Location
- **Authoritative aggregate/entity:** Shipment (Outbound); Inventory Transaction if Location changed
- **Expected state change:** Shipment → Staged
- **Resulting event(s):** `ShipmentStaged`
- **Idempotency requirement:** Keyed on Shipment reference
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** Staging Location at capacity

### LoadShipment
- **Owning context:** Outbound (reference) → Yard's `RecordLoading` is authoritative (A6)
- **Purpose:** Confirm physical loading of a Shipment onto a vehicle.
- **Actor:** Warehouse Operator
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Shipment reference, Dock Assignment reference
- **Authoritative aggregate/entity:** Loading/Unloading (Yard-owned)
- **Expected state change:** Shipment → Loading → Loaded
- **Resulting event(s):** `LoadingCompleted` (Yard)
- **Idempotency requirement:** Keyed on Shipment + Dock Assignment
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Dock Assignment not in the correct state

### DispatchShipment
- **Owning context:** Outbound
- **Purpose:** Confirm vehicle departure with the Shipment.
- **Actor:** Warehouse Supervisor / Yard-Dock Coordinator
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Shipment reference, departure timestamp
- **Authoritative aggregate/entity:** Shipment
- **Expected state change:** Shipment Loaded → Dispatched
- **Resulting event(s):** `ShipmentDispatched`
- **Idempotency requirement:** Keyed on Shipment reference
- **Authorization requirement:** Warehouse Supervisor
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Shipment not in Loaded state

### CompleteShipment
- **Owning context:** Outbound
- **Purpose:** Close out the Shipment/Order workflow after dispatch.
- **Actor:** System (workflow completion)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Shipment reference
- **Authoritative aggregate/entity:** Shipment, Customer Order
- **Expected state change:** Shipment → Completed; Order → Closed
- **Resulting event(s):** `ShipmentCompleted`, `OrderClosed`
- **Idempotency requirement:** Keyed on Shipment reference
- **Authorization requirement:** System context
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** None expected — terminal workflow step

---

## Yard

### CreateAppointment — see Inbound section (`ScheduleAppointment`); canonical Yard-owned command.

### CheckInVehicle — see Inbound section (`RegisterVehicleArrival`); canonical Yard-owned command.

### AssignDock — see Inbound section; canonical Yard-owned command (also used by Outbound for outbound Dock Assignments).

### RecordLoading
- **Owning context:** Yard
- **Purpose:** Record physical loading activity at an assigned Dock, for an outbound Shipment.
- **Actor:** Warehouse Operator
- **Scope:** Warehouse, Customer (via Shipment)
- **Input concept:** Dock Assignment reference, Shipment reference
- **Authoritative aggregate/entity:** Loading/Unloading
- **Expected state change:** Dock Assignment → In Use (loading) → Released
- **Resulting event(s):** `LoadingCompleted`
- **Idempotency requirement:** Keyed on Dock Assignment + Shipment
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Dock Assignment not in correct state

### RecordUnloading
- **Owning context:** Yard
- **Purpose:** Record physical unloading activity at an assigned Dock, for an inbound ASN.
- **Actor:** Warehouse Operator
- **Scope:** Warehouse, Customer (via ASN)
- **Input concept:** Dock Assignment reference, ASN reference
- **Authoritative aggregate/entity:** Loading/Unloading
- **Expected state change:** Dock Assignment → In Use (unloading) → Released
- **Resulting event(s):** `UnloadingCompleted`
- **Idempotency requirement:** Keyed on Dock Assignment + ASN
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Dock Assignment not in correct state

### GateOut
- **Owning context:** Yard
- **Purpose:** Record vehicle departure and close the associated Appointment.
- **Actor:** Warehouse Operator (gate staff)
- **Scope:** Warehouse
- **Input concept:** Vehicle/Trailer reference, Appointment reference
- **Authoritative aggregate/entity:** Appointment, Vehicle/Trailer
- **Expected state change:** Vehicle → Departed; Appointment → Completed
- **Resulting event(s):** `VehicleDeparted`, `AppointmentCompleted`
- **Idempotency requirement:** Keyed on Appointment reference
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Standard operational audit record
- **Possible failure conditions:** Loading/Unloading not yet completed (exception, per `docs/domain/lifecycle-specifications.md` §4)

---

## Cold Chain

### RecordTelemetry
- **Owning context:** Integration/Automation adapter (produces the normalized input); **not** a Cold Chain command per se — included here for completeness of the pipeline, but Cold Chain does not own this step (`docs/domain/bounded-contexts.md` §10).
- **Purpose:** Ingest a normalized Temperature Reading.
- **Actor:** System (adapter)
- **Scope:** Warehouse (via sensor-to-zone/location mapping)
- **Input concept:** Sensor ID, value, unit, timestamp
- **Authoritative aggregate/entity:** Temperature Reading (Cold-Chain-consumed, adapter-produced)
- **Expected state change:** New Temperature Reading recorded
- **Resulting event(s):** (none domain-significant by itself; feeds `EvaluateTemperature`)
- **Idempotency requirement:** Keyed on sensor + timestamp
- **Authorization requirement:** Integration/system account only
- **Audit requirement:** Standard operational log (not necessarily a full CLAUDE.md §17 audit record per reading, given volume — open question)
- **Possible failure conditions:** Malformed telemetry payload (adapter-level concern)

### EvaluateTemperature
- **Owning context:** Cold Chain
- **Purpose:** Evaluate a Temperature Reading against the applicable Temperature Range, detecting Warning/Excursion conditions.
- **Actor:** System (triggered per Reading or on a schedule)
- **Scope:** Warehouse (Zone/Location)
- **Input concept:** Temperature Reading, applicable Temperature Range
- **Authoritative aggregate/entity:** (evaluation logic; produces Excursion if breach confirmed)
- **Expected state change:** Zone monitoring state Normal → Warning/Excursion
- **Resulting event(s):** (leads to `CreateExcursion` if threshold is breached)
- **Idempotency requirement:** Keyed on Reading + Range evaluation
- **Authorization requirement:** System context
- **Audit requirement:** Standard operational log; full audit record if an Excursion results
- **Possible failure conditions:** No applicable Range configured for the Zone (a configuration gap, not a runtime error)

### CreateExcursion
- **Owning context:** Cold Chain
- **Purpose:** Formally record a confirmed temperature excursion.
- **Actor:** System
- **Scope:** Warehouse (Zone/Location)
- **Input concept:** Sensor, Zone, breach start time, severity
- **Authoritative aggregate/entity:** Excursion
- **Expected state change:** New Excursion created, status Detected
- **Resulting event(s):** `TemperatureExcursionDetected`
- **Idempotency requirement:** Keyed on Sensor + breach window (avoid duplicate Excursions for one continuous breach)
- **Authorization requirement:** System context
- **Audit requirement:** Full audit record
- **Possible failure conditions:** None expected

### AcknowledgeExcursion
- **Owning context:** Cold Chain
- **Purpose:** Record human acknowledgment of a detected Excursion, typically triggering/accompanying alerting.
- **Actor:** Quality-Compliance Officer
- **Scope:** Warehouse
- **Input concept:** Excursion reference
- **Authoritative aggregate/entity:** Excursion
- **Expected state change:** Excursion Detected → Acknowledged
- **Resulting event(s):** `ExcursionAlertSent` (or a separate acknowledgment event — naming not finalized)
- **Idempotency requirement:** Keyed on Excursion reference
- **Authorization requirement:** Quality-Compliance Officer
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Excursion already closed

### RunImpactAnalysis
- **Owning context:** Cold Chain
- **Purpose:** Correlate the Excursion's Reading window against Inventory's spatial/temporal data to identify affected entities, and persist the result (A15).
- **Actor:** System (Quality-Compliance Officer may trigger manually)
- **Scope:** Warehouse
- **Input concept:** Excursion reference, Reading window
- **Authoritative aggregate/entity:** Impact Analysis (persisted record)
- **Expected state change:** New Impact Analysis record created with affected-entity list
- **Resulting event(s):** `ImpactAnalysisCompleted`
- **Idempotency requirement:** Keyed on Excursion reference + analysis run (re-running is permitted and produces a new record, not an error — per the known freshness-gap limitation)
- **Authorization requirement:** System context / Quality-Compliance Officer
- **Audit requirement:** Full audit record; the Impact Analysis record itself is the audit evidence (A15)
- **Possible failure conditions:** Insufficient Inventory spatial/temporal data to correlate (rare, flagged as a data-quality risk)

### QuarantineAffectedInventory
- **Owning context:** Cold Chain (trigger) → **calls** Inventory's `ApplyQuarantine`
- **Purpose:** Apply Quarantine to all inventory identified as affected by an Impact Analysis.
- **Actor:** System / Quality-Compliance Officer
- **Scope:** Customer, Warehouse, Tenant (per affected entity)
- **Input concept:** Impact Analysis reference, affected-entity list
- **Authoritative aggregate/entity:** (Cold Chain: trigger; **Inventory: Hold/Quarantine** — see `ApplyQuarantine` above)
- **Expected state change:** Each affected entity's Balance → Quarantined
- **Resulting event(s):** `InventoryQuarantined` (Inventory, once per affected entity or batched — not finalized)
- **Idempotency requirement:** Keyed on Impact Analysis reference + affected entity
- **Authorization requirement:** System context / Quality-Compliance Officer
- **Audit requirement:** Full audit record (via Inventory's Quarantine)
- **Possible failure conditions:** Some affected entities already consumed/shipped (partial success — flagged for escalation)

### ReleaseAffectedInventory
- **Owning context:** Cold Chain (trigger) → **calls** Inventory's `ReleaseQuarantine`
- **Purpose:** Release Quarantine following a disposition decision on excursion-affected inventory.
- **Actor:** Quality-Compliance Officer
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Excursion/Impact Analysis reference, disposition outcome
- **Authoritative aggregate/entity:** (Cold Chain: Excursion closure; **Inventory: Hold/Quarantine release**)
- **Expected state change:** Affected entities' Balance → Available (or Consumed if scrapped); Excursion → Closed
- **Resulting event(s):** `InventoryQuarantineReleased` (Inventory), `ExcursionClosed` (Cold Chain)
- **Idempotency requirement:** Keyed on Excursion reference
- **Authorization requirement:** Quality-Compliance Officer
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Disposition decision not yet recorded

---

## Returns

### CreateReturnAuthorization
- **Owning context:** Outbound
- **Purpose:** Register a first-class Return Authorization (A8) — not a "negative order."
- **Actor:** Customer (portal, if approved) / Customer Service
- **Scope:** Customer, Tenant
- **Input concept:** Original Shipment/Order reference, return reason, expected lines
- **Authoritative aggregate/entity:** Return Authorization
- **Expected state change:** New Return Authorization created, status Requested
- **Resulting event(s):** `ReturnAuthorizationCreated`
- **Idempotency requirement:** Client request ID
- **Authorization requirement:** Customer or Customer Service
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Original Shipment/Order reference invalid

### ApproveReturn
- **Owning context:** Outbound
- **Purpose:** Approve or reject a requested Return Authorization.
- **Actor:** Customer Service / Warehouse Supervisor
- **Scope:** Customer, Warehouse (if a receiving warehouse is assigned), Tenant
- **Input concept:** Return Authorization reference, decision
- **Authoritative aggregate/entity:** Return Authorization
- **Expected state change:** Requested → Approved \| Rejected
- **Resulting event(s):** `ReturnAuthorizationApproved` \| `ReturnAuthorizationRejected`
- **Idempotency requirement:** Keyed on Return Authorization reference
- **Authorization requirement:** Customer Service/Warehouse Supervisor
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Already decided

### ReceiveReturn
- **Owning context:** Inbound (reuses `RecordReceipt`) — see Inbound section
- **Purpose:** Physically receive returned goods against an approved Return Authorization.
- **Actor:** Warehouse Operator
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Return Authorization reference, received quantity/condition
- **Authoritative aggregate/entity:** Inventory Transaction (`receipt` type, source=return — sub-type flagged as an open gap)
- **Expected state change:** New receipt transaction committed, tagged to the Return Authorization
- **Resulting event(s):** `InventoryReceived` (Inventory), `ReturnReceived` (Returns workflow)
- **Idempotency requirement:** Keyed on Return Authorization + line
- **Authorization requirement:** Warehouse Operator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Received quantity/condition mismatch vs. Return Authorization (recorded as discrepancy, not blocking)

### InspectReturn
- **Owning context:** Inbound (reuses Quality Inspection)
- **Purpose:** Assess condition of returned goods to inform disposition.
- **Actor:** Warehouse Operator / Quality-Compliance Officer
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Return Authorization reference, condition assessment
- **Authoritative aggregate/entity:** Return Authorization (inspection outcome)
- **Expected state change:** Received → Inspected
- **Resulting event(s):** `ReturnInspectionCompleted`
- **Idempotency requirement:** Keyed on Return Authorization reference
- **Authorization requirement:** Warehouse Operator/Quality-Compliance Officer
- **Audit requirement:** Full audit record
- **Possible failure conditions:** None expected

### ApplyDisposition
- **Owning context:** Outbound/Returns workflow (trigger) → calls the corresponding Inventory command
- **Purpose:** Record the disposition decision (restock/quarantine/scrap/repair/RTV) and trigger its inventory effect.
- **Actor:** Quality-Compliance Officer / Inventory Controller
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Return Authorization reference, disposition decision, reason
- **Authoritative aggregate/entity:** Return Authorization (decision record); Inventory (effect, via the specific command below)
- **Expected state change:** Inspected → Disposed
- **Resulting event(s):** `ReturnDispositionApplied`
- **Idempotency requirement:** Keyed on Return Authorization reference
- **Authorization requirement:** Quality-Compliance Officer/Inventory Controller
- **Audit requirement:** Full audit record — decision and reason both mandatory
- **Possible failure conditions:** Disposition decision conflicts with inspection outcome (business-rule validation, not specified further)

### RestockReturn — calls Inventory's `RecordPutaway`; see Inbound section for the canonical command.

### QuarantineReturn — calls Inventory's `ApplyQuarantine`; see Inventory section for the canonical command.

### ScrapReturn — calls Inventory's `AdjustInventory` (reason=scrap); see Inventory section for the canonical command.

### StartRepair **(pending B7)**
- **Owning context:** Inventory (Hold/Quarantine reason, default per B7) — or a dedicated Repair workflow if B7 resolves otherwise
- **Purpose:** Mark goods as under repair.
- **Actor:** Inventory Controller
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Return Authorization reference, repair reason
- **Authoritative aggregate/entity:** Hold/Quarantine (reason=repair) under the default model
- **Expected state change:** Balance status → On Hold (reason=repair)
- **Resulting event(s):** `InventoryHeld` (reason=repair)
- **Idempotency requirement:** Keyed on Return Authorization reference
- **Authorization requirement:** Inventory Controller
- **Audit requirement:** Full audit record
- **Possible failure conditions:** None expected under the default model
- **Note:** If B7 resolves to a full repair workflow, this command's shape and owning context may change materially.

### CompleteRepair **(pending B7)**
- **Owning context:** Same as `StartRepair`
- **Purpose:** Close out a repair, re-dispositioning the goods (restock or scrap).
- **Actor:** Inventory Controller
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Repair Hold reference, outcome (restock/scrap)
- **Authoritative aggregate/entity:** Hold/Quarantine release + subsequent `RecordPutaway`/`AdjustInventory`
- **Expected state change:** Balance status On Hold (repair) → Available or Consumed
- **Resulting event(s):** `InventoryHoldReleased` + the resulting outcome event
- **Idempotency requirement:** Keyed on the original repair Hold reference
- **Authorization requirement:** Inventory Controller
- **Audit requirement:** Full audit record
- **Possible failure conditions:** None expected under the default model

---

## 3PL / Billing

### ConfigureRateCard
- **Owning context:** 3PL
- **Purpose:** Define/update billing rules per event type for a Customer's Contract.
- **Actor:** Billing Administrator
- **Scope:** Customer, Tenant
- **Input concept:** Contract reference, billing rules per event type (storage, receiving, putaway, picking, packing, dispatch, VAS, returns, cold storage — full catalogue pending B9)
- **Authoritative aggregate/entity:** Rate Card
- **Expected state change:** Rate Card created/updated
- **Resulting event(s):** `RateCardConfigured`
- **Idempotency requirement:** Keyed on Contract + effective date
- **Authorization requirement:** Billing Administrator
- **Audit requirement:** Full audit record (billing/configuration change, CLAUDE.md §17)
- **Possible failure conditions:** Overlapping effective-date rate cards for the same Contract

### RecordBillableEvent
- **Owning context:** 3PL/Billing (derives asynchronously from the authoritative source event, per `docs/adr/007-event-authority-and-billing.md`)
- **Purpose:** Record a billable operational fact derived from its single authoritative source event.
- **Actor:** System (event-driven)
- **Scope:** Customer, Warehouse, Tenant
- **Input concept:** Source event reference, billable-event type, quantity/duration
- **Authoritative aggregate/entity:** Billable Event
- **Expected state change:** New Billable Event created
- **Resulting event(s):** (none further required — feeds `GenerateInvoice`)
- **Idempotency requirement:** Keyed on source event's `event_id`/`causation_id` — critical for satisfying A12/A13's one-authoritative-source rule
- **Authorization requirement:** System context only
- **Audit requirement:** Full audit record
- **Possible failure conditions:** No Rate Card rule matches the billable-event type **(pending B9's full catalogue)**

### GenerateInvoice
- **Owning context:** 3PL/Billing
- **Purpose:** Aggregate Billable Events for a Customer/period into an Invoice.
- **Actor:** System (scheduled) / Billing Administrator (manual trigger)
- **Scope:** Customer, Tenant
- **Input concept:** Customer reference, billing period
- **Authoritative aggregate/entity:** Invoice
- **Expected state change:** New Invoice created, status Draft
- **Resulting event(s):** `InvoiceGenerated`
- **Idempotency requirement:** Keyed on Customer + period (re-running for the same period must not double-generate)
- **Authorization requirement:** System context / Billing Administrator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** No Billable Events for the period (empty invoice — may or may not be valid, business rule not specified)

### ApproveInvoice
- **Owning context:** 3PL/Billing
- **Purpose:** Approve a Draft Invoice for issuance.
- **Actor:** Billing Administrator
- **Scope:** Customer, Tenant
- **Input concept:** Invoice reference
- **Authoritative aggregate/entity:** Invoice
- **Expected state change:** Invoice Draft → Approved
- **Resulting event(s):** `InvoiceApproved`
- **Idempotency requirement:** Keyed on Invoice reference
- **Authorization requirement:** Billing Administrator
- **Audit requirement:** Full audit record
- **Possible failure conditions:** Invoice already approved
