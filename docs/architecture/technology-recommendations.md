# Technology Recommendations

**All recommendations in this document are PROPOSED, not APPROVED.** They follow from `docs/architecture/technology-comparison.md`'s scoring and `docs/architecture/technology-options.md`'s narrative analysis. No recommendation here constitutes product/architecture approval — see `docs/architecture/technology-selection-review.md` for the approval-status breakdown.

Every recommendation states its dependency (or lack thereof) on B1–B10, per instruction.

---

## 1. Frontend

- **Recommended:** React (with TypeScript).
- **Why:** Highest weighted score (4.25); largest ecosystem/hiring pool; component model supports building both a lean RF/handheld operational client and a richer Customer Portal from shared infrastructure.
- **Alternatives considered:** Angular (strong but heavier for handheld use), Vue (smaller enterprise ecosystem), Svelte (smallest footprint, most attractive for the RF-scan client specifically, but immature enterprise track record), server-rendered (rejected — poor offline fit).
- **Major risks:** Frontend tooling/ecosystem churn requiring periodic upgrade discipline.
- **Mitigations:** Adopt a stable, well-supported meta-framework/build-tool convention early rather than assembling one from scratch.
- **Reconsider if:** Svelte's enterprise ecosystem matures materially, or the RF-scan client's bundle-size constraints prove more severe than anticipated (in which case Svelte specifically for that client, React for the Portal, is a reasonable split).
- **B1–B10 dependency:** None. Frontend technology is independent of all ten business decisions — it renders whatever the API returns, regardless of B1/B2's LPN content shape, B4's Reservation staging, or any other pending decision.

## 2. Backend / Runtime

