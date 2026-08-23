# Technology Selection Review

Final synthesis of the Technology Evaluation phase. Consolidates `docs/architecture/technology-evaluation-methodology.md`, `docs/architecture/technology-options.md`, `docs/architecture/technology-comparison.md`, `docs/architecture/technology-recommendations.md`, `docs/architecture/proposed-technology-stack.md`, `docs/architecture/technology-tco.md`, `docs/architecture/technology-risk-register.md`, and ADRs 008–013. **Every recommendation in this document remains PROPOSED — none is approved by this review.**

---

### Recommended Stack

| # | Category | Recommended Technology | ADR |
|---|---|---|---|
| 1 | Frontend | React + TypeScript | — (low-risk, no ADR needed) |
| 2 | Backend/Runtime | Java 21/25 LTS + Spring Boot (OpenJDK distribution) | `008` |
| 3 | Database | PostgreSQL | `009` |
| 4 | Cache | None initially; Valkey if activated | — |
| 5–6 | Message Broker / Event Platform | In-process+outbox → RabbitMQ → Kafka (sequenced) | `010` |
| 7 | Object/File Storage | S3-API-contract; implementation via POC | — |
| 8 | Search | None (deferred) | — |
| 9 | Identity | Keycloak | `011` |
| 10 | Reporting Engine | Lightweight library + JasperReports (Community, pending verification) | — |
| 11 | Label Engine | ZPL-native + open-source GS1 library | — |
| 12 | IoT | MQTT + OPC-UA | — |
| 13 | Integration Framework | Apache Camel (contingent on #2) | — |
| 14 | API Gateway | None (deferred) | — |
| 15 | Observability | OpenTelemetry + Prometheus + Grafana | `012` |
| 16 | Deployment Model | Containerized, orchestrator-optional | `013` |
| 17 | Edge Architecture | Custom Go agent, containerized | `013` |

### Alternatives

.NET 8/10 LTS is a fully legitimate, near-tied alternative to Java+Spring Boot (category 2) — not selected only for ecosystem-depth reasons, and worth revisiting with actual team-composition data. RabbitMQ-first or Kafka-first sequencing is an alternative to the proposed three-stage escalation if a concrete volume/latency target emerges early. Garage/SeaweedFS are direct alternatives to MinIO pending the recommended POC. BIRT is a direct alternative to JasperReports pending licensing verification. Auth0/Entra ID/Okta remain legitimate for confirmed cloud-only deployments. Full detail per category: `docs/architecture/technology-recommendations.md`.

### Major Trade-offs

- **Self-hosted-first, low-licensing-risk stack** in exchange for **in-house operational expertise requirements** across PostgreSQL, Keycloak, RabbitMQ/Kafka, and Prometheus/Grafana (`docs/architecture/technology-tco.md` §4, Risk R9).
- **Sequenced messaging (outbox → RabbitMQ → Kafka)** trades immediate full event-streaming capability for avoiding premature operational complexity (CLAUDE.md §28) — the trade-off is a deliberate, re-evaluable choice, not a permanent ceiling.
- **Custom-built Edge Agent** trades a small ongoing engineering commitment for a footprint precisely matched to the actual edge requirement, rather than adopting a heavier off-the-shelf edge platform.
- **JVM-based backend** trades a larger memory footprint per instance for the deepest available legacy-integration ecosystem — a direct trade against CLAUDE.md §7's explicit legacy-ERP requirement.

### Technology Decisions That Are Safe to Approve

These carry no significant licensing, lock-in, or architectural-fit concern identified in this evaluation, and are low-cost to reverse if needed:

- **Frontend: React** — no dependency on any other category, trivially replaceable, zero licensing risk.
- **Database: PostgreSQL** — highest-scoring candidate in the entire evaluation (5.00/5.00), zero licensing risk, directly resolves the multi-tenant isolation-mechanism question via RLS.
- **Observability: OpenTelemetry (instrumentation layer specifically)** — CNCF-Graduated, vendor-neutral by design, safe regardless of which backend (Prometheus/Grafana or a managed alternative) is ultimately paired with it.
- **Cache/Search/API Gateway: remain deferred** — "safe to approve" in the sense that *not deciding yet* is itself the correct, low-risk decision, consistent with the existing pending-decision recommendations.

### Technology Decisions That Need Product/Architecture Approval

- **Backend/Runtime (Java vs. .NET)** — a near-tied, high-impact, hard-to-reverse decision that should not be finalized without actual team-composition/hiring input this evaluation lacked (`docs/adr/008`).
- **Identity (Keycloak vs. a managed alternative)** — depends on the organization's actual appetite for self-hosting a security-critical component vs. accepting a cloud-only identity story for some deployments (`docs/adr/011`).
- **Messaging sequencing timing** — when exactly to move from outbox to RabbitMQ to Kafka is a judgment call requiring product/architecture visibility into actual integration and Cold Chain telemetry volume projections (`docs/adr/010`).
- **Deployment model split** (supporting two topologies) — an explicit operational-cost trade-off the product/architecture owner should confirm is worth the doubled documentation/testing surface (`docs/adr/013`).

### Technology Decisions Still Requiring Proof of Concept

1. **Object storage implementation** — MinIO vs. Garage vs. SeaweedFS, given MinIO's source-verified 2025 feature-restriction precedent (`docs/architecture/technology-risk-register.md` R2).
2. **GS1/SSCC label-encoding correctness** — the open-source ZPL/GS1 library approach must be validated against official GS1 conformance test data before production use (R6) — this is the single highest-priority POC given the operational consequence of failure (mis-scanned shipments).
3. **JasperReports Community licensing terms** — must be verified before commitment; BIRT is the fallback if verification is unfavorable (R13).
4. **Inventory aggregate/consistency boundary** — not strictly a "technology" POC, but a design exercise that should be completed (or at least substantially scoped) before PostgreSQL schema design begins, since it directly determines how PostgreSQL's concurrency features are applied (`docs/adr/002`, R5).

### Business Decisions That Could Affect the Stack

Per category, restated from `docs/architecture/technology-recommendations.md`:

| Business Decision | Affects Technology Choice? | Affects Schema/Config Built On It? |
|---|:---:|:---:|
| B1 (mixed-SKU LPN/HU) | No | Yes — PostgreSQL schema/JSONB shape |
| B2 (mixed-lot LPN/HU) | No | Yes — same as B1 |
| B3 (Lot vs. Batch) | No | Yes — schema shape |
| B4 (Reservation vs. Allocation) | No | Yes — command/state design |
| B5 (shared warehouse) | No | Yes — Warehouse schema |
| B6 (Location segregation) | No | No — mechanism already schema-ready, only the default value is pending |
| B7 (Repair workflow) | No | No — default requires no new schema |
| B8 (RTV destination-Party) | No | Yes — Shipment schema |
| B9 (billing event authority) | No (broker/DB choice) | Yes — event-routing configuration, Billing schema |
| B10 (Cold Chain retention) | No | No — affects retention/archival policy only |

**No technology recommendation in this review changes based on B1–B10's eventual answers.** This is a deliberate, verified property of the stack (`docs/architecture/proposed-technology-stack.md` §What This Stack Deliberately Does Not Decide) — the technology layer is designed to be neutral to these pending business decisions, which was itself one of this evaluation's implicit success criteria.

### Top 10 Technology Risks

Ranked by combined probability/impact per `docs/architecture/technology-risk-register.md`:

1. **R5** — Inventory aggregate/consistency boundary undecided when implementation begins (High impact).
2. **R7** — Billing double-derivation if B9 resolves late without technical enforcement (High impact).
3. **R6** — GS1/SSCC encoding correctness defect (High impact, requires the POC above).
4. **R15** — Multi-tenant RLS policy design error (High impact, security-critical).
5. **R9** — Insufficient in-house operational expertise for the self-hosted-first stack (High impact).
6. **R3** — Backend language decision made without team-composition data (Medium impact).
7. **R2** — MinIO further restricting its open-source edition (Medium impact, mitigated by S3-API-contract design).
8. **R11** — Unknown target ERP/EDI systems poorly served by Apache Camel (Medium impact).
9. **R8** — Inventory Transaction ledger unbounded growth without partitioning (Medium impact, long horizon).
10. **R10** — Edge Agent update-reliability across many distributed sites (Medium impact).

### Recommended Proofs of Concept

In priority order:

1. GS1/SSCC label-encoding conformance testing (highest operational-consequence risk).
2. Object storage implementation selection (MinIO vs. Garage vs. SeaweedFS).
3. Inventory command-level concurrency design exercise, informing the aggregate-boundary ADR (`docs/adr/002`) resolution.
4. JasperReports Community licensing-terms verification (or BIRT substitution).
5. A minimal end-to-end trace: React → Spring Boot → PostgreSQL → OpenTelemetry → Prometheus/Grafana, to validate `correlation_id`/`causation_id` propagation actually works across the proposed stack before broader implementation begins.

### Implementation Readiness

**Technology selection is ready for approval review** (product/architecture owner sign-off on ADRs 008–013 and the category-level recommendations in `docs/architecture/technology-recommendations.md`). **Implementation is not ready to begin.** Per `docs/architecture/architecture-readiness-checklist.md`, database/schema design, application skeleton creation, UI development, integration implementation, and infrastructure implementation all remain blocked — now by the technology-approval step itself (this document), the recommended POCs above, and the still-pending schema-blocking business decisions (B1, B2, B4, B5, B8, per `docs/domain/domain-readiness.md`), not by any gap in this evaluation's own completeness.

**The sequence from here:**

```
This Review (PROPOSED stack)
        ↓
Product/Architecture Owner Approval of ADRs 008–013
        ↓
Recommended POCs (label encoding, object storage, concurrency design, reporting licensing, tracing)
        ↓
ADRs 008–013 status changed from PROPOSED to Approved (or superseded, per POC/approval outcomes)
        ↓
ONLY THEN → Database/schema design, API contract design, application skeleton, implementation
```

No step in this sequence has been skipped or assumed complete by this review.
