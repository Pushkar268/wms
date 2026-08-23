# Proposed Technology Stack

**Status: PROPOSED. Not approved.** Consolidates `docs/architecture/technology-recommendations.md` into one coherent picture and verifies it preserves every approved architectural principle. No technology here is installed, configured, or implemented by this document.

---

## The Stack

| Layer | Proposed Technology | Category |
|---|---|---|
| Frontend | React + TypeScript | 1 |
| Backend | Java 21/25 LTS + Spring Boot (OpenJDK distribution — Temurin/Corretto/Zulu) | 2 |
| Database | PostgreSQL | 3 |
| Cache | None initially; Valkey if/when activated | 4 |
| Messaging | In-process + outbox (PostgreSQL) initially; RabbitMQ next; Kafka (vanilla) reserved for high-volume streaming | 5–6 |
| Events | Same platform as Messaging — command-then-event pattern, `event_id`/`correlation_id`/`causation_id` envelope | 5–6 |
| Storage | S3-API-contract; MinIO/Garage/SeaweedFS evaluated via POC for on-prem self-hosting | 7 |
| Search | None (deferred) | 8 |
| Identity | Keycloak (self-hosted, realm-per-Tenant/Customer) | 9 |
| Reporting | Lightweight PDF/XLSX library + JasperReports (Community, pending license verification) for complex reports | 10 |
| Labels | ZPL-native rendering + open-source GS1/SSCC encoding library | 11 |
| IoT | MQTT (Cold Chain) + OPC-UA (Automation/PLC) | 12 |
| Integration | Apache Camel (contingent on Java backend) | 13 |
| API Gateway | None (deferred); Traefik if/when activated | 14 |
| Observability | OpenTelemetry + Prometheus + Grafana | 15 |
| Deployment | Containerized, orchestrator-optional (Kubernetes for cloud/large sites, lightweight container runtime for small on-prem sites) | 16 |
| Edge | Custom lightweight agent (Go), containerized, per warehouse | 17 |

---

## How These Interact

```
                              ┌─────────────────────────┐
                              │   React Customer Portal /  │
                              │   Operational UI (RF/handheld)│
                              └────────────┬──────────────┘
                                           │ HTTPS / REST (versioned, DTO-bounded)
                              ┌────────────▼──────────────┐
                              │   Java 21/25 + Spring Boot    │  ← WMS Core (modular monolith)
                              │   (bounded contexts as modules)│
                              │                                │
                              │   Keycloak-issued OAuth2/OIDC   │
                              │   tokens validated per request  │
                              └───┬────────┬─────────┬────────┘
                                  │        │         │
                    ┌─────────────┘        │         └─────────────┐
                    ▼                      ▼                       ▼
           ┌────────────────┐   ┌──────────────────┐    ┌────────────────────┐
           │  PostgreSQL      │   │ In-process events  │    │ Apache Camel          │
           │  (Inventory       │   │  + Outbox table     │    │ (Adapter → Canonical  │
           │  Transaction       │   │  (same PostgreSQL)   │    │  Model → Application  │
           │  ledger, Balance   │   │       │              │    │  Command)             │
           │  projection, all   │   │       ▼              │    └──────────┬────────────┘
           │  domain state,     │   │  RabbitMQ / Kafka     │               │
           │  RLS for tenant     │   │  (when activated)     │      ┌────────┼────────┬──────────┐
           │  isolation)        │   └──────────────────────┘      ▼        ▼        ▼          ▼
           └────────────────┘                              ERP/EDI/SFTP  MQTT      OPC-UA    Webhooks/
                                                             (external)   (Cold      (PLC/     Carriers
                                                                          Chain)     WCS)

           ┌────────────────┐   ┌──────────────────┐    ┌────────────────────┐
           │ S3-API storage   │   │ JasperReports /    │    │ ZPL/GS1 Label        │
           │ (documents,       │   │ lightweight PDF/    │    │ rendering             │
           │ labels archive)    │   │ XLSX library         │    │       │               │
           └────────────────┘   └──────────────────┘    └───────┼───────────────┘
                                                                    ▼
                                                        ┌─────────────────────┐
                                                        │  Edge Agent (Go)       │
                                                        │  per warehouse:         │
                                                        │  - MQTT/OPC-UA ingest    │
                                                        │  - Print Queue dispatch  │
                                                        │  - Store-and-forward     │
                                                        └──────────┬──────────────┘
                                                                    │
                                                    Printers · Sensors · AGV/AMR/PLC
                                                    (all vendor-specific, confined
                                                     entirely to the Edge Agent and
                                                     Camel adapters — never reaching
                                                     the Spring Boot core directly)

           ┌───────────────────────────────────────────────────────────────┐
           │  OpenTelemetry instrumentation throughout every layer above →    │
           │  Prometheus (metrics) + Grafana (dashboards), correlation_id/    │
           │  causation_id propagated end-to-end                             │
           └───────────────────────────────────────────────────────────────┘
```

**Key interaction rules preserved:**

- The React frontend never talks to PostgreSQL, RabbitMQ/Kafka, or any adapter directly — only to the Spring Boot core's versioned API, per `docs/api/api-principles.md`.
- Camel adapters, the MQTT/OPC-UA edge ingestion, and the Label rendering layer never write to PostgreSQL directly — every inventory-affecting outcome flows back through the Spring Boot core's own command handlers (`docs/api/command-catalogue.md`), which are the only code permitted to touch Inventory's persistence, per `docs/domain/bounded-contexts.md` §5.
- The Edge Agent is deliberately dumb relative to the core — it translates protocols and buffers during disconnection, but issues no business decisions itself; all commands it triggers (e.g., a confirmed print, a normalized telemetry reading) are recorded through the core's normal command/event path once connectivity is restored.
- Keycloak sits outside the request path for domain logic — it issues tokens the Spring Boot core validates per request, never becoming a runtime dependency for read/write access to domain state beyond that validation step.

