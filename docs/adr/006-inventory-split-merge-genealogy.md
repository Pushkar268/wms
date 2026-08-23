# 0006. Inventory Split/Merge and Genealogy

## Status

**Approved (conceptual domain operations).** See `docs/domain/domain-decisions.md` A12. Physical schema (exact transaction-type enum values, linkage field shape) is **Deferred** — not decided by this ADR.

## Context

The Inventory Transaction type set documented in `docs/domain/core-entities.md` §4 (`receipt | putaway | pick | pack | ship | adjustment | transfer | count | hold | release`) has no representation for operations that transform one handling unit into multiple, or combine multiple into one:

- **Repacking** — breaking down received goods into different handling units (e.g., a mixed pallet broken into single-SKU cartons).
- **Case-break** — breaking a case-level LPN into eaches or smaller units.
- **Consolidation** — combining multiple partial LPNs into one (e.g., combining two partially-picked pick-face LPNs).
- **Deconsolidation** — the reverse.
- **Cross-docking** — receiving goods that move directly to an outbound LPN without a putaway step in between, which is structurally a special case of split/merge occurring during the inbound-to-outbound handoff.

Without an explicit representation for these operations, the traceability chain required by CLAUDE.md §11 (Product → Lot/Batch → Serial → LPN/HU → Pallet → Location → Warehouse → Customer/Tenant) silently breaks whenever one of these operations occurs — the resulting LPN(s) have no recorded relationship to their source LPN(s) beyond whatever can be informally reconstructed from timestamps and location co-occurrence.

## Decision

**Approved:** The inventory domain model conceptually supports two new operation types — **split** and **merge** — as first-class Inventory Transaction concepts, alongside the existing types. These are Inventory-owned, authoritative operations, invoked via new commands following the same command-then-event pattern as every other Inventory mutation (`docs/domain/bounded-contexts.md` §5):

- `SplitInventory` — takes one source LPN/HU (and a quantity/content specification) and produces one or more target LPN/HUs, recorded as a `split` transaction (or a linked set of transactions) with an explicit source→target relationship.
- `MergeInventory` — takes multiple source LPN/HUs and produces one target LPN/HU, recorded as a `merge` transaction with an explicit multi-source→target relationship.

Each produces the corresponding post-commit event (`InventorySplit`, `InventoryMerged`) per the existing event-authority pattern (`docs/domain/domain-decisions.md` A13).

**Not decided (Deferred):**
- The exact transaction-type enum representation (a single `split`/`merge` type vs. a pair of `debit-source`/`credit-target` transactions linked by a shared reference).
- The exact linkage field shape (a single `parent_transaction_id`-style field vs. a many-to-many junction, needed because merge has multiple sources and split has multiple targets).
- Whether cross-docking is implemented as a genuine split/merge pair or as a distinct transaction type of its own (it has the same genealogy need but a different operational trigger — received goods bypassing putaway).

## Alternatives Considered

- **No explicit split/merge representation; reconstruct genealogy informally from timestamps/location co-occurrence:** Rejected — this is the current (absent) state and does not satisfy CLAUDE.md §11's traceability requirement; it also cannot survive an audit that specifically asks "prove these two LPNs came from the same source."
- **Model split/merge purely as paired `adjustment` transactions (a decrement adjustment on the source, an increment adjustment on the target):** Rejected as the primary mechanism, because generic `adjustment` transactions are reserved for quantity/quality corrections (per CLAUDE.md §17's reason-required semantics) and conflating a routine operational transformation with a correction-type transaction would blur that distinction and weaken reporting/audit clarity. A dedicated type is preferred.

## Consequences

- The Inventory Transaction type set will need to grow beyond its current documented list once physical schema is designed — this is now a tracked, expected change, not a surprise.
- LPN/HU's existing `parent_lpn_id` field (documented in `docs/domain/core-entities.md` §4) needs reconciling with this decision: `parent_lpn_id` currently suggests a simple single-parent nesting relationship (consistent with Pallet-contains-LPN, per A2), which is a *structural containment* relationship, distinct from the *genealogical* split/merge relationship this ADR introduces (an LPN can have a structural parent Pallet and, separately, a genealogical source LPN it was split from). These two relationships must not be conflated into one field when physical schema is designed.
- Cross-docking's exact transaction representation remains open and should be resolved alongside the general split/merge schema design, not treated as a separate, later concern.

## What Would Resolve the Deferred Portion

Detailed schema design work (not a business decision) once database technology and the Inventory aggregate boundary (`docs/adr/002-inventory-consistency-boundary.md`) are further along — the split/merge *capability* is approved and can inform command/API design now; only the physical field-level shape is deferred.
