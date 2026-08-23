# 0002. Inventory Consistency Boundary (Aggregate Determination)

## Status

**Deferred.** The ledger-vs-projection relationship (Inventory Transaction is authoritative, Inventory Balance is derived) is Approved — see `docs/domain/domain-decisions.md` A10. The specific aggregate boundary for Inventory mutation — the unit of consistency a single command must enforce atomically — is explicitly **not decided** by this ADR and is deferred to detailed design.

## Context

`docs/domain/domain-model.md` §5 and `docs/domain/core-entities.md` §4 both state that Inventory Balance is a derived/materialized view maintained exclusively through Inventory Transaction, and that Inventory Transaction is the immutable, append-only source of truth. This relationship is well-established and not in question.

What is not established is the **aggregate boundary**: in DDD terms, what is the unit within which invariants must be enforced atomically and consistently under concurrent access? Candidate boundaries include:

- Per-LPN/HU (all mutations affecting one LPN's contents/location are one consistency boundary).
- Per-Product+Lot+Location (a finer-grained boundary matching how Inventory Balance is keyed).
- Per-Location (all inventory in one physical Location is one consistency boundary — relevant for capacity/segregation invariants).
- Per-Allocation/Reservation (a separate boundary for the allocation-vs-available-quantity invariant, potentially overlapping with the above).

Choosing incorrectly has real consequences: too coarse a boundary (e.g., one aggregate per Warehouse) would serialize unrelated concurrent operations unnecessarily; too fine a boundary (e.g., one aggregate per Inventory Transaction row) would fail to enforce cross-row invariants (e.g., "total allocated quantity must not exceed total available quantity for this Product+Lot") atomically.

CLAUDE.md §11 requires inventory transactions to be atomic and concurrency-safe, and specifically calls out competing allocations as a scenario that must be handled correctly (also required as a test category in CLAUDE.md §20). The aggregate boundary decision is the primary mechanism by which that requirement is actually satisfied — it is not a cosmetic modeling choice.

## Decision

No aggregate boundary is chosen by this ADR. This is a deliberate, explicit deferral, not an oversight: the previous domain-model review's proposal to declare "Inventory Transaction is automatically the aggregate root" was rejected as premature (see `docs/domain/domain-decisions.md` A10) because it would lock in a partitioning scheme before the actual command-level concurrency and invariant requirements have been analyzed in detail (e.g., during application-service design for `AllocateForOrderLine`, `RecordPick`, `ApplyQuarantine`, and the split/merge operations introduced in A12).

**What is decided:** the boundary determination must be driven by:
1. **Command consistency requirements** — which invariants must hold true immediately after a command commits, and what data must be read/locked together to guarantee that.
2. **Concurrency characteristics** — expected contention patterns (e.g., many concurrent pickers allocating against the same fast-moving SKU at one Location vs. low-contention slow-moving SKUs).
3. **Invariant requirements** — specifically the "allocated ≤ available" invariant (CLAUDE.md §11, §20) and any segregation invariant introduced by `docs/domain/domain-decisions.md` B6.

## Alternatives Considered (for future resolution, not decided here)

- **Coarse-grained (per-Product+Lot):** Simplifies the "allocated ≤ available" invariant (naturally co-located), but risks contention under high concurrent order volume against a single fast-moving Lot.
- **Fine-grained (per-LPN or per-Location):** Reduces contention for unrelated LPNs, but the "allocated ≤ available" invariant then spans multiple aggregates, requiring either eventual consistency (undesirable per CLAUDE.md §11) or a separate coordinating mechanism (e.g., a dedicated Allocation-counter aggregate per Product+Lot, consulted by commands operating on individual LPNs).
- **Hybrid:** A dedicated "Allocatable Quantity" aggregate per Product+Lot(+Location) that mediates the allocate/release invariant, separate from the per-LPN/Transaction aggregates that record physical movement. This is a plausible direction but is explicitly not chosen here — flagged as the leading candidate for the eventual detailed-design decision.

## Consequences

- Application-layer command handlers for Inventory (`AllocateForOrderLine`, `RecordPick`, `RecordReceipt`, `ApplyQuarantine`, `AdjustInventory`, the future split/merge commands from A12) cannot be fully designed until this boundary is set — this is a known, accepted blocker for detailed design, not a gap in this documentation pass.
- Database-level concurrency control (optimistic vs. pessimistic, per `docs/data/data-architecture.md` §8) is downstream of this decision and remains correctly listed as unresolved there.
- This ADR should be revisited and either superseded or promoted to Approved once command-level design work begins.

## What Would Resolve This Decision

Detailed command-level design work analyzing actual concurrency scenarios (concurrent allocation, concurrent adjustment, split/merge) against the candidate boundaries above. This is an architectural/technical exercise, not a business decision — no product-owner input is required to resolve it, only design effort that has not yet occurred.
