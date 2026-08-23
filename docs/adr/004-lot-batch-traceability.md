# 0004. Lot vs. Batch Traceability

## Status

**Pending Business Decision.** See `docs/domain/domain-decisions.md` B3. This ADR documents the options and a working default; it does not select a final model.

## Context

CLAUDE.md §4 lists "Lot, Batch, Serial number" together, without distinguishing them, under both Master Data and Inventory contexts (resolved elsewhere — see `docs/domain/bounded-contexts.md` §6 — as tracking-configuration vs. instance ownership). Throughout `docs/domain/domain-model.md` and `docs/domain/core-entities.md`, "Lot" and "Batch" are written as a single hyphenated term ("Lot/Batch") with one entity and one field set.

In practice, different industries use these terms differently:
- Some treat them as pure synonyms (a "Lot" and a "Batch" are the same thing, just different regional/industry vocabulary).
- Some distinguish a **supplier-assigned Lot** (the identifier on goods as received) from an **internally-assigned Batch** (an identifier created when the 3PL repacks, combines, or reprocesses received goods — e.g., combining two supplier lots into one internal batch during a repack operation).

The current model cannot represent the second case: it has no relationship allowing a Batch to reference one or more source Lots (or vice versa). If any target customer requires that traceability — common in food/pharma manufacturing-adjacent 3PL — the current single-concept model is insufficient.

## Decision

Not decided. Two options are documented for product-owner review.

### Option A — One concept, configurable terminology (current default, lower cost)

Lot and Batch remain a single domain concept, with terminology (which word is shown to users) configurable per Tenant/Customer (e.g., "Lot" for food/pharma tenants, "Batch" for manufacturing-oriented tenants). No schema change; purely a display-label configuration on top of the existing Lot/Batch entity.

**Cannot represent:** "This internal Batch B123 was created by combining supplier Lots L001 and L002" as a first-class, queryable relationship. If that traceability is captured at all under Option A, it would have to be done informally (e.g., free-text notes), undermining CLAUDE.md §11's traceability requirement for that scenario specifically.

### Option B — Two distinct, linked concepts

Batch becomes its own entity, referencing one or more source Lot instances (a many-to-many or one-to-many relationship, depending on whether a Batch can combine multiple Lots and whether a Lot can be split across multiple Batches). Lot remains the receipt-level identifier; Batch becomes the internal-processing-level identifier.

**Enables:** Full two-level traceability for repack/reprocess-heavy operations. **Cost:** A new entity and relationship in Inventory; every place that currently references "Lot/Batch" as one concept (Inventory Balance, Inventory Transaction, GRN lines, allocation strategy, cold-chain impact analysis, labels, documents) must be re-examined to determine whether it should reference Lot, Batch, or both.

## Alternatives Considered

- **Always require both fields, Batch mandatory even when trivially equal to Lot:** Rejected as unnecessary overhead for the common case (most receipts likely don't undergo a repack); Option A's configurable-label approach serves that common case with zero schema cost, and Option B is reserved for when the relationship is actually needed.

## Consequences

- Until this is resolved, all documentation continues to use the "Lot/Batch" combined term as a **provisional convenience**, not a permanent structural decision — per explicit instruction, this is not collapsed into a de facto Option A adoption.
- If Option B is later chosen, the affected surfaces listed above (Inventory Balance/Transaction, GRN, allocation strategy, cold-chain impact analysis, labels, documents) will each need a follow-up review to determine their correct Lot-vs-Batch reference.

## What Would Resolve This Decision

Product-owner confirmation of whether any near-term target customer (particularly food/pharma manufacturing-adjacent 3PL operations) requires supplier-Lot-to-internal-Batch traceability as a first-class relationship, as opposed to a single traceability identifier with configurable terminology.