- **Recommended:** Java 21 or 25 (LTS) with Spring Boot, running on an OpenJDK distribution (Eclipse Temurin, Amazon Corretto, or Azul Zulu — not Oracle JDK, to avoid Oracle's commercial-licensing terms entirely).
- **Why:** Tied top score (4.75) with .NET; broken in favor of Java because of the direct, source-verified ecosystem depth for CLAUDE.md §7's legacy-ERP/EDI integration requirement (Apache Camel/Spring Integration, category 13) and Java's long-standing enterprise concurrency track record, directly relevant to Invariant 13/18.
- **Alternatives considered:** .NET 8/10 LTS (equally strong technical fit; would be the natural choice if the organization already has deep .NET expertise or a Microsoft-centric enterprise agreement — a legitimate, close alternative, not a weak one). Node.js/NestJS (rejected as primary — the single-threaded concurrency model is a genuine mismatch with Inventory's core invariant, not merely a style difference). Go (rejected as the core backend for ecosystem-breadth reasons, but recommended separately for the Edge Architecture component, category 17).
- **Major risks:** JVM memory footprint at scale; verbosity of Spring configuration if not disciplined.
- **Mitigations:** Establish clear module boundaries early, mapped directly to the bounded contexts in `docs/domain/bounded-contexts.md`, to prevent Spring's flexibility from eroding the modular-monolith structure.
- **Reconsider if:** the organization has strong existing .NET expertise (in which case .NET is an equally valid PROPOSED alternative, not a fallback) — this recommendation should be revisited with actual team-composition input, which was explicitly unavailable for this evaluation (`docs/architecture/technology-evaluation-methodology.md` §4).
- **B1–B10 dependency:** None directly. The backend runtime supports any outcome of B1–B10 equally; only the *code built on top of it* (out of scope for this phase) depends on those decisions.

## 3. Database

- **Recommended:** PostgreSQL (a current stable major version at implementation time — not pinned to a specific version number here, since that would be a premature commitment ahead of implementation timing).
- **Why:** Highest score of any candidate in this entire evaluation (5.00/5.00) — native row-level security directly addresses the still-open multi-tenant database-isolation mechanism (`docs/architecture/multi-tenancy.md` §8), MVCC concurrency directly serves the over-allocation-prevention invariant, JSONB support accommodates the deferred LPN/HU content-shape decision without forcing it, and the permissive PostgreSQL License carries zero licensing risk.
- **Alternatives considered:** SQL Server (strong technically, weaker on licensing/lock-in), Oracle Database (rejected — highest lock-in/cost of any candidate evaluated), MySQL (adequate but weaker RLS/JSON story), CockroachDB (a reasonable future scale-out path, premature as a starting choice absent a confirmed volume target).
- **Major risks:** Horizontal write-scaling requires deliberate future architecture (partitioning or a distributed-SQL migration path) if volume eventually exceeds a single well-tuned instance's capacity.
- **Mitigations:** Design the Inventory Transaction ledger's partitioning strategy (e.g., by Warehouse or time range) early, even if not activated immediately, so a future scale-out does not require a full redesign.
- **Reconsider if:** a confirmed transaction-volume target emerges that a single well-tuned PostgreSQL instance (with read replicas) cannot plausibly serve — at that point, CockroachDB or a PostgreSQL-compatible distributed layer becomes the natural escalation, not a replacement decision.
- **B1–B10 dependency:** **Directly affects schema design** (per `docs/domain/domain-readiness.md`'s finding that B1, B2, B4, B5, B8 block schema-level work) but **does not affect the database technology choice itself** — PostgreSQL's JSONB and relational features accommodate any resolution of B1–B10 equally well. The *tables and columns* built on PostgreSQL depend on B1–B10; PostgreSQL as the engine does not.

## 4. Cache

- **Recommended:** No dedicated cache initially (in-process caching only, per the existing deferred decision). **If/when a demonstrated performance need emerges, recommend Valkey over Redis.**
- **Why:** No confirmed performance need exists yet (`docs/architecture/non-functional-requirements.md` §Performance); introducing a stateful component prematurely conflicts with CLAUDE.md §28. When the need does emerge, Valkey's clean BSD-3-Clause license and Redis-compatible, battle-tested codebase make it the lower-risk choice over Redis's now-volatile licensing history.
- **Alternatives considered:** Redis (rejected as the default specifically due to its source-verified three-license-change history in under two years — a genuine "prefer mature, well-supported technologies" concern per CLAUDE.md §26, independent of its technical capability, which remains strong). Memcached (weaker fit for the configuration/template caching use case that would justify introducing a cache at all).
- **Major risks:** None while deferred. If activated, standard distributed-cache risks apply (invalidation correctness, tenant-scoping discipline).
- **Mitigations:** When activated, enforce tenant/customer-scoped cache keys as a code-review-level rule from day one (Invariant 1–2).
- **Reconsider if:** a specific, measured performance bottleneck is identified in configuration resolution, Master Data lookups, or template resolution.
- **B1–B10 dependency:** None.

## 5–6. Message Broker & Event Platform

- **Recommended:** Start with no dedicated broker — in-process domain-event dispatch plus a durable outbox table in PostgreSQL for application/integration events. **Introduce RabbitMQ as the first dedicated broker** when genuine cross-process/cross-service messaging is needed (e.g., if the modular monolith is later split, or if integration volume grows past what synchronous adapters comfortably serve). **Reserve Apache Kafka (vanilla, not Confluent Platform)** specifically for high-volume event-streaming needs — most plausibly Cold Chain telemetry-adjacent volume — if and when that materializes.
- **Why:** Matches the modular-monolith-first principle exactly; avoids operational complexity (CLAUDE.md §28) ahead of a demonstrated need; sequencing (outbox → RabbitMQ → Kafka) matches increasing volume/complexity rather than over-provisioning from day one.
- **Alternatives considered:** NATS (interesting for edge-specific messaging, smaller enterprise ecosystem than RabbitMQ/Kafka for the core platform role).
- **Major risks:** Delaying broker introduction too long could result in ad hoc, unreliable async mechanisms being built as a stopgap (the same risk already named in `docs/adr/architecture-decisions-pending.md` #5).
- **Mitigations:** Define the outbox pattern's contract (event shape, `causation_id`/`correlation_id` propagation per A14) rigorously from the start, so that a future migration to RabbitMQ or Kafka is a transport change, not a contract rewrite.
- **Reconsider if:** cross-process messaging becomes a firm near-term requirement (service extraction) or Cold Chain telemetry volume is confirmed to exceed what an outbox-based approach can serve.
- **B1–B10 dependency:** **B9 (billing event authority) is directly relevant** — whichever broker/pattern is chosen must correctly implement the one-authoritative-source-per-fact rule once B9 resolves; the broker technology itself is agnostic to B9's specific answer, but the event-routing *configuration* built on top of it is not.

## 7. Object / File Storage

- **Recommended:** Design to the S3 API as the storage contract (not a specific product). For self-hosted on-prem deployments, evaluate MinIO alongside Garage/SeaweedFS via a proof-of-concept before committing (see `docs/architecture/technology-selection-review.md` §Recommended Proofs of Concept), given MinIO's source-verified 2025 console-removal precedent.
- **Why:** The contract-level decision (S3 API) is what preserves portability across cloud-managed storage and self-hosted on-prem deployments without application-code changes — this is the decision that actually matters architecturally; the specific self-hosted implementation is a secondary, POC-informed choice.
- **Alternatives considered:** Cloud-native-only storage (rejected — conflicts with §27's on-prem requirement), filesystem-based storage (rejected — least portable/scalable).
- **Major risks:** MinIO's demonstrated willingness to move previously-open features into a commercial edition is a real roadmap risk if MinIO is the chosen implementation.
- **Mitigations:** Keep the application's storage-access layer strictly confined to the standard S3 API surface (no MinIO-specific extensions), so switching to Garage/SeaweedFS or a cloud S3 service remains a configuration change, not a code change.
- **Reconsider if:** MinIO further restricts its Community Edition, or a POC finds Garage/SeaweedFS's operational maturity insufficient for production on-prem use.
- **B1–B10 dependency:** None directly, though document/label volume (affected indirectly by B1/B2's container-model outcome, since content-line-based labels may be more numerous) could inform capacity planning later.

## 8. Search

- **Recommended:** Remain deferred. No technology selected. If activated later, prefer OpenSearch (Apache 2.0, no licensing complexity) over Elasticsearch, or PostgreSQL full-text search first if the need is modest.
- **B1–B10 dependency:** None.

## 9. Authentication / Identity

- **Recommended:** Keycloak, self-hosted, using a realm-per-Tenant (or realm-per-large-Customer) model.
- **Why:** Highest score (4.45); Apache 2.0-licensed, CNCF-incubating (a credible maturity/governance signal), free at any scale, and the only candidate that natively serves both the on-prem/hybrid deployment requirement and the still-open "separate realms vs. shared platform with tenant claims" question by supporting either pattern without a platform change.
- **Alternatives considered:** Auth0, Microsoft Entra ID, Okta — all strong, fully-managed options, but all SaaS-only, which does not natively serve disconnected/on-prem warehouse deployments, and all introduce a recurring commercial cost that scales with customer-portal user count.
- **Major risks:** Self-hosting shifts HA/upgrade/backup operational burden onto the platform team rather than a vendor.
- **Mitigations:** Treat Keycloak's own availability as a first-class operational concern (HA deployment, regular upgrade cadence) from day one, given that authentication is a single point of failure for the entire platform if not operated carefully.
- **Reconsider if:** the organization strongly prefers a fully-managed identity service and is willing to accept a cloud-only or complicated hybrid identity story for on-prem sites, or if Keycloak's CNCF trajectory stalls materially.
- **B1–B10 dependency:** None directly. The realm-per-Tenant/Customer decision is informed by, but not blocked by, B5 (shared warehouse) and B6 (Location segregation) — Keycloak's model supports either outcome of those business decisions without a platform change.

## 10. Reporting Engine

- **Recommended:** A hybrid — a lightweight PDF/XLSX generation library for the high-volume, simpler transactional documents (GRN, picking slip, packing slip, putaway sheet), and JasperReports (Community Edition, pending a licensing-terms verification specific to the exact edition/version used) for the more complex analytical reports (stock aging, SLA, customer statement).
- **Why:** Per the methodology's consolidation check (§3.3), this category is a legitimate case for splitting rather than forcing one engine — the near-tied scores in `docs/architecture/technology-comparison.md` reflect that no single candidate is clearly best across both document complexity tiers.
- **Alternatives considered:** BIRT (a viable substitute for JasperReports if licensing verification favors it — genuinely undecided between the two pending that check), a commercial BI platform (rejected — disproportionate cost for what is fundamentally structured document generation, not analytics).
- **Major risks:** Introducing two rendering technologies instead of one adds a small amount of operational surface area.
- **Mitigations:** Keep both behind the same Reporting/Documents context abstraction (`docs/architecture/reporting-architecture.md` §3) so the split is invisible to consumers and could be collapsed to one engine later if the complexity proves unwarranted.
- **Reconsider if:** the lightweight library alone proves sufficient for the analytical reports too (collapsing to one engine), or licensing verification rules out JasperReports Community entirely (in which case BIRT is the direct substitute).
- **B1–B10 dependency:** **B9 directly affects report content** (the Storage/Handling/SLA/Invoice-support reports depend on the billable-event catalogue) but not the engine choice itself. **B1/B2 affects the Traceability and label-adjacent report content shape** but not the engine choice.

## 11. Label Engine

- **Recommended:** A ZPL-native (or equivalent thermal-print-language) open-source rendering library combined with an open-source GS1/SSCC barcode-encoding library, integrated into the backend service rather than a separate commercial platform.
- **Why:** Highest score (4.45); avoids the vendor-dependency conflict that commercial platforms (Loftware/BarTender-class) introduce at exactly the layer CLAUDE.md §2/§15 requires to remain independently replaceable, and fits the backend-driven, cloud/on-prem-hybrid architecture better than historically Windows-centric commercial tools.
- **Alternatives considered:** Loftware, BarTender, and comparable commercial label-management suites (rejected as the primary choice — strong compliance track record, but the vendor-dependency and licensing-model mismatch outweighs that for this architecture specifically; may still be worth a targeted evaluation if a specific enterprise customer contractually requires one of these platforms).
- **Major risks:** GS1/SSCC encoding correctness has no vendor guarantee behind it — the highest correctness-risk category in this entire evaluation, per `docs/architecture/technology-options.md` §11.
- **Mitigations:** Mandatory conformance testing against official GS1 test data before production use (see `docs/architecture/technology-selection-review.md` §Recommended Proofs of Concept) — this is not optional given the operational consequences of mis-encoded labels.
- **Reconsider if:** a specific target customer contractually mandates a named commercial label platform, or conformance testing reveals correctness gaps the open-source library ecosystem cannot adequately close.
- **B1–B10 dependency:** **B1/B2 directly affects label content shape** (a mixed-content LPN/Pallet needs a different label template than single-content) — flagged in `docs/architecture/label-catalogue.md` §8 already; the engine choice itself is unaffected by B1/B2's outcome, only the templates built on it.

## 12. IoT Protocol / Platform

- **Recommended:** MQTT for Cold Chain sensor telemetry, OPC-UA for PLC/industrial-automation-adjacent integration (complementary, not competing) — both confined entirely to the Integration/Automation adapter layer.
- **Why:** Both are open, vendor-neutral, industrial-standard protocols scoring highest (4.45/4.20) and directly serving CLAUDE.md §8's vendor-independence mandate; MQTT's low bandwidth and pub/sub model fit the edge/store-and-forward requirement, OPC-UA's rich typing and built-in security fit PLC/WCS integration specifically.
- **Alternatives considered:** HTTP-polling (a necessary fallback for sensor hardware lacking pub/sub support, not a primary pattern), managed cloud IoT platforms (rejected — cloud-vendor dependency conflicts directly with the independence mandate).
- **Major risks:** Broker/gateway component (for MQTT) is itself a small piece of infrastructure requiring its own security configuration (TLS, authentication).
- **Mitigations:** Treat the MQTT broker as part of the Edge Architecture component (category 17), not a separate central service, keeping it close to the sensors it serves.
- **Reconsider if:** a specific target sensor/PLC vendor's hardware doesn't support either protocol natively (in which case a vendor-specific gateway normalizing to MQTT/OPC-UA at the edge remains consistent with the adapter pattern).
- **B1–B10 dependency:** **B10 (Cold Chain retention)** affects how long ingested telemetry is retained, not the ingestion protocol itself.

## 13. Integration Framework

- **Recommended:** Apache Camel, contingent on the Java backend recommendation (category 2) being adopted. If the .NET alternative is chosen instead, this recommendation would shift to a .NET-native integration approach (not independently researched in this pass, since it is contingent on category 2's outcome).
- **Why:** Highest score (4.45) *conditional on* the Java backend; the largest pre-built component library directly serving CLAUDE.md §7's EDI/legacy-protocol breadth requirement, and its enterprise-integration-pattern abstractions map cleanly onto the already-documented Adapter → Canonical Model pattern.
- **Alternatives considered:** Spring Integration (a lighter-weight alternative if the integration breadth needed proves more modest than Camel's full scope), MuleSoft (rejected — heavyweight commercial platform conflicting with the modular-monolith-first and anti-overengineering principles), hand-built adapters (rejected as the starting choice — reimplements plumbing the frameworks already provide).
- **Major risks:** Tight coupling to the backend-language choice — if category 2's recommendation is later revisited, this recommendation must be revisited with it.
- **Mitigations:** Keep the Canonical Integration Model (the actual architectural contract, per `docs/architecture/integration-contracts.md`) independent of Camel's internal route/DSL representation, so a future framework change stays contained to the adapter layer.
- **Reconsider if:** category 2's backend recommendation changes, or the actual target ERP/EDI systems (still unknown, per `docs/adr/architecture-decisions-pending.md` #13) turn out to be poorly served by Camel's component library.
- **B1–B10 dependency:** None directly — the integration framework serves the Canonical Integration Model regardless of B1–B10's outcomes; only specific canonical-model field shapes (an implementation detail, not this framework decision) would depend on them.

## 14. API Gateway

- **Recommended:** Remain deferred. No technology selected. If/when activated (post-service-extraction), prefer Traefik over Kong for its lighter operational footprint at this system's likely initial scale.
- **B1–B10 dependency:** None.

## 15. Observability

- **Recommended:** OpenTelemetry for instrumentation (traces, metrics, logs), Prometheus for metrics storage, Grafana for dashboards — all self-hostable, avoiding a managed-vendor dependency by default (a managed backend remains a legitimate option per-deployment for cloud-only Tenants).
- **Why:** Highest score (4.45); OpenTelemetry's CNCF-Graduated status (achieved May 2026) is the single strongest maturity signal identified anywhere in this evaluation, and its vendor-neutral instrumentation model directly serves both the `correlation_id`/`causation_id` requirement (A14) and CLAUDE.md §32's replaceability principle applied to the observability layer itself.
- **Alternatives considered:** A managed/commercial observability backend (adequate for cloud-only deployments, weaker for on-prem/hybrid and long-term vendor-independence).
- **Major risks:** Grafana's AGPLv3 license (since April 2021) requires a licensing-terms review before any scenario involving redistribution or offering it as a service to third parties — not a concern for internal operational use, per this evaluation's model-inference reading, but flagged for legal confirmation regardless.
- **Mitigations:** Instrument with OpenTelemetry from the very first service built, not retroactively — retrofitting correlation/causation propagation later is significantly more expensive, as already noted in `docs/adr/architecture-decisions-pending.md` #15.
- **Reconsider if:** the operational burden of self-hosting Prometheus/Grafana at scale proves excessive relative to a managed alternative's cost — OpenTelemetry's vendor-neutral instrumentation makes this a low-risk, low-cost switch if it ever becomes necessary, since the backend can change without re-instrumenting the application.
- **B1–B10 dependency:** None directly, though B9's resolution should be specifically monitored via observability once implemented, given the billing double-derivation risk already identified in `docs/architecture/final-architecture-review.md`.

## 16. Deployment Model

- **Recommended:** Containerized packaging, orchestrator-optional — deployable via Kubernetes for cloud/large multi-warehouse operators, and via a simpler container runtime (e.g., Docker Compose or a comparable lightweight orchestrator) for smaller on-prem single-warehouse sites.
- **Why:** Highest score (4.45); preserves the portability recommendation across cloud/on-prem/hybrid without forcing every deployment size to bear Kubernetes's operational complexity, consistent with the modular-monolith-first principle's implication about initial deployment-unit count.
- **Alternatives considered:** Kubernetes-only (adequate for larger deployments, disproportionate for smaller on-prem sites), VM-based (loses environment-consistency benefits), fully managed cloud PaaS (rejected as the sole model — direct conflict with §27).
- **Major risks:** Supporting two deployment topologies (orchestrated and simple) doubles the operational documentation/testing surface.
- **Mitigations:** Design the container images to be topology-agnostic (twelve-factor-style configuration via environment, no orchestrator-specific assumptions baked in) so the same image works in both topologies without variants.
- **Reconsider if:** the actual mix of cloud-vs-on-prem-vs-hybrid deployments (still unknown — CLAUDE.md §27's requirement is a capability, not yet a confirmed usage pattern) turns out to be overwhelmingly one or the other, simplifying to a single topology.
- **B1–B10 dependency:** None.

## 17. Edge Architecture

- **Recommended:** A custom, lightweight, containerized local agent per warehouse — built in Go given its footprint and concurrency-model advantages for this specific component (independent of whatever language wins category 2 for the core backend) — handling MQTT/OPC-UA ingestion, print-queue dispatch to the Label Engine, and store-and-forward buffering for disconnected periods.
- **Why:** Highest score (4.45); matches the "minimum viable local footprint" evaluation criterion already documented, sized to the actual scoped edge needs (printing, sensor ingestion, automation adapters) rather than defaulting to a heavier platform.
- **Alternatives considered:** K3s at the edge (a reasonable escalation path if the agent's own complexity grows — not the starting recommendation), no dedicated edge layer (rejected outright — direct conflict with CLAUDE.md §27).
- **Major risks:** The agent itself is a piece of software requiring its own release/update process across potentially many warehouse sites.
- **Mitigations:** Design the agent's update mechanism (remote, staged rollout, rollback-capable) as a first-class concern from initial design, not an afterthought — this is the component most likely to be deployed at the largest number of physically-distributed sites.
- **Reconsider if:** the number of distinct protocols/adapters needed at the edge grows enough that local orchestration (restart policies, resource isolation between adapters) becomes genuinely necessary — at that point, K3s is the natural escalation.
- **B1–B10 dependency:** None directly.
