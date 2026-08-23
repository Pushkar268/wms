# Container Model Analysis — LPN/HU Content Structure

Source: `docs/domain/domain-decisions.md` B1/B2, `docs/adr/003-container-model-lpn-hu.md`. This document performs the comparative analysis referenced by that ADR. **No final model is selected here** — this is analysis in support of a pending business decision.

## 1. Purpose

The current LPN/HU entity (`docs/domain/core-entities.md` §4) has a single `product_id`/`lot_id`/`serial_ids`/`qty` field set — implying one Product and one Lot per LPN/HU. Whether this is sufficient, or whether a container needs to hold multiple Products/Lots simultaneously, is unresolved (`docs/domain/domain-decisions.md` B1/B2). This document compares three candidate models against the scenarios the WMS must support, to give the product owner enough grounding to make that decision — it does not make the decision.

Pallet-level aggregation (`Pallet → contains → LPN/HU`) is already **approved** (`docs/domain/domain-decisions.md` A2) and is not re-litigated here; this analysis is specifically about content structure *within* a single LPN/HU, and how that interacts with the already-approved Pallet layer.

## 2. The Three Models

### Model A — Single-Content LPN

```
LPN
 └── Product/Lot/Qty        (exactly one of each per LPN)
```

The current documented model. An LPN/HU is a flat record: one Product, one Lot (optionally one or more Serials under that Lot), one quantity. A mixed pallet is represented by a Pallet containing multiple single-content LPNs, each holding a different Product/Lot.

### Model B — Multi-Content LPN

```
LPN
 ├── Content Line
 │    ├── Product
 │    ├── Lot/Batch
 │    ├── Serial(s)
 │    └── Quantity
 └── Content Line ...
```

An LPN/HU becomes a header entity with one or more content lines, each independently specifying Product, Lot/Batch, Serial(s), and Quantity. A single LPN can hold multiple Products and/or multiple Lots directly, without needing a Pallet layer to achieve mixing.

### Model C — Hierarchical Handling Units

```
Pallet
 └── LPN
      └── Content Lines
```

Combines the already-approved Pallet-aggregates-LPN relationship (Model A2) with Model B's content-line flexibility at the LPN level — a Pallet contains one or more LPNs, and each LPN itself can hold multiple content lines. This is Model B with the Pallet layer made explicit as part of the same analysis, not a fourth independent structure.

## 3. Scenario Analysis

| Scenario | Model A (single-content) | Model B (multi-content) | Model C (hierarchical + multi-content) |
|---|---|---|---|
| **3PL general** | Adequate for single-customer, single-SKU-per-container operations; requires Pallet-level workarounds for anything mixed | Directly supports mixed operations without workarounds | Same as B, plus clean Pallet-level physical asset tracking |
| **FMCG** | Common FMCG pattern (single-SKU cases/pallets) fits well; mixed-case/promotional-pack scenarios do not | Directly supports mixed promotional packs/display units | Best fit if FMCG operations involve both single-SKU pallets and mixed promotional units |
| **Retail** | Struggles with retail's common mixed-carton consolidation (multiple SKUs per shipping carton for store replenishment) | Directly supports mixed-SKU shipping cartons | Best fit for retail distribution patterns |
| **Food** | Adequate if lot-level segregation per container is already the norm (common in food for traceability) | Needed if food operations combine multiple lots of the same SKU in one container (e.g., replenishment top-off) — see B2 | Same as B; Pallet layer adds physical tracking for food pallets specifically |
| **Pharma** | Often *preferred* — many pharma operations deliberately keep one Lot/Serial set per container for strict traceability and to simplify recall scoping | Increases recall-scoping complexity: a recall on one Lot now requires identifying which *lines* of which LPNs are affected, not just which LPNs | Same trade-off as B; the added Pallet layer doesn't change the pharma-specific traceability concern |
| **Manufacturing** | Adequate if raw-material/component receipts are single-SKU per container (common) | Needed if kitting/component-consolidation operations combine multiple SKUs into one container ahead of a manufacturing pull | Best fit if manufacturing involves both raw single-SKU receipts and consolidated kits |
| **Cold storage** | Simplifies cold-chain Impact Analysis (§6 below) — one container maps to exactly one Lot for excursion-impact purposes | Complicates Impact Analysis — an excursion affecting one LPN must now resolve which of potentially several lots/products within it are impacted | Same trade-off as B |
| **Mixed pallets** | Achievable only via multiple single-content LPNs under one Pallet (already supported today via A2) | Achievable directly at the LPN level, in addition to the Pallet-level approach | Achievable both ways — most flexible, but flexibility itself is a design-complexity cost |
| **Case picking** | Straightforward — a case-pick LPN naturally holds one Product/Lot | No inherent advantage for pure case-picking; the flexibility is unused overhead in this scenario | Same as B |
| **Repacking** | An LPN cannot itself represent a repacked mixed unit; repacking must always produce new single-content LPNs consolidated under a Pallet | An LPN can directly represent the repacked mixed content without a Pallet wrapper | Most natural fit if repacking commonly produces mixed-content units below the Pallet level |
| **Cross-docking** | Adequate if cross-dock flow-through units remain single-SKU (common in pure cross-dock/consolidation) | Needed if cross-dock consolidation combines multiple SKUs into one outbound container before the goods ever reach putaway | Same as B |
| **Returns** | Adequate for single-SKU returns (common for e-commerce/parcel returns); struggles with bulk mixed-SKU return consolidations from a single customer/store | Directly supports mixed-SKU return consolidation | Same as B |
| **Serial tracking** | Straightforward — `serial_ids` on a single-content LPN unambiguously belong to the one Product/Lot on that LPN | Requires `serial_ids` to be scoped per content line, not per LPN — a real but manageable schema implication | Same as B |
| **Lot tracking** | Straightforward — one Lot per LPN, no ambiguity | Requires quantity/allocation logic to operate per content line rather than per LPN | Same as B |
| **FEFO/FIFO** | Allocation strategy operates cleanly at the LPN level (one Lot per LPN means "pick this LPN" unambiguously satisfies the FEFO/FIFO choice) | Allocation strategy must operate at the content-line level; picking "this LPN" no longer unambiguously means "this Lot" if the LPN holds multiple lots | Same as B — the added Pallet layer does not simplify this |
| **Labeling** | Simple — one label per LPN, unambiguous content (one Product/Lot) to encode | More complex — a label must either represent a single content line (requiring per-line labels within one physical container) or a rolled-up multi-content summary (weaker machine-readability) | Same as B |
| **Reporting** | Simple aggregation — one row per LPN maps to one Product/Lot | Requires reporting to aggregate at the content-line level, not the LPN level — a real but standard denormalization concern | Same as B |
| **Billing** | Storage/handling billing can reasonably bill per LPN (since it maps to one Product/Lot/quantity) | Billing must bill per content line for quantity-driven charges (e.g., picking a specific SKU within a mixed LPN), or per LPN for container-driven charges (e.g., handling fee) — both are legitimate 3PL billing patterns, but the model must clarify which applies | Same as B |
| **Inventory genealogy** | Clean — an LPN's genealogy (via split/merge, per A12) traces one Product/Lot lineage | More complex — a split/merge on a multi-content LPN must specify which content lines move where, not just "this LPN became these LPNs" | Same as B |

