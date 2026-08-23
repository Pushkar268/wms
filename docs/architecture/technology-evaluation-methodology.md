# Technology Evaluation Methodology

Source of truth for this evaluation: `docs/architecture/architecture-baseline.md`, `docs/architecture/technology-selection-requirements.md`, `docs/architecture/architecture-decisions-pending.md`, `docs/domain/domain-invariants.md`, `docs/domain/domain-decisions.md`. This document explains *how* technologies are evaluated and scored in the documents that follow it — it makes no recommendation itself.

## 1. Evaluation Principle

Per this phase's explicit instruction, technologies are not chosen for popularity. Every candidate is evaluated against **this WMS's actual architecture**, not a generic enterprise-software checklist. Concretely, that means every candidate is checked against:

- The approved architectural decisions (A1–A16) and invariants in `docs/domain/domain-invariants.md` — e.g., a database candidate is scored on its fit for the append-only Inventory Transaction ledger and the deferred aggregate-boundary decision, not on generic "database performance."
- The domain/3PL/cold-chain/automation/ERP/reporting/label/deployment constraints already attached to each category in `docs/adr/architecture-decisions-pending.md`.
- CLAUDE.md's explicit non-negotiables: ERP/IoT/automation/reporting/label/cloud vendor independence (§2, §8, §32), modular-monolith-first (§3), configuration-over-code (§6), multi-tenant isolation at every layer (§5), inventory integrity (§11), and the requirement to evaluate maturity/licensing/scalability/maintenance/integration/lock-in before any technology decision (§26).

## 2. Source Discipline

Every factual claim about a technology (license, support lifecycle, capability) in the documents that follow is labeled with one of three tags:

- **SOURCE-VERIFIED FACT** — confirmed via web research against official documentation, official licensing pages, or other authoritative technical sources during this evaluation. A source citation accompanies the claim.
- **MODEL INFERENCE** — a reasoned judgment (e.g., "this fits the modular-monolith pattern well because...") that is not itself a verifiable external fact, but a conclusion drawn from applying the architecture's requirements to a technology's known design.
- **RECOMMENDATION** — an explicit proposal, always marked **PROPOSED**, never **APPROVED**, per this phase's constraint that Claude Code's own recommendation does not constitute product/architecture approval.

No claim about licensing, performance, or support lifecycle is made without one of these three labels. Where research could not confirm a claim with confidence, it is stated as such rather than presented as fact.

## 3. Scoring Model

### 3.1 Criteria

Each candidate in `docs/architecture/technology-comparison.md` is scored 1–5 (5 = best fit) on the criteria below, grouped into four weighted clusters. The clusters and weights reflect this WMS's own stated priorities — not a generic technology-scoring template:

| Cluster | Weight | Criteria in this cluster | Why this weight |
|---|---|---|---|
| **Domain/Inventory Integrity Fit** | 30% | WMS domain fit; transaction integrity; concurrency; reliability | CLAUDE.md §11 states inventory correctness is one of the highest-priority requirements in the entire system — this cluster is weighted highest because a failure here is the most severe possible failure mode for this specific product, not a generic quality attribute. |
| **Multi-Tenant, Integration & Edge Fit** | 25% | Multi-tenancy; integration capability; legacy integration; industrial/edge integration; on-premise support; hybrid support; cloud support | CLAUDE.md §5 (tenant isolation), §7–§8 (ERP/IoT/automation independence), and §27 (cloud/on-prem/hybrid) are all explicit, repeated, non-negotiable requirements specific to this product's 3PL/multi-site nature — weighted second-highest because these are the areas most likely to be under-served by a technology chosen for generic popularity. |
| **Operational Sustainability** | 25% | Developer productivity; maintainability; operational complexity; observability; security; ecosystem; hiring availability | Reflects CLAUDE.md §26's explicit requirement to evaluate maintenance, operational impact, and long-term suitability before selection — and CLAUDE.md §28's anti-overengineering principle, which penalizes unnecessary operational complexity. |
| **Commercial & Longevity Risk** | 20% | Licensing/TCO; vendor lock-in; maturity; upgrade risk | Reflects CLAUDE.md §26's licensing/vendor-lock-in evaluation requirement and §32's principle that core infrastructure choices should remain independently replaceable. |

