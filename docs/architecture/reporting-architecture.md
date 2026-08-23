# Reporting Architecture

Source: CLAUDE.md §1, §2, §4 (Reporting, Documents), §14, §23

## 1. Principle

Reports and operational documents must not contain business transaction logic (CLAUDE.md §14). Report generation must never change WMS transaction state (CLAUDE.md §14). Reporting/document engines are external, replaceable capabilities integrated via adapters (CLAUDE.md §2, §32) — not embedded in core domain logic. **This document was reviewed against the corrected inventory-integration model in `docs/domain/bounded-contexts.md` §5–§11 and found already consistent**: Reporting/Documents were, and remain, read-only consumers of post-commit data from all core contexts (§3 below), never a party to an authoritative mutation. The projections described in §3 follow the general projection rules in `docs/domain/bounded-contexts.md` §7 (authoritative-owner-plus-projections, never the reverse).

## 2. Scope Split: Reporting vs. Documents

CLAUDE.md §4 lists Reporting and Documents as distinct bounded contexts. This document covers both, since they share the same architectural pattern (read-only projection + external rendering/delivery), while `docs/domain/bounded-contexts.md` keeps them as separate context entries for ownership clarity.

| | Reporting | Documents |
|---|---|---|
| Examples (CLAUDE.md §4) | Customer reports, operational reports, management reports, scheduled reports, report subscriptions, report exports, report delivery | Pre-tally sheet, picking slip, putaway sheet, GRN, packing slip, loading sheet, dispatch manifest, cycle count sheet, document repository, document versioning |
| Nature | Analytical/summary views, often filtered/aggregated, often scheduled/subscribed | Operational, transaction-specific, often generated at a specific point in a workflow (e.g., GRN at receipt completion) |
| Content types (CLAUDE.md §14) | inventory, stock aging, SLA, billing, cold chain, operations, activity, customer-specific reports | — |

## 3. Reporting/Document Abstraction (CLAUDE.md §14)

```
Core Bounded Contexts (Inbound, Inventory, Outbound, Yard, Cold Chain, 3PL/Billing)
    │  (read-only projections / query models, or consumed events)
    ▼
Reporting & Documents Abstraction
    │  (template resolution, data assembly — no business rules)
    ▼
Rendering/Delivery Adapter  (PDF, XLSX, CSV, print, email, scheduled delivery — vendor-replaceable)
    │
    ▼
Output (preview, file, print, email, report history / document repository)
```

Core contexts never call into Reporting/Documents synchronously as part of a business transaction — a report or document is always generated *from* already-committed state, after the fact (or from a scheduled/subscribed trigger), never as a precondition for a transaction to complete. This directly enforces "report generation must not change WMS transaction state" (CLAUDE.md §14) and, by extension, must not be a dependency that can block a transaction either.

## 4. Required Delivery Capabilities (CLAUDE.md §14, verbatim)

- preview
- PDF
- XLSX
- CSV
- printing
- email
- scheduled delivery
- report history
- document repository

## 5. Template-Driven Generation

Document/report content and layout are template-driven, consistent with CLAUDE.md §6 (configuration over customer-specific code). A customer requiring a differently formatted GRN or a custom report layout is satisfied by a document/report template configuration, not by branching code per customer.

## 6. Document Repository and Versioning (CLAUDE.md §4, verbatim)

Generated documents are retained in a document repository with versioning — supporting audit/history requirements (CLAUDE.md §17) and allowing regeneration/reprint without recomputing from scratch or losing the historical record of what was actually issued to a customer at a point in time.

## 7. Tenant Isolation (cross-reference CLAUDE.md §5)

Report and document access is tenant/customer-scoped end-to-end: generation, delivery, history, and the document repository must all enforce the same tenant isolation rules as any other data access path (CLAUDE.md §5, verbatim: "reports," "file/document access" are explicitly named enforcement layers).

## 8. Background Processing (CLAUDE.md §23)

Report generation, scheduled reports, and document generation are explicitly named as background job examples in CLAUDE.md §23 and must be designed for retry, idempotency, monitoring, cancellation where appropriate, dead-letter handling, and failure recovery.

## 9. Replaceable Engine Principle (CLAUDE.md §2, §32)

The reporting engine and document/label rendering engine are named explicitly in CLAUDE.md §32 as components that must be independently replaceable without changing core WMS logic. This is achieved by the same abstraction/adapter pattern used for all external technology: the Reporting/Documents bounded context defines the data-assembly and template-resolution logic; the actual rendering/export/delivery technology sits behind a replaceable adapter.

## 10. Unresolved Decisions

- Specific reporting/document rendering engine technology — see `architecture-decisions-pending.md`.
- Report/document template format and templating technology.
- Exact set of standard reports/documents beyond the CLAUDE.md-listed examples (business input required).
- Report subscription model (push vs. pull, per-user vs. per-customer subscriptions).
- Document repository retention policy and storage technology (relates to `docs/data/data-architecture.md` and object storage decision in `architecture-decisions-pending.md`).
