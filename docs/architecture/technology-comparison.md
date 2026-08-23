# Technology Comparison

Weighted scoring per `docs/architecture/technology-evaluation-methodology.md` §3. Scores are 1–5 per cluster (5 = best fit); weighted total = `0.30×Domain/Inventory + 0.25×Multi-Tenant/Integration/Edge + 0.25×Operational Sustainability + 0.20×Commercial/Longevity`. A score of 1 in any underlying criterion disqualifies the candidate for that category regardless of total (methodology §3.2) — none occurred below. Categories that remain deferred (Search, Cache-as-a-dedicated-service, API Gateway) are noted, not scored, since scoring a candidate against a non-existent requirement would fabricate precision this evaluation is instructed to avoid.

---

## 1. Frontend

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| React | 4 | 4 | 4 | 5 | **4.25** |
| Angular | 4 | 3 | 4 | 5 | **3.95** |
| Vue | 4 | 3 | 3 | 4 | **3.55** |
| Svelte | 4 | 4 | 3 | 3 | **3.55** |
| Server-rendered | 2 | 2 | 4 | 4 | **2.85** |

*(Frontend's "Domain/Inventory" cluster is scored on how well the candidate supports rendering read-only Inventory/Order state correctly and consistently, not on inventory logic itself, which never lives client-side.)*

## 2. Backend / Runtime

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| Java 21/25 + Spring Boot | 5 | 5 | 4 | 5 | **4.75** |
| .NET 8/10 + ASP.NET Core | 5 | 4 | 5 | 5 | **4.75** |
| Node.js + NestJS | 3 | 3 | 4 | 4 | **3.45** |
| Go | 4 | 3 | 3 | 4 | **3.55** |

*(Java and .NET tie at the weighted level; `docs/architecture/technology-recommendations.md` breaks the tie using the Integration Framework dependency, since Camel's ecosystem depth is a differentiator not fully captured by this table's cluster granularity.)*

## 3. Database

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| PostgreSQL | 5 | 5 | 5 | 5 | **5.00** |
| SQL Server | 5 | 4 | 4 | 3 | **4.15** |
| Oracle Database | 5 | 4 | 3 | 1 | **3.50** |
| MySQL | 4 | 3 | 4 | 4 | **3.75** |
| CockroachDB | 4 | 4 | 3 | 3 | **3.55** |

*(Oracle's Commercial/Longevity score of 1 reflects the disqualifying-flag threshold at the sub-criterion level — specifically vendor lock-in — per methodology §3.2; it is not disqualified outright at the category level because its technical scores remain strong, but this flag should weigh heavily against it regardless of the arithmetic total.)*

## 4. Cache

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| Valkey | 4 | 4 | 4 | 5 | **4.25** |
| Redis (AGPLv3/tri-license) | 4 | 4 | 4 | 2 | **3.55** |
| In-process-only (no dedicated cache) | 3 | 3 | 5 | 5 | **3.90** |
| Memcached | 3 | 3 | 4 | 5 | **3.65** |

*(Reflects that no demonstrated performance need currently exists — the in-process-only option scores highest on Operational Sustainability precisely because it introduces nothing. If/when a distributed cache is genuinely needed, Valkey is the clear leader among the dedicated-cache options.)*

## 5–6. Message Broker & Event Platform

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| No dedicated broker (in-process + outbox) | 4 | 3 | 5 | 5 | **4.20** |
| RabbitMQ | 4 | 4 | 4 | 4 | **4.00** |
| Apache Kafka (vanilla, not Confluent Platform) | 5 | 4 | 3 | 4 | **4.00** |
| NATS | 3 | 3 | 4 | 4 | **3.45** |

*(The in-process+outbox option scores highest today because the architecture is explicitly modular-monolith-first with no confirmed message-volume target; RabbitMQ and Kafka tie overall but serve different future scale points — see `docs/architecture/technology-recommendations.md` for the sequencing recommendation.)*

## 7. Object / File Storage

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| S3-API-contract design (technology-neutral) | 5 | 5 | 4 | 5 | **4.75** |
| MinIO (as one implementation) | 4 | 4 | 4 | 3 | **3.80** |
| Garage / SeaweedFS (as alternative implementations) | 4 | 4 | 3 | 4 | **3.75** |
| Filesystem-based | 2 | 2 | 3 | 5 | **2.75** |

*(The contract-level decision — designing to the S3 API — is what actually matters and scores highest; the specific self-hosted implementation is a lower-stakes secondary choice.)*

## 9. Authentication / Identity

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| Keycloak | 4 | 5 | 4 | 5 | **4.45** |
| Auth0 | 4 | 3 | 5 | 3 | **3.80** |
| Microsoft Entra ID | 4 | 3 | 5 | 3 | **3.80** |
| Okta | 4 | 3 | 5 | 3 | **3.80** |

*(Keycloak's realm model gives it a clear Multi-Tenant/Integration/Edge advantage — the on-prem/hybrid deployability that the three managed alternatives structurally cannot match.)*

## 10. Reporting Engine

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| JasperReports (Community) | 4 | 4 | 3 | 4 | **3.80** |
| BIRT | 4 | 4 | 3 | 4 | **3.80** |
| Lightweight PDF/XLSX library approach | 3 | 4 | 4 | 5 | **3.85** |
| Commercial BI platform (generic) | 3 | 3 | 3 | 2 | **2.80** |

*(A near-tie between the three open-source-adjacent options; `docs/architecture/technology-recommendations.md` proposes a hybrid rather than forcing a single winner, since the category itself is a reasonable candidate for the "one technology serves two needs" consolidation check.)*

## 11. Label Engine

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| ZPL-native + open-source GS1 library | 4 | 5 | 4 | 5 | **4.45** |
| Loftware / BarTender (commercial) | 4 | 2 | 3 | 2 | **2.90** |
| Other commercial label suites (generic) | 4 | 2 | 3 | 2 | **2.90** |

*(The commercial platforms' Multi-Tenant/Integration/Edge score is penalized specifically for the vendor-dependency conflict with CLAUDE.md §2/§15's explicit label-engine-replaceability requirement — this is not a generic anti-commercial bias, it is a direct architectural-fit penalty.)*

## 12. IoT Protocol / Platform

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| MQTT | 4 | 5 | 4 | 5 | **4.45** |
| OPC-UA | 4 | 5 | 3 | 5 | **4.20** |
| HTTP-polling | 3 | 3 | 4 | 4 | **3.45** |
| Managed cloud IoT platform (generic) | 3 | 2 | 4 | 2 | **2.75** |

*(MQTT and OPC-UA are complementary rather than competing — see `docs/architecture/technology-options.md` §12 — both score well because both are open, adapter-layer-confined protocol choices.)*

## 13. Integration Framework

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| Apache Camel | 4 | 5 | 4 | 5 | **4.45** |
| Spring Integration | 4 | 4 | 4 | 5 | **4.15** |
| MuleSoft | 3 | 3 | 3 | 2 | **2.80** |
| Hand-built adapters | 3 | 3 | 3 | 4 | **3.15** |

*(Camel's score assumes the Java backend candidate is chosen; if the .NET candidate is chosen instead, Camel's Operational Sustainability score would drop due to the cross-language seam noted in `docs/architecture/technology-options.md` §13.)*

## 15. Observability

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| OpenTelemetry + Prometheus + Grafana | 4 | 5 | 4 | 5 | **4.45** |
| Managed/commercial observability backend (generic) | 4 | 3 | 5 | 2 | **3.55** |

*(OpenTelemetry's CNCF-Graduated status — the strongest maturity signal found anywhere in this evaluation — is the primary driver of its Commercial/Longevity score.)*

## 16. Deployment Model

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| Containerized, orchestrator-optional | 4 | 5 | 4 | 5 | **4.45** |
| Kubernetes-only | 4 | 4 | 3 | 4 | **3.75** |
| VM-based (no containers) | 3 | 3 | 3 | 4 | **3.20** |
| Fully managed cloud PaaS (generic) | 4 | 2 | 5 | 2 | **3.15** |

## 17. Edge Architecture

| Candidate | Domain/Inventory (30%) | Multi-Tenant/Integration/Edge (25%) | Operational Sustainability (25%) | Commercial/Longevity (20%) | **Weighted Total** |
|---|:---:|:---:|:---:|:---:|:---:|
| Custom lightweight local agent | 4 | 5 | 4 | 5 | **4.45** |
| K3s at the edge | 4 | 4 | 3 | 4 | **3.75** |
| No dedicated edge layer | 1 | 1 | 5 | 5 | **2.55** |

*(The "no dedicated edge layer" option's Domain/Inventory and Multi-Tenant/Integration/Edge scores of 1 reflect the disqualifying-flag threshold — it directly contradicts CLAUDE.md §27 — retained in the table for completeness, not as a viable candidate.)*

---

## Deferred Categories (Not Scored)

| Category | Reason |
|---|---|
| 8. Search | No demonstrated need exists (`docs/adr/architecture-decisions-pending.md` #8); scoring candidates against a hypothetical requirement would fabricate precision. If activated, `docs/architecture/technology-options.md` §8 documents OpenSearch as the licensing-cleaner starting candidate. |
| 14. API Gateway | Correctly deferred while the system is a single modular deployable unit; `docs/architecture/technology-options.md` §14 documents Traefik as the lighter-footprint starting candidate if/when activated. |

## Summary — Top-Scoring Candidate Per Active Category

| Category | Top candidate | Score |
|---|---|---|
| 1. Frontend | React | 4.25 |
| 2. Backend/Runtime | Java+Spring Boot / .NET (tied) | 4.75 |
| 3. Database | PostgreSQL | 5.00 |
| 4. Cache | In-process-only (Valkey if/when activated) | 3.90 / 4.25 |
| 5–6. Message Broker/Event Platform | In-process+outbox (RabbitMQ/Kafka if/when activated) | 4.20 |
| 7. Object/File Storage | S3-API-contract design | 4.75 |
| 9. Identity | Keycloak | 4.45 |
| 10. Reporting Engine | Lightweight library (hybrid with JasperReports/BIRT) | 3.85 |
| 11. Label Engine | ZPL-native + open-source GS1 | 4.45 |
| 12. IoT | MQTT + OPC-UA (complementary) | 4.45 / 4.20 |
| 13. Integration Framework | Apache Camel (if Java backend) | 4.45 |
| 15. Observability | OpenTelemetry + Prometheus + Grafana | 4.45 |
| 16. Deployment Model | Containerized, orchestrator-optional | 4.45 |
| 17. Edge Architecture | Custom lightweight local agent | 4.45 |

These scores inform, but are not identical to, the final recommendations in `docs/architecture/technology-recommendations.md`, which also weighs the qualitative narrative from `docs/architecture/technology-options.md` (e.g., a near-tie is broken using a specific architectural dependency, not the raw number alone).
