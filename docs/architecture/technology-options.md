# Technology Options

Per-category candidate analysis. Methodology and source-labeling convention: `docs/architecture/technology-evaluation-methodology.md`. No selection is made in this document — see `docs/architecture/technology-recommendations.md`.

---

## 1. Frontend

**Candidates:** React, Angular, Vue, Svelte, server-rendered (no SPA framework).

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| React | Largest ecosystem and hiring pool (**MODEL INFERENCE**, based on well-documented long-standing market dominance); component model suits both an operational RF-scan UI and a Customer Portal from one codebase; strong offline/PWA tooling ecosystem | Requires more architectural discipline (state management, routing) than an opinionated framework; frequent ecosystem churn in tooling | Good — supports building a lean, RF/handheld-optimized operational UI and a separate, more feature-rich Customer Portal from a shared component library |
| Angular | Opinionated, batteries-included (DI, routing, forms) — reduces bikeshedding; strong TypeScript-first design; long-term Google backing | Steeper learning curve; heavier bundle size, a real concern for low-power handheld/RF devices | Adequate — good fit for the Customer Portal/admin UI; less ideal for a lightweight RF-scan client where bundle size matters |
| Vue | Gentle learning curve; good documentation; smaller bundle footprint than Angular | Smaller enterprise hiring pool than React (**MODEL INFERENCE**); ecosystem less deep for complex enterprise patterns | Adequate |
| Svelte | Smallest runtime footprint, compiles away the framework — attractive specifically for handheld/RF-constrained devices | Smaller ecosystem and hiring pool; less enterprise track record for large, long-lived codebases (**MODEL INFERENCE**) | Interesting for the RF-scan client specifically, weaker fit for the broader Customer Portal given ecosystem maturity |
| Server-rendered (no SPA) | Simplest offline story is actually worse, not better, for a disconnected warehouse floor (contrary to intuition) since every interaction needs a round trip | Poor fit for the explicit offline/edge requirement (`docs/architecture/non-functional-requirements.md` §Deployment) | Poor fit — rejected primarily on the offline-tolerance requirement |

**Operational considerations:** All SPA candidates require a build pipeline and a CDN/static-hosting strategy that must work on-prem, not just cloud (§27). **Licensing:** React, Vue, Svelte are MIT-licensed (**MODEL INFERENCE** — long-standing, stable, low-risk licenses, not independently re-verified this pass given low licensing-risk profile). Angular is MIT-licensed (**MODEL INFERENCE**, same basis). **Deployment:** all are static-asset-serving, deployable anywhere. **Integration:** all consume the API layer exclusively, per `docs/api/api-principles.md` §2 — no candidate differs materially here. **Risks:** none of the candidates threaten an approved architectural decision; this is the lowest-risk category in the entire evaluation.

---

## 2. Backend / Runtime

**Candidates:** Java (Spring Boot), .NET (ASP.NET Core), Node.js (NestJS), Go.

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| Java 21/25 LTS + Spring Boot | Deepest enterprise-integration ecosystem (Camel, Spring Integration, mature EDI/X12 libraries) directly relevant to CLAUDE.md §7's legacy-ERP requirement; mature DI/clean-architecture support; large, stable hiring pool; strong concurrency primitives | Heavier memory footprint than Go/Node; more verbose than some alternatives | Strong — Spring's modular structure maps naturally onto the bounded-context/modular-monolith model (`docs/domain/bounded-contexts.md` §1), and the integration ecosystem directly serves `docs/architecture/integration-contracts.md`'s per-category breadth |
| .NET 8/10 LTS + ASP.NET Core | Excellent tooling (Visual Studio/Rider), strong typed concurrency (async/await, Channels), clean-architecture patterns well-established in the .NET community; **SOURCE-VERIFIED FACT:** .NET 8 is LTS supported through November 10, 2026, and .NET 10 (November 2025) is LTS supported through November 14, 2028, with a new major release every November [Microsoft .NET Blog, learn.microsoft.com] | Smaller EDI/legacy-integration open-source ecosystem than Java's (**MODEL INFERENCE**); historically stronger on Windows, though cross-platform on Linux/macOS is now mature | Strong — comparable fit to Java for DDD/clean-architecture; slightly weaker on out-of-the-box legacy-protocol libraries |
| Node.js + NestJS | Same language (TypeScript) as the frontend, reducing context-switching for a full-stack team; NestJS provides Angular-like DI/module structure suited to bounded contexts; **SOURCE-VERIFIED FACT:** Node.js is moving to one major LTS-track release per year starting with Node 27 in 2026 (currently Node 22 Maintenance LTS to Apr 2027, Node 24 Active LTS to Apr 2028) [nodejs.org, InfoQ] | Single-threaded event-loop model requires more deliberate design for CPU-bound and highly concurrent transactional workloads than JVM/CLR threading models (**MODEL INFERENCE**) — a real concern given CLAUDE.md §11's concurrency-safety requirement for Inventory specifically | Adequate — workable, but the concurrency-model mismatch with Inventory's core requirement is a genuine, non-trivial risk, not just a style preference |
| Go | Excellent concurrency primitives (goroutines/channels), small footprint, fast startup — attractive for edge-agent components specifically | Less mature DI/clean-architecture convention (no dominant framework analogous to Spring/ASP.NET Core); smaller enterprise-integration library ecosystem for EDI/legacy protocols (**MODEL INFERENCE**) | Adequate for the core WMS backend, but weaker ecosystem fit for CLAUDE.md §7's legacy-integration breadth; **strong fit specifically for the Edge Architecture component** (category 17), where its footprint and concurrency model are direct advantages |