## 4. Summary Trade-off

- **Model A** is simpler across nearly every dimension *except* the scenarios that fundamentally require mixed content within one physical container (retail mixed-carton consolidation, manufacturing kitting, some repack/cross-dock flows, bulk mixed-SKU returns). Where mixing is needed, Model A still achieves it at the **Pallet** level (already approved, A2) — so Model A is not "no mixing support," it is "mixing only above the LPN level."
- **Model B** directly supports mixing at the LPN level itself, which several scenarios above (retail, manufacturing kitting, repacking, bulk returns) benefit from — but it materially increases design and downstream-consumer complexity (Labels, Reporting, Billing, FEFO/FIFO allocation, and genealogy all shift from LPN-level to content-line-level granularity), and works *against* the pharma-favored pattern of strict one-Lot-per-container traceability.
- **Model C** is Model B's flexibility plus the already-approved Pallet layer made explicit; it does not introduce a materially different trade-off than Model B — it is presented separately mainly to confirm the two layers (Pallet aggregation, content-line flexibility) are orthogonal and can be adopted independently or together.

## 5. Recommendation

**No final model is selected**, per instruction — this decision requires business input (`docs/domain/domain-decisions.md` B1/B2). The analysis above supports the following framing for that decision, offered as guidance rather than a conclusion:

- If the confirmed target customer base is dominated by scenarios that fit Model A cleanly (single-SKU pallets/cases, pharma-style strict lot segregation, straightforward case-picking), **Model A is the lower-cost, lower-risk starting point**, since Pallet-level mixing (already approved) covers the common "mixed pallet" need without the content-line complexity.
- If the confirmed target customer base includes significant retail distribution, manufacturing kitting, heavy repack/consolidation operations, or bulk mixed-SKU returns processing, **Model B/C's content-line flexibility is likely necessary**, and deferring it would mean a breaking schema migration once those operations are onboarded.
- A middle path not explicitly modeled above but worth flagging: adopt Model A now, but design the LPN/HU entity's *external contract* (API/event shapes) so that a future migration to Model B's content-line structure is additive where possible (e.g., avoid any consumer treating "LPN ID" as synonymous with "one Product/Lot" in a way that would be hard to generalize later) — this is a forward-compatibility discipline, not a structural commitment, and does not require deciding B1/B2 now.

## 6. What Business Input Is Required

- Confirmation of which target industries/customer segments are near-term priorities (directly determines which rows of the scenario table above are load-bearing).
- Specifically: does any near-term target customer perform retail-style mixed-SKU carton consolidation, manufacturing kitting, or bulk mixed-SKU returns processing as a core operational pattern (not an edge case)?
- Whether pharma/food customers' preference for strict single-lot-per-container traceability is a hard requirement (favoring Model A) or a soft preference that could coexist with Model B's flexibility (used only where needed, single-content as the common case within a Model B schema).

This input feeds directly into `docs/domain/domain-decisions.md` B1/B2 and `docs/adr/003-container-model-lpn-hu.md`.
