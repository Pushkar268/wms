# Technology Total Cost of Ownership (Qualitative)

**No fabricated precise costs appear in this document.** Where an actual price point was found during research, it is cited with its source and the date this evaluation was performed. Everywhere else, cost is evaluated qualitatively (licensing model, infrastructure footprint category, staffing implication) per this phase's explicit instruction.

---

## 1. Licensing

| Category | Proposed technology | Licensing model | Cost implication |
|---|---|---|---|
| Frontend | React | MIT (**MODEL INFERENCE**, standard long-standing license, not independently re-verified this pass) | Zero licensing cost |
| Backend | Java (OpenJDK distribution) + Spring Boot | GPLv2+Classpath Exception (OpenJDK) / Apache 2.0 (Spring) — both free (**SOURCE-VERIFIED FACT for OpenJDK's license terms**; Spring's Apache 2.0 status is **MODEL INFERENCE**, long-standing, not independently re-verified this pass) | Zero licensing cost, provided an OpenJDK distribution (not Oracle JDK) is used |
| Database | PostgreSQL | PostgreSQL License, permissive, OSI-approved (**SOURCE-VERIFIED FACT**) | Zero licensing cost |
| Cache | Valkey (if activated) | BSD-3-Clause (**SOURCE-VERIFIED FACT**) | Zero licensing cost |
| Messaging | RabbitMQ / Apache Kafka | MPL-2.0 / Apache 2.0 (**SOURCE-VERIFIED FACT**, both) | Zero licensing cost for self-managed use; a managed Kafka/RabbitMQ cloud service would carry its own separate commercial pricing, not evaluated here since no provider is selected |
| Storage | S3-API self-hosted (MinIO/Garage/SeaweedFS) | AGPLv3 (MinIO) / Apache 2.0 (Garage, SeaweedFS — **MODEL INFERENCE** for the latter two) | Zero licensing cost for the open-source server software; MinIO's commercial "AIStor" edition (management console) carries separate commercial pricing not evaluated here |
| Identity | Keycloak | Apache 2.0 (**SOURCE-VERIFIED FACT**) | Zero licensing cost |
| Reporting | JasperReports Community / lightweight library | Requires verification (flagged in `docs/architecture/technology-recommendations.md` §10) / permissive (typical for lightweight PDF/XLSX libraries — **MODEL INFERENCE**) | Likely zero to low licensing cost pending verification |
| Labels | Open-source ZPL/GS1 libraries | Varies by specific library — **not independently verified this pass**, flagged for confirmation before final library selection | Likely zero to low licensing cost |
| IoT | MQTT, OPC-UA (open protocols) | Open standards, not licensed software per se (**MODEL INFERENCE**) | Zero licensing cost for the protocols; a specific broker (e.g., Mosquitto — EPL/EDL, or EMQX — Apache 2.0/commercial dual) carries its own terms, not independently verified this pass |
| Integration | Apache Camel | Apache 2.0 (**MODEL INFERENCE**, long-standing ASF project, not independently re-verified this pass) | Zero licensing cost |
| Observability | OpenTelemetry / Prometheus / Grafana | Apache 2.0 / Apache 2.0 / AGPLv3 (**SOURCE-VERIFIED FACT** for all three) | Zero licensing cost for self-hosted use; Grafana's AGPL terms should be reviewed by counsel before any redistribution scenario |
| Deployment | Kubernetes / container runtime | Apache 2.0 (Kubernetes — **MODEL INFERENCE**, not independently re-verified this pass) | Zero licensing cost for the orchestrator itself; managed Kubernetes services (cloud-provider-operated) carry separate commercial pricing, not evaluated here since no cloud provider is selected |
| Edge | Custom Go agent | N/A — built in-house | No third-party licensing cost; development cost is a staffing consideration, not a licensing one |