Scalability and performance are deliberately folded into "Reliability" and "WMS domain fit" respectively rather than given standalone top-level weight, because `docs/architecture/non-functional-requirements.md` §Performance explicitly states no numeric targets exist yet — scoring a standalone "performance" criterion with fabricated precision would violate this evaluation's own source discipline. Where performance is a genuine differentiator (e.g., an in-memory cache vs. no cache), it is captured qualitatively in the category's narrative in `docs/architecture/technology-options.md`, not force-fit into a numeric score.

### 3.2 Score Definitions

| Score | Meaning |
|---|---|
| 5 | Directly and explicitly satisfies the requirement; source-verified where a factual claim is involved; no meaningful gap identified. |
| 4 | Satisfies the requirement well; a minor, manageable gap or dependency exists. |
| 3 | Adequate; satisfies the requirement but with a real trade-off or missing capability that would need to be built or worked around. |
| 2 | Weak fit; satisfies the letter of the requirement but with a significant operational, licensing, or architectural cost. |
| 1 | Poor fit; would require compromising an approved architectural decision or invariant to use. |

A score of 1 in any criterion is treated as a **disqualifying flag** for that candidate in that category, regardless of its weighted total — consistent with this evaluation's instruction not to let an aggregate score paper over a fundamental architectural mismatch (e.g., a technology that cannot support tenant isolation at all would score 1 there and be disqualified outright, no matter how well it scores elsewhere).

### 3.3 Not Every Category Needs a Separate Product

Per this phase's explicit instruction, the evaluation checks for legitimate consolidation before treating all 17 categories as independent purchase decisions. Two consolidations are evaluated explicitly in `docs/architecture/technology-options.md` and carried into the proposed stack:

- **Message Broker and Event Platform** (categories 5–6) are evaluated as one combined decision, since `docs/adr/architecture-decisions-pending.md` already documents them as "closely tied... should be evaluated together, not independently."
- **Observability's three signal types** (logs, metrics, traces) are evaluated for a single vendor-neutral instrumentation layer (OpenTelemetry) feeding potentially different backend tools, rather than three separate category decisions — this is standard practice in the observability space, not a WMS-specific consolidation, and is noted as such.

No other consolidation is assumed without explicit justification in the relevant category's write-up.

## 4. Assumptions Made for This Evaluation

Per CLAUDE.md §26, these are stated explicitly rather than left implicit:

- No confirmed transaction-volume, tenant-count, or warehouse-count figures exist yet (`docs/architecture/non-functional-requirements.md` §Performance) — this evaluation scores for **general enterprise-scale suitability**, not a specific throughput target. Any numeric capacity claim in the documents that follow is explicitly flagged as such.
- No confirmed target ERP/EDI systems, sensor vendors, or printer hardware exist yet (`docs/adr/architecture-decisions-pending.md` #13, #12, #11 "Information still needed") — Integration Framework, IoT, and Label Engine evaluations score for **protocol/ecosystem breadth**, not confirmed fit to a specific named system.
- No confirmed hiring-market or team-expertise constraints exist yet — the "hiring availability" criterion is scored against general enterprise-market availability (a reasonably well-documented, stable signal), not this specific organization's actual hiring pipeline.
- B1–B10 remain unanswered. Where a technology decision's fit depends on one of these, that dependency is stated explicitly in `docs/architecture/technology-recommendations.md` per category — no decision is silently made contingent on an assumed answer.

## 5. Decision Principles Carried Into Every Recommendation

1. Never recommend a technology that would require embedding a specific ERP, IoT, automation, reporting, label, or cloud vendor's SDK inside WMS domain/application code (CLAUDE.md §2, §8, §32) — every recommendation is checked against this before being written down.
2. Prefer mature, well-supported technologies for core WMS functionality over newer or less-proven alternatives, per CLAUDE.md §26 — "mature" is evaluated using the source-verified support-lifecycle/community-health facts gathered in this evaluation, not assumed.
3. Do not introduce a technology/category before a demonstrated need exists (CLAUDE.md §28) — categories already marked "defer" in `docs/adr/architecture-decisions-pending.md` (Cache, Search, API Gateway) are re-evaluated against this evaluation's research but are not automatically "activated" just because this phase exists.
4. Every recommendation remains **PROPOSED**, never **APPROVED**, per this phase's explicit constraint — this methodology document itself does not and cannot approve anything.