**Operational considerations:** JVM and CLR both have mature, well-understood production operational tooling (GC tuning, profiling, APM integration) (**MODEL INFERENCE**, based on decades of enterprise track record). **Licensing:** **SOURCE-VERIFIED FACT:** OpenJDK itself is GPL v2 with Classpath Exception (free, unrestricted); Oracle JDK specifically has commercial licensing terms that changed for JDK 17+ (NFTC free terms apply for a limited window per release) [Oracle Java SE Support Roadmap] — this means **the JDK distribution choice matters**: using an OpenJDK-based distribution (Eclipse Temurin, Amazon Corretto, Azul Zulu — all free, permissively licensed) avoids any Oracle JDK commercial-licensing exposure entirely. .NET/ASP.NET Core is MIT-licensed and free (**MODEL INFERENCE**, long-standing Microsoft OSS policy, not independently re-verified this pass). **Deployment:** all four run on Linux containers, supporting cloud/on-prem/hybrid equally. **Integration:** Java and .NET both have mature EDI/X12, SOAP, and MQTT client libraries; Node.js and Go have adequate but thinner options (**MODEL INFERENCE**). **Risks:** Node.js's concurrency-model mismatch with Inventory's core invariants is the most significant risk in this category; using Oracle JDK instead of an OpenJDK distribution would introduce unnecessary licensing risk.

---

## 3. Database

