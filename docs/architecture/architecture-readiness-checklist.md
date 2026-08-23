# Architecture Readiness Checklist

Source: `docs/architecture/architecture-baseline.md` and every document it consolidates. Status model: **[PASS]** · **[BLOCKED]** · **[OPEN]** · **[DEFERRED]** · **[NOT REQUIRED]**. This checklist evaluates readiness to proceed to each of eight subsequent phases — it does not itself advance to any of them.

---

## 1. Technology Evaluation

**[PASS]**

- Every one of the 17 technology categories has documented functional/non-functional/integration/multi-tenant/operational/licensing/deployment/failure requirements and evaluation criteria (`docs/architecture/technology-selection-requirements.md`).
- Domain-model, 3PL, cold-chain, automation, ERP-integration, reporting, label, and deployment constraints are attached to every pending decision (`docs/adr/architecture-decisions-pending.md`).
- No business decision (B1–B10) blocks the start of this phase (`docs/domain/domain-readiness.md` §B1–B10 Classification — all marked "does not block tech selection").
- **Ready to proceed.**

## 2. ADR Approval

**[OPEN]**

- Seven ADRs exist; four carry a definitive Approved-or-Pending status per their own text (`001` Recommended/Pending, `002` Deferred, `004`/`005` Pending, `007` Mixed).
- `002` (Inventory Consistency Boundary) and `006` (Split/Merge Genealogy)'s conceptual portions are Approved but their resolution mechanism (aggregate boundary; physical schema) is explicitly not an ADR-approval matter — it requires design work, not a vote.
- **Open, not blocked:** ADR approval can proceed for the already-Approved portions (A1–A16 collectively); the Pending-Business-Decision ADRs (`001`, `003`'s B1/B2 portion, `004`, `005`, `007`'s B9 portion) cannot be marked Approved until their respective business decisions resolve — this is expected and correctly reflected in each ADR's own Status section, not a defect.

## 3. Database / Schema Design

**[BLOCKED]**

- Blocked by: the Inventory aggregate-boundary decision (`docs/adr/002-inventory-consistency-boundary.md`, architectural, not yet resolved) and five business decisions with direct schema impact — B1, B2, B4, B5, B8 (`docs/domain/domain-readiness.md` §B1–B10 Classification, column C).
- Also blocked by: the database technology selection itself (Phase 1 above must complete first for this specific category).
- **Not ready.** Proceeding to schema design before these resolve risks a costly rework of the LPN/HU, Allocation/Reservation, Warehouse, and Shipment (RTV) schemas specifically.

## 4. API Contract Design

**[OPEN]**

- Command/event conceptual contracts are complete (`docs/api/command-catalogue.md`, `docs/architecture/event-catalogue.md`).
- Field-level DTO schemas, canonical integration model schemas, and the structured error response schema do not exist yet (`docs/architecture/api-event-readiness.md` §Missing Contracts Identified) — correctly not yet created, since API protocol/style (REST vs. other) is itself a pending technology decision (`docs/api/api-principles.md` §9).
- **Open, not fully blocked:** contract-shape design (which fields, which validation rules) can begin once the API protocol/style technology decision is made; it does not require B1–B10 to resolve first for most commands, except where a command's shape is itself B-dependent (e.g., `ReserveInventory`, RTV commands).

## 5. Application Skeleton Creation

**[BLOCKED]**

- Blocked by: Backend/Runtime technology selection (Phase 1), which has not occurred.
- Also blocked by: the same aggregate-boundary and schema-impacting business decisions as Phase 3, since a skeleton's module/package structure would otherwise need rework once those resolve.
- **Not ready — and explicitly out of scope for this review regardless**, per this task's constraints (no source-code directories).

## 6. UI Development

**[BLOCKED]**

- Blocked by: Frontend technology selection (Phase 1, not yet done), API contract design (Phase 4, open), and Customer Portal write-access scope (`docs/product/functional-scope.md` §14, still unresolved — affects whether portal UI needs order-creation flows).
- **Not ready — and explicitly out of scope for this review regardless.**

## 7. Integration Implementation

**[BLOCKED]**

- Blocked by: Integration Framework technology selection (Phase 1), canonical model field-level schemas (not yet defined, Phase 4 gap), and — for ERP/EDI specifically — the still-unknown target ERP/EDI systems (`docs/adr/architecture-decisions-pending.md` #13 "Information still needed").
- **Not ready — and explicitly out of scope for this review regardless.**

## 8. Infrastructure Implementation

**[BLOCKED]**

- Blocked by: Deployment Model and Edge Architecture technology selections (Phase 1), both currently open.
- **Not ready — and explicitly out of scope for this review regardless, and explicitly prohibited by this task's constraints (no Docker, no infrastructure, no deployment manifests).**

---

## Summary

| Phase | Status |
|---|---|
| 1. Technology Evaluation | **[PASS]** |
| 2. ADR Approval | **[OPEN]** |
| 3. Database/Schema Design | **[BLOCKED]** |
| 4. API Contract Design | **[OPEN]** |
| 5. Application Skeleton Creation | **[BLOCKED]** |
| 6. UI Development | **[BLOCKED]** |
| 7. Integration Implementation | **[BLOCKED]** |
| 8. Infrastructure Implementation | **[BLOCKED]** |

**The architecture is ready for Phase 1 (Technology Evaluation) only.** Phases 3 and 5–8 are blocked by technology selection, schema-impacting business decisions, or both. Phases 2 and 4 are open (partially actionable) but not fully unblocked. **No phase beyond Technology Evaluation should begin yet** — this matches the task's stated expected outcome exactly.
