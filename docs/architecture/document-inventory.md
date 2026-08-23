# Document Inventory

Source: full sweep of `docs/` as of the Final Architecture Baseline Review. Authority order per this task's instructions: (1) CLAUDE.md, (2) approved decisions in `docs/domain/domain-decisions.md`, (3) ADRs marked Approved, (4) other architecture/domain documents. This inventory does not delete or restructure any document.

**Classification legend:** **Authoritative** = the source of truth for its subject matter, cited by other documents. **Supporting** = elaborates or applies an authoritative document's decisions without introducing new ones. **Pending** = contains open/business-pending content as its primary subject (not merely a section within an otherwise-settled document).

---

## Product

| File | Purpose | Status | Primary bounded context(s) | Dependencies | Important unresolved decisions | Classification |
|---|---|---|---|---|---|---|
| `product/product-vision.md` | Product scope, actors/roles, non-goals | Stable | Cross-cutting | CLAUDE.md §1, §31 | Final role/permission list; non-goals confirmation | Authoritative (product scope) |
| `product/functional-scope.md` | Functional scope by bounded context | Stable | Cross-cutting | CLAUDE.md §4; `product-vision.md` | Customer Portal write-access scope (§14) | Supporting |

## Domain

| File | Purpose | Status | Primary bounded context(s) | Dependencies | Important unresolved decisions | Classification |
|---|---|---|---|---|---|---|
| `domain/bounded-contexts.md` | Context map, ownership, integration pattern (command-then-event) | Revised twice; current | All contexts | CLAUDE.md §3–§4, §11 | Service-extraction trigger (§12); Automation sub-context split | **Authoritative** |
| `domain/domain-model.md` | Entity/relationship detail within the ownership model | Revised, aligned to `bounded-contexts.md` | All contexts | `bounded-contexts.md` | Warehouse-sharing detail (superseded by B5/ADR-001, see below); Customer Account vs. Customer | Supporting (elaborates `bounded-contexts.md`) |
| `domain/core-entities.md` | Attribute-level entity reference | Revised, aligned | Master Data, Inventory, Inbound, Outbound, Cold Chain, 3PL | `domain-model.md` | Field-level detail throughout marked "assumption" | Supporting |
| `domain/domain-decisions.md` | Decision register: Approved (A1–A16) / Business Required (B1–B10) / Open / Deferred | Actively maintained, current | All contexts | CLAUDE.md; all ADRs | **B1–B10, unresolved by design** | **Authoritative** (for decision status) |
| `domain/container-model.md` | LPN/HU content-structure comparative analysis (Model A/B/C) | Analysis only, no decision | Inventory, Outbound | `domain-decisions.md` B1/B2; `adr/003` | B1/B2 (feeds this analysis, not resolved by it) | Supporting (analysis feeding a pending decision) |
| `domain/domain-invariants.md` | 24 explicit business invariants | Current | All contexts | `domain-decisions.md`, `bounded-contexts.md` | Invariant 21's ownership-transfer command doesn't exist yet (open question) | **Authoritative** (for invariant statements) |
| `domain/lifecycle-specifications.md` | State/transition models for 7 core workflows | Current | Inbound, Inventory, Outbound, Yard, Cold Chain, Returns, RTV | `domain-decisions.md`, `bounded-contexts.md`, `domain-invariants.md` | Multiple lifecycles flagged "(pending B4/B7/B8)" | Supporting |

## Architecture