---

## Architecture Fit Verification

| # | Principle | Preserved? | How |
|---|---|:---:|---|
| 1 | Modular monolith first | **Yes** | Spring Boot's module system maps directly onto bounded contexts; no service extraction implied by this stack — Kubernetes is available *if* needed for a large deployment, not mandated. |
| 2 | DDD bounded contexts | **Yes** | Nothing in the stack couples two contexts' persistence; PostgreSQL schemas/tables can be organized per context without cross-context foreign keys, consistent with `docs/data/data-architecture.md` §2. |
| 3 | Clean architecture | **Yes** | Spring Boot's dependency-injection model supports the Presentation → Application → Domain ← Infrastructure layering in `docs/architecture/system-architecture.md` §1 without forcing any framework-specific coupling into the Domain layer. |
| 4 | Dependency inversion | **Yes** | Domain-layer ports (e.g., a `LabelPrintPort`, `ERPOrderSource`) are defined by the application; Camel/MQTT/OPC-UA/S3 adapters implement them from the infrastructure layer — no adapter technology is imported into domain code. |
| 5 | Inventory authority | **Yes** | PostgreSQL's row-level locking and transactional guarantees back Inventory's command handlers as the sole write path; no other component (Camel, the Edge Agent, the frontend) has direct database write access to Inventory tables. |
| 6 | Command-based authoritative mutations | **Yes** | Every inventory-affecting integration (ERP order via Camel, telemetry via the Edge Agent) is designed to invoke the Spring Boot core's command handlers, never to write to PostgreSQL directly — enforced architecturally, not by this stack alone, but the stack does not work against it. |
| 7 | Post-commit events | **Yes** | The outbox pattern in PostgreSQL (and later RabbitMQ/Kafka) publishes only after a transaction commits — this is the outbox pattern's defining property, directly matching `docs/domain/bounded-contexts.md` §5. |
| 8 | ERP independence | **Yes** | Apache Camel's adapter/route model confines all ERP-specific logic to the Integration Framework layer; no ERP vendor SDK is imported into the Spring Boot core's domain/application code. |
| 9 | IoT independence | **Yes** | MQTT/OPC-UA are open, vendor-neutral protocols; sensor-specific normalization happens in the Edge Agent, never in the Cold Chain domain model. |
| 10 | Automation independence | **Yes** | OPC-UA and the Edge Agent's adapter pattern keep PLC/WCS/AGV-vendor specifics entirely outside the core, matching `docs/architecture/automation-architecture.md` §3. |
| 11 | Reporting independence | **Yes** | JasperReports/the lightweight library consume only read models assembled by the Reporting context; neither engine has direct database write access, matching `docs/architecture/reporting-architecture.md` §3. |
| 12 | Label independence | **Yes** | The ZPL-native rendering library is invoked from the Labels context; swapping it for a different rendering approach later would not touch domain code, per `docs/architecture/label-architecture.md` §8. |
| 13 | Multi-tenant isolation | **Yes** | PostgreSQL RLS provides a database-layer enforcement option (resolving the previously-open mechanism question at the technology level, though the specific RLS policy design remains an implementation task); Keycloak realms provide identity-layer isolation; every other enforcement layer (API, application, events, reports, files, integrations — `docs/architecture/multi-tenancy.md` §3) is implementable on this stack without a gap. |
| 14 | Auditability | **Yes** | PostgreSQL's transactional guarantees support the immutable Inventory Transaction ledger; OpenTelemetry's tracing supports the correlation/causation requirement end-to-end. |
| 15 | Idempotency | **Yes** | PostgreSQL (idempotency-key storage), the outbox pattern (natural at-least-once with dedup), and RabbitMQ/Kafka (consumer-side dedup patterns) all support the idempotency invariants without any stack component working against them. |
| 16 | Concurrency safety | **Yes** | PostgreSQL's MVCC and row-level locking directly serve Invariant 13/18; the specific aggregate-boundary decision (`docs/adr/002`) remains an application-layer design task this stack does not preempt. |
| 17 | Cloud/on-prem/hybrid deployment | **Yes** | Every component in this stack (PostgreSQL, Keycloak, RabbitMQ/Kafka, MinIO/Garage, Prometheus/Grafana) is self-hostable, avoiding forced cloud-vendor dependency; the containerized/orchestrator-optional deployment model runs identically across all three modes. |
| 18 | Warehouse edge operation | **Yes** | The Go-based Edge Agent is purpose-built for exactly this — local MQTT/OPC-UA/print handling with store-and-forward buffering, independent of core-WMS connectivity. |

**All 18 principles are preserved by this proposed stack.** No component requires compromising an approved architectural decision to use.

---

## What This Stack Deliberately Does Not Decide

- The specific self-hosted S3-compatible implementation (MinIO vs. Garage vs. SeaweedFS) — pending POC.
- The JasperReports-vs-BIRT choice — pending a licensing-terms verification.
- Whether the .NET alternative to Java+Spring Boot is preferred — pending actual team-composition input this evaluation did not have access to.
- Any field-level schema, API contract, or configuration — explicitly out of scope for this phase.
- B1–B10 — untouched, as required.
