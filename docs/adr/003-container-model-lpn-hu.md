# 0003. Container Model — LPN/HU, Pallet, Carton

## Status

**Mixed.** LPN/HU-as-unified-concept, Pallet's containment direction, and Carton-as-alias are **Approved** (see `docs/domain/domain-decisions.md` A1–A3). Whether LPN/HU supports single-content or multi-content (mixed-SKU/mixed-lot) is **Pending Business Decision** (B1/B2). See `docs/domain/container-model.md` for the full comparative analysis referenced by this ADR.

## Context

The domain-model review identified several unresolved or contradictory aspects of the container model:
- Whether LPN and Handling Unit are one concept or two.
- A direct contradiction between `domain-model.md`'s nesting text ("LPN → Pallet → multiple LPNs") and `core-entities.md`'s Pallet definition (which contains `lpn_ids`) on which entity nests inside which.
- Whether Carton needs its own entity.
- Whether an LPN/HU can hold more than one Product or Lot at a time — implied "no" by the current single-field schema, but never stated as a deliberate rule.

`docs/domain/container-model.md` performs the full comparative analysis (Model A: single-content LPN; Model B: multi-content LPN with content lines; Model C: hierarchical handling units) against the relevant industry scenarios (3PL, FMCG, retail, food, pharma, manufacturing, cold storage, mixed pallets, case picking, repacking, cross-docking, returns, serial tracking, lot tracking, FEFO/FIFO, labeling, reporting, billing, genealogy). This ADR records the decisions that follow from that analysis.

## Decision

### Approved now

1. **LPN and HU are one unified concept** (`docs/domain/domain-decisions.md` A1). No separate entities. A `type` discriminator may be added later without restructuring if a concrete need emerges.
2. **Pallet contains LPN/HU, never the reverse** (`docs/domain/domain-decisions.md` A2). `Pallet → lpn_ids [LPN/HU, LPN/HU, ...]`. The contradictory nesting text in `domain-model.md` is corrected (see Phase 3 of this documentation pass).
3. **Carton is an operational alias/type of LPN/HU, not a separate entity** (`docs/domain/domain-decisions.md` A3), with cartonization-specific attributes (dimensions, weight, packing-optimization output) flagged as a documented, not-yet-built extension point.

### Pending business decision

4. **Single-content vs. multi-content LPN/HU (B1, B2):** Whether one LPN/HU can hold multiple Products and/or multiple Lots simultaneously. This is the highest-impact open container-model question — see `docs/domain/container-model.md` for the full Model A/B/C comparison and `docs/domain/domain-decisions.md` B1/B2 for the business-decision framing. **Not decided here.**

## Alternatives Considered

See `docs/domain/container-model.md` for the complete Model A / Model B / Model C comparison, including per-industry-scenario analysis. Summary:
- **Model A (single-content LPN):** Current default; simplest; insufficient for mixed pallets/cartons without pushing all mixing to the Pallet level.
- **Model B (multi-content LPN via content lines):** Most flexible; needed if mixed-SKU/mixed-lot LPN/HUs (not just mixed-SKU Pallets) are required; materially larger schema and downstream-consumer impact.
- **Model C (hierarchical: Pallet → LPN → Content Lines):** A superset combining Pallet-level aggregation (already approved, A2) with Model B's content-line flexibility at the LPN level. This is the structurally most complete model but is not adopted outright because Model B's core question (does the business need multi-content LPNs at all) is unresolved — adopting Model C's full structure now would be committing to Model B's schema impact without business confirmation.

## Consequences

- Until B1/B2 is resolved, all downstream design (Inventory Balance/Transaction shape, Outbound Packing, Labels, Documents, Reporting, Billing) must be built against Model A (single-content) as the working assumption, with awareness that a Model B/C migration is a plausible, non-trivial future change — not a purely additive one.
- Any interim implementation choices should avoid hard-coding "one Product per LPN" assumptions in ways that would be expensive to reverse (e.g., avoid using LPN ID as a de facto Product-Lot composite key in downstream systems) — a forward-compatibility discipline, not a structural commitment.

## What Would Resolve This Decision

Product-owner confirmation on B1/B2, informed by `docs/domain/container-model.md`'s scenario analysis — specifically, whether any near-term target customer requires mixed-SKU or mixed-lot content within a single LPN/HU (as opposed to achieving mixing only at the Pallet level, which Model A already supports).
