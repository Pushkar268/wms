# Domain Invariants

Source: CLAUDE.md §5, §10, §11, §12, §13, §17, §19, §20; `docs/domain/domain-decisions.md`; `docs/domain/lifecycle-specifications.md`. This document states explicit business invariants — rules that must hold true at all times, regardless of implementation technology. No database or framework technology is selected here; "enforcement mechanism" is described conceptually only.

For each invariant: **Invariant** (the rule) → **Enforcement boundary** (where in the architecture it must be checked) → **Enforcement mechanism** (conceptual approach, not a technology) → **Consequence of violation** (what breaks if it's not enforced).

---

## 1. Tenant Isolation

- **Invariant:** A Tenant (3PL Organization) must never read, write, or infer the existence of another Tenant's data through any path.
- **Enforcement boundary:** Every layer independently — API, application/service, database (where appropriate), authorization, background jobs, events, reports, file/document access, integrations (CLAUDE.md §5, `docs/architecture/multi-tenancy.md` §3).
- **Enforcement mechanism (conceptual):** Every request/command/query resolves and validates a tenant context from the authenticated principal (never a client-supplied unvalidated value) before any domain logic executes; every persisted record and every event carries `tenant_id`.
- **Consequence of violation:** Cross-tenant data leakage — the single most severe failure mode for a multi-tenant 3PL platform; contractually and legally unacceptable.

## 2. Customer Ownership

- **Invariant:** A Customer must never access, allocate against, or receive a document/report/label referencing another Customer's inventory, orders, or commercial data — even within a shared Warehouse (per `docs/domain/domain-decisions.md` B5, architecturally recommended).
- **Enforcement boundary:** Same layers as Tenant Isolation, one level down; specifically the Inventory command API (`AllocateInventory`, `RecordPick`, etc.) and every read model/projection.
- **Enforcement mechanism (conceptual):** `customer_id` is mandatory on every Inventory-instance entity (Balance, Transaction, Lot/Batch, Serial, LPN/HU, Pallet, Allocation, Hold — per A5); every command validates that the requesting principal's Customer scope matches the target entity's `customer_id` before proceeding.
- **Consequence of violation:** A Customer could allocate, view, or be billed for another Customer's goods — a severe trust and contractual failure, and potentially a physical-fulfillment error (wrong goods shipped to the wrong customer's order).

## 3. Warehouse Ownership / Scope

