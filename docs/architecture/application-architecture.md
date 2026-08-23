# Application Architecture

Source: CLAUDE.md §3, §6, §18, §22, §23

## 1. Purpose

This document describes how the application layer within each bounded context is structured — the layer that orchestrates domain logic, exposes use cases, and mediates between presentation/infrastructure and the domain model.

## 2. Layered Responsibilities (per bounded context)

| Layer | Responsibility | Must not do |
|---|---|---|
| Presentation | Accept requests (API/UI), map to application DTOs, return responses | Contain business rules; access domain/infrastructure directly |
| Application | Orchestrate use cases, transaction boundaries, authorization checks, DTO mapping, call other contexts' command/application APIs for authoritative mutations (e.g., Inventory's), publish domain/application events **after** the relevant state change has committed | Contain core business rules (those belong in domain); know about specific external vendors; publish an event as a substitute for, or a precursor to, an authoritative mutation it does not itself own |
| Domain | Entities, aggregates, value objects, domain events, invariants, business rules | Depend on infrastructure, frameworks, or presentation concerns |
| Infrastructure | Persistence implementations, adapter implementations, messaging, external calls | Contain business rules; be depended upon by domain |

This mirrors CLAUDE.md §3's requirement for "strong separation of domain, application, infrastructure, and presentation concerns."

## 3. Use Case / Command Pattern

Each significant business operation (e.g., "Receive ASN Line," "Release Wave," "Adjust Inventory") is modeled as an explicit application-layer use case/command handler. This provides:

- A single, testable entry point per business operation (supports CLAUDE.md §20 testing requirements).
- A natural place to enforce tenant/authorization checks before touching domain logic (CLAUDE.md §5, §16).
- A natural place to enforce idempotency for retried/duplicated commands (CLAUDE.md §10).
- A natural place to emit audit records (CLAUDE.md §17) and domain/application events (CLAUDE.md §9).

**Assumption:** The command/use-case pattern (as opposed to, e.g., a purely CRUD/service-layer style) is recommended based on CLAUDE.md's emphasis on DDD, auditability, and idempotency, but the exact pattern name/style is not mandated by CLAUDE.md and is not a final decision.

**Correction — Inventory-mutating commands are cross-context, not just intra-context:** Per `docs/domain/bounded-contexts.md` §5, when a use case in Inbound, Outbound, Yard, Cold Chain, or Automation needs to affect inventory state, its command handler does not publish a domain event for Inventory to eventually consume — it calls Inventory's own command/application API synchronously (e.g., `Inventory.RecordReceipt`, `Inventory.AllocateForOrderLine`, `Inventory.ApplyQuarantine`) as part of its own use-case execution, and only proceeds to publish its own workflow-completion event (see `docs/architecture/event-architecture.md` §4) after that call succeeds. Inventory's own use-case handlers are the only ones permitted to write to Inventory's persistence (Inventory Balance, Inventory Transaction, Lot/Batch/Serial instances, LPN/HU, Pallet, Allocation/Reservation, Hold/Quarantine). In the current modular-monolith default (§1, and `docs/architecture/system-architecture.md` §5), this cross-context command call is an in-process, dependency-inverted interface call — not a network request — preserving the option to extract Inventory as an independent service later without changing this calling contract's shape.

## 4. Configuration-Driven Behavior (CLAUDE.md §6)

Customer-specific or warehouse-specific variation in behavior must be resolved through configuration inputs to use cases, not through conditional branches keyed on customer identity. Concretely:

- Use cases accept a resolved **configuration context** (rules, workflow definition, rate card, template) as input, resolved by a configuration-resolution service based on tenant/customer/warehouse/product context.
- Variation points are implemented as strategy/plugin interfaces (e.g., `AllocationStrategy`, `BillingRuleEngine`, `DocumentTemplateResolver`) with configuration selecting the concrete strategy — never `if customer == "X"` in application or domain code.

## 5. Idempotency Handling (CLAUDE.md §10)

Application-layer command handlers for operations that may be retried or duplicated (externally triggered commands, integration-originated commands, background job re-execution) must:

- Accept or derive an idempotency key (e.g., correlation ID + operation type, or a supplied client request ID).
- Check for prior execution before applying effects.
- Return the prior result on duplicate detection rather than reapplying effects.

This applies especially to integration-originated commands (duplicate ASN, duplicate receiving message, duplicate shipment message, duplicate webhook, duplicate ERP/automation response — CLAUDE.md §10, verbatim examples).

**Unresolved decision:** Idempotency key storage mechanism and retention period — deferred to `docs/data/data-architecture.md` and technology decisions.

## 6. Error Handling at the Application Layer (CLAUDE.md §22)

- Errors are never silently swallowed.
- Errors are classified (e.g., validation error, business rule violation, external dependency failure, transient vs. permanent) so callers and retry logic can react appropriately.
- Business rule violations are distinct from technical failures and are surfaced as explicit, typed outcomes to the presentation layer — not as generic exceptions with lost context.

## 7. Background Job Orchestration (CLAUDE.md §23)

Background processing (report generation, scheduled reports, email delivery, ERP synchronization, EDI processing, IoT processing, billing, document generation — CLAUDE.md §23, verbatim) is treated as application-layer orchestration invoking domain/infrastructure services, and must be designed for:

- retry
- idempotency (see §5 above)
- monitoring
- cancellation where appropriate
- dead-letter handling
- failure recovery

No specific job scheduling/queueing technology is chosen at this stage — see `docs/architecture/architecture-decisions-pending.md`.

## 8. API Contract Boundary (CLAUDE.md §18)

The application layer is responsible for translating between internal domain models and external API request/response DTOs. Internal database entities and domain aggregates are never exposed directly as public API contracts (CLAUDE.md §18). See `docs/api/api-principles.md` for full detail.

## 9. Unresolved Decisions

- Specific application framework/language — see `docs/architecture/architecture-decisions-pending.md`.
- Whether CQRS (separate read/write models) is adopted, particularly for Inventory Balance (a derived/materialized view per `docs/domain/domain-model.md`) versus the Inventory Transaction ledger. CLAUDE.md does not mandate CQRS; this is a candidate pattern worth evaluating given the "balance is derived from transactions" invariant, not a decision.
- Idempotency key storage and TTL strategy.
- Background job/workflow orchestration approach (simple scheduler vs. workflow engine) — not decided; evaluate against CLAUDE.md §28's anti-overengineering guidance.