**Candidates:** PostgreSQL, SQL Server, Oracle Database, MySQL, CockroachDB.

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| PostgreSQL | **SOURCE-VERIFIED FACT:** licensed under the PostgreSQL License, a permissive BSD/MIT-style license with no copyleft obligations, OSI-approved [opensource.org, credativ.de]; full ACID compliance; mature MVCC-based concurrency (readers never block writers); native row-level security (directly relevant to the still-open tenant-isolation-mechanism decision, `docs/architecture/multi-tenancy.md` §8); rich JSON/JSONB support; native table partitioning; huge extension ecosystem (e.g., TimescaleDB for time-series, directly relevant to Temperature Reading storage) | Horizontal write-scaling requires more deliberate architecture (partitioning/sharding, or a distributed-SQL layer) than some NewSQL alternatives (**MODEL INFERENCE**) | Excellent — RLS directly addresses the open multi-tenant database-mechanism decision; MVCC concurrency directly serves Invariant 13/18's over-allocation prevention requirement; JSONB is well-suited to the deferred LPN/HU content-shape decision (B1/B2) without forcing that decision now, since a JSONB content column can hold either a single-content or multi-content shape without a schema rewrite |
| SQL Server | Mature enterprise tooling, strong Windows-ecosystem integration, row-level security support, temporal tables (directly relevant to the audit/reversal invariants) | Commercial licensing cost, scales with cores/CAL model (**MODEL INFERENCE**, general knowledge of SQL Server's licensing structure — not independently re-verified with current pricing this pass); weaker Linux/on-prem-non-Windows story historically, though improved in recent versions | Adequate — strong technical fit, weaker fit against CLAUDE.md §26's licensing/lock-in evaluation criterion and the portability recommendation already established for other categories |
| Oracle Database | Extremely mature enterprise RDBMS, strong partitioning/HA features | Among the highest commercial licensing costs and strongest vendor lock-in of any candidate evaluated in this document (**MODEL INFERENCE**, based on Oracle's well-documented licensing complexity and audit practices) — directly at odds with CLAUDE.md §26's vendor-lock-in evaluation criterion | Poor fit on commercial/lock-in grounds specifically, despite strong technical capability |
| MySQL | Widely deployed, large hiring pool, GPL-licensed (open source) with a dual-licensed commercial option (**MODEL INFERENCE** for general licensing structure) | Weaker native row-level security and JSON tooling than PostgreSQL; historically weaker standards-compliance depth for complex transactional integrity patterns (**MODEL INFERENCE**) | Adequate — a workable relational choice but weaker fit than PostgreSQL specifically against the RLS/JSONB advantages that matter for this WMS's open decisions |
| CockroachDB | PostgreSQL-wire-compatible distributed SQL, built-in horizontal scaling and multi-region resilience, strong consistency guarantees | Newer, smaller operational track record than PostgreSQL/SQL Server/Oracle (**MODEL INFERENCE**); commercial licensing for enterprise features; added operational complexity of a distributed system for a workload that may not need it yet (CLAUDE.md §28) | Adequate as a future scale-out path, premature as a starting choice given no confirmed transaction-volume target exists yet (`docs/architecture/non-functional-requirements.md` §Performance) |

**Operational considerations:** PostgreSQL has mature, well-documented backup/restore (`pg_dump`/WAL archiving/point-in-time-recovery), replication (streaming, logical), and HA tooling (Patroni and similar) (**MODEL INFERENCE**, based on long-standing, well-documented operational practice). **Deployment:** PostgreSQL runs identically on cloud-managed services, self-hosted VMs, and on-prem hardware — directly serving the portability recommendation already in `docs/adr/architecture-decisions-pending.md` #3. **Integration:** mature drivers/ORMs for both Java and .NET candidates from category 2. **Risks:** none of PostgreSQL's weaknesses threaten an approved invariant; the main risk is under-provisioning for a future transaction-volume target that doesn't exist yet, which is a capacity-planning risk, not a technology-fit risk.

---

## 4. Cache

**Candidates:** Valkey, Redis, in-process-only (no dedicated cache), Memcached.

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| Valkey | **SOURCE-VERIFIED FACT:** BSD-3-Clause-licensed fork of Redis, created by the Linux Foundation in March 2024 after Redis's license change, drop-in-compatible with Redis's protocol/API [Medium/DSA Research/devops-daily.com summaries of the fork]; **SOURCE-VERIFIED FACT:** AWS made Valkey the default for new ElastiCache/MemoryDB clusters, priced below Redis OSS [same sources] | Newer project than Redis itself, though built on Redis's mature 7.2.4 codebase (**MODEL INFERENCE**) | Strong — same technical capability as Redis (it forked from a mature, battle-tested codebase) with a clean permissive license, avoiding the licensing uncertainty documented below |
| Redis | Extremely mature, richest feature set (data structures, Streams, pub/sub), largest existing ecosystem/tooling | **SOURCE-VERIFIED FACT:** Redis moved from permissive BSD to a dual source-available license (RSALv2/SSPLv1) in March 2024, then to a tri-license including AGPLv3 starting with Redis 8.0 in May 2025 [multiple corroborating sources: Medium, DSA Research, oneuptime.com, redisvsmemcached.com]; AGPLv3 is OSI-approved but is a strong-copyleft license with different obligations than the BSD license the community had relied on for over a decade — a material licensing-stability risk given CLAUDE.md §26's licensing-evaluation requirement | Adequate technically, but the licensing volatility itself (three license changes in under two years) is a direct, source-verified maturity/stability concern for a "prefer mature, well-supported technologies" requirement (CLAUDE.md §26) |
| In-process-only (no dedicated cache) | Zero additional operational component; consistent with the existing deferred-decision recommendation (`docs/adr/architecture-decisions-pending.md` #4) and CLAUDE.md §28 | No shared-cache benefit across multiple application instances | Matches the current architecture's own stated default until a demonstrated performance need exists — this remains the **most architecturally consistent starting point**, independent of which distributed-cache candidate would eventually be chosen |
| Memcached | Simple, well-understood, permissively (BSD) licensed (**MODEL INFERENCE**) | Simpler data model than Redis/Valkey (string-only values, no native data structures); no built-in persistence | Weaker fit than Valkey for the configuration/template-caching use case named in `docs/architecture/technology-selection-requirements.md` §4, which benefits from richer data structures |

**Operational considerations:** all distributed-cache candidates add a stateful component requiring its own HA/backup consideration if used for anything beyond ephemeral caching. **Deployment:** Valkey/Redis/Memcached all run identically on cloud, VM, container, or on-prem hardware. **Risks:** the primary risk in this category is licensing volatility (Redis specifically), not technical capability — this is the clearest example in this evaluation of a widely-popular default that fails the "don't choose for popularity" principle on closer inspection.

---

## 5–6. Message Broker & Event Platform (Evaluated Together)

**Candidates:** No dedicated broker (in-process + outbox), RabbitMQ, Apache Kafka, NATS.

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| No dedicated broker (in-process event dispatch + outbox pattern in the primary database) | Zero additional operational component; matches the existing pattern-level recommendation (`docs/adr/architecture-decisions-pending.md` #6); trivially supports at-least-once delivery via the outbox table itself | Does not scale to true cross-process/cross-service messaging if the modular monolith is later split | **Best starting fit** — directly matches `docs/domain/bounded-contexts.md` §1's modular-monolith-first principle and the already-documented pattern recommendation; the outbox lives in PostgreSQL (category 3), adding no new technology |
| RabbitMQ | **SOURCE-VERIFIED FACT:** licensed under Mozilla Public License 2.0, a weak-copyleft license with no restriction on commercial/proprietary use of the broker as a dependency [live.rabbitmq.com, Wikipedia]; **SOURCE-VERIFIED FACT:** Broadcom (which acquired VMware in 2023) now holds copyright; the open-source server itself remains MPL-2.0-licensed, with Broadcom's managed/enterprise offerings under the Tanzu portfolio [same sources]; simpler operational model than Kafka; strong routing flexibility (exchanges/queues) suited to command-adjacent point-to-point patterns | Lower raw throughput ceiling and weaker long-term event-replay/streaming story than Kafka (**MODEL INFERENCE**) — a real consideration if event-sourcing-style replay becomes a firm requirement later | Strong second step (after outbox) once cross-process messaging is genuinely needed — a natural fit for `docs/architecture/event-catalogue.md`'s workflow-completion and integration events, which are more "message" than "stream" in nature |
| Apache Kafka | **SOURCE-VERIFIED FACT:** Apache Kafka itself is Apache 2.0-licensed [Confluent developer FAQ, forum.confluent.io]; note that **Confluent Platform** (a commercial distribution built around Kafka) has a mixed licensing model — Apache 2.0 for core Kafka, Confluent Community License for some bundled tooling (connectors, ksqlDB, Schema Registry), and a separate Confluent Enterprise License for commercial features [confluent.io Community License FAQ]; using vanilla Apache Kafka (not Confluent Platform) avoids this mixed-licensing complexity entirely; industry-standard for high-volume event streaming with strong replay/audit support | Materially higher operational complexity than RabbitMQ (partition management, consumer-group tuning, ZooKeeper-or-KRaft cluster operations) (**MODEL INFERENCE**) — a real cost against CLAUDE.md §28's anti-overengineering principle if introduced before the volume justifies it | Strong fit specifically for high-volume Cold Chain telemetry-adjacent event streams (`docs/architecture/integration-contracts.md` §2 "IoT Telemetry") if/when that volume materializes — premature as the default choice for the modular-monolith-first stage |
| NATS | Lightweight, simple operational model, good for edge/low-resource environments, Apache 2.0-licensed (**MODEL INFERENCE**, general knowledge, not independently re-verified this pass) | Smaller enterprise-integration ecosystem and hiring pool than Kafka/RabbitMQ (**MODEL INFERENCE**); JetStream (its persistence layer) is less battle-tested at Kafka's scale (**MODEL INFERENCE**) | Interesting specifically for the Edge Architecture category (17), less compelling as the core platform's primary broker given ecosystem maturity |

**Deployment:** RabbitMQ and Kafka both support on-prem/cloud/hybrid deployment; the in-process+outbox option requires no separate deployment at all. **Integration:** both RabbitMQ and Kafka have mature Java and .NET client libraries. **Risks:** the primary risk is sequencing — introducing Kafka before there's a genuine streaming/high-volume need would itself be the risk (unnecessary operational complexity, CLAUDE.md §28), not a property of Kafka itself.

---

## 7. Object / File Storage

**Candidates:** Design to the S3 API contract (cloud S3, MinIO, Garage, SeaweedFS interchangeably), cloud-native-only storage, filesystem-based storage.

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| S3-API-contract design (technology-neutral) | Any S3-compatible implementation can be swapped in per deployment (cloud S3 for cloud deployments, a self-hosted option for on-prem) without changing application code — directly serves the portability recommendation already documented | Requires disciplined use of the S3 API surface only (no vendor-specific extensions) to preserve portability | **Best fit** — this is the actual decision that matters (an architectural contract), independent of which specific self-hosted implementation is used per site |
| MinIO (as a candidate self-hosted S3 implementation) | Very widely adopted, S3-API-compatible, high performance | **SOURCE-VERIFIED FACT:** core server licensed under AGPLv3 since 2021 [Wikipedia, multiple 2025 sources]; **SOURCE-VERIFIED FACT:** in May 2025, MinIO removed the management Console/GUI from the open-source Community Edition, moving policy management, site-replication configuration, and lifecycle management into the commercial "AIStor" enterprise edition, generating significant community backlash [blocksandfiles.com, futuriom.com, pepitedata.com] | Adequate technically, but the May 2025 feature-removal from the open-source edition is a direct, source-verified example of the "commercial pressure eroding an open-source product" risk this evaluation is specifically instructed to watch for — not disqualifying, but a real and recent trust/roadmap risk |
| Garage / SeaweedFS (alternative self-hosted S3-compatible implementations) | Both Apache-2.0-licensed (**MODEL INFERENCE**, general knowledge of these projects, not independently re-verified this pass) with no equivalent commercial-edition feature-stripping precedent identified in this research | Smaller community/ecosystem and enterprise track record than MinIO (**MODEL INFERENCE**) | Reasonable fallback self-hosted candidates specifically because they avoid MinIO's documented 2025 risk — worth a proof-of-concept before committing to either MinIO or an alternative (see `docs/architecture/technology-selection-review.md`) |
| Filesystem-based storage | Simplest possible option | Least portable, least scalable, no native multi-site replication story | Poor fit — explicitly the weakest option per the existing category-7 evaluation criteria in `docs/adr/architecture-decisions-pending.md` |

**Deployment/Licensing:** the S3-API-contract decision is what preserves cloud/on-prem/hybrid portability; the specific self-hosted implementation is a secondary, lower-stakes decision precisely because the contract-level decision protects against lock-in either way. **Risks:** MinIO's 2025 console removal is the clearest concrete example this evaluation found of exactly the kind of vendor-behavior risk CLAUDE.md §26 asks to be evaluated for.

---

## 8. Search

**Candidates:** None yet (deferred), Elasticsearch, OpenSearch, PostgreSQL full-text search.

Per `docs/adr/architecture-decisions-pending.md` #8 and `docs/domain/domain-readiness.md`, no confirmed need exists yet. This evaluation nonetheless researched the two most relevant candidates given their licensing divergence is directly relevant to a future decision:

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| OpenSearch | **SOURCE-VERIFIED FACT:** Apache 2.0-licensed, governed by the Linux Foundation, no restriction on managed-service offerings [Instaclustr, bigdataboutique.com] | Forked from Elasticsearch in 2021; feature parity with the latest Elasticsearch releases requires independent verification at decision time (**MODEL INFERENCE**) | If/when a search need is confirmed, OpenSearch is the licensing-cleaner starting candidate |
| Elasticsearch | Deep feature set, large ecosystem | **SOURCE-VERIFIED FACT:** triple-licensed under AGPLv3, SSPLv1, and Elastic License 2.0 as of late 2024 [elastic.co blog, pureinsights.com]; SSPL/ELv2 specifically restrict offering Elasticsearch as a competing managed service — not a blocker for internal use, but a licensing-complexity signal | Adequate, but OpenSearch's simpler single-license (Apache 2.0) model is the lower-friction choice if this category is ever activated |
| PostgreSQL full-text search | Zero additional technology, reuses category 3's choice | Materially weaker relevance-ranking and faceting than a dedicated search engine (**MODEL INFERENCE**) | Sufficient for basic operational search (e.g., "find this SKU") without introducing a new category at all — the most CLAUDE.md §28-consistent starting point if any search need emerges before volume justifies a dedicated engine |

**Recommendation-relevant note:** this category remains correctly deferred; the research above exists so that *if* it is activated later, the licensing-cleaner path (OpenSearch, or simply PostgreSQL full-text search first) is already documented.

---

## 9. Authentication / Identity

**Candidates:** Keycloak, Auth0, Microsoft Entra ID, Okta.

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| Keycloak | **SOURCE-VERIFIED FACT:** Apache License 2.0, accepted to CNCF as an Incubating project on April 10, 2023 [cncf.io]; self-hostable, full OAuth2/OIDC/SAML support, native multi-realm design directly suited to per-Tenant identity isolation (`docs/architecture/security-architecture.md` §11's open question); free at any scale | Self-hosted operational burden (HA, upgrades, backup) falls on the platform operator, not a vendor (**MODEL INFERENCE**) | Strong — the realm-per-Tenant (or realm-per-large-Customer) model maps directly onto the Platform → Tenant → Customer hierarchy (`docs/domain/domain-model.md` §2), and self-hostability directly serves the on-prem/hybrid deployment requirement (§27) at zero licensing cost |
| Auth0 | Fully managed, fast to integrate, strong developer experience | SaaS-only (cloud-hosted) — does not natively serve the on-prem deployment requirement without a separate on-prem identity story for disconnected warehouses; per-active-user commercial pricing at scale (**MODEL INFERENCE**, general knowledge of Auth0's pricing model, not independently re-verified this pass) | Adequate for cloud-only deployments; weaker fit against §27's on-prem requirement specifically |
| Microsoft Entra ID | Deep integration if the organization is already Microsoft-centric; strong enterprise SSO story | Cloud-hosted (Azure AD), same on-prem gap as Auth0; strongest fit only if paired with the .NET backend candidate and an existing Microsoft enterprise agreement (**MODEL INFERENCE**) | Adequate, situationally strong, but introduces a cloud-vendor dependency at the identity layer that cuts against the general vendor-independence principle (CLAUDE.md §32) more than a self-hostable option would |
| Okta | Mature enterprise IAM, strong SSO/SCIM ecosystem | Same SaaS-only on-prem gap as Auth0/Entra ID; commercial licensing cost at scale (**MODEL INFERENCE**) | Adequate for cloud-only deployments |

**Multi-tenant requirements:** Keycloak's realm model is the clearest direct fit for the still-open "separate realms vs. shared platform with tenant claims" question (`docs/architecture/security-architecture.md` §11) — it supports either pattern natively, deferring that specific sub-decision without deferring the platform choice itself. **Risks:** self-hosting Keycloak shifts operational responsibility onto the platform team; the managed alternatives shift it to a vendor at commercial cost and at the expense of on-prem support.

---

## 10. Reporting Engine

**Candidates:** JasperReports (Community), BIRT, a lightweight PDF/XLSX library approach, commercial BI platforms (e.g., a generic "enterprise BI suite" category, not a specific product research target here).

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| JasperReports (Community Edition) | Mature, widely used in enterprise Java environments, strong template-driven design (JRXML), PDF/XLSX/CSV output, embeddable | Community Edition has a smaller commercial-support safety net than the paid Jaspersoft/Cloudera-affiliated offering (**MODEL INFERENCE**, not independently re-verified this pass); AGPL-adjacent licensing for some editions requires verification at decision time (**MODEL INFERENCE** — not independently confirmed this pass, flagged for a licensing check before final commitment) | Strong template-driven fit for `docs/architecture/document-catalogue.md`'s transactional documents (GRN, packing slip, manifest) specifically |
| BIRT (Eclipse Business Intelligence and Reporting Tools) | Eclipse Public License (permissive) (**MODEL INFERENCE**, general knowledge, not independently re-verified this pass); embeddable, template-driven | Community activity/maintenance cadence should be verified before commitment (**MODEL INFERENCE** — not independently confirmed this pass) | Adequate alternative to JasperReports if licensing verification favors it |
| Lightweight PDF/XLSX library approach (no unifying "reporting engine") | Minimal footprint, maximum control, avoids a heavyweight dependency for simpler documents (packing slips, labels-adjacent documents) | Requires building the template-resolution/data-assembly layer that `docs/architecture/reporting-architecture.md` already requires to exist regardless of engine choice — more implementation effort, less "engine" reuse | Good fit specifically for the simpler, high-volume transactional documents; weaker fit for complex multi-page analytical reports (stock aging, SLA reports) |
| Commercial BI platform (generic category) | Richest analytical/dashboarding capability | Licensing cost scales with the multi-tenant customer base in a way that's hard to justify for what CLAUDE.md §14 defines as fundamentally read-model rendering, not analytics | Weak fit — likely disproportionate cost/complexity for this system's actual reporting scope, which is closer to "structured document generation" than "business intelligence" |

**Recommendation-relevant note:** a hybrid is plausible — a lightweight library for the high-volume transactional documents (GRN, picking slip, manifest) and JasperReports/BIRT for the more complex analytical reports (stock aging, SLA, customer statement) — this is explored in `docs/architecture/technology-recommendations.md`.

---

## 11. Label Engine

**Candidates:** ZPL-native open-source library + GS1 barcode-encoding library, Loftware, BarTender, Seagull/NiceLabel-class commercial platforms.

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| ZPL-native library + open-source GS1/barcode encoding | Direct control over template rendering, no per-seat/per-printer licensing, integrates naturally into the backend service (category 2) rather than requiring a separate Windows-centric application | Correctness of GS1/SSCC encoding must be carefully validated (unit-tested against the GS1 specification) since there is no vendor providing a compliance guarantee (**MODEL INFERENCE**) — directly the correctness risk `docs/architecture/technology-selection-requirements.md` §11 already names | Strong fit for a cloud/on-prem-hybrid, backend-driven architecture — avoids the Windows-centric operational model that commercial label platforms typically assume |
| Loftware / BarTender (commercial label platforms) | Mature GS1/compliance track record, centralized multi-printer/multi-site management console, vendor support | Historically Windows-centric deployment model (**MODEL INFERENCE**, general industry knowledge, not independently re-verified this pass); per-printer/per-seat commercial licensing; introduces a label-vendor dependency at exactly the layer CLAUDE.md §2/§15 requires to remain vendor-replaceable | Weaker architectural fit — the commercial platform's own internal template/routing model would sit awkwardly alongside `docs/architecture/label-catalogue.md`'s already-defined template/routing model, effectively duplicating it inside a vendor product |
| Other commercial label-management suites (generic category) | Similar strengths/weaknesses to Loftware/BarTender | Same vendor-dependency concern | Same weaker fit |

**Deployment considerations:** the ZPL-native approach fits the Edge/Print Agent pattern (`docs/architecture/label-catalogue.md` §4) directly — the Print Agent can be a small service co-located with the label rendering logic or receiving already-rendered ZPL from the core, either way without a commercial platform's licensing model. **Risks:** the correctness risk is real and should be mitigated with a proof-of-concept and conformance testing against GS1 test data before production use, regardless of which engine is chosen (see `docs/architecture/technology-selection-review.md` §Recommended Proofs of Concept).

---

## 12. IoT Protocol / Platform

**Candidates:** MQTT (with a broker such as Eclipse Mosquitto or EMQX), OPC-UA, HTTP-polling gateways, a managed cloud IoT platform (generic category).

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| MQTT | Lightweight publish/subscribe protocol, extremely widely adopted in industrial/sensor telemetry, low bandwidth, well-suited to intermittent-connectivity edge scenarios; open protocol (OASIS standard), not vendor-owned (**MODEL INFERENCE**, general knowledge of MQTT's standardization, not independently re-verified this pass) | Requires a broker component (adds a small piece of edge/gateway infrastructure); security (TLS, auth) must be deliberately configured, not automatic | Strong fit — matches the edge/store-and-forward requirement (`docs/architecture/technology-selection-requirements.md` §17) and is protocol-agnostic to sensor vendor, directly serving CLAUDE.md §8's vendor-independence mandate |
| OPC-UA | Industrial-automation-standard protocol, strong for PLC/industrial-equipment integration specifically, built-in security model, rich data typing | Heavier and more complex to implement than MQTT (**MODEL INFERENCE**); more relevant to Automation (category-adjacent PLC/WCS integration) than to Cold Chain temperature sensors specifically | Strong fit specifically for the Automation boundary (PLC/WCS, per `docs/architecture/automation-architecture.md`), complementary to rather than competing with MQTT for Cold Chain telemetry |
| HTTP-polling gateways | Simplest to implement against sensors that don't support pub/sub protocols | Higher latency and bandwidth cost than MQTT push; weaker fit for near-real-time excursion detection (`docs/domain/domain-invariants.md` Invariant 17) | Fallback option for sensor hardware that only supports HTTP, not the primary pattern |
| Managed cloud IoT platform (generic category) | Reduces operational burden for ingestion/device-management at scale | Introduces a cloud-vendor dependency at exactly the layer CLAUDE.md §8 requires to remain independent; weaker on-prem/edge story for disconnected warehouses | Weak fit against the explicit vendor-independence and edge/offline requirements |

**Recommendation-relevant note:** MQTT (Cold Chain telemetry) and OPC-UA (Automation/PLC) are complementary, not competing — both are protocol-layer choices that stay entirely within the adapter layer, never reaching the domain model, per `docs/architecture/cold-chain-architecture.md` §5 and `docs/architecture/automation-architecture.md` §3.

---

## 13. Integration Framework

**Candidates:** Apache Camel, Spring Integration, MuleSoft, hand-built adapters unified only by the Canonical Integration Model.

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| Apache Camel | **MODEL INFERENCE:** Apache 2.0-licensed (long-standing ASF project, general knowledge, not independently re-verified this pass); very large library of pre-built components (EDI, SFTP, file, HTTP, JMS, and hundreds more) directly serving CLAUDE.md §7's legacy-integration breadth; implements enterprise-integration-pattern abstractions (routes, transformers) that map cleanly onto the Adapter → Canonical Model pattern already documented in `docs/architecture/integration-contracts.md` | Learning curve for the routing DSL; if the backend (category 2) is Java, integrates natively; less natural fit if the backend is .NET or Node.js (**MODEL INFERENCE**) | Strong fit **if the Java backend candidate is chosen** — otherwise a cross-language operational seam is introduced |
| Spring Integration | Native to the Spring ecosystem, lighter-weight than Camel, same enterprise-integration-pattern philosophy | Smaller pre-built component library than Camel, particularly for EDI/legacy-format parsing (**MODEL INFERENCE**) | Strong fit if the Java+Spring Boot backend candidate is chosen and the integration breadth needed is more modest than Camel's full component library implies |
| MuleSoft | Very mature enterprise iPaaS, strong low-code integration tooling, large connector marketplace | Commercial licensing, and by design a comprehensive platform that would sit *around* rather than *within* the backend — a significant vendor dependency at the Integration bounded context specifically, and a poor fit for the modular-monolith-first, adapter-owned-by-the-application pattern already established in `docs/architecture/integration-architecture.md` | Weak fit — introduces exactly the kind of heavyweight, vendor-centric integration platform CLAUDE.md §28's anti-overengineering guidance and the modular-monolith-first principle argue against at this stage |
| Hand-built adapters (custom, unified only by the Canonical Integration Model contract) | Maximum control, no framework dependency at all | Reimplements integration-pattern plumbing (retry, dead-letter, routing) that Camel/Spring Integration already provide — more effort, higher long-term maintenance cost (**MODEL INFERENCE**) | Adequate as a fallback if the pre-built frameworks prove a poor fit in practice, but not the recommended starting point given the effort trade-off |

**Risks:** the primary risk in this category is coupling the integration-framework choice too tightly to the backend-language choice (category 2) without acknowledging the dependency explicitly — this dependency is stated, not hidden, in `docs/architecture/technology-recommendations.md`.

---

## 14. API Gateway

**Candidates:** None yet (deferred), Kong, Traefik, NGINX.

Per `docs/adr/architecture-decisions-pending.md` #14, this remains correctly deferred while the system is a single modular deployable unit. Research performed for future reference:

| Candidate | Strengths | Weaknesses | WMS Fit (if/when activated) |
|---|---|---|---|
| Traefik | **SOURCE-VERIFIED FACT:** MIT-licensed [Wikipedia, api7.ai comparison]; simple configuration, strong container/orchestrator-native service discovery, lower operational complexity than Kong for basic routing/TLS-termination needs | Fewer advanced API-management features (rate limiting, API key management) out of the box than Kong (**MODEL INFERENCE**) | Better fit for the lightweight, "just enough" gateway need this system would have if/when activated, consistent with §28 |
| Kong | **SOURCE-VERIFIED FACT:** open-source Community Edition under Apache 2.0, with a separate commercial Enterprise Edition [developer.konghq.com] | Richer feature set than needed for a single-deployable-unit system; Enterprise features require commercial licensing | Adequate if/when advanced API-management (multi-service rate limiting, developer portal) becomes a genuine need after service extraction |
| NGINX | Extremely mature, minimal footprint, widely understood operationally | Requires more manual configuration for API-gateway-specific features (auth, rate limiting) than Kong/Traefik's purpose-built tooling (**MODEL INFERENCE**) | Adequate as a simple reverse-proxy/TLS-termination layer even before a "real" API Gateway decision is needed |

**Recommendation-relevant note:** this category remains deferred; if/when activated, Traefik's lighter operational footprint is the better starting fit for this system's stage, per the same anti-overengineering reasoning already applied to Cache and Search.

---

## 15. Observability

**Candidates:** OpenTelemetry (instrumentation) + Prometheus (metrics) + Grafana (dashboards); OpenTelemetry + a managed/commercial observability backend (generic category).

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| OpenTelemetry | **SOURCE-VERIFIED FACT:** achieved CNCF Graduated status (the highest CNCF maturity level) on May 11, 2026, after a formal governance review and third-party security audit [cncf.io, opentelemetry.io]; vendor-neutral instrumentation standard for traces, metrics, and logs — directly serves the `correlation_id`/`causation_id` propagation requirement (A14) without locking the instrumentation layer to any specific backend vendor | Instrumentation still requires care to correctly propagate context across the async event boundaries this WMS's architecture specifically has (command → event → consumer) (**MODEL INFERENCE**) | Excellent fit — CNCF-graduated status is the strongest maturity signal available among any candidate in this entire evaluation, and vendor-neutrality directly serves CLAUDE.md §32's replaceability principle applied to the observability layer itself |
| Prometheus | **SOURCE-VERIFIED FACT:** Apache 2.0-licensed [Wikipedia, cross-referenced against Grafana Labs' own comparison]; mature, widely adopted metrics store and query language (PromQL), strong Kubernetes-ecosystem integration | Metrics-focused; traces/logs need complementary tooling (which OpenTelemetry + Grafana/Loki/Tempo provide) | Strong fit for the metrics pillar specifically |
| Grafana | Best-in-class dashboarding, strong plugin ecosystem, native Prometheus/OpenTelemetry integration | **SOURCE-VERIFIED FACT:** Grafana, Loki, and Tempo (Grafana Labs' log and trace stores) moved from Apache 2.0 to AGPLv3 in April 2021 [grafana.com/blog, Wikipedia] — AGPL's copyleft obligations trigger on distributing modified versions or offering the software as a network service to third parties; for this WMS's **internal operational use** (not redistributing Grafana itself, not offering it as a service to external parties), AGPL does not impose the obligations that would concern an external distributor (**MODEL INFERENCE** — this is a licensing interpretation, not a substitute for legal review before commercial deployment) | Strong fit for internal-use dashboarding specifically, with the licensing caveat noted for legal review before any scenario involving redistribution |
| Managed/commercial observability backend (generic category) | Reduces operational burden of running Prometheus/Grafana/Loki/Tempo yourself | Recurring commercial cost that scales with data volume; potential vendor lock-in at the observability layer, cutting against CLAUDE.md §32 | Adequate for cloud-only deployments; weaker fit for the on-prem/hybrid requirement and the vendor-independence principle applied broadly |

**Risks:** none of these candidates threaten an approved invariant; the AGPL licensing note on Grafana specifically should be confirmed with legal review before final commitment, consistent with this evaluation's discipline of not making unsupported licensing claims.

---

## 16. Deployment Model

**Candidates:** Containerized + Kubernetes, containerized + simpler orchestration (Docker Compose/Nomad-class), VM-based deployment, fully managed cloud PaaS.

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| Containerized, orchestrator-optional (container images runnable via Kubernetes for larger/cloud sites, or via Docker Compose/a single VM for smaller on-prem sites) | Preserves the portability recommendation across cloud/on-prem/hybrid without forcing every deployment (including small warehouse sites) to run a full Kubernetes cluster | Requires disciplined packaging (twelve-factor-style configuration) to actually work both ways (**MODEL INFERENCE**) | **Best fit** — directly matches the modular-monolith-first principle's implication that the initial deployment should be a small number of units, not a distributed-systems-scale orchestration footprint, while still being fully containerized for cloud/larger-site use |
| Kubernetes-only | Strong for cloud/large-scale multi-warehouse operators; huge ecosystem | Meaningful operational complexity and expertise requirement for a small on-prem warehouse deployment (**MODEL INFERENCE**) — a direct tension with CLAUDE.md §28's anti-overengineering guidance if mandated everywhere | Adequate for larger cloud/multi-tenant deployments specifically, not as the universal default |
| VM-based deployment (no containers) | Simple, well-understood by traditional IT operations | Loses the portability/consistency benefit of a container image running identically everywhere (**MODEL INFERENCE**) | Weaker fit — increases drift risk between cloud and on-prem environments |
| Fully managed cloud PaaS (generic category) | Minimal operational burden | Strong cloud-vendor lock-in, directly conflicting with CLAUDE.md §27's explicit on-prem/hybrid requirement | Poor fit as the sole deployment model, though acceptable as one option among several for cloud-only Tenants specifically |

**Recommendation-relevant note:** this is essentially the same reasoning already documented in `docs/adr/architecture-decisions-pending.md` #16, reaffirmed by this evaluation's research rather than contradicted.

---

## 17. Edge Architecture

**Candidates:** Custom lightweight local agent (containerized), K3s (lightweight Kubernetes) at the edge, no dedicated edge layer.

| Candidate | Strengths | Weaknesses | WMS Fit |
|---|---|---|---|
| Custom lightweight local agent (a small, purpose-built service per warehouse, containerized, handling MQTT/OPC-UA ingestion, print-queue dispatch, and store-and-forward buffering) | Minimum footprint matched to the actual edge need (printers, sensors, automation adapters, offline queueing) — directly serves `docs/adr/architecture-decisions-pending.md` #17's "minimum viable local footprint" evaluation criterion | Is itself a piece of software to build and maintain, however small (**MODEL INFERENCE**) | **Best fit** — matches the pattern-level recommendation already documented, sized to the actual requirement rather than defaulting to a heavier platform |
| K3s (lightweight Kubernetes distribution designed for edge/IoT) | If the edge agent's own complexity grows (multiple containerized adapters per site, need for local orchestration/restart policies), K3s provides a much smaller-footprint Kubernetes than a full cluster (**MODEL INFERENCE**, general knowledge of K3s's edge-oriented design, not independently re-verified this pass) | Still meaningfully heavier than a single custom agent process for the currently-scoped edge needs (printing, sensor ingestion, automation adapter) | Reasonable escalation path if/when the edge footprint genuinely grows beyond a single lightweight agent, not the starting recommendation |
| No dedicated edge layer (route all device communication through the core WMS directly) | Simplest possible architecture | Directly contradicts CLAUDE.md §27's explicit statement that not every warehouse has continuous connectivity | Poor fit — already rejected in the existing pending-decision document, reaffirmed here |

**Recommendation-relevant note:** Go (category 2's fourth candidate) is specifically well-suited to building this custom lightweight agent, given its small footprint and strong concurrency model — even if Go is not chosen for the core backend, it remains a strong candidate specifically for this edge-agent component.
