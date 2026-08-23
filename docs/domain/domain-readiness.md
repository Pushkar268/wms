# Domain Readiness Assessment

Source: `docs/domain/domain-model.md`, `docs/domain/core-entities.md`, `docs/domain/domain-decisions.md`, `docs/domain/domain-invariants.md`, `docs/domain/lifecycle-specifications.md`, `docs/domain/container-model.md`. Evaluates whether the domain model is sufficiently stable to begin technology selection. **B1–B10 are not answered here** — each is classified per the A/B/C/D scheme requested.

## Overall Assessment

**The domain model is sufficiently stable for technology selection to begin.** It is **not** sufficiently stable for final database schema commitment — that distinction is the core finding of this document. Every structural decision needed to evaluate technology *categories* (relational vs. non-relational, message-broker-or-not, etc.) is settled; several decisions needed to finalize *field-level schema* are correctly and deliberately still pending.

---

## Status by Area

### Entity Ownership
**Status: Stable.** Every entity in `core-entities.md` has exactly one owning context, consistently applied since the ownership-correction passes. No open ownership questions remain except Cold Chain's Sensor Device registration (Cold Chain vs. Master Data's Equipment — a minor, low-impact open item, not blocking).

### Aggregate Boundaries
**Status: Deliberately open — not a stability gap.** `docs/domain/domain-decisions.md` A10 explicitly declines to fix the Inventory aggregate boundary, and `docs/adr/002-inventory-consistency-boundary.md` documents why: fixing it before command-level concurrency analysis risks locking in the wrong partitioning. This is an **architectural decision required**, not a business decision, and does not require B1–B10 to resolve first — it requires detailed command design work, which can proceed in parallel with technology evaluation (the aggregate boundary informs, but does not depend on, which database technology is chosen).

### Commands
**Status: Stable at the conceptual level.** `docs/api/command-catalogue.md` defines ~60 commands with owner, actor, scope, idempotency, authorization, and audit requirements for every context. A handful of commands (`ReserveInventory`, `StartRepair`/`CompleteRepair`, RTV-specific commands) are explicitly marked inactive-pending-B4/B7/B8 — this is intentional flagging, not an oversight.

### State Machines
**Status: Stable.** `docs/domain/lifecycle-specifications.md` defines states and transitions for all seven core workflows. Several transitions are marked "(pending B#)" where the state machine's shape depends on an unresolved business decision (most notably the entire RTV lifecycle, pending B8) — again, intentional flagging.

### Invariants
**Status: Stable.** `docs/domain/domain-invariants.md` states 24 explicit invariants with enforcement boundary and consequence-of-violation for each. One invariant (21, cross-customer movement) names an operation that has no corresponding command yet — flagged as an open question, not a defect in the invariant statement itself.

### Inventory Ledger
**Status: Stable.** Inventory Transaction as the immutable, authoritative source of truth is one of the most consistently and repeatedly confirmed decisions across every document reviewed (`domain-model.md` §5, `core-entities.md` §4, `data-architecture.md` §4, `domain-invariants.md` Invariants 4–7). No ambiguity found.

### Inventory Balance Projections
**Status: Stable.** Consistently modeled as derived/materialized, never independently written. The mechanism (database view, materialized view, or application-maintained projection) is correctly left as a technology decision (`data-architecture.md` §8).

### LPN/HU
**Status: Structurally stable; content shape pending (B1/B2).** Unified-concept, Pallet-containment, and Carton-alias decisions (A1–A3) are settled. Whether an LPN/HU can hold multiple Products/Lots is the single largest open domain question, fully analyzed in `docs/domain/container-model.md` but not resolved. **This blocks LPN/HU field-level schema, not technology category selection** (a relational database supports either Model A or Model B equally well; the choice affects table/column design, not the database engine choice).

### Lot/Batch
**Status: Structurally stable; one-vs-two-concept question pending (B3).** The instance-vs-configuration ownership split (Inventory vs. Master Data) is settled and consistently applied. Whether Lot and Batch are one concept or two linked concepts is open (`docs/adr/004-lot-batch-traceability.md`). Same blocking scope as LPN/HU: schema-level, not technology-category-level.

### Serial
**Status: Stable with one flagged design gap.** Serial-trackable instance ownership is settled. The absence of a direct Serial→LPN reference (relying on Transaction-ledger reconstruction instead) is a known, documented design choice with a cost trade-off, not an unresolved decision — it can be added at schema-design time without needing further business input.

### Allocation/Reservation
**Status: Structurally stable; staging question pending (B4).** Intent-vs-authority split (Outbound vs. Inventory) is settled and is one of the more thoroughly reasoned parts of the model. One-stage vs. two-stage lifecycle is open (`docs/adr/005-reservation-vs-allocation.md`) — affects command design and ATP behavior, not database technology choice.

### Returns
**Status: Stable as a cross-context capability.** Ownership mapping (`bounded-contexts.md` §9) is settled; Return Authorization exists as an approved first-class entity (A9). Attribute-level schema for Return Authorization has not yet been added to `core-entities.md` — a documentation completeness gap, not a decision gap.