**Pattern:** the proposed stack is overwhelmingly composed of permissively- or weak-copyleft-licensed, self-hostable open-source technologies specifically because that pattern was found, through this evaluation's research, to best satisfy CLAUDE.md §26's licensing/vendor-lock-in evaluation criterion for this particular product's on-prem/hybrid/multi-tenant requirements. This is a consequence of the evaluation, not a starting assumption — several individual categories (Redis, MinIO's console, Oracle) were specifically researched and found to carry real licensing risk, and were recommended against or qualified as a direct result.

## 2. Infrastructure Footprint

| Component category | Qualitative footprint | Notes |
|---|---|---|
| Backend (Spring Boot) | Moderate per instance (JVM memory overhead); scales horizontally | Standard for a JVM-based enterprise application (**MODEL INFERENCE**) |
| Database (PostgreSQL) | Moderate to significant, grows with Inventory Transaction ledger volume | The append-only ledger (Invariant 5) means storage grows monotonically absent an archival/partitioning strategy — a capacity-planning item, not a technology risk |
| Cache (if activated) | Small to moderate, in-memory | Only relevant once activated |
| Messaging (if activated) | Small (RabbitMQ) to moderate (Kafka, which typically wants multiple broker nodes for durability) | Kafka's footprint is a direct reason it is sequenced *after* RabbitMQ in the recommendation, not the starting choice |
| Storage (S3-API) | Grows with document/label volume and, once resolved, whatever retention period B10/general audit retention settle on | Directly dependent on business decisions not yet made — footprint cannot be sized precisely at this stage |
| Identity (Keycloak) | Small to moderate | Standard for a self-hosted IAM service |
| Observability (Prometheus/Grafana) | Moderate, grows with metric/log/trace retention | Retention policy is itself a future operational decision, not fixed by this evaluation |
| Edge Agent | Very small, per-warehouse | Deliberately minimal footprint, per the "minimum viable local footprint" evaluation criterion |

## 3. Managed-Service Costs

Not evaluated with specific pricing, since no cloud provider or managed-service vendor has been selected (out of scope for this phase, and no such selection was made). Where a Tenant/deployment chooses a managed equivalent of any self-hostable component in this stack (managed PostgreSQL, managed Kafka, managed Kubernetes, a commercial observability backend), that carries its own provider-specific commercial pricing, which this evaluation is not positioned to quote without a specific provider decision — quoting a number here would violate this document's explicit "do not produce fake precise costs" instruction.

## 4. Operational Staffing

| Consideration | Implication |
|---|---|
| Self-hosted-first stack (PostgreSQL, Keycloak, RabbitMQ/Kafka, Prometheus/Grafana, MinIO/Garage) | Requires operational expertise (database administration, identity-platform operation, message-broker operation, observability-stack operation) in-house or via a managed-service layer chosen later — a real staffing implication, not a hidden cost, and directly why `docs/architecture/technology-evaluation-methodology.md` §3.1 weights "Operational Sustainability" at 25% |
| Edge Agent (custom-built) | Requires the capability to build and maintain a small distributed piece of software across many physical sites — a genuine, non-trivial ongoing engineering commitment, not a "set and forget" component |
| Java/Spring Boot | Large hiring pool for enterprise Java engineering (**MODEL INFERENCE**, based on long-standing market presence, not independently re-verified with current job-market data this pass) |
| Apache Camel | Smaller specialized hiring pool than general Java/Spring Boot, though the skill is learnable by a competent Java team (**MODEL INFERENCE**) |

## 5. Support Requirements

Every self-hosted open-source component in this stack has a corresponding **commercial support option available from a vendor or the originating company** (e.g., Confluent for Kafka, Broadcom/Tanzu for RabbitMQ, Red Hat-affiliated support for Keycloak-adjacent products, Grafana Labs for Grafana/Prometheus-adjacent stacks) if the organization prefers paid support over pure self-support — this is a deliberate property of choosing widely-adopted open-source technologies over niche alternatives, evaluated qualitatively here since no specific support contract has been priced.

## 6. Training

