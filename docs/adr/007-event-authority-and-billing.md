# 0007. Event Authority and Billing

## Status

**Mixed.** The general event-authority rule (one authoritative source per business fact) and the conceptual causation-tracking mechanism are **Approved** — see `docs/domain/domain-decisions.md` A13, A14. The concrete per-billable-event-type source mapping is **Pending Business Decision** — see `docs/domain/domain-decisions.md` B9.

## Context

Following the correction of Inventory's integration model (`docs/domain/bounded-contexts.md` §5), two distinct event streams now legitimately exist for what can be the same underlying business occurrence:

1. **Inventory's own post-commit events** (e.g., `InventoryReceived`, `InventoryPicked`, `InventoryQuarantined`), published only after an Inventory command has committed.
2. **The initiating context's own workflow-completion events** (e.g., `GRNCompleted`, `PickCompleted`, `TemperatureExcursionDetected`), published by Inbound/Outbound/Cold Chain to describe their own process milestones.

`docs/architecture/event-architecture.md` §5 documents both streams flowing into Billing without specifying which one Billing should treat as authoritative for a given billable-event type. This is a genuine risk: if Billing (or any other consumer) subscribes to both streams without a defined mapping, the same physical occurrence (e.g., one receiving event) could be counted twice — once via `InventoryReceived`, once via `GRNCompleted` — silently double-billing a customer for one receipt.

This is not a technical duplicate-delivery problem (already correctly handled by the existing idempotent-consumer guidance in `event-architecture.md` §6) — it is a **semantic double-processing** risk from two independently-true events describing overlapping facts.

## Decision

### Approved — General rule (A13)

For each business fact, exactly one event stream is authoritative for a given consumer's purpose. A consumer must not derive the same fact from both streams. This is a platform-wide integration rule, documented in `docs/architecture/event-architecture.md` (Phase 3 amendment) and binding on all future event-consuming integrations, not just Billing.

### Approved — Causation tracking (A14)

Event envelopes conceptually carry `event_id`, `correlation_id`, and `causation_id`, so that an `InventoryReceived` event and a `GRNCompleted` event that both trace back to the same originating `RecordReceipt` command are provably linked — supporting both the general rule's enforceability and general auditability (CLAUDE.md §21).

### Pending — Billing's specific source mapping (B9)

The concrete mapping — for each billable operational fact (receiving, putaway, storage, picking, packing, dispatch, returns, VAS, cold storage, and other contractual services), which single event stream Billing consumes — is **not decided here**. It requires the product owner to first define the full billable-event-type list (a 3PL commercial/contractual matter), after which the architectural mapping (Inventory's post-commit events vs. the initiating context's workflow events) is a comparatively mechanical follow-on decision.

**Architectural guidance for when the mapping is made:** as a general pattern (not a decision), facts that are fundamentally inventory-quantity-driven (receiving, putaway, picking, storage duration) are more naturally sourced from Inventory's post-commit events, since those are guaranteed to correspond 1:1 with an actual committed inventory state change; facts that are process-milestone-driven but not necessarily inventory-quantity-driven (e.g., VAS performed, which may not touch inventory at all) are more naturally sourced from the initiating context's workflow events. This is offered as a starting heuristic for whoever makes the B9 decision, not as a pre-made decision.

## Alternatives Considered

- **Allow Billing to consume both streams and de-duplicate by business meaning at query time:** Rejected — pushes a correctness-critical concern (avoiding double-billing) into ad hoc query logic rather than an explicit, auditable mapping; harder to verify correct and harder to change safely.
- **Eliminate one of the two streams entirely (e.g., Inbound/Outbound never publish their own workflow-completion events, only Inventory's post-commit events are ever published):** Rejected — the two streams serve different, legitimate purposes (Inventory's events describe inventory state changes specifically; the initiating context's events describe its own business-process completion, which may be needed by consumers with no interest in inventory mechanics, e.g., a customer-notification service reacting to `GRNCompleted`). Collapsing them would force irrelevant consumers to depend on Inventory's internal event shape.

## Consequences

- `docs/architecture/event-architecture.md` is amended (Phase 3) to state the general rule (A13) and the causation-tracking requirement (A14) explicitly.
- Billing's design cannot be finalized until B9 is resolved — this is an accepted, tracked blocker, not a gap in this documentation pass.
- Any other future consumer of Inventory-adjacent events (Reporting, a customer-notification service, an ERP-sync outbound integration) must document its own source-stream choice at design time, per the general rule — this ADR establishes the pattern all such future decisions must follow.

## What Would Resolve the Pending Portion

Product-owner definition of the full billable-event-type list and, for each, confirmation of which operational fact it should be billed against (`docs/domain/domain-decisions.md` B9) — this is a 3PL billing-rules decision, not an architectural one.
