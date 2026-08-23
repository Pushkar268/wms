# Non-Functional Requirements

Source: `docs/architecture/security-architecture.md`, `docs/architecture/multi-tenancy.md`, `docs/data/data-architecture.md`, `docs/architecture/integration-contracts.md`, `docs/architecture/event-architecture.md`, `docs/domain/domain-invariants.md`, `docs/architecture/system-architecture.md`. Consolidates the non-functional requirements already established across these documents into one reference for technology evaluation. No numeric targets are invented; no technology is selected.

---

## Security

| Requirement | Source | Status |
|---|---|---|
| Authentication (API, service-to-service, SSO, OAuth/OIDC, SAML where required) | `security-architecture.md` §2 | Principle settled; provider/protocol implementation is a pending technology decision |
| Authorization: RBAC baseline, ABAC-style scoping for tenant/customer/warehouse | `security-architecture.md` §2–§3 | Principle settled (assumption, marked as such); policy engine vs. RBAC-with-parameters implementation choice open |
| Service authentication (integration/system accounts) | `security-architecture.md` §5, §10 | Principle settled: narrowly-scoped, per-integration/tenant credentials, never shared across tenants |
| Secret management | `security-architecture.md` §6 | Requirement settled (never in source control); technology not chosen |
| Encryption (in transit, at rest) | `security-architecture.md` §7 | Requirement settled; field-level encryption deferred pending data classification |
| Audit (security-relevant events) | `security-architecture.md` §8; `domain-invariants.md` Invariant 24 | Fully specified at the principle level |

## Multi-Tenancy

| Layer | Requirement | Source |
|---|---|---|
| Platform → 3PL Organization → Customer → Warehouse → Zone → Location | Hierarchy consistently enforced; Warehouse-level customer scope pending B5 | `multi-tenancy.md` §2, §6 |
| Inventory ownership | `customer_id` mandatory on every Inventory-instance entity (A5) | `domain-decisions.md` A5; `core-entities.md` §4 |
| `tenant_id` propagation | Mandatory on every persisted record and every event envelope | `multi-tenancy.md` §3; `event-catalogue.md` envelope fields |
| `customer_id` propagation | Mandatory wherever the underlying fact carries customer scope; explicitly noted per event in `event-catalogue.md` | Same |
| Background jobs | Must carry and enforce tenant scope; no unscoped "all data" iteration except explicitly platform-level jobs | `multi-tenancy.md` §3 |
| Events | Must carry tenant/customer context; consumers must not process outside declared scope without explicit cross-tenant authorization | `multi-tenancy.md` §3 |
| Reports | Scoped to requesting tenant/customer; scheduled reports bound to owner at creation | `multi-tenancy.md` §3; `document-catalogue.md` |
| Files | Tenant/customer-scoped access control for documents/labels/uploads | `multi-tenancy.md` §3; `label-catalogue.md` §6 |
| Integrations | Canonical models carry tenant/customer context end-to-end; credentials never span tenants | `multi-tenancy.md` §3; `integration-contracts.md` §3 |

**Not yet resolved:** the concrete database-layer isolation mechanism (row-level security, schema-per-tenant, database-per-tenant, or application-enforced scoping only) — this is the single highest-priority multi-tenancy item for technology selection (see `technology-selection-requirements.md` §3 Database).

## Reliability

| Requirement | Source | Status |
|---|---|---|
| Idempotency | `domain-invariants.md` Invariants 19/20; every command in `command-catalogue.md` | Principle and per-command key basis settled; storage mechanism pending |
| Retries | `integration-contracts.md` §3 | Principle settled (non-idempotent operations never blindly retried); parameters pending |
| Timeout | `integration-contracts.md` §3 | Principle settled (unknown-outcome handling, not silent success/failure assumption) |
| Circuit breaking (conceptual) | `integration-contracts.md` §3 | Principle named; mechanism explicitly not chosen |
| Dead-letter handling | `integration-contracts.md` §3; `event-catalogue.md` Category C | Principle settled |
| Reconciliation | `integration-architecture.md` §9 | Principle settled; frequency/scope per integration open |
| Partial failure | `integration-architecture.md` §8 | Principle settled (granularity is per-message-type, business-configurable); default policy per type open |

## Inventory Integrity

| Requirement | Source | Status |
|---|---|---|
| Atomicity | `domain-invariants.md` Invariant 4, 5 | Fully specified — every command's transaction+balance effect succeeds or fails together |
| Concurrency | `domain-invariants.md` Invariant 13, 18 | Fully specified as a requirement; enforcement boundary (aggregate scope) explicitly deferred per `adr/002` |
| Optimistic/pessimistic strategy | `data-architecture.md` §4 | **Explicitly a future technology decision** — not decided here, per instruction |
| Transaction integrity | `domain-invariants.md` Invariant 5, 6 | Fully specified (immutability, reversal linkage) |
| Auditability | `domain-invariants.md` Invariant 24 | Fully specified |
| Traceability | `domain-invariants.md` Invariant 7, 11, 12; CLAUDE.md §11 | Fully specified (full chain); Serial→LPN direct reference gap noted as a design cost, not a requirement gap |