Every technology in this stack has substantial public documentation and widely-available training material (**MODEL INFERENCE**, based on each project's general popularity/maturity signal already documented in `docs/architecture/technology-options.md`) — no candidate in the final recommendation set is a niche or poorly-documented technology, which was itself one of the evaluation criteria (§Operational Sustainability, "ecosystem").

## 7. Upgrades

| Component | Upgrade cadence consideration |
|---|---|
| Java LTS (21 or 25) | **SOURCE-VERIFIED FACT:** Java LTS releases occur roughly every two years (Java 21 in 2023, Java 25 in 2025, next planned LTS Java 29 in September 2027) [multiple sources, Oracle Java SE Support Roadmap]; premier support runs 5 years, extended support 3 years further — a predictable, well-documented upgrade cadence |
| PostgreSQL | Annual major-version releases with a well-established, low-friction upgrade path (**MODEL INFERENCE**, based on long-standing PostgreSQL release practice) |
| Node.js (not selected, but relevant to the alternative-consideration record) | **SOURCE-VERIFIED FACT:** moving to a single annual major release with ~30-month LTS windows starting with Node 27 in 2026 [nodejs.org, InfoQ] |
| Keycloak, RabbitMQ, Kafka, Prometheus, Grafana, OpenTelemetry | All actively maintained with regular release cadences (**MODEL INFERENCE** based on the research already gathered in `docs/architecture/technology-options.md`); none showed signs of stagnation in this evaluation's research |

**Upgrade risk pattern:** the proposed stack's components all have either a clearly-documented LTS/support policy (Java, .NET-as-alternative, Node.js-as-rejected-alternative) or a demonstrated active-maintenance track record — this was a deliberate selection filter, not an afterthought, consistent with CLAUDE.md §26's "prefer mature, well-supported technologies" requirement.

## 8. Backup / Disaster Recovery

Not specified in numeric terms (RPO/RTO targets do not exist yet, consistent with `docs/architecture/non-functional-requirements.md` §Performance's finding that no numeric targets have been set). Qualitatively: PostgreSQL, Keycloak, RabbitMQ/Kafka, and MinIO/Garage/SeaweedFS all have documented backup/restore and replication mechanisms (**MODEL INFERENCE**, standard for mature, widely-deployed open-source infrastructure software) — none of the proposed technologies lack a backup/DR story, but designing the *specific* backup/DR architecture (frequency, retention, cross-site replication) is explicitly a future, implementation-phase task.

## 9. Development Tooling

Java/Spring Boot, PostgreSQL, and React all have mature, widely-adopted IDE and developer-tooling ecosystems (**MODEL INFERENCE**, general industry knowledge). No candidate in the final recommendation requires bespoke or unusual tooling investment beyond standard enterprise-development practice.

## 10. Commercial/Vendor Dependency Summary

| Component | Vendor dependency level |
|---|---|
| Frontend, Backend, Database, Identity, Integration Framework, Observability instrumentation (OpenTelemetry) | **None** — fully open-source, no single-vendor dependency for the technology itself |
| Messaging (if RabbitMQ/Kafka activated) | **Low** — open-source core; Broadcom (RabbitMQ) and Confluent (a Kafka-adjacent commercial vendor, not required for vanilla Apache Kafka) exist as optional commercial-support relationships, not mandatory dependencies |
| Storage (MinIO specifically) | **Moderate** — MinIO's 2025 feature-restriction precedent (§Licensing above) is the one component in this stack where a vendor's commercial incentives have already visibly affected the open-source edition; mitigated by the S3-API-contract design allowing a switch to Garage/SeaweedFS without application changes |
| Observability (Grafana specifically) | **Low** — AGPL licensing note only, no vendor lock-in beyond the licensing terms themselves |
| None of the proposed technologies | Depend on a single cloud provider, a single ERP vendor, a single IoT/automation vendor, or a single printer/label vendor — directly satisfying CLAUDE.md §2/§8/§32's independence requirements |

This TCO analysis surfaces no disqualifying cost finding against the proposed stack; it surfaces two items warranting explicit attention before final commitment: Storage's implementation choice (MinIO's precedent) and Reporting's licensing-terms verification (JasperReports Community edition specifics) — both already flagged as POC/verification items in `docs/architecture/technology-selection-review.md`.