### RTV
**Status: Provisional, structurally dependent on B8.** The entire RTV lifecycle in `lifecycle-specifications.md` §7 is explicitly built on the assumption that Shipment gains a generic destination Party. If B8 resolves differently, this section requires rework, not just extension — this is the one area of the domain model with a real risk of *structural* (not just field-level) change pending a business decision.

### Cold Chain
**Status: Stable.** Zone/Range/device-identity/telemetry separation (`bounded-contexts.md` §10) is settled and consistently applied. Impact Analysis persistence (A15) is settled. Retention duration (B10) and the sensor-telemetry-gap detection gap are open but do not affect structural readiness — they affect retention policy and a monitoring capability respectively, both addable without restructuring the domain model.

### 3PL Billing
**Status: Least stable area, by design.** The billable-event catalogue and per-fact authoritative-source mapping (B9) is the least resolved item in the entire domain model — `docs/architecture/event-catalogue.md` §H has multiple explicit "Pending B9" cells, including an unresolved Packing-event ambiguity. This does not block technology selection (Billing needs the same database/broker/etc. regardless of B9's outcome) but is the single most consequential open item for correct implementation once building begins.

### Audit Model
**Status: Stable.** Consistently stated across every context (CLAUDE.md §17, `domain-invariants.md` Invariant 24, `core-entities.md` §8). General retention policy (beyond the cold-chain-specific B10) remains genuinely undecided and untracked as a named business decision — flagged as a gap in this review (see Recommendations).

### Tenant Isolation
**Status: Stable at the principle level; one architectural decision open.** Enforcement-layer principle (`multi-tenancy.md` §3) is comprehensive and consistently applied. The concrete database-layer mechanism (row-level security vs. schema-per-tenant vs. application-only enforcement) is correctly deferred to technology selection, not a domain-modeling gap.

---

## B1–B10 Classification

| Decision | A. Blocks tech selection | B. Does not block tech selection | C. Blocks database/schema implementation | D. Can remain configurable |
|---|:---:|:---:|:---:|:---:|
| B1 (mixed-SKU LPN/HU) | No | **Yes** | **Yes** | No — this is a structural schema choice, not a runtime toggle |
| B2 (mixed-lot LPN/HU) | No | **Yes** | **Yes** | No — bundled with B1 |
| B3 (Lot vs. Batch) | No | **Yes** | **Yes** | Partially — the *terminology* (display label) can be configurable regardless of outcome; the *structural* question (one entity vs. two linked entities) cannot |
| B4 (Reservation vs. Allocation) | No | **Yes** | **Yes** | No — this changes the command/state model, not a runtime flag |
| B5 (shared warehouse) | No | **Yes** | **Yes** | No — affects a foreign-key nullability/schema shape decision |
| B6 (Location segregation) | No | **Yes** | No — the *mechanism* is already schema-ready (a configuration flag); only the *default value* is pending | **Yes** — explicitly designed to be configurable per Location/Zone |
| B7 (Repair) | No | **Yes** | No — the default (Hold/Quarantine reason) requires no new schema; only a future workflow expansion would | **Yes** — the default is itself a configurable-reason approach |
| B8 (RTV destination Party) | No | **Yes** | **Yes** | No — a structural Shipment schema decision |
| B9 (Billable-event catalogue) | No | **Yes** | No — Billing's own schema (Billable Event, Invoice) is already stable; B9 affects *business rule content* (which event maps to which fact), not the schema shape | **Yes** — the mapping itself is naturally a configuration table, not a code branch |
| B10 (Cold Chain retention) | No | **Yes** | No — affects retention/archival policy, not the transactional schema | **Yes** — retention periods are inherently configuration |

**Pattern:** None of B1–B10 blocks technology *selection*. Four (B1, B2, B4, B5, B8) genuinely block *schema-level* implementation and cannot be deferred to configuration — these are the decisions to prioritize obtaining from the product owner before database design begins. The remaining decisions (B3 partially, B6, B7, B9, B10) either have configurable mechanisms already in place or affect policy/business-rule content that can be added post-schema without restructuring.

---

## Recommendations

1. Proceed to technology evaluation (`docs/architecture/technology-selection-requirements.md`) — the domain model does not block this.
2. Prioritize obtaining B1, B2, B4, B5, and B8 before database schema design begins, per the table above.
3. Add a general (non-cold-chain-specific) audit-retention policy as a tracked open item — currently only the cold-chain-specific case (B10) is a named business decision; general audit retention has no equivalent tracked decision anywhere in the register. This is a gap in the decision register itself, not merely in this readiness assessment, and should be added to `docs/domain/domain-decisions.md` in a future pass.
4. Add attribute-level Return Authorization and Repair (if B7 resolves to a full workflow) entity definitions to `core-entities.md` as a documentation-completeness follow-up — not blocking.
