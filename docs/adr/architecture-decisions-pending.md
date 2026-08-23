# Architecture Decisions Pending

Source: CLAUDE.md §25, §26, §31; updated in the Final Architecture Baseline Review with domain-model, 3PL, cold-chain, automation, ERP-integration, reporting, label, and deployment constraints from `docs/domain/domain-invariants.md`, `docs/architecture/technology-selection-requirements.md`, `docs/architecture/integration-contracts.md`, and `docs/architecture/non-functional-requirements.md`.

## Purpose

This document lists every major architecture/technology decision that remains open. Per CLAUDE.md §31, no production technology stack has been approved yet, and per CLAUDE.md §26, technology selection must not be assumed before the architecture has been evaluated: for each decision, alternatives, operational impact, licensing, scalability, maintenance, integration capability, and vendor lock-in must be evaluated before it is finalized. **No specific vendor/product is selected in this document.** Where a recommendation is given, it is a *category-level* direction (e.g., "a relational database"), not a product choice — final product selection is a separate, subsequent decision requiring its own evaluation and ADR (see `docs/adr/README.md`).

---

## 1. Frontend Technology

**Decision:** Framework/technology for the operational warehouse UI and the customer portal (may be the same or different stacks for each).

**Why it matters:** Directly affects developer velocity, warehouse-floor usability (often on rugged/handheld devices), accessibility, and long-term maintainability. CLAUDE.md does not mandate a specific frontend approach.

**Options:** Server-rendered web app; single-page application (SPA) framework; native/mobile app for warehouse-floor RF devices; hybrid (web-based operational UI + separate scanner/RF client).

**Evaluation criteria:** Suitability for handheld/RF scanner devices and barcode input; offline/edge tolerance (CLAUDE.md §27); accessibility; team familiarity; ecosystem maturity; licensing.

**Recommendation:** None at this stage — warehouse-floor UX requirements (device types, offline needs) must be clarified first (see "Information still needed").

**Information still needed:** Target devices for warehouse-floor operations (dedicated RF scanners vs. general tablets/phones); whether the customer portal has materially different requirements than the operational UI; offline requirements for the operational UI specifically.

**Risks:** Choosing a stack poorly suited to handheld scanning hardware would require a costly rework; choosing before device/offline requirements are known increases this risk.

**Domain-model constraints:** Must render the Customer Portal as a presentation/channel only (`docs/domain/bounded-contexts.md` §8) — no domain logic in the client. **Deployment constraints:** must support edge/offline operation for warehouse-floor scanning (`docs/architecture/non-functional-requirements.md` §Deployment). No 3PL/cold-chain/automation/ERP/reporting/label-specific constraint beyond rendering their respective read models and documents/labels via the API layer.

---

## 2. Backend Technology (language/framework)

**Decision:** Primary language and application framework for the WMS core (all bounded contexts).

