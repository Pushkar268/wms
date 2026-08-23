# System Architecture

Source: CLAUDE.md §2, §3, §27, §28, §32

## 1. Architectural Style

The system is a **modular, clean-architecture** application organized around the bounded contexts defined in `docs/domain/bounded-contexts.md`. Per CLAUDE.md §3, microservices are not introduced by default — the system starts as a well-structured modular architecture (a "modular monolith" pattern, in common industry terminology, though CLAUDE.md does not use that term explicitly).

Layering, per CLAUDE.md §3:

```
┌─────────────────────────────────────────────┐
│              Presentation                     │  APIs, portal UI, admin UI
├─────────────────────────────────────────────┤
│              Application                      │  use cases, orchestration, DTOs
├─────────────────────────────────────────────┤
│                 Domain                         │  entities, aggregates, domain events,
│                                                 │  business rules (per bounded context)
├─────────────────────────────────────────────┤
│              Infrastructure                   │  persistence, adapters, messaging,
│                                                 │  external integrations
└─────────────────────────────────────────────┘
```

Dependency direction: Presentation → Application → Domain ← Infrastructure (dependency inversion — infrastructure depends on domain-defined interfaces, not the reverse). This is a direct application of CLAUDE.md §3's "dependency inversion" and §2's requirement that external technology changes must not require changes to core warehouse transaction logic.

## 2. High-Level Component View

```
                         ┌───────────────────────┐
                         │   Customer Portal /     │
                         │   Operational UI        │  (presentation)
                         └───────────┬─────────────┘
                                     │
                         ┌───────────▼─────────────┐
                         │        API Layer          │  (presentation)
                         │  REST/other, versioned     │
                         └───────────┬─────────────┘
                                     │
       ┌─────────────────────────────┼─────────────────────────────┐
       │                             │                             │
┌──────▼───────┐          ┌──────────▼─────────┐        ┌──────────▼─────────┐
│  WMS Core      │          │  Supporting          │        │  Generic             │
│  Bounded        │◀───────▶│  Bounded Contexts     │◀──────▶│  Bounded Contexts     │
│  Contexts       │  events  │  (Yard, Master Data,  │ events │  (Integration,        │
│  (Inbound,      │          │   Automation)         │        │   Reporting,          │
│   Inventory,     │          └──────────────────────┘        │   Documents, Labels)  │
│   Outbound,      │                                           └──────────┬──────────┘
│   Cold Chain,    │                                                      │
│   3PL/Billing)   │                                                      │
└──────┬───────────┘                                                      │
       │                                                                  │
┌──────▼──────────────────────────────────────────────────────────────────▼──────┐
│                          Infrastructure Layer                                     │
│  Persistence · Messaging/Events · Integration Adapters · Print/Label Adapters ·    │
│  IoT/Automation Adapters · Observability                                          │
└─────────────────────────────────────────────────────────────────────────────────┘
                                     │
                    ┌────────────────┼────────────────┐
                    ▼                ▼                ▼
             External ERPs    IoT/Sensors/AGV    Printers/Email/Storage
             (via adapters)   (via adapters)      (via adapters)
```

## 3. Core Architectural Principle (CLAUDE.md §2)

The WMS core must remain independent from external systems. ERP, EDI, SFTP, IoT, sensors, AGV, AMR, conveyor, sorter, PLC, WCS, RFID, printers, reporting engines, label engines, email providers, and customer-specific integrations must all be implemented through APIs, events, adapters, or providers — never embedded in core domain logic. Changing an external technology must not require changes to core warehouse transaction logic.

This is enforced architecturally by:
- Domain layer defines interfaces (ports) for anything it needs from the outside world (e.g., `NotificationPort`, `ERPOrderSource`, `LabelPrintPort`).
- Infrastructure layer provides adapters implementing those ports for specific vendors/protocols.
- Domain and application layers never import vendor SDKs, protocol libraries (SOAP/EDI parsers), or device drivers directly.

## 4. Deployment Topology (conceptual, technology-agnostic)

CLAUDE.md §27 requires the architecture to support cloud, private cloud, on-premise, and hybrid deployment, and explicitly states warehouses may not have continuous internet connectivity. This implies:

- The core WMS application must be deployable as a single unit (or small number of units) without mandatory dependence on always-on external cloud services for core transactions.
- Edge capabilities (printers, scanners, IoT, automation, local integrations) must tolerate intermittent connectivity — see `docs/architecture/automation-architecture.md` §Edge Architecture and `docs/architecture/integration-architecture.md`.
- No specific deployment technology (containers, orchestration platform, cloud provider) is chosen at this stage — see `docs/architecture/architecture-decisions-pending.md`.

## 5. Service Extraction Criteria (CLAUDE.md §3)

Modules may later be extracted into independently deployable services only when justified by one or more of:
- independent scaling needs
- deployment independence requirements
- fault isolation requirements
- integration boundary needs (e.g., isolating a flaky external integration)
- workload characteristics (e.g., a CPU-bound label rendering service)
- organizational ownership (separate teams)

No such extraction is decided at this stage. Candidate future extraction points, based on the context map, are Integration adapters, Reporting/Document generation, and Label/print services — because they are generic-domain, I/O-heavy, and naturally isolable — but this is a **forward-looking observation, not a decision**.

## 6. Anti-Goals (CLAUDE.md §28)

Explicitly avoid: unnecessary microservices, unnecessary abstractions, unnecessary frameworks, unnecessary event buses, unnecessary distributed transactions. The simplest architecture that satisfies the requirements is preferred, without compromising tenant isolation, inventory integrity, auditability, security, integration boundaries, or extensibility (CLAUDE.md §28).

## 7. Unresolved Decisions

- Specific technology stack for each layer — see `docs/architecture/architecture-decisions-pending.md`.
- Whether the initial deployment is a single deployable unit ("modular monolith") or split into a small number of units (e.g., core WMS + integration gateway) from day one. CLAUDE.md's default guidance (§3) favors a single modular unit unless a concrete reason exists; no concrete reason has been documented yet.
- Exact edge/offline architecture for warehouses without continuous connectivity (local caching, local queueing, sync strategy).