| File | Purpose | Status | Primary bounded context(s) | Dependencies | Important unresolved decisions | Classification |
|---|---|---|---|---|---|---|
| `architecture/system-architecture.md` | Layering, component view, deployment topology, anti-goals | Stable, not touched in later passes | Cross-cutting | CLAUDE.md §2–§3, §27–§28 | Single-unit vs. multi-unit initial deployment (§7) | **Authoritative** (system-level structure) |
| `architecture/application-architecture.md` | Layered responsibilities, command pattern, idempotency, error handling | Revised (command-based Inventory integration) | Cross-cutting | `bounded-contexts.md` §5 | CQRS adoption; idempotency-key storage | Supporting |
| `architecture/integration-architecture.md` | Canonical integration pattern (general) | Revised (command clarification added) | Integration | `bounded-contexts.md` | Integration framework technology; partial-failure policy per message type | Supporting |
| `architecture/integration-contracts.md` | Canonical pattern applied per external-system category (15 categories) | Current, detailed | Integration, Automation, Cold Chain, Labels | `integration-architecture.md`, `automation-architecture.md`, `cold-chain-architecture.md`, `label-architecture.md` | Retry/backoff parameters; reconciliation frequency | Supporting (elaborates `integration-architecture.md`) |
| `architecture/event-architecture.md` | Event categories, authority rule (A13), causation (A14) | Revised (command-then-event correction + A13/A14 added) | Cross-cutting | `bounded-contexts.md` §5 | Transport technology; delivery-guarantee technology; full event catalogue completion (superseded in part by `event-catalogue.md`) | **Authoritative** (event principles) |
| `architecture/event-catalogue.md` | Canonical event list, 7 categories, Billing source-mapping table | Current, detailed | Cross-cutting | `event-architecture.md`, `command-catalogue.md` | B9 (Billing mapping — several rows explicitly marked pending); Packing ambiguity unresolved | Supporting (elaborates `event-architecture.md`); **Pending** for its §H mapping specifically |
| `architecture/multi-tenancy.md` | Tenant isolation enforcement layers, shared-warehouse recommendation | Revised (B5/B6 cross-referenced) | Cross-cutting | CLAUDE.md §5 | B5 final confirmation; B6 default policy; database-layer mechanism (technology) | **Authoritative** (tenant isolation) |
| `architecture/security-architecture.md` | AuthN/AuthZ model, secrets, encryption | Stable, not touched in later passes | Cross-cutting | CLAUDE.md §16–§18 | Identity technology; final role/permission matrix; ABAC vs. RBAC-with-scoping implementation choice | **Authoritative** (security principles) |
| `architecture/cold-chain-architecture.md` | Cold Chain separation of concerns, Impact Analysis persistence | Revised (A15 added; device/telemetry separation) | Cold Chain | `bounded-contexts.md` §10 | B10 (retention); sensor telemetry-gap detection (open question) | Supporting |
| `architecture/automation-architecture.md` | Automation integration pattern (AGV/AMR/WCS/PLC) | Stable, not touched in later passes | Automation | CLAUDE.md §8 | Synchronous vs. async contract per equipment class; edge deployment model | Supporting |
| `architecture/reporting-architecture.md` | Reporting/Documents abstraction, no-mutation rule | Revised (projection terminology aligned) | Reporting, Documents | CLAUDE.md §14 | Rendering engine technology; template format | Supporting |
| `architecture/label-architecture.md` | Label generation pattern, Edge/Print Agent | Revised (LPN ownership clarified) | Labels | CLAUDE.md §15 | Rendering technology; whether rendering happens centrally or at the edge | Supporting |
| `architecture/document-catalogue.md` | Every operational document: source/format/access/audit | Current, detailed | Inbound, Inventory, Outbound, Returns, Cold Chain, 3PL | `reporting-architecture.md` | SLA report depends on undefined SLA entity (open question) | Supporting |
| `architecture/label-catalogue.md` | Every label type: template/routing/queue/audit | Current, detailed | Labels | `label-architecture.md` | Mixed-content label shape depends on B1/B2 | Supporting |
| `architecture/architecture-review-status.md` | Report from the prior (lifecycle/invariant/catalogue) refinement pass | Historical snapshot, superseded in currency by this review but not contradicted | Cross-cutting | All Phase-2–8 documents from that pass | Numbering-note flagged, not a contradiction | Supporting (historical record — **not obsolete**, but superseded as the "latest status" by this document's own final report) |

## API

| File | Purpose | Status | Primary bounded context(s) | Dependencies | Important unresolved decisions | Classification |
|---|---|---|---|---|---|---|
| `api/api-principles.md` | API contract standards, versioning, idempotency, tenant context | Revised (command/event distinction corrected) | Cross-cutting | CLAUDE.md §18 | Protocol/style choice (technology); versioning mechanism (technology); API gateway (technology) | **Authoritative** (API principles) |
| `api/command-catalogue.md` | ~60 conceptual commands, all contexts | Current, detailed | All contexts | `bounded-contexts.md` §5, `lifecycle-specifications.md` | Several commands flagged "(pending B4/B7)"; Inventory aggregate-boundary-dependent idempotency-key design | Supporting |

## Data

| File | Purpose | Status | Primary bounded context(s) | Dependencies | Important unresolved decisions | Classification |
|---|---|---|---|---|---|---|
| `data/data-architecture.md` | Data ownership, inventory-integrity data implications, tenant-aware indexing | Revised (tenant fields, reversal/split-merge referenced) | Cross-cutting | CLAUDE.md §19; `domain-decisions.md` A5/A10/A11/A12 | Database technology; single vs. multi-database; concurrency strategy (technology) | **Authoritative** (data principles) |

## ADR

| File | Purpose | Status | Primary bounded context(s) | Dependencies | Important unresolved decisions | Classification |
|---|---|---|---|---|---|---|
| `adr/README.md` | ADR process/template | Stable | N/A | — | Process itself is a proposed default, not confirmed with the team | Supporting |
| `adr/architecture-decisions-pending.md` | 17 pending technology decisions | Current, to be updated in this pass (Phase 7) | Cross-cutting | All architecture documents | All 17 — by definition | **Pending** |
| `adr/001-shared-warehouse-model.md` | Shared warehouse ADR | Recommended, Pending Business Decision | Master Data, Inventory, Multi-tenancy | B5 | B5 final confirmation | **Pending** |
| `adr/002-inventory-consistency-boundary.md` | Aggregate boundary ADR | Deferred | Inventory | A10 | Aggregate boundary itself (deferred by design, not business-pending) | **Pending** (architecturally deferred) |
| `adr/003-container-model-lpn-hu.md` | Container model ADR | Mixed: A1–A3 Approved, B1/B2 Pending | Inventory, Outbound, Labels | `container-model.md` | B1/B2 | **Pending** (for its B1/B2 portion) |
| `adr/004-lot-batch-traceability.md` | Lot vs. Batch ADR | Pending Business Decision | Inventory | B3 | B3 | **Pending** |
| `adr/005-reservation-vs-allocation.md` | Reservation/Allocation staging ADR | Pending Business Decision | Outbound, Inventory | B4 | B4 | **Pending** |
| `adr/006-inventory-split-merge-genealogy.md` | Split/merge genealogy ADR | Approved (conceptual); schema Deferred | Inventory | A12 | Physical schema (deferred, not business-pending) | Supporting (conceptual portion Approved) |
| `adr/007-event-authority-and-billing.md` | Event authority + Billing mapping ADR | Mixed: A13/A14 Approved, B9 Pending | Cross-cutting, 3PL/Billing | B9 | B9 | **Pending** (for its B9 portion) |

---

## Obsolete / Duplicate / Superseded / Contradictory Documents

**None found to be obsolete, duplicate, or contradictory.** Specifically checked:

- `architecture/event-architecture.md` vs. `architecture/event-catalogue.md`: **Not duplicate** — the former states principles and categories; the latter is the concrete catalogue built on those principles. Kept separate deliberately (elaboration, not replacement).
- `architecture/integration-architecture.md` vs. `architecture/integration-contracts.md`: **Not duplicate** — same relationship as above (general pattern vs. per-category application).
- `architecture/reporting-architecture.md`/`label-architecture.md` vs. `architecture/document-catalogue.md`/`label-catalogue.md`: **Not duplicate** — same relationship.
- `architecture/architecture-review-status.md`: **Superseded in currency only** by this review's own final report (`docs/architecture/final-architecture-review.md`, Phase 10 of this pass) — not contradicted, not obsolete; retained as the historical record of the prior pass's findings.
- No document was found asserting a decision that contradicts a later-approved decision. The one self-contradictory sentence found in a prior pass (`domain-model.md` §3, Master Data replication) was already corrected before this review began.

**One naming/numbering inconsistency, not a contradiction, carried forward from the prior pass's own report:** `architecture-review-status.md` §4 already documents that a task prompt in that pass used a different A-numbering scheme than the register's actual numbering (A9–A15 vs. the register's real A9–A16). This is a documentation-authoring artifact across task prompts, not a defect in any document itself, and requires no correction — flagged here for completeness of the inventory, per the instruction to identify contradictory documents.