## Observability

| Requirement | Source | Status |
|---|---|---|
| Logs | CLAUDE.md §21; `system-architecture.md` (infrastructure layer) | Requirement named; structured-logging technology not chosen |
| Metrics | CLAUDE.md §21 | Requirement named; technology not chosen |
| Traces | CLAUDE.md §21 | Requirement named; technology not chosen |
| Correlation ID | `event-architecture.md` §8; every catalogue document | Fully specified conceptually |
| Causation ID | `domain-decisions.md` A14 | Fully specified conceptually |
| Operational dashboards | — | **Gap identified in this review** — no document defines what operational dashboards are required (e.g., integration health, dead-letter queue depth, pick-rate). Not previously tracked anywhere. |
| Alerting | Partially covered for Cold Chain (`cold-chain-architecture.md` §7 excursion alerts) | General platform alerting policy (e.g., failed integration alerting, SLA breach alerting) is **not defined anywhere** — a genuine gap, flagged here for the first time |
| Audit visibility | `security-architecture.md` §8; Auditor role in `product-vision.md` §3 | Requirement named (an Auditor role exists); no document specifies how audit records are surfaced/queried operationally |

**This section surfaces two genuine, previously-untracked gaps** (operational dashboards, general alerting policy) — they do not block technology selection (observability platforms can be evaluated generically) but should be added to the domain-decisions register as Open Questions in a future pass.

## Performance

Per instruction, **no numeric targets are invented**. The following performance *characteristics* require future capacity planning, once real volume/usage data or product-owner targets are available:

- Inventory command throughput under concurrent load (directly tied to the aggregate-boundary decision, `adr/002`).
- Allocation latency under high-SKU-cardinality FEFO/FIFO evaluation (`domain-invariants.md` Invariant 15).
- Event/message volume for high-frequency Cold Chain telemetry ingestion (`integration-contracts.md` §2 "IoT Telemetry").
- Report/document generation latency for large traceability reports (`document-catalogue.md`, Traceability report).
- Label print-queue throughput during peak dispatch windows (`label-catalogue.md` §5).
- Multi-tenant query performance at scale (number of tenants × warehouses × SKUs) — directly relevant to the database-layer isolation mechanism decision.

**None of these have targets defined in any document reviewed.** This is appropriate at the current stage (CLAUDE.md §31 — architecture initialization) but must be addressed before capacity-sensitive technology decisions (database sizing, broker throughput tier, cache sizing) are finalized.

## Deployment

| Consideration | Requirement | Source | Status |
|---|---|---|---|
| Cloud | Must be supportable | CLAUDE.md §27 | Principle settled; provider not chosen |
| On-premise | Must be supportable; not every warehouse has continuous connectivity | CLAUDE.md §27 | Principle settled; concrete on-prem packaging not chosen |
| Hybrid | Must be supportable | CLAUDE.md §27 | Principle settled |
| Warehouse edge | Printers, scanners, IoT, automation, local integrations need edge capability | `system-architecture.md` §4; `automation-architecture.md` §7; `label-architecture.md` §5 | Principle settled across three independent documents, consistently; concrete edge architecture pattern is a named pending technology decision |
| Offline/degraded operation | Core warehouse transactions (receiving, picking) must not halt on integration/connectivity loss | `integration-architecture.md` §11 | Principle settled |
| Edge connectivity | Store-and-forward queuing for disconnected periods | `integration-architecture.md` §11; `automation-architecture.md` §7 | Principle settled; mechanism not chosen |
| Printer connectivity | Edge/Print Agent dispatches locally, independent of core WMS connectivity | `label-architecture.md` §5; `label-catalogue.md` §4 | Principle settled; implementation not chosen |
| IoT connectivity | Gateway/adapter layer likely needs edge placement for latency/resilience | `cold-chain-architecture.md` §5; `integration-contracts.md` §2 "IoT Telemetry" | Principle settled; platform not chosen |
| Automation connectivity | Automation Interface/Adapter may need edge placement for low-latency physical control | `automation-architecture.md` §7 | Principle settled; runtime model not chosen |

---

## Summary

Every non-functional area reviewed has its **principles fully and consistently specified** across the existing documentation. The remaining gaps are exclusively of two kinds: (1) **technology-selection inputs** (encryption provider, secret management, identity provider, database concurrency mechanism, observability platform, edge runtime) — correctly deferred, tracked in `docs/adr/architecture-decisions-pending.md`; and (2) **two newly-identified documentation gaps** (operational dashboards, general alerting policy) that should be added to the decision register but do not block proceeding to technology evaluation.
