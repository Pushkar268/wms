# Architecture Baseline

This is the consolidated architecture baseline for the WMS, synthesized from the full documentation set under `docs/`. It is the single reference point for what is settled, what requires a business decision, what requires an architectural decision, what requires a technology decision, and what is deliberately deferred. Every section links to its full source document rather than restating it in full.

**Status tags used throughout:** **APPROVED** · **BUSINESS DECISION REQUIRED** · **ARCHITECTURAL DECISION REQUIRED** · **TECHNOLOGY DECISION REQUIRED** · **DEFERRED**.

---

## 1. Product Scope — **APPROVED**

Enterprise-grade, multi-tenant 3PL WMS supporting general warehousing, ambient/chilled/frozen/configurable cold storage, retail/FMCG/food/pharma/manufacturing use cases, ERP/EDI/API/SFTP/event integration, IoT and industrial automation, operational documents, customer reports, labels, 3PL billing, and a customer portal (CLAUDE.md §1). Full detail: `docs/product/product-vision.md`, `docs/product/functional-scope.md`.

## 2. Architectural Principles — **APPROVED**

Modular, clean-architecture, DDD/bounded-context organization; modular-monolith-first (no premature microservices); API-first; event-driven where it provides clear value; ERP/vendor/device/reporting/label technology independence via adapters; configuration over customer-specific code; inventory integrity as the highest-priority invariant (CLAUDE.md §2–§3, §6, §11, §28). Full detail: `docs/architecture/system-architecture.md`.

## 3. Bounded Contexts — **APPROVED**

Master Data, Inbound, Inventory, Outbound, Yard, 3PL, Cold Chain, Automation, Integration, Reporting, Documents, Labels, Billing, plus Returns/Reverse Logistics as a cross-context capability (not a new context). Customer Portal is explicitly a presentation/channel, not a bounded context. Full detail: `docs/domain/bounded-contexts.md`.

## 4. Context Ownership — **APPROVED**