**Why it matters:** Affects everything — team hiring, ecosystem for the integration/EDI/IoT protocol needs listed in CLAUDE.md §4, concurrency model (important given CLAUDE.md §11's concurrency-safety requirement for inventory), and long-term maintainability of a system with the scope described in CLAUDE.md §1.

**Options:** Any mature, strongly-supported general-purpose backend language/framework combination capable of clean-architecture/DDD-style modular design.

**Evaluation criteria:** Maturity and long-term support (CLAUDE.md §26 "prefer mature, well-supported technologies for core WMS functionality"); concurrency/transaction support quality; ecosystem for EDI/SOAP/legacy protocol libraries; team expertise; licensing; talent availability; operational tooling maturity.

**Recommendation:** None at this stage — this is the single highest-impact technology decision and should not be made without deliberate evaluation per CLAUDE.md §26.

**Information still needed:** Team's existing expertise/preferences; hiring market constraints; any organizational standard technology mandates not yet stated.

**Risks:** A poor fit for the concurrency and transactional-integrity demands of core inventory operations (CLAUDE.md §11) would be very costly to correct later.

**Domain-model constraints:** Must support the command/event separation (`docs/api/command-catalogue.md`, `docs/architecture/event-catalogue.md`) and the deferred Inventory aggregate-boundary decision (`docs/adr/002-inventory-consistency-boundary.md`) without technology-level rework once that boundary is set. **3PL constraint:** must support async Billing derivation without coupling Billing's runtime to core transaction latency. **Cold-chain constraint:** must handle high-frequency telemetry-adjacent processing (`docs/architecture/integration-contracts.md` §2 "IoT Telemetry") without blocking core transactions. **Automation constraint:** must support both synchronous and asynchronous automation-interface contracts (`docs/architecture/automation-architecture.md` §9, undecided per equipment class). **ERP-integration constraint:** must support the Canonical Integration Model pattern (`docs/architecture/integration-architecture.md` §2) as a first-class application-layer concept. **Reporting/label constraint:** must not permit reporting/label code paths to acquire write access to domain persistence (`docs/architecture/reporting-architecture.md` §3). **Deployment constraint:** must be deployable on-prem/hybrid, not cloud-runtime-locked (CLAUDE.md §27).

---

## 3. Database (primary transactional store)

**Decision:** Primary database technology for core transactional data (Inventory, Inbound, Outbound, Master Data, etc.).

**Why it matters:** CLAUDE.md §11 states inventory correctness is one of the highest-priority requirements, requiring atomic, auditable, traceable, concurrency-safe transactions. CLAUDE.md §19 requires proper foreign keys, transactional integrity, and concurrency control. This strongly constrains the category of database suitable for the core.

**Options:** Relational (SQL, ACID-compliant); document/NoSQL; NewSQL/distributed-SQL; polyglot persistence (relational for core transactional data, other stores for specific supporting needs like search or time-series).

**Evaluation criteria:** ACID transaction support and concurrency control quality (CLAUDE.md §11, §19); foreign key/constraint support (§19); operational maturity; horizontal scalability characteristics; multi-tenancy support patterns (row-level security, schema isolation); licensing; hosting flexibility for cloud/on-prem/hybrid (§27).

**Recommendation:** A mature relational (ACID-compliant) database is recommended as the *category* for the core transactional store, given CLAUDE.md §11 and §19's explicit emphasis on transactional integrity, foreign keys, and concurrency control — these are native strengths of the relational model. This is a category-level recommendation only; specific product selection remains open.

**Information still needed:** Expected transaction volume/scale; cloud vs. on-prem hosting requirements per deployment; whether time-series data (temperature readings) is stored in the same database or a specialized store (see Search/analytics decision below).

**Risks:** Choosing a database without strong transactional guarantees would directly conflict with CLAUDE.md §11's inventory-integrity mandate.

**Domain-model constraints:** Must support the Inventory Transaction (immutable ledger) + Inventory Balance (derived projection) pattern, the conceptual reversal (`reverses_transaction_id`) and split/merge relationships (`docs/domain/domain-decisions.md` A10–A12), and explicit `tenant_id`/`customer_id`/`warehouse_id` fields on every instance-level entity (A5) — this is the **primary decision blocking the multi-tenant database-isolation mechanism** (checkpoint #31, `docs/architecture/architecture-consistency-report.md`). **3PL constraint:** must support Billable Event/Invoice schema independent of B9's resolution. **Cold-chain constraint:** must support high-volume Temperature Reading storage (possibly a specialized time-series pattern, per the still-open Search/analytics question) alongside transactional data. **Automation constraint:** none beyond ordinary transactional writes for task/device state. **ERP-integration constraint:** must support idempotency-key storage for integration-originated commands. **Reporting/label constraint:** must support efficient read-model/projection queries without requiring a separate Search technology prematurely. **Deployment constraint:** must support cloud/on-prem/hybrid hosting without single-cloud lock-in (§27, portability recommendation).

---

## 4. Cache

**Decision:** Caching layer/technology for frequently-read, less-frequently-changed data (e.g., resolved configuration, master data lookups).

**Why it matters:** Supports performance under load (CLAUDE.md §20 names performance tests as a required test category) without compromising the freshness requirements of tenant-isolated, security-sensitive data.

**Options:** In-process/application-level caching only; a dedicated distributed cache; no dedicated cache initially (defer per CLAUDE.md §28 anti-overengineering guidance until a concrete performance need is demonstrated).

**Evaluation criteria:** Whether a demonstrated performance need exists yet; cache invalidation complexity, especially for tenant-scoped and configuration data; operational overhead of an additional stateful component.

**Recommendation:** Defer introducing a dedicated distributed cache until a concrete, measured performance need exists, consistent with CLAUDE.md §28 ("do not introduce unnecessary... frameworks"). Application-level caching of clearly safe, short-lived data (e.g., resolved configuration) may be introduced pragmatically without a platform-wide caching decision.

**Information still needed:** Expected read/write ratios and load profile once functional scope stabilizes.

**Risks:** Introducing a cache prematurely adds operational complexity and cache-invalidation risk (including tenant-isolation risk if invalidation/scoping is done incorrectly) without a proven need.

**Domain-model constraints:** If introduced, cache keys must be tenant/customer-scoped (`docs/domain/domain-invariants.md` Invariants 1–2) and must never become a hidden source of truth for Master Data projections (`docs/domain/bounded-contexts.md` §7). No 3PL/cold-chain/automation/ERP/reporting/label/deployment-specific constraint beyond the general projection-freshness rule.

---

## 5. Message Broker

**Decision:** Technology for asynchronous messaging between bounded contexts and for integration/automation communication (if a broker is used at all — see `docs/architecture/event-architecture.md`).

**Why it matters:** CLAUDE.md §9 requires distinguishing domain/application/integration events; CLAUDE.md §23 requires background jobs to support retry, monitoring, and dead-letter handling — a broker is a natural (though not the only) way to implement this reliably.

**Options:** No dedicated broker initially (in-process event dispatch + a job/queue table in the primary database); a dedicated message broker/queue technology; a full event-streaming platform (see Event Platform decision below — these two decisions are related and may resolve to the same technology).

**Evaluation criteria:** Delivery guarantees needed (at-least-once minimum, per `event-architecture.md` §6); ordering guarantees needed per use case; operational overhead; multi-tenancy/edge implications (CLAUDE.md §27 — warehouses without continuous connectivity may need local queueing); consistency with CLAUDE.md §28's anti-overengineering guidance.

**Recommendation:** None at this stage; closely tied to the Backend Technology and Event Platform decisions and should be evaluated together, not independently.

**Information still needed:** Expected message volume; specific ordering/delivery requirements once business scenarios are enumerated in detail; edge/offline messaging requirements per `docs/architecture/integration-architecture.md` §11.

**Risks:** Introducing a distributed broker before it's needed adds significant operational complexity (CLAUDE.md §28); deferring too long risks bolting on unreliable ad hoc async mechanisms that don't meet the retry/dead-letter requirements of §23.

**Domain-model constraints:** Must support the command-then-event pattern (`docs/domain/bounded-contexts.md` §5) — never used as a substitute for the synchronous Inventory command path — and the post-commit event set in `docs/architecture/event-catalogue.md` Categories A–B. **3PL constraint:** must support async Billing derivation reliably (no lost billable-fact events). **Cold-chain constraint:** must handle Excursion/Impact-Analysis event volume without delaying quarantine-triggering commands (which remain synchronous regardless). **Automation constraint:** must support Device Status/Event telemetry volume. **ERP-integration constraint:** must support outbound integration-event publication per `docs/architecture/integration-contracts.md`. **Reporting/label constraint:** must support `LabelRequested`/document-generation-trigger event delivery reliably. **Deployment constraint:** must support edge/offline local queueing for disconnected warehouses (§27).

---

## 6. Event Platform

**Decision:** Whether/how domain, application, and integration events (per `docs/architecture/event-architecture.md`) are technically implemented — distinct from, but related to, the Message Broker decision.

**Why it matters:** Determines how cross-context communication, integration event publishing, and background-job triggering are implemented in practice.

**Options:** Simple in-process publish/subscribe for domain events + outbox pattern to a relational table for application/integration events (low operational overhead); a dedicated event-streaming platform; a hybrid (in-process for domain events, broker-based for application/integration events).

**Evaluation criteria:** Same as Message Broker (§5), plus: event replay/audit needs (relates to CLAUDE.md §17 auditability); schema evolution support (`event-architecture.md` §10).

**Recommendation:** Given CLAUDE.md §3's default-to-modular-monolith guidance and §28's anti-overengineering stance, an in-process event mechanism for domain events combined with a durable outbox for application/integration events is a reasonable starting *pattern*, with a dedicated broker/streaming platform introduced only if extraction or scale later justifies it. This is a pattern-level recommendation, not a product choice.

**Information still needed:** Same as Message Broker.

**Risks:** Same as Message Broker; additionally, choosing an event platform independently of the Message Broker decision risks architectural inconsistency.

**Domain-model constraints:** Must support `event_id`/`correlation_id`/`causation_id` envelope fields (`docs/domain/domain-decisions.md` A14) and the one-authoritative-source-per-fact rule (A13) — the technology must not make it structurally harder to distinguish Category A (Inventory authoritative) from Category B (workflow-completion) events. **3PL constraint:** must support the Billing authoritative-source mapping once B9 resolves (`docs/architecture/event-catalogue.md` §H). **Cold-chain/automation/ERP-integration/reporting/label constraints:** same as Message Broker (§5). **Deployment constraint:** same as Message Broker.

---

## 7. Object/File Storage

**Decision:** Storage technology for generated documents, labels, uploaded files, and the document repository (CLAUDE.md §14, §15).

**Why it matters:** Documents and print-related artifacts must be retained (document repository/versioning, CLAUDE.md §4), tenant-isolated (CLAUDE.md §5's "file/document access" enforcement layer), and available across cloud/on-prem/hybrid deployments (§27).

**Options:** Cloud object storage service; self-hosted object storage compatible with a common object-storage API; filesystem-based storage (simplest, least scalable/portable).

**Evaluation criteria:** Cloud/on-prem/hybrid portability (§27); tenant isolation/access control support; durability/retention guarantees; cost at scale; integration with the chosen reporting/document/label rendering technology.

**Recommendation:** Favor an object-storage API that has both cloud-managed and self-hosted implementations, to preserve deployment flexibility across cloud/on-prem/hybrid (§27) without committing to a single cloud vendor — a category-level recommendation, not a product choice.

**Information still needed:** Expected document/label volume and retention duration; specific on-prem deployment constraints from target customers.

**Risks:** A cloud-only storage choice would conflict with CLAUDE.md §27's on-premise/hybrid deployment requirement unless a portable/self-hostable option is chosen or an abstraction layer is maintained.

**Domain-model constraints:** Must support the document-repository versioning requirement (`docs/architecture/reporting-architecture.md` §6) and tenant/customer-scoped access control (`docs/architecture/multi-tenancy.md` §3). **3PL constraint:** must retain invoice-support documents per whatever general audit-retention policy is eventually set (currently untracked — see `docs/domain/domain-readiness.md` Recommendations). **Cold-chain constraint:** must retain Impact Analysis records per B10 once resolved. **Automation constraint:** none beyond general document storage. **ERP-integration constraint:** none beyond canonical-model archival if required for reconciliation. **Reporting/label constraint:** primary consumer — must integrate with whichever Reporting/Label Engine technologies are chosen. **Deployment constraint:** portability across cloud/on-prem/hybrid (§27), as already stated above.

---

## 8. Search

**Decision:** Whether a dedicated search/indexing technology is needed (e.g., for operational search across inventory, orders, products) beyond what the primary database provides.

**Why it matters:** Not explicitly named in CLAUDE.md, but implied by the scale of Master Data and Inventory described in §4 and the reporting needs in §14 — full-text/faceted search across large product/order catalogs may exceed what basic relational queries comfortably support at scale.

**Options:** No dedicated search technology initially, relying on the primary database's query/indexing capabilities; a dedicated search/indexing technology introduced later if/when justified.

**Evaluation criteria:** Actual query patterns and scale once functional scope and data volume are better understood; operational overhead of an additional stateful component; consistency with CLAUDE.md §28's anti-overengineering guidance.

**Recommendation:** Defer — do not introduce a dedicated search technology until a concrete, demonstrated need exists, consistent with CLAUDE.md §28.

**Information still needed:** Expected catalog/order volume per tenant; specific search/filter UX requirements for the operational UI and customer portal.

**Risks:** Premature introduction adds operational overhead and a second data-consistency concern (keeping a search index in sync with the primary store) without proven need.

**Domain-model constraints:** If introduced, must respect tenant/customer scoping identically to the primary store (`docs/domain/domain-invariants.md` Invariant 1–2). No 3PL/cold-chain/automation/ERP/reporting/label/deployment-specific constraint identified — this decision remains fully deferred.

---

## 9. Authentication / Identity

**Decision:** Identity provider and authentication/authorization technology (CLAUDE.md §16: RBAC, ABAC where justified, SSO, OAuth/OIDC, SAML where required, API authentication, service-to-service authentication).

**Why it matters:** Security is mandatory (CLAUDE.md §16); tenant isolation depends partly on correct, consistent authentication/authorization (CLAUDE.md §5). Must support both internal warehouse-staff users and external customer-portal users, and possibly different identity requirements for each (see `docs/architecture/security-architecture.md` §11's open question).

**Options:** A managed identity provider (supporting OAuth/OIDC/SAML/SSO out of the box); a self-hosted identity/access-management technology; building custom authentication (strongly discouraged given CLAUDE.md §26's "prefer mature, well-supported technologies" and the security sensitivity of authentication).

**Evaluation criteria:** OAuth/OIDC/SAML/SSO support maturity (§16); multi-tenant identity support (separate realms/tenants per customer, or a single realm with tenant claims); service-to-service auth support; on-prem/hybrid deployability (§27); licensing cost at scale (many customer-portal users across many tenants).

**Recommendation:** Favor a mature, standards-based (OAuth2/OIDC) identity technology over a custom-built authentication system, given the security-critical nature of this component and CLAUDE.md §26's guidance to prefer mature, well-supported technologies for core functionality — a category-level recommendation; specific product not yet selected.

**Information still needed:** Whether customer-portal users require separate identity realms per customer/tenant or a shared identity platform with tenant claims; expected user volume; specific SSO requirements from target 3PL/customer organizations.

**Risks:** Building custom authentication would be a significant, avoidable security risk, explicitly contrary to CLAUDE.md §26's technology-maturity guidance.

**Domain-model constraints:** Must support the Principal × Role × Tenant × Customer × Warehouse × Action × Resource authorization shape (`docs/architecture/security-architecture.md` §3) and scope integration/system accounts per Tenant (never shared, §5). **3PL constraint:** Customer Portal principals need Customer-scoped (not just Tenant-scoped) authorization. **Cold-chain constraint:** Quality-Compliance Officer role needs Quarantine/Release authorization distinct from ordinary Inventory Controller actions. **Automation/ERP-integration constraint:** system/integration accounts must be first-class, narrowly-scoped principals (`docs/architecture/security-architecture.md` §10). **Reporting/label constraint:** none beyond ordinary read-scoped authorization. **Deployment constraint:** must support on-prem/hybrid deployability, not solely cloud-hosted identity (§27).

---

## 10. Reporting Engine

**Decision:** Technology for report data assembly and rendering (PDF/XLSX/CSV, preview, scheduled delivery — CLAUDE.md §14).

**Why it matters:** Named explicitly in CLAUDE.md §25 and §32 as requiring its own ADR and as a component that must remain independently replaceable from core WMS logic.

**Options:** A dedicated reporting engine/library; building report rendering directly against export-format libraries per output type without a unifying "reporting engine" abstraction; a third-party/commercial reporting platform.

**Evaluation criteria:** Support for all required output formats (§14); template-driven design support (§6); licensing (commercial reporting platforms often have significant licensing cost); embeddability/on-prem deployability (§27); scheduling/subscription support maturity.

**Recommendation:** None at this stage — requires the Reporting bounded context's template model to be further defined (see `docs/architecture/reporting-architecture.md`) before evaluating specific technologies.

**Information still needed:** Volume and complexity of reports expected; whether commercial reporting-platform licensing cost is acceptable given the multi-tenant customer base.

**Risks:** A tightly-coupled choice here (e.g., a reporting engine that assumes direct database access rather than working from the Reporting context's assembled read models) would violate the "reports must not contain business transaction logic" principle in CLAUDE.md §14.

**Domain-model constraints:** Must consume only read models/projections (`docs/domain/bounded-contexts.md` §7) and support every document/report in `docs/architecture/document-catalogue.md`. **3PL constraint:** must render Storage/Handling/SLA/Statement/Invoice-support reports whose content depends on B9's resolution — the engine itself is independent of that outcome. **Cold-chain constraint:** must render the Impact-Analysis report as a retained, audit-facing document (A15). **Automation constraint:** none beyond general operational reporting. **ERP-integration constraint:** none. **Label constraint:** shares the template-driven pattern but is architecturally kept separate (`docs/architecture/label-architecture.md` §1–§2) — do not assume one engine serves both. **Deployment constraint:** embeddable/on-prem-deployable, not SaaS-only.

---

## 11. Label Engine

**Decision:** Technology for label template resolution and rendering (ZPL or equivalent thermal-print languages, barcode/QR/DataMatrix/SSCC/GS1 encoding — CLAUDE.md §15).

**Why it matters:** Named explicitly in CLAUDE.md §25 and §32 as requiring its own ADR and independent replaceability.

**Options:** A dedicated label-rendering library/technology supporting common thermal print languages; a commercial label-design/print platform; building label generation directly (higher risk given barcode-encoding correctness requirements).

**Evaluation criteria:** Support for required symbologies/standards (SSCC, GS1, barcode, QR, DataMatrix — §15); ZPL (or equivalent) generation support; correctness/compliance with GS1 standards (critical for retail/FMCG customers); integration with the Edge/Print Agent pattern (`docs/architecture/label-architecture.md` §5).

**Recommendation:** None at this stage — favor a technology with proven GS1/SSCC standards compliance over building barcode encoding logic from scratch, given the compliance risk of incorrect encoding; specific product not yet selected.

**Information still needed:** Target printer hardware/vendors used by warehouses (informs which print languages must be supported); GS1 compliance requirements from target retail/FMCG customers.

**Risks:** Incorrect barcode/GS1 encoding has direct operational consequences for customers (mis-scanned shipments) — this decision has above-average correctness risk and should not be rushed.

**Domain-model constraints:** Must support every label type in `docs/architecture/label-catalogue.md` §1 and the LPN/HU-unified-concept content model (`docs/domain/domain-decisions.md` A1) — mixed-content label shape depends on B1/B2, not the engine choice itself. **3PL constraint:** none beyond ordinary Pallet/LPN/Carton labeling. **Cold-chain constraint:** none directly. **Automation constraint:** none directly. **ERP-integration constraint:** may need to interoperate with carrier-provided label generation (`docs/architecture/integration-contracts.md` §2 "External Carrier/Shipping Systems"). **Reporting constraint:** kept architecturally separate (see Reporting Engine above). **Deployment constraint:** must support edge deployment for the Print Agent specifically (§27).

---

## 12. IoT Protocol / Platform

**Decision:** Protocol(s) and platform for ingesting IoT telemetry (primarily temperature sensors, per CLAUDE.md §13, §8) via the IoT Gateway / Device Integration Layer / Event-Telemetry Platform pipeline.

**Why it matters:** Cold-chain compliance depends on timely, reliable telemetry ingestion (CLAUDE.md §13); the WMS must not depend directly on a specific sensor manufacturer (§8).

**Options:** Support for common IoT protocols (e.g., MQTT-class lightweight pub/sub, or vendor-specific gateway integrations normalized at the adapter layer); a managed IoT platform service; a self-hosted IoT ingestion stack.

**Evaluation criteria:** Protocol support breadth (must accommodate multiple sensor vendors without core WMS changes, per §8); latency characteristics relative to the duration thresholds used in excursion detection (§13); on-prem/edge deployability for warehouses with limited connectivity (§27); reliability/durability of telemetry delivery.

**Recommendation:** None at this stage — the adapter/gateway layer must be defined generically enough to onboard multiple sensor vendors regardless of the underlying platform choice, per §8; the platform choice itself should follow, not precede, a clearer picture of target sensor hardware.

**Information still needed:** Target sensor vendors/hardware for initial cold-chain deployments; acceptable telemetry latency for compliance purposes; connectivity profile of target warehouses.

**Risks:** A platform choice that is difficult to abstract behind the required adapter layer would violate CLAUDE.md §8's vendor-independence mandate.

**Domain-model constraints:** Must normalize to the canonical Temperature Reading shape before reaching Cold Chain's domain model (`docs/domain/bounded-contexts.md` §10) and must support the (currently undefined) sensor-offline detection gap identified in this review. **3PL constraint:** cold-storage billing (B9) depends on reliable telemetry, not on this platform choice directly. **Automation constraint:** shares the general adapter-layer pattern with AGV/AMR/WCS/PLC integration (`docs/architecture/integration-contracts.md`). **ERP-integration/reporting/label constraints:** none directly. **Deployment constraint:** on-prem/edge deployability is the primary driver (§27).

---

## 13. Integration Framework

**Decision:** Framework/technology used to build ERP/EDI/SFTP integration adapters (CLAUDE.md §7, §4 Integration context).

**Why it matters:** Must support the breadth of protocols named in CLAUDE.md §4 (REST, SOAP, EDI, SFTP, CSV/XML/JSON, webhooks, message queues) and the reliability requirements of §7 (retries, idempotency, dead-letter handling, monitoring, audit logging).

**Options:** A general-purpose integration/ETL framework or library set within the chosen backend technology; a dedicated integration platform (iPaaS) as a separate component; hand-built adapters per integration using protocol-specific libraries, unified only by the Canonical Integration Model contract.

**Evaluation criteria:** EDI/legacy-protocol support maturity (a common gap in modern frameworks, and a real requirement per CLAUDE.md §1/§7); operational visibility/monitoring support (§7, §21); consistency with the Backend Technology decision; licensing.

**Recommendation:** None at this stage — closely dependent on the Backend Technology decision and the specific ERP/EDI systems target customers actually use, which are not yet known.

**Information still needed:** Which ERPs and EDI standards target customers actually use (this materially affects framework/library suitability); expected integration volume.

**Risks:** Underestimating legacy/EDI protocol support needs is a common integration-project risk given CLAUDE.md's explicit legacy-ERP requirement (§1, §7).

**Domain-model constraints:** Must implement the full canonical pattern (`docs/architecture/integration-contracts.md` §1) and never allow an external system to write directly to domain state (§4 of that document). **3PL constraint:** ERP-originated orders must flow through `CreateOrder`/Billing's normal command path, not a side channel. **Cold-chain constraint:** none directly (IoT is a separate category). **Automation constraint:** shares the adapter pattern but is evaluated separately (see IoT Protocol/Platform above — automation-specific protocols are covered there and in `docs/architecture/automation-architecture.md`). **Reporting/label constraint:** none directly. **Deployment constraint:** must support edge/offline queueing for disconnected warehouses (§27, §11 of `integration-architecture.md`).

---

## 14. API Gateway

**Decision:** Whether a dedicated API gateway component is introduced, and if so, which technology.

**Why it matters:** An API gateway can centralize cross-cutting API concerns (authentication, rate limiting, versioning routing) but is also a candidate for CLAUDE.md §28's "unnecessary" category if introduced without a concrete need in a modular-monolith-stage architecture.

**Options:** No dedicated gateway initially (cross-cutting concerns handled in the application's own API layer); a dedicated API gateway component/service.

**Evaluation criteria:** Whether multiple independently deployed services actually exist yet (an API gateway is most justified once there is more than one deployable API surface — CLAUDE.md §3's service-extraction criteria apply here too); operational overhead; consistency with §28.

**Recommendation:** Defer — while the system remains a single modular deployable unit (per `docs/architecture/system-architecture.md` §5), a dedicated API gateway is not clearly justified; revisit if/when services are extracted.

**Information still needed:** Outcome of the service-extraction question in `system-architecture.md` §7 (still open).

**Risks:** Introducing a gateway prematurely adds an operational component and a network hop without a concrete need, contrary to §28.

**Domain-model constraints:** None directly — this decision is downstream of the service-extraction question (`docs/architecture/system-architecture.md` §5, still not decided). No 3PL/cold-chain/automation/ERP/reporting/label/deployment-specific constraint identified.

---

## 15. Observability (logging, metrics, tracing)

**Decision:** Technology stack for structured logging, metrics, tracing, correlation IDs, integration monitoring, job monitoring, error tracking, and health checks (CLAUDE.md §21).

**Why it matters:** CLAUDE.md §21 requires that "a support user should be able to determine Request → WMS → Integration → External System → Response using correlation information" — this is a hard operational requirement, not a nice-to-have, especially given the breadth of external integrations in scope.

**Options:** A unified observability platform (logs+metrics+traces together); separate best-of-breed tools per signal type (logging, metrics, tracing) unified by a shared correlation-ID convention; a minimal/self-hosted stack vs. a managed observability service.

**Evaluation criteria:** Correlation-ID propagation support across sync and async boundaries (critical given the event-driven architecture in `event-architecture.md`); on-prem/hybrid deployability (§27); cost at scale across many tenants; integration monitoring and dead-letter visibility support (§7, §23).

**Recommendation:** Favor a solution with strong distributed-tracing/correlation-ID support from day one — retrofitting correlation-ID propagation across an already-built event-driven system is significantly more costly than designing for it from the start. Category-level recommendation only.

**Information still needed:** Cloud vs. on-prem observability requirements per deployment target; expected data volume/retention needs; existing organizational observability standards, if any.

**Risks:** Deferring observability investment until after core features are built risks the exact diagnosability gap CLAUDE.md §21 warns against.

**Domain-model constraints:** Must support `correlation_id`/`causation_id` propagation across the command-then-event and Categories A–G event boundaries (`docs/architecture/event-catalogue.md`). Two gaps newly identified in this review — operational dashboards and general alerting policy (`docs/architecture/non-functional-requirements.md` §Observability) — are not yet specified in enough detail to be evaluation criteria; they should inform, not block, this decision. **3PL constraint:** Billing double-derivation risk (checkpoint #29) is partly mitigated by good observability into event-consumption behavior. **Cold-chain constraint:** excursion/alert visibility. **Automation/ERP-integration constraint:** dead-letter/integration-monitoring visibility (`docs/architecture/integration-architecture.md` §10). **Reporting/label constraint:** none directly. **Deployment constraint:** on-prem/hybrid observability per deployment target.

---

## 16. Deployment Model

**Decision:** How the system is packaged and deployed across cloud, private cloud, on-premise, and hybrid environments (CLAUDE.md §27).

**Why it matters:** CLAUDE.md §27 explicitly requires support for all four deployment modes and states that not every warehouse has continuous internet connectivity — this is a first-class architectural constraint, not an operational afterthought.

**Options:** Containerized deployment (portable across cloud/on-prem); cloud-provider-native deployment (higher lock-in, potentially conflicts with on-prem requirement unless paired with a portable option); a hybrid model with a cloud-hosted core plus on-prem edge components (see Edge Architecture, §17).

**Evaluation criteria:** Portability across the four required deployment modes (§27); operational complexity for customers who self-host on-prem; consistency with the Object Storage and Database decisions' portability recommendations.

**Recommendation:** Favor a portable, containerizable packaging approach over a deployment model that assumes a single cloud provider, given the explicit on-prem/hybrid requirement in §27. Category-level recommendation; specific orchestration/platform technology not yet selected.

**Information still needed:** Concrete on-prem deployment scenarios from target customers (how common is on-prem actually expected to be, and for which customer segment); expected operational maturity of customers self-hosting on-prem (affects how much deployment complexity is acceptable).

**Risks:** A cloud-provider-locked deployment model would directly conflict with CLAUDE.md §27.

**Domain-model constraints:** Must support the modular-monolith-first single-or-small-number-of-deployable-units model (`docs/domain/bounded-contexts.md` §1) without precluding later service extraction. **3PL/cold-chain/automation/ERP-integration/reporting/label constraints:** all converge on the same requirement — no component's deployment model may assume continuous connectivity, per each category's own edge/offline requirements already stated in `docs/architecture/technology-selection-requirements.md`. **Deployment constraint:** this section *is* the deployment-model decision; see also Edge Architecture (§17) for the complementary edge-specific portion.

---

## 17. Edge Architecture

**Decision:** Architecture for on-premise/edge components that must function with intermittent or no connectivity to the core WMS — printers, scanners, IoT gateways, automation adapters, local integrations (CLAUDE.md §27).

**Why it matters:** CLAUDE.md §27 explicitly names printers, scanners, IoT, automation, and local integrations as needing edge capability. This intersects with the Label Architecture's Edge/Print Agent (`label-architecture.md` §5), the Automation Architecture's on-premise adapter needs (`automation-architecture.md` §7), and the Integration Architecture's offline-tolerance needs (`integration-architecture.md` §11).

**Options:** A lightweight local agent/service per warehouse handling print queue dispatch, local device communication, and store-and-forward queuing for connectivity gaps; no dedicated edge layer, with all device communication assumed to route through the core WMS directly (higher risk given §27's explicit connectivity caveat); a full edge-computing platform (likely overkill at this stage per §28).

**Evaluation criteria:** Minimum viable local footprint to satisfy §27 without violating §28's anti-overengineering guidance; store-and-forward/reconciliation behavior on reconnect (relates to idempotency requirements in §10); operational manageability across many warehouse sites.

**Recommendation:** A lightweight local edge agent (handling print dispatch and local device/gateway communication with store-and-forward queuing) is recommended as the *pattern*, sized to the minimum needed to satisfy §27 — avoiding a full edge-computing platform unless later justified. Pattern-level recommendation; specific technology not yet selected.

**Information still needed:** Actual connectivity profile of target warehouses (how common and how long are disconnection periods expected to be); which edge capabilities (printing, scanning, IoT, automation) are needed in the initial release versus later.

**Risks:** Underinvesting in edge architecture would leave warehouse-floor operations (printing, scanning) dependent on continuous WMS connectivity, directly contrary to §27; overinvesting (a full edge-computing platform) would violate §28.

**Domain-model constraints:** Must support idempotent reconciliation on reconnect (`docs/domain/domain-invariants.md` Invariants 19–20) for any command queued while disconnected. **3PL constraint:** none directly (Billing is inherently async and tolerant of delay). **Cold-chain constraint:** IoT Gateway edge placement (`docs/architecture/cold-chain-architecture.md` §5). **Automation constraint:** Automation Interface/Adapter edge placement for low-latency physical control (`docs/architecture/automation-architecture.md` §7). **ERP-integration constraint:** store-and-forward for outbound integration messages (`docs/architecture/integration-architecture.md` §11). **Reporting constraint:** none (reporting is inherently async/tolerant). **Label constraint:** Edge/Print Agent is the primary edge component for this category (`docs/architecture/label-catalogue.md` §4).

---

## Summary Table

| # | Decision | Status | Category-level recommendation given? |
|---|---|---|---|
| 1 | Frontend technology | Open | No |
| 2 | Backend technology | Open | No |
| 3 | Database | Open | Yes (relational/ACID category) |
| 4 | Cache | Open | Yes (defer) |
| 5 | Message broker | Open | No |
| 6 | Event platform | Open | Yes (in-process + outbox pattern initially) |
| 7 | Object/file storage | Open | Yes (portable object-storage API) |
| 8 | Search | Open | Yes (defer) |
| 9 | Authentication/identity | Open | Yes (standards-based OAuth2/OIDC category) |
| 10 | Reporting engine | Open | No |
| 11 | Label engine | Open | No |
| 12 | IoT protocol/platform | Open | No |
| 13 | Integration framework | Open | No |
| 14 | API gateway | Open | Yes (defer) |
| 15 | Observability | Open | Yes (prioritize correlation-ID/tracing support) |
| 16 | Deployment model | Open | Yes (portable/containerizable category) |
| 17 | Edge architecture | Open | Yes (lightweight local agent pattern) |

All decisions remain **open pending approval**. Nothing in this document constitutes a final technology selection, per CLAUDE.md §26 and §31.
