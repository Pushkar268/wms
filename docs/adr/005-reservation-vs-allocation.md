# 0005. Reservation vs. Allocation

## Status

**Pending Business Decision.** See `docs/domain/domain-decisions.md` B4. This ADR documents the options, their operational consequences, and a comparison framework; it does not select a final model.

## Context

`docs/domain/domain-model.md` §6 and §11, and `docs/domain/bounded-contexts.md` §11, currently model Allocation and Reservation as one combined entity/concept, committed via a single command (`Inventory.AllocateForOrderLine`) executed at wave-release time. Outbound owns fulfillment intent (Order, Order Line, Wave); Inventory owns the authoritative Allocation/Reservation record and physical inventory state — this split is already well-established and is not what this ADR revisits.

What this ADR addresses is whether a **single commitment stage** (current model) is sufficient, or whether the business requires a **two-stage lifecycle**:

```
Order → soft Reservation (order-entry time) → hard Allocation (wave-release time) → Pick
```

## Decision

Not decided. Both options are architecturally sound; the choice depends on business requirements around order-acceptance behavior.

### Option A — Single-stage (current model)

Stock is committed to an Order Line only at wave-release time, via `AllocateForOrderLine`. Order entry may show an estimated available-to-promise (ATP) figure from a non-authoritative, staleness-tolerant projection (per `bounded-contexts.md` §11), but the order itself is accepted without any binding stock commitment.

**Simpler:** One command, one state, no expiry/cancellation lifecycle to manage. **Risk:** An order can be accepted that later turns out to be unfulfillable at wave-release time if stock was consumed by other orders in the interim — the customer-facing promise ("in stock," accepted order) is weaker than the actual inventory commitment.

### Option B — Two-stage (Reservation then Allocation)

A new, earlier stage: `ReserveForOrderLine`, executed at order-entry/acceptance time, creates a soft, cancelable Reservation against Inventory — reducing available-to-promise immediately, without yet resolving *which* specific Lot/LPN/Location will fulfill it. At wave-release time, `AllocateForOrderLine` converts the Reservation into a hard Allocation, resolving the specific Lot/LPN/Location per the configured FIFO/FEFO/LIFO strategy.

**Stronger customer promise:** An accepted order genuinely holds stock from the moment of acceptance. **Cost:** A new state and command, plus an expiry/cancellation policy for Reservations that are never converted (e.g., an order canceled before wave release) — an unmanaged Reservation lifecycle would otherwise silently lock stock away from other orders indefinitely.

## Analysis: ATP, Customer Promise, Concurrency, Operations

| Dimension | Option A (single-stage) | Option B (two-stage) |
|---|---|---|
| **Available-to-Promise accuracy at order entry** | Estimate only, non-binding, can be stale | Real, binding commitment from the moment of Reservation |
| **Customer promise strength** | Order acceptance ≠ guaranteed fulfillment | Order acceptance = genuine stock hold |
| **Concurrency window** | Narrower — only exists between wave-release allocation attempts | Wider — a Reservation can sit uncommitted for the time between order entry and wave release, during which it must still correctly reduce ATP for all other orders |
| **Operational complexity** | Lower — no Reservation lifecycle to manage | Higher — requires expiry/cancellation policy, and a defined behavior when a Wave releases but a Reservation can no longer be satisfied by the original strategy (e.g., the reserved quantity's Lot expired in the interim) |
| **Best fit** | Batch-oriented fulfillment (e.g., scheduled wave-based B2B replenishment) where same-moment promise accuracy is less critical | Real-time/e-commerce fulfillment where order acceptance must reflect true availability immediately |

## Alternatives Considered

- **Always two-stage, even for batch-oriented customers:** Rejected as unnecessary complexity for order flows that don't need immediate binding commitment (CLAUDE.md §28) — the two-stage model should be adopted only if a genuine real-time-promise requirement exists.
- **Configurable per Customer/Warehouse (some orders two-stage, others single-stage):** A plausible refinement of Option B, not a third structural option — if Option B is adopted, whether it applies universally or is itself configurable is a follow-on question, not decided here.

## Consequences

- The current architecture (single combined Allocation/Reservation entity, single command) remains the working model until this is resolved.
- If Option B is chosen, `AllocateForOrderLine` is renamed/split conceptually into `ReserveForOrderLine` and `AllocateForOrderLine` (the latter now meaning "convert an existing Reservation"), and a Reservation expiry/cancellation mechanism must be designed.

## What Would Resolve This Decision

Product-owner confirmation of whether target order-intake channels (e.g., a real-time e-commerce/customer-portal order flow vs. batch EDI/ERP order intake) require a binding stock commitment at order-acceptance time, as opposed to at wave-release time.