Every entity has exactly one owning context (verified clean in `docs/architecture/architecture-consistency-report.md` checkpoint #1). Notable resolved boundaries: Inventory owns Lot/Batch/Serial/LPN/HU/Pallet instances (Master Data owns only their tracking configuration); Yard owns Appointment/Dock Assignment/Loading-Unloading (Master Data owns the physical Dock/Door resource). Full detail: `docs/domain/bounded-contexts.md` §3, §6, §10a.

## 5. Domain Model — **APPROVED** (structure) / **BUSINESS DECISION REQUIRED** (several field-level details)

Entity/relationship model is structurally stable (`docs/domain/domain-readiness.md` Overall Assessment). Open field-level questions: LPN/HU content shape (B1/B2), Lot vs. Batch (B3), Reservation staging (B4), Warehouse customer-scope finality (B5), RTV destination model (B8) — none block this baseline. Full detail: `docs/domain/domain-model.md`, `docs/domain/core-entities.md`, `docs/domain/container-model.md`.

## 6. Inventory Authority — **APPROVED**

Inventory is the sole authoritative owner of inventory state, reached only through synchronous commands (`RecordReceipt`, `AllocateInventory`, `ApplyQuarantine`, etc.); events publish only after commit. Inventory Transaction is the immutable ledger; Inventory Balance is a derived projection. The exact aggregate/consistency boundary is **ARCHITECTURAL DECISION REQUIRED**, explicitly deferred (`docs/adr/002-inventory-consistency-boundary.md`). Full detail: `docs/domain/bounded-contexts.md` §5, `docs/domain/domain-invariants.md` §4–7, 13, 18.

## 7. Command Model — **APPROVED**

~60 conceptual commands cataloged with owner, actor, scope, idempotency basis, authorization, and audit requirement (`docs/api/command-catalogue.md`). A handful are inactive pending B4/B7/B8. Full detail: `docs/api/command-catalogue.md`, `docs/architecture/api-event-readiness.md`.

## 8. Event Model — **APPROVED**

Command-then-event pattern; two legitimate event categories (Inventory post-commit vs. workflow-completion) governed by the one-authoritative-source-per-fact rule; `correlation_id`/`causation_id` required on every event envelope (conceptually). Billing's specific per-fact source mapping is **BUSINESS DECISION REQUIRED** (B9). Full detail: `docs/architecture/event-architecture.md`, `docs/architecture/event-catalogue.md`.

## 9. Integration Model — **APPROVED**

Canonical pattern (External System → Adapter → Canonical Model → Application Command → Domain → Committed State → Event → Outbound Adapter) applied uniformly across 15 external-system categories (ERP, WMS-to-WMS, EDI, SFTP, REST, webhooks, async messaging, IoT, AGV/AMR, WCS, Conveyor/Sorter, PLC, Printers, Carriers). No external system may mutate domain state directly. Full detail: `docs/architecture/integration-architecture.md`, `docs/architecture/integration-contracts.md`.

## 10. Multi-Tenancy — **APPROVED** (principle) / **TECHNOLOGY DECISION REQUIRED** (database mechanism)

Platform → 3PL Organization → Customer → Warehouse → Zone → Location hierarchy; enforcement required at every layer independently (API, application, database, authorization, jobs, events, reports, files, integrations); shared-warehouse model architecturally recommended (**BUSINESS DECISION REQUIRED**, B5, final confirmation pending). Database-layer isolation mechanism (RLS/schema-per-tenant/app-only) is unresolved and directly blocks database technology selection criteria. Full detail: `docs/architecture/multi-tenancy.md`, `docs/domain/domain-invariants.md` §1–3.

## 11. Security — **APPROVED** (principle) / **TECHNOLOGY DECISION REQUIRED** (identity provider)

RBAC baseline with ABAC-style tenant/customer/warehouse scoping; service-to-service auth scoped per Tenant; secrets never in source control; encryption in transit/at rest required. Identity provider, secret-management technology, and field-level encryption scope remain open. Full detail: `docs/architecture/security-architecture.md`, `docs/architecture/non-functional-requirements.md` §Security.

## 12. Audit — **APPROVED** (principle) / gap noted (general retention policy)

Every business-critical operation produces an audit record (who/what/when/tenant/warehouse/previous-new value/source/correlation ID/reason); records never casually deletable. A general (non-cold-chain-specific) audit-retention policy has no tracked decision anywhere — flagged as a new gap by `docs/domain/domain-readiness.md`, to be added to the decision register in a future pass. Full detail: `docs/domain/domain-invariants.md` §24.

## 13. Cold Chain — **APPROVED** (structure) / **BUSINESS DECISION REQUIRED** (retention, B10)

Zone configuration (Master Data) / Temperature Range (Cold Chain) / device identity (thin Cold Chain registration) / telemetry (Integration/Automation adapter) separation is settled; Impact Analysis is a persisted, audit-facing record. Retention duration and sensor-offline detection remain open. Full detail: `docs/architecture/cold-chain-architecture.md`, `docs/architecture/document-catalogue.md` §Cold Chain.

## 14. Automation — **APPROVED**

WMS Task → Automation Interface → Vendor Adapter → Physical Equipment pattern; automation completion always routes back through the owning context's own command (Inventory is never called directly by an automation adapter). Synchronous-vs-async contract per equipment class is **ARCHITECTURAL DECISION REQUIRED** (not business-pending). Full detail: `docs/architecture/automation-architecture.md`.

## 15. Reporting — **APPROVED**

Read-only projection, template-driven, never a precondition for or side effect of a WMS transaction (CLAUDE.md §14). Full detail: `docs/architecture/reporting-architecture.md`, `docs/architecture/document-catalogue.md`.

## 16. Documents — **APPROVED**

Every operational document catalogued with source, format, access, and audit requirement; document repository is versioned. SLA report depends on an undefined SLA entity — a documentation gap, not a contradiction. Full detail: `docs/architecture/document-catalogue.md`.

## 17. Labels — **APPROVED**

Template-driven, symbology/standard-compliant, Print Queue → Edge/Print Agent → Physical Printer pipeline; kept architecturally distinct from general Reporting. Mixed-content label shape depends on B1/B2. Full detail: `docs/architecture/label-architecture.md`, `docs/architecture/label-catalogue.md`.

## 18. Billing — **APPROVED** (structure) / **BUSINESS DECISION REQUIRED** (catalogue, B9)

Billable Event derived asynchronously from its single authoritative source event, never independently double-derived; Invoice aggregates Billable Events per period. The full billable-event catalogue and its per-fact source mapping — including an explicitly unresolved Packing-event ambiguity — is the least-resolved item in the entire baseline. Full detail: `docs/domain/domain-decisions.md` B9, `docs/architecture/event-catalogue.md` §H, `docs/adr/007-event-authority-and-billing.md`.

## 19. Customer Portal — **APPROVED**

Presentation/channel only, not a bounded context; authenticates as a Customer-scoped principal calling existing contexts' APIs (Inventory read, Outbound, Reporting, Documents, Billing). Order write-access scope remains open (`docs/product/functional-scope.md` §14). Full detail: `docs/domain/bounded-contexts.md` §8.

## 20. API Architecture — **APPROVED** (principle) / **TECHNOLOGY DECISION REQUIRED** (protocol/style)

Versioned, documented, DTO-bounded (never raw domain aggregates), idempotent-where-appropriate, tenant-context-validated on every request. REST-vs-other protocol choice, versioning mechanism, and API Gateway introduction remain open. Full detail: `docs/api/api-principles.md`, `docs/architecture/api-event-readiness.md`.

## 21. Data Architecture — **APPROVED** (principle) / **TECHNOLOGY DECISION REQUIRED** (database, concurrency mechanism)

Per-context data ownership; command-vs-event as the two (non-interchangeable) cross-context data-access mechanisms; tenant-aware indexing as a primary access pattern. Database technology, single-vs-multi-database, and optimistic-vs-pessimistic concurrency strategy remain open, explicitly deferred as future technology decisions. Full detail: `docs/data/data-architecture.md`.

## 22. Reliability — **APPROVED** (principle) / **TECHNOLOGY DECISION REQUIRED** (mechanisms)

Idempotency, retries, timeout, circuit-breaking (conceptual), dead-letter handling, reconciliation, and partial-failure handling all stated as requirements with per-command/per-integration detail. Mechanisms and parameters (retry backoff, reconciliation frequency) remain open. Full detail: `docs/architecture/non-functional-requirements.md` §Reliability, `docs/architecture/integration-contracts.md` §3.

## 23. Observability — **APPROVED** (principle) / gaps noted (dashboards, alerting)

Correlation/causation ID propagation fully specified conceptually. Operational dashboards and general alerting policy are newly-identified gaps with no prior tracked decision — added to this baseline's risk list (§Recommendations below), not yet in the decision register. Full detail: `docs/architecture/non-functional-requirements.md` §Observability.

## 24. Deployment Considerations — **APPROVED** (principle) / **TECHNOLOGY DECISION REQUIRED** (model)

Cloud/private cloud/on-premise/hybrid all must be supportable; not every warehouse has continuous connectivity. Concrete deployment packaging (containerized vs. cloud-native) is open. Full detail: `docs/architecture/system-architecture.md` §4, `docs/architecture/non-functional-requirements.md` §Deployment.

## 25. Edge Architecture — **APPROVED** (principle) / **TECHNOLOGY DECISION REQUIRED** (implementation)

Printers, scanners, IoT gateways, automation adapters, and local integrations must tolerate intermittent/no connectivity via store-and-forward queuing; a lightweight local edge agent is the architecturally-favored *pattern* (not product). Full detail: `docs/adr/architecture-decisions-pending.md` #17, `docs/architecture/technology-selection-requirements.md` §17.

## 26. Technology Decisions Pending — **TECHNOLOGY DECISION REQUIRED** (all 17, by definition)

Frontend, Backend/Runtime, Database, Cache, Message Broker, Event Platform, Object/File Storage, Search, Authentication/Identity, Reporting Engine, Label Engine, IoT Platform/Protocol, Integration Framework, API Gateway, Observability, Deployment Model, Edge Architecture. Every category now carries domain-model, 3PL, cold-chain, automation, ERP-integration, reporting, label, and deployment constraints (`docs/adr/architecture-decisions-pending.md`, updated this pass). No product is selected anywhere in the baseline.

---

## Consolidated Decision-Status Summary

| Status | Count | Examples |
|---|---|---|
| **APPROVED** | 19 of 26 sections fully; 7 more approved-in-principle with an open technology/business sub-item | §1–4, 6 (structure), 7–9, 10 (principle), 11–12 (principle), 13 (structure), 14–17, 18 (structure), 19–25 (principle) |
| **BUSINESS DECISION REQUIRED** | Present in §5, 10, 13, 18 | B1–B10, see `docs/domain/domain-decisions.md` |
| **ARCHITECTURAL DECISION REQUIRED** | Present in §6, 14 | Inventory aggregate boundary (`adr/002`); Automation sync/async contract per equipment class |
| **TECHNOLOGY DECISION REQUIRED** | Present in §10–11, 20–26 | All 17 categories in `docs/architecture/technology-selection-requirements.md` |
| **DEFERRED** | Physical schema for reversal/split-merge; Cache/Search/API-Gateway introduction; general audit-retention policy | See `docs/domain/domain-decisions.md` §4 Deferred Decisions |

## Recommendations Carried Into This Baseline

1. Two newly-identified observability gaps (operational dashboards, general alerting policy) and one newly-identified audit gap (general retention policy) should be added to `docs/domain/domain-decisions.md` as tracked Open Questions in a follow-up pass — they were surfaced during this review but not yet formally registered.
2. Prioritize B1, B2, B4, B5, and B8 among the business decisions, per `docs/domain/domain-readiness.md`'s finding that these are the only ones that structurally block schema-level implementation.
3. Prioritize the Database and Backend/Runtime technology categories first among the 17 pending technology decisions, since they gate the resolution of the multi-tenant isolation mechanism and the Inventory aggregate-boundary decision.

This baseline supersedes no prior document — it is a synthesis and index. Where any statement here appears to conflict with a source document, the source document (per the authority order: CLAUDE.md → `domain-decisions.md` → Approved ADRs → other architecture/domain documents) governs.