- **Invariant:** An operation scoped to one Warehouse must not silently affect or read state in another Warehouse, except through an explicit, audited cross-warehouse operation (Transfer — see Invariant 21).
- **Enforcement boundary:** Application/service layer; every Inventory command that takes a Location parameter validates the Location belongs to the expected Warehouse.
- **Enforcement mechanism (conceptual):** `warehouse_id` mandatory on every Inventory-instance entity; Location/Zone/Dock resolution always validated against the command's declared Warehouse context.
- **Consequence of violation:** Inventory recorded against the wrong physical facility — breaks both operational accuracy (staff looking for stock that isn't physically there) and billing accuracy (storage billed to the wrong facility).

## 4. Inventory Balance Integrity

- **Invariant:** Inventory Balance must always equal the net effect of all committed Inventory Transactions for the same Product+Lot+Serial+Location+LPN+Customer+Warehouse+Status key — it is never independently correct or independently wrong; it is derived, full stop.
- **Enforcement boundary:** Inventory context internally — no other context ever writes to Balance.
- **Enforcement mechanism (conceptual):** Balance is a materialized/derived projection recomputed from the Transaction ledger, never accepting a direct write; any apparent "Balance-only" operation (e.g., a UI-driven quantity edit) must be modeled as an Inventory Transaction (an Adjustment), never a direct field update.
- **Consequence of violation:** Silent inventory drift — the single highest-priority failure mode named in CLAUDE.md §11; downstream effects include failed picks (system says available, physically isn't, or vice versa), incorrect billing, and failed audits.

## 5. Inventory Transaction Immutability

- **Invariant:** Once committed, an Inventory Transaction record is never updated or deleted. Corrections are new transactions (see Invariant 6), not edits to history.
- **Enforcement boundary:** Inventory persistence layer; also a policy/access-control boundary (no role, including administrative roles, has ordinary update/delete privilege on committed transactions).
- **Enforcement mechanism (conceptual):** Append-only write pattern; any "fix" is expressed as a new transaction referencing the one it corrects.
- **Consequence of violation:** Loss of auditability (CLAUDE.md §17) — an altered history cannot support a compliance audit, a customer billing dispute, or a root-cause investigation.

## 6. Reversal / Correction

- **Invariant:** A transaction that corrects or reverses a prior transaction must carry an explicit, provable link (`reverses_transaction_id`, per `docs/domain/domain-decisions.md` A10/A11) to the transaction it corrects. A transaction must not be reversed more than once (idempotent reversal).
- **Enforcement boundary:** Inventory command layer (`ReverseTransaction`).
- **Enforcement mechanism (conceptual):** The reversal command validates the target transaction exists, is not already reversed, and produces a new transaction with the linkage field populated and an equal-and-opposite quantity effect.
- **Consequence of violation:** Two unrelated-looking transactions in the ledger that an auditor cannot prove are related — undermines the specific "prove this was a correction" auditability requirement identified in the prior domain review.

## 7. Split / Merge Genealogy

- **Invariant:** When one handling unit becomes multiple (split) or multiple become one (merge), the resulting transaction(s) must preserve a provable source→target relationship, distinct from ordinary movement, so that full genealogy (which physical unit(s) this LPN's contents originated from) is reconstructable (CLAUDE.md §11's traceability chain, extended per `docs/domain/domain-decisions.md` A12).
- **Enforcement boundary:** Inventory command layer (`RecordSplit`, `RecordMerge`).
- **Enforcement mechanism (conceptual):** Dedicated transaction types (`split`/`merge`) with explicit source/target linkage, distinct from `parent_lpn_id`'s structural-containment meaning (A2) — the two relationships must never be conflated (per `docs/adr/006-inventory-split-merge-genealogy.md`).
- **Consequence of violation:** Genealogy silently breaks at every repack/cross-dock/case-break event — a traceability gap that is specifically dangerous for recall scenarios (cannot determine which downstream units came from an affected source lot).

## 8. LPN/HU Containment

- **Invariant:** An LPN/HU's content (Product/Lot/Serial/Quantity) is set only by an Inventory command (`RecordReceipt`, `RecordSplit`, `RecordMerge`) — never inferred, never edited outside a command, and (under the current Model A single-content assumption, pending `docs/domain/domain-decisions.md` B1/B2) never spans more than one Product/Lot simultaneously.
- **Enforcement boundary:** Inventory command layer.
- **Enforcement mechanism (conceptual):** Content fields are set at creation and mutated only through the defined commands; validation rejects any command that would violate the single-content constraint while it remains in force.
- **Consequence of violation:** An LPN whose recorded content doesn't match its physical content — breaks picking accuracy, labeling accuracy, and billing accuracy simultaneously.

## 9. Pallet Containment

- **Invariant:** A Pallet contains LPN/HUs; the reverse relationship is never modeled (`docs/domain/domain-decisions.md` A2). A given LPN/HU belongs to at most one Pallet at a time.
- **Enforcement boundary:** Inventory command layer (`MoveInventory`/`RecordPutaway` when building/breaking a pallet).
- **Enforcement mechanism (conceptual):** `Pallet.lpn_ids` is the sole containment reference; an LPN cannot simultaneously appear under two Pallets.
- **Consequence of violation:** Ambiguous physical location — if an LPN could belong to two Pallets, a single physical movement of one Pallet would leave the system unable to determine whether the LPN moved with it.

## 10. Loose Inventory

- **Invariant:** Inventory without an LPN/HU (nullable `lpn_id`, per A4) is a valid, fully-supported state — not an error condition — but every other invariant (tenant/customer/warehouse scope, traceability to Product/Lot/Serial, balance integrity) still applies identically to loose inventory.
- **Enforcement boundary:** Inventory command layer — commands must not assume `lpn_id` is always present.
- **Enforcement mechanism (conceptual):** `lpn_id` nullable on Balance/Transaction; every command's validation logic branches correctly on its absence rather than failing or silently defaulting.
- **Consequence of violation:** Either loose-inventory warehouses are unsupportable (if commands wrongly assume LPN presence), or — worse — a bug in null-handling silently drops tenant/customer scope along with the missing LPN reference.

## 11. Lot/Batch Traceability

- **Invariant:** Every unit of lot-trackable inventory (per the Product's Master-Data tracking configuration) must be traceable to exactly one Lot/Batch instance at all times; a Lot/Batch instance, once created, never changes its `product_id`.
- **Enforcement boundary:** Inventory command layer (`RecordReceipt` creates the Lot; no command mutates `product_id` on an existing Lot).
- **Enforcement mechanism (conceptual):** Lot creation is validated against the Product's `lot-trackable` configuration flag; whether Lot and Batch are one concept or two (`docs/domain/domain-decisions.md` B3) does not change this invariant's substance — it changes how many linked instances exist per physical receipt, not whether traceability holds.
- **Consequence of violation:** Inability to scope a recall or quality investigation to the correct set of physical goods — a regulatory/compliance failure for food/pharma customers specifically.

## 12. Serial Traceability

- **Invariant:** Every unit of serial-trackable inventory must be traceable to exactly one Serial instance, and a Serial instance's status (available/allocated/quarantined/consumed/etc.) must always be consistent with the Inventory Balance record(s) referencing it.
- **Enforcement boundary:** Inventory command layer.
- **Enforcement mechanism (conceptual):** Serial creation validated against the Product's `serial-trackable` flag; Serial status transitions driven by the same commands that drive Balance transitions (no independent Serial-status update path). The absence of a direct Serial→LPN reference (an open modeling question) does not violate this invariant as long as the Transaction ledger correctly reconstructs current containment — but it does increase the *cost* of enforcing/verifying it, which is why it's flagged as an open question rather than settled.
- **Consequence of violation:** A specific serialized unit (e.g., a high-value or regulated item) becomes untraceable — a severe compliance and loss-prevention failure.

## 13. Allocation / Reservation Integrity

- **Invariant:** The sum of all Allocated quantity for a given Product+Lot(+Location, depending on strategy) must never exceed the Available quantity for that same key at the moment of allocation — "allocated ≤ available" must hold under concurrent access, not just in the single-threaded case.
- **Enforcement boundary:** Inventory command layer (`AllocateInventory`), specifically at whatever consistency boundary is eventually determined (`docs/adr/002-inventory-consistency-boundary.md`, explicitly deferred).
- **Enforcement mechanism (conceptual):** Concurrency control (optimistic or pessimistic, technology TBD) applied at the aggregate boundary; a losing concurrent allocation attempt must fail explicitly, not silently over-commit.
- **Consequence of violation:** Over-allocation — the system promises more stock than physically exists, leading to failed picks, broken customer promises, and (if B4 introduces a Reservation stage) broken ATP accuracy at order-acceptance time.

## 14. Hold / Quarantine

- **Invariant:** Inventory in an On Hold or Quarantined state must be excluded from allocation and movement (except movement explicitly permitted for quarantine handling, e.g., moving quarantined stock to a dedicated quarantine Location) until an explicit Release command is issued by an authorized actor.
- **Enforcement boundary:** Inventory command layer — `AllocateInventory`, `RecordPick`, `MoveInventory` must all check Hold/Quarantine status before proceeding.
- **Enforcement mechanism (conceptual):** Hold/Quarantine status is part of the Balance's status field; every allocation/movement command's precondition check includes "not on hold, not quarantined" unless the command is itself the quarantine-handling movement.
- **Consequence of violation:** Quarantined or held goods (e.g., failed quality inspection, cold-chain excursion, returns pending disposition) shipped or consumed anyway — potentially a safety/compliance incident, not just an operational error.

## 15. FEFO / FIFO

- **Invariant:** When a configured allocation strategy (FEFO/FIFO/LIFO/customer-specific) applies, `AllocateInventory` must select stock consistent with that strategy — e.g., under FEFO, it must not skip an earlier-expiring, eligible Lot in favor of a later-expiring one, absent an explicit override.
- **Enforcement boundary:** Inventory command layer, within the allocation decision logic.
- **Enforcement mechanism (conceptual):** Allocation strategy is resolved from configuration (Product/Customer/Warehouse, per CLAUDE.md §6) and applied deterministically; lot restrictions, expiry rules, shelf-life requirements, and quality/quarantine status are all considered constraints on top of the base ordering (CLAUDE.md §12), not overridden by it.
- **Consequence of violation:** For FEFO specifically, violating this invariant directly causes increased expiry write-offs and, for regulated goods, potential compliance violations (e.g., shipping later-dated stock ahead of earlier-dated stock in a way that breaches a customer or regulatory shelf-life agreement).

## 16. Expiry

- **Invariant:** Inventory past its Lot's `expiry_date` must not be allocatable or shippable; the system must be able to identify all such inventory without relying on manual review.
- **Enforcement boundary:** Inventory command layer (`AllocateInventory` precondition) and a background monitoring process (mechanism not specified — technology deferred).
- **Enforcement mechanism (conceptual):** Expiry is checked as an allocation precondition (not just a periodic sweep) so that a Lot expiring between two allocation attempts is caught at the moment of the second attempt, not only at the next batch check; the periodic sweep exists as a backstop that quarantines newly-expired stock proactively (§2 Inventory lifecycle, "Expiry" transition).
- **Consequence of violation:** Expired goods shipped to a customer — a direct compliance and safety violation, especially for food/pharma.

## 17. Cold-Chain Quarantine

- **Invariant:** Inventory identified by a Cold Chain Impact Analysis as potentially affected by a temperature excursion must be quarantined before it can be allocated or shipped, and the quarantine must remain in effect until an explicit, audited disposition decision releases it.
- **Enforcement boundary:** Same as Invariant 14 (Hold/Quarantine), specifically triggered from Cold Chain via `ApplyQuarantine` (Cold Chain never mutates Inventory directly — `docs/domain/bounded-contexts.md` §10).
- **Enforcement mechanism (conceptual):** Impact Analysis output (the affected-entity list) is the input to `ApplyQuarantine`; the known gap (inventory arriving in an affected Location after the analysis window closes) means this invariant is only as strong as the Impact Analysis's freshness — flagged as an open risk, not fully closed by current design.
- **Consequence of violation:** Temperature-compromised goods (potentially unsafe, e.g., pharma cold-chain breach) shipped to a customer — a severe safety and regulatory failure.

## 18. Concurrent Inventory Operations

- **Invariant:** Two or more concurrent commands targeting overlapping inventory state must produce a result equivalent to *some* valid serial ordering of those commands — never a result that could not have occurred under any serial execution (e.g., two concurrent `AllocateInventory` calls must never both succeed if only one unit is available).
- **Enforcement boundary:** Inventory command layer, at the (currently deferred) aggregate/consistency boundary.
- **Enforcement mechanism (conceptual):** Concurrency control at whatever granularity the eventual aggregate-boundary decision selects (`docs/adr/002-inventory-consistency-boundary.md`); this invariant is the business justification *for* that ADR's careful, non-premature treatment — picking the wrong granularity either serializes unrelated operations unnecessarily or fails to prevent the race this invariant forbids.
- **Consequence of violation:** Overselling, double-picking, or lost updates under load — directly named as a required test scenario in CLAUDE.md §20.

## 19. Duplicate Commands

- **Invariant:** A command received more than once with the same idempotency key (e.g., due to a client retry after a timeout, or a duplicate integration message) must be applied at most once in effect — the second and subsequent deliveries return the original result without reapplying the operation.
- **Enforcement boundary:** Application layer, at every command handler for operations that may be retried (CLAUDE.md §10) — most importantly every Inventory command.
- **Enforcement mechanism (conceptual):** An idempotency key (derived from correlation_id + operation type, or a supplied client request ID) is checked for prior execution before the command's effects are applied; exact storage mechanism for the key is deferred (`docs/domain/domain-decisions.md` Deferred Decisions).
- **Consequence of violation:** Duplicate receipts, duplicate picks, duplicate billing events — directly named in CLAUDE.md §10 as scenarios that must not corrupt state.

## 20. Idempotency (General)

- **Invariant:** All commands and integration handlers explicitly documented as retriable (per CLAUDE.md §10 and the command catalogue) are safe to execute more than once with the same input/key; commands that are inherently non-idempotent (if any exist) must be explicitly marked as such and never blindly retried.
- **Enforcement boundary:** Application layer, integration adapters, background job handlers.
- **Enforcement mechanism (conceptual):** Same as Invariant 19, generalized beyond just "duplicate commands" to cover integration message replay and background job re-execution (CLAUDE.md §22's "do not retry non-idempotent operations blindly").
- **Consequence of violation:** Same as Invariant 19, extended to integration and background-job contexts specifically — e.g., a retried ERP sync job double-applying an inventory adjustment.

## 21. Cross-Customer Inventory Movement

- **Invariant:** Inventory belonging to one Customer must never be moved, allocated, or transformed (split/merge) in a way that changes its `customer_id` to a different Customer, except through an explicit, authorized, audited ownership-transfer operation (not currently defined as a standard command — flagged as an open gap, since no such command exists in the current catalogue and none should be assumed to exist implicitly).
- **Enforcement boundary:** Inventory command layer — every command that could plausibly alter `customer_id` (notably `RecordSplit`/`RecordMerge`, since a merge of two LPNs must reject if their `customer_id` differs) must validate this explicitly.
- **Enforcement mechanism (conceptual):** `customer_id` is treated as effectively immutable on an Inventory instance once created, except via a not-yet-defined explicit transfer command; `RecordMerge` specifically must reject merging LPNs with differing `customer_id`.
- **Consequence of violation:** One Customer's goods silently become attributable to another Customer — a severe ownership/billing/legal failure, arguably worse than simple cross-tenant visibility because it corrupts the record of *ownership*, not just *access*.

## 22. Cross-Warehouse Movement

- **Invariant:** Inventory moved from one Warehouse to another must go through an explicit Transfer operation (`TransferInventory`) that produces a paired debit (source Warehouse) and credit (target Warehouse) transaction — never an implicit relocation via ordinary `MoveInventory` (which is scoped to movement within one Warehouse).
- **Enforcement boundary:** Inventory command layer — `MoveInventory` validates source and target Location belong to the same Warehouse; cross-warehouse movement is rejected unless issued via `TransferInventory`.
- **Enforcement mechanism (conceptual):** `TransferInventory` produces a `transfer` transaction type explicitly, distinct from a same-warehouse `move`, so warehouse-level reporting and billing can distinguish the two.
- **Consequence of violation:** Inventory location/warehouse-scoped reporting and per-warehouse billing become inaccurate; potentially also a tenant-isolation risk if the two warehouses belong to different Tenants (should never be permitted at all — see Invariant 1).

## 23. Customer Segregation

- **Invariant:** Where a Location/Zone is configured as customer-segregated (per `docs/domain/domain-decisions.md` B6, policy pending), inventory belonging to more than one Customer must never coexist in that Location at the same time — this is a hard platform safety constraint, not merely a default that can be silently overridden.
- **Enforcement boundary:** Inventory command layer (`RecordPutaway`, `MoveInventory`) — validated against the target Location's segregation configuration (owned by Master Data) before committing.
- **Enforcement mechanism (conceptual):** A configuration flag on Location/Zone; every putaway/move command checks it as a hard precondition, distinct from and enforced regardless of the general policy default (which remains B6-pending).
- **Consequence of violation:** Contractual/regulatory breach for customers requiring guaranteed segregation (e.g., pharma), and potential physical mis-pick risk (picker takes the wrong customer's identical-looking product from a shared Location).

## 24. Auditability

- **Invariant:** Every business-critical operation (inventory adjustments, receiving changes, allocation, picking, shipment changes, master data changes, billing changes, configuration changes, user/role changes, integration activity — CLAUDE.md §17, verbatim) produces an Audit Record capturing who/what/when/tenant/warehouse/previous value/new value/source/correlation ID/reason, and that record is never casually deletable.
- **Enforcement boundary:** Application layer (every command handler for the operations listed) and a data-layer access-control boundary preventing casual deletion of audit records.
- **Enforcement mechanism (conceptual):** Audit-record creation is a mandatory side effect of the relevant command handlers, not an optional or best-effort logging call; deletion/update of committed audit records requires an explicitly elevated, separately-audited privilege (if permitted at all — retention/deletion policy is itself deferred pending B10-adjacent decisions for cold-chain-specific records, and undecided generally for other categories).
- **Consequence of violation:** Inability to support a compliance audit, a billing dispute, a security investigation, or a root-cause analysis — undermines nearly every other invariant's practical enforceability, since most of them rely on the audit trail as the mechanism of proof.
