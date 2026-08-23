# Technology Selection Requirements

Source: consolidates requirements from every architecture/domain document reviewed in this baseline pass. **No technology is selected here.** Each category below defines what a candidate technology must satisfy, to be used as the evaluation rubric during the (separate, subsequent) technology-evaluation phase. Per instruction, no specific product is recommended unless an existing Approved ADR already does so — none of the seven existing ADRs makes a product-level recommendation, so no category below names one.

---

## 1. Frontend

- **Functional requirements:** Operational warehouse UI (RF/handheld-compatible), Customer Portal (presentation/channel per `bounded-contexts.md` §8, not a bounded context), admin/configuration UI.
- **Non-functional requirements:** Usable on handheld/RF scanner form factors; accessible; responsive under warehouse-floor conditions (gloves, poor lighting — operationally implied by CLAUDE.md's warehouse-operator role, not separately specified).
- **Integration requirements:** Consumes the API layer exclusively (per `api-principles.md` §2, "Presentation/UI API" boundary) — never bypasses commands to reach domain state directly.
- **Multi-tenant requirements:** Must render Customer Portal in a strictly tenant/customer-scoped context (`multi-tenancy.md` §3); no client-side-only tenant filtering (explicit CLAUDE.md §5 prohibition).
- **Operational requirements:** Must support offline/degraded operation for warehouse-floor scanning where connectivity to the core WMS may be intermittent (`system-architecture.md` §4).
- **Licensing considerations:** Not yet evaluated — deferred to the technology-evaluation phase itself.
- **Deployment considerations:** Must be deployable in on-prem/edge contexts for warehouse-floor use, not solely cloud-hosted.
- **Failure/recovery requirements:** Must degrade gracefully on connectivity loss rather than becoming unusable (ties to the edge/offline architecture decision, category 17).
- **Evaluation criteria:** Suitability for handheld/RF devices and barcode input; offline-tolerance support; accessibility; ecosystem maturity; team familiarity (per CLAUDE.md §26).

## 2. Backend / Runtime

- **Functional requirements:** Must support the full command/event model in `command-catalogue.md`/`event-catalogue.md`; clean-architecture layering (`system-architecture.md` §1); modular-monolith-first (`bounded-contexts.md` §1).
- **Non-functional requirements:** Strong concurrency-control support (required by Invariant 13/18, `domain-invariants.md`); mature transactional semantics.
- **Integration requirements:** Must support the protocol breadth named in `integration-contracts.md` (REST, SOAP, EDI, SFTP, webhooks, async messaging) via its ecosystem, not necessarily built-in.
- **Multi-tenant requirements:** Must support carrying tenant/customer context through every layer without leakage (dependency-inversion-friendly for enforcing this at the application layer, `system-architecture.md` §3).
- **Operational requirements:** Must support the observability requirements in `non-functional-requirements.md` (structured logging, correlation/causation propagation) via its ecosystem.
- **Licensing considerations:** Prefer mature, well-supported, non-restrictive licensing (CLAUDE.md §26).
- **Deployment considerations:** Must support cloud/on-prem/hybrid deployment (CLAUDE.md §27); must not mandate a single cloud provider's proprietary runtime.
- **Failure/recovery requirements:** Must support the error-classification and idempotent-retry patterns in `application-architecture.md` §5–§6.
- **Evaluation criteria:** Maturity/long-term support; concurrency/transaction quality; EDI/legacy-protocol ecosystem availability; team expertise; hiring-market availability (per `adr/architecture-decisions-pending.md` #2, carried forward).

## 3. Database

- **Functional requirements:** Must support the Inventory Transaction ledger (append-only, immutable) and Inventory Balance projection pattern (`data-architecture.md` §4); must support the eventual aggregate-boundary decision (`adr/002`) without requiring a database-technology change to implement whatever boundary is chosen.
- **Non-functional requirements:** ACID transaction support; strong concurrency control (pessimistic and/or optimistic); foreign-key/constraint support (`data-architecture.md` §3).
- **Integration requirements:** Must support the tenant-aware indexing pattern (`data-architecture.md` §5) as a primary access pattern, not an afterthought.
- **Multi-tenant requirements:** **Directly blocks a specific decision** — must be evaluated against all three candidate tenant-isolation mechanisms (row-level security, schema-per-tenant, application-only enforcement) named in `multi-tenancy.md` §8, since this decision is explicitly unresolved and database-technology-dependent.
- **Operational requirements:** Migration tooling/versioned schema-change support (CLAUDE.md §19 — no manual production schema changes).
- **Licensing considerations:** Evaluate per CLAUDE.md §26 (licensing, vendor lock-in).
- **Deployment considerations:** Must support cloud, on-prem, and hybrid hosting (CLAUDE.md §27) without a single-cloud-provider lock-in, per the portability recommendation already noted for Object Storage (category 7) and applicable here too.
- **Failure/recovery requirements:** Must support the reversal/correction (A11) and split/merge (A12) conceptual operations at the schema level once designed; must not preclude the audit-immutability requirement (Invariant 5).
- **Evaluation criteria:** ACID/concurrency quality (primary); tenant-isolation mechanism support; operational maturity; horizontal scalability; hosting flexibility. **A relational/ACID-compliant category remains the architectural recommendation** (carried forward from `adr/architecture-decisions-pending.md` #3) — product selection within that category is not made here.

## 4. Cache

- **Functional requirements:** Support for caching resolved configuration (tracking rules, allocation strategy, label/document templates) and other read-heavy, infrequently-changing data.
- **Non-functional requirements:** Low-latency reads; safe invalidation semantics.
- **Integration requirements:** Must not become a path by which stale data bypasses tenant-isolation enforcement (`multi-tenancy.md` §3) — cache keys must always be tenant/customer-scoped.
- **Multi-tenant requirements:** Cache entries must never leak across tenant/customer scope; invalidation must be scoped correctly on Master Data changes (`bounded-contexts.md` §7 projection rules apply equally to a cache as to any other projection).
- **Operational requirements:** Should not become a hidden source-of-truth — always a projection of an authoritative store.
- **Licensing considerations:** Not yet evaluated.
- **Deployment considerations:** Must support on-prem deployment if introduced (no cloud-only caching layer, consistent with §27).
- **Failure/recovery requirements:** Cache unavailability must degrade to the authoritative source, never to an error or a stale-without-fallback state.
- **Evaluation criteria:** **Introduction itself remains deferred** (`adr/architecture-decisions-pending.md` #4) pending a demonstrated performance need — evaluation criteria apply only once that need is confirmed.

## 5. Message Broker

- **Functional requirements:** Must support the command-vs-event distinction (`bounded-contexts.md` §1) — i.e., must not be used as a substitute for the synchronous command path; must support the post-commit event publication pattern.
- **Non-functional requirements:** At-least-once delivery minimum (`event-architecture.md` §6); per-aggregate ordering where required (§7).
- **Integration requirements:** Must support the dead-letter/reconciliation/replay requirements in `integration-contracts.md` §3.
- **Multi-tenant requirements:** Messages must carry tenant/customer context; topic/queue partitioning strategy must not allow cross-tenant message visibility.
- **Operational requirements:** Must support the edge/offline queueing need for disconnected warehouses (`integration-architecture.md` §11) — either natively or via a local buffering component.
- **Licensing considerations:** Not yet evaluated.
- **Deployment considerations:** Must support on-prem/hybrid deployment; evaluate operational overhead against CLAUDE.md §28's anti-overengineering guidance.
- **Failure/recovery requirements:** Dead-letter handling, replay support (per `integration-contracts.md` §3).
- **Evaluation criteria:** Delivery/ordering guarantees needed per use case; operational overhead; edge/offline compatibility. **Closely tied to categories 2 (Backend) and 6 (Event Platform) — evaluate together**, per `adr/architecture-decisions-pending.md` #5.

## 6. Event Platform

- **Functional requirements:** Must support the full event catalogue structure (`event-catalogue.md`) — Categories A–G, with `event_id`/`correlation_id`/`causation_id` envelope fields (A14).
- **Non-functional requirements:** Support for the one-authoritative-source-per-fact enforcement pattern (A13) — at minimum, must not make it harder to distinguish Category A from Category B events at the transport level.
- **Integration requirements:** Must support outbound integration-event publication per `integration-contracts.md`'s canonical pattern.
- **Multi-tenant requirements:** Same as Message Broker.
- **Operational requirements:** Must support event replay for audit/reconciliation purposes (ties to `domain-invariants.md` Invariant 24's auditability requirement).
- **Licensing considerations:** Not yet evaluated.
- **Deployment considerations:** Same as Message Broker.
- **Failure/recovery requirements:** Must not silently lose events — CLAUDE.md §22's never-silently-swallow-errors principle applies to event delivery, not just synchronous errors.
- **Evaluation criteria:** As `adr/architecture-decisions-pending.md` #6 already recommends: an in-process mechanism for domain events combined with a durable outbox for application/integration events is the architecturally-favored *pattern* (not product) for the modular-monolith-first stage (`bounded-contexts.md` §1).

## 7. Object / File Storage

- **Functional requirements:** Must support the document repository (versioned, per `reporting-architecture.md` §6) and label/print asset storage.
- **Non-functional requirements:** Durability/retention guarantees sufficient for the (currently undefined, per B10 and the general-retention gap) audit-retention needs once those are set.
- **Integration requirements:** Must integrate with the eventual Reporting/Documents and Label rendering technology choices.
- **Multi-tenant requirements:** Tenant/customer-scoped access control at the storage layer (`multi-tenancy.md` §3, "file/document access").
- **Operational requirements:** Support for the document-repository versioning requirement.
- **Licensing considerations:** Not yet evaluated.
- **Deployment considerations:** **Directly named as a portability concern** in `adr/architecture-decisions-pending.md` #7 — must favor an object-storage API with both cloud-managed and self-hosted implementations, to preserve cloud/on-prem/hybrid flexibility (CLAUDE.md §27) without single-cloud-vendor commitment.
- **Failure/recovery requirements:** Must not lose committed documents/labels — durability requirement tied to the compliance-relevance of several document types (GRN, manifest, impact-analysis report — `document-catalogue.md`).
- **Evaluation criteria:** Cloud/self-hosted portability (primary); tenant isolation support; cost at scale; integration fit with rendering technology.

## 8. Search

- **Functional requirements:** Not yet triggered by a confirmed need — no document identifies a specific search/faceting requirement beyond what relational queries could plausibly serve.
- **Non-functional/Integration/Multi-tenant/Operational/Licensing/Deployment/Failure requirements:** Not evaluated — introduction remains deferred (`adr/architecture-decisions-pending.md` #8) pending a demonstrated need, consistent with CLAUDE.md §28.
- **Evaluation criteria:** Deferred; revisit once catalog/order volume and search/filter UX requirements are known.

## 9. Authentication / Identity

- **Functional requirements:** RBAC baseline, ABAC-style tenant/customer/warehouse scoping (`security-architecture.md` §2–§3); SSO/OAuth2/OIDC/SAML support where required.
- **Non-functional requirements:** Must support the authorization model's principal × role × tenant × customer × warehouse × action × resource evaluation shape (`security-architecture.md` §3).
- **Integration requirements:** Must support service-to-service/integration-account authentication, scoped per Tenant (`security-architecture.md` §5).
- **Multi-tenant requirements:** Must support either separate identity realms per Tenant/Customer or a shared platform with tenant claims — **explicitly unresolved**, both options must be evaluated (`security-architecture.md` §11).
- **Operational requirements:** Session/token lifetime, refresh, revocation policy support (currently unresolved parameters, not a technology gap).
- **Licensing considerations:** Cost at scale across potentially many customer-portal users across many tenants (`adr/architecture-decisions-pending.md` #9).
- **Deployment considerations:** Must support on-prem/hybrid deployability, not solely a cloud-hosted identity service.
- **Failure/recovery requirements:** Not specified beyond general reliability expectations.
- **Evaluation criteria:** Standards-based (OAuth2/OIDC) maturity is the architecturally-favored *category* (`adr/architecture-decisions-pending.md` #9); custom-built authentication is explicitly disfavored per CLAUDE.md §26.

## 10. Reporting Engine

- **Functional requirements:** Must support the full `document-catalogue.md` output-format list (PDF, XLSX, CSV, preview, print, email, scheduled delivery, report history).
- **Non-functional requirements:** Must not require direct database access bypassing the Reporting context's own read-model assembly (`reporting-architecture.md` §3) — CLAUDE.md §14's no-mutation, no-business-logic-in-reports rule.
- **Integration requirements:** Must consume read models/projections, never write back (`bounded-contexts.md` §7).
- **Multi-tenant requirements:** Must enforce the same tenant/customer scoping as any other data access path (`multi-tenancy.md` §3, "Reports" row).
- **Operational requirements:** Must support the document-repository versioning and background-job reliability requirements (CLAUDE.md §23).
- **Licensing considerations:** Commercial reporting platforms often carry significant licensing cost relevant to a multi-tenant customer base (`adr/architecture-decisions-pending.md` #10).
- **Deployment considerations:** Must be embeddable/on-prem-deployable, not solely SaaS.
- **Failure/recovery requirements:** Report generation failure must not affect any WMS transaction (`reporting-architecture.md` §3).
- **Evaluation criteria:** Output-format completeness; template-driven design support (CLAUDE.md §6); licensing cost; embeddability.

## 11. Label Engine

- **Functional requirements:** Must support all symbologies/standards in `label-catalogue.md` §1–§2 (SSCC, GS1, Code 128, QR, DataMatrix, ZPL-or-equivalent thermal print language).
- **Non-functional requirements:** GS1/SSCC standards-compliance correctness is safety/compliance-relevant (mis-scanned shipments) — higher correctness bar than most other categories.
- **Integration requirements:** Must integrate with the Print Queue → Edge/Print Agent → Physical Printer pipeline (`label-catalogue.md` §4).
- **Multi-tenant requirements:** Template isolation per Tenant/Customer/Warehouse (`label-catalogue.md` §6).
- **Operational requirements:** Retry, duplicate-print protection, reprint authorization (`label-catalogue.md` §5, §7).
- **Licensing considerations:** Not yet evaluated.
- **Deployment considerations:** Must support edge deployment for the Print Agent specifically (connectivity-independent printing, CLAUDE.md §27).
- **Failure/recovery requirements:** Failed print jobs must notify the operator, not silently drop (`label-catalogue.md` §5).
- **Evaluation criteria:** Symbology/standard compliance (primary, given the correctness risk); target-printer-hardware compatibility; Edge/Print Agent integration fit.

## 12. IoT Platform / Protocol

- **Functional requirements:** Must normalize sensor telemetry to the canonical Temperature Reading shape (`cold-chain-architecture.md` §5) before it reaches the Cold Chain domain model; must support multiple sensor vendors without core changes (CLAUDE.md §8).
- **Non-functional requirements:** Telemetry latency must support meaningful excursion detection relative to configured duration thresholds (`cold-chain-architecture.md` §9).
- **Integration requirements:** Protocol breadth (MQTT, HTTP, Modbus, OPC-UA, or vendor-proprietary, per `integration-contracts.md` §2 "IoT Telemetry") absorbed entirely in the adapter layer.
- **Multi-tenant requirements:** Sensor-to-Zone/Location mapping must respect tenant/warehouse scope.
- **Operational requirements:** Must support (or enable building) sensor-offline detection — a gap this review specifically surfaced (`domain-decisions.md` Open Questions).
- **Licensing considerations:** Not yet evaluated.
- **Deployment considerations:** On-prem/edge deployability for warehouses with limited connectivity.
- **Failure/recovery requirements:** Telemetry gaps must not be silently indistinguishable from "normal" readings.
- **Evaluation criteria:** Protocol breadth; latency profile; edge deployability. **Adapter genericity is the primary evaluation lens** — the platform choice must not compromise CLAUDE.md §8's vendor-independence mandate.

## 13. Integration Framework

- **Functional requirements:** Must support the full canonical-pattern breadth in `integration-contracts.md` (ERP, WMS-to-WMS, EDI, SFTP, REST, webhooks, async messaging).
- **Non-functional requirements:** EDI/legacy-protocol support maturity (a common gap in modern frameworks, and a real requirement per CLAUDE.md §1/§7).
- **Integration requirements:** Must support the cross-cutting requirements table in `integration-contracts.md` §3 (idempotency, retries, timeout, circuit-breaking, dead-letter, replay, reconciliation, ordering, dedup, partial failure, audit, correlation, tenant isolation, credential isolation).
- **Multi-tenant requirements:** Same as above — credential isolation per Tenant/integration specifically.
- **Operational requirements:** Must support monitoring/observability integration (CLAUDE.md §21's diagnosability requirement).
- **Licensing considerations:** Not yet evaluated.
- **Deployment considerations:** Must support edge/offline operation for disconnected warehouses.
- **Failure/recovery requirements:** As per §3 of `integration-contracts.md`, comprehensively.
- **Evaluation criteria:** EDI/legacy support maturity; operational visibility; consistency with the Backend Technology choice; which ERPs/EDI standards target customers actually use (not yet known — an information gap, not a technology gap).

## 14. API Gateway

- **Functional requirements:** Centralizing cross-cutting API concerns (auth, rate limiting, versioning routing) — only if a concrete need exists.
- **Non-functional/Integration/Multi-tenant/Operational/Licensing/Deployment/Failure requirements:** Not evaluated — introduction remains deferred while the system is a single modular deployable unit (`system-architecture.md` §5; `adr/architecture-decisions-pending.md` #14).
- **Evaluation criteria:** Deferred; revisit if/when services are extracted from the modular monolith.

## 15. Observability Platform

- **Functional requirements:** Structured logging, metrics, tracing, correlation ID, causation ID propagation (§Observability in `non-functional-requirements.md`); the two newly-identified gaps (operational dashboards, general alerting policy) should inform this evaluation once specified.
- **Non-functional requirements:** Must support cross-boundary correlation (sync and async) — critical given the event-driven architecture.
- **Integration requirements:** Must support the "Request → WMS → Integration → External System → Response" diagnosability chain (CLAUDE.md §21).
- **Multi-tenant requirements:** Log/trace data must itself respect tenant-scoped access where it contains tenant-identifiable data.
- **Operational requirements:** Dead-letter/integration-monitoring visibility (`integration-architecture.md` §10).
- **Licensing considerations:** Cost at scale across many tenants.
- **Deployment considerations:** On-prem/hybrid observability requirements per deployment target.
- **Failure/recovery requirements:** Must not itself become a single point of failure that obscures diagnosis during an incident.
- **Evaluation criteria:** Correlation/causation-ID support from day one is the primary lens (`adr/architecture-decisions-pending.md` #15) — retrofitting is costly.

## 16. Deployment Model

- **Functional requirements:** Must support cloud, private cloud, on-premise, and hybrid (CLAUDE.md §27).
- **Non-functional/Integration/Multi-tenant/Operational requirements:** As stated in `non-functional-requirements.md` §Deployment.
- **Licensing considerations:** Not yet evaluated.
- **Deployment considerations:** A portable, containerizable packaging approach is architecturally favored over single-cloud-provider-native deployment (`adr/architecture-decisions-pending.md` #16).
- **Failure/recovery requirements:** Must support the modular-monolith-first single-or-small-number-of-deployable-units model (`system-architecture.md` §4) without precluding later service extraction.
- **Evaluation criteria:** Portability across the four required deployment modes; operational complexity for self-hosting customers.

## 17. Edge Architecture

- **Functional requirements:** Must support printers, scanners, IoT gateways, automation adapters, and local integrations operating with intermittent/no connectivity to the core WMS (CLAUDE.md §27).
- **Non-functional requirements:** Store-and-forward queuing for connectivity gaps; reconciliation on reconnect (idempotency requirements apply here too, per Invariant 19/20).
- **Integration requirements:** Must host or coordinate with the Edge/Print Agent (label printing), IoT Gateway (telemetry), and Automation Interface/Adapter (per `automation-architecture.md` §7) as needed per warehouse.
- **Multi-tenant requirements:** Edge components must still respect tenant/customer scope even when operating disconnected from the core.
- **Operational requirements:** Manageable across many warehouse sites without excessive operational burden.
- **Licensing considerations:** Not yet evaluated.
- **Deployment considerations:** Sized to the minimum needed to satisfy CLAUDE.md §27 without violating §28's anti-overengineering guidance — a full edge-computing platform is explicitly disfavored as a default (`adr/architecture-decisions-pending.md` #17).
- **Failure/recovery requirements:** Must not leave warehouse-floor operations (printing, scanning) dependent on continuous core-WMS connectivity.
- **Evaluation criteria:** Minimum viable local footprint; store-and-forward reliability; operational manageability at scale.

---

## Cross-Category Notes

- Categories 5 (Message Broker) and 6 (Event Platform) should be evaluated together, not independently, per `adr/architecture-decisions-pending.md` #5/#6.
- Category 3 (Database) is the single highest-priority evaluation, since it directly determines the resolution path for the still-open multi-tenant database-isolation mechanism (checkpoint #31 in `architecture-consistency-report.md`) and the Inventory concurrency/aggregate-boundary question (checkpoint #34, `adr/002`).
- No category above recommends a specific product — every recommendation stops at the *category* or *pattern* level, consistent with CLAUDE.md §26's requirement to evaluate before assuming.
