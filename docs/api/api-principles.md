# API Principles

Source: CLAUDE.md §5, §7, §10, §18

> **Consistency update:** §2's "Internal cross-context API" row previously described cross-context synchronous calls as "used sparingly, events preferred." That is corrected below: per `docs/domain/bounded-contexts.md` §5, synchronous command/application-API calls are the *required* mechanism for any cross-context call that authoritatively mutates another context's state (most importantly Inventory); events remain the right tool only for post-commit notification.

## 1. Core Standards (CLAUDE.md §18, verbatim)

APIs must be:

- versioned
- documented
- consistent
- secure
- idempotent where appropriate
- backward compatible where possible

Internal database entities must never be exposed directly as public API contracts (CLAUDE.md §18). Explicit request/response DTOs (or equivalent contracts) are required at every API boundary. External API contracts are treated as products and evolved carefully (CLAUDE.md §18) — not casually broken to suit internal refactors.

## 2. API Boundary Placement

APIs exist at multiple boundaries, each with the same standards applied:

| Boundary | Direction | Consumers |
|---|---|---|
| Public/Partner API | WMS → external | Customer ERPs, EDI trading partners, customer portal frontend, third-party integrators |
| Integration Adapter API | External → WMS | ERP adapters, IoT gateways, automation adapters translating into Canonical Integration Model (see `integration-architecture.md`) |
| Internal cross-context command/application API | WMS → WMS | Bounded contexts calling another context's command/application API synchronously to request an authoritative state change — **required**, not optional, whenever the target context (most importantly Inventory) is the sole authority for the state being changed (CLAUDE.md §11; see `docs/domain/bounded-contexts.md` §5). Also used for query/read use cases. Events (see `event-architecture.md`) are for *notifying* other contexts after such a change has committed — they are a complement to this API type, not a substitute for it. |
| Presentation/UI API | WMS → operational UI, portal | Warehouse staff applications, customer portal |

All are governed by the same principles in this document; only authentication/authorization specifics differ (see `docs/architecture/security-architecture.md`).

## 3. Versioning (CLAUDE.md §18)

- Every public-facing API is explicitly versioned (mechanism not yet chosen — see `architecture-decisions-pending.md`).
- Breaking changes require a new version; existing consumers on a prior version continue to function during a defined deprecation window (window length not yet defined — requires product/partner input).
- Non-breaking, additive changes do not require a version bump.

## 4. Tenant Context in APIs (CLAUDE.md §5)

Every API request must resolve to an explicit tenant/customer context before any business logic executes, and that context must be validated (not merely trusted from a client-supplied field) against the authenticated principal's actual authorization. This is the API-layer half of the multi-tenancy enforcement described in `docs/architecture/multi-tenancy.md` §3.

## 5. Idempotency (CLAUDE.md §10, §18)

APIs that create or mutate state and may be retried by a client or integration (network timeout, retry logic, duplicate webhook delivery) must be idempotent where appropriate — accepting a client-supplied idempotency key or deriving one, and returning the original result for a detected duplicate rather than reapplying the operation. This mirrors the idempotency requirement described in `docs/architecture/application-architecture.md` §5 and `docs/architecture/integration-architecture.md` §7, applied specifically at the API contract level (e.g., how the idempotency key is passed and how duplicates are surfaced to the caller).

## 6. Error Contracts

Consistent with CLAUDE.md §22 ("never silently swallow errors," errors must be "logged, classified, observable, actionable"), API error responses must:

- Distinguish business rule violations from technical/infrastructure failures.
- Provide enough detail for the caller to act (retry, correct input, escalate) without leaking internal implementation details (stack traces, internal identifiers) to external consumers.
- Include a correlation ID enabling cross-system tracing (CLAUDE.md §21).

**Assumption:** A consistent, structured error response shape (e.g., a standard error envelope) applies across all APIs. Not stated explicitly in CLAUDE.md but implied by "consistent" (§18) and the observability requirements (§21).

## 7. Protocol Support (cross-reference `integration-architecture.md` §4)

CLAUDE.md §4 (Integration context) names REST, SOAP, GraphQL (where justified), EDI, SFTP, CSV/XML/JSON, webhooks, and message queues as supported integration modes. For the WMS's own public/partner-facing API surface, no specific protocol is mandated at this stage — see `architecture-decisions-pending.md`.

## 8. Canonical vs. API Contract Distinction

The Canonical Integration Model (`integration-architecture.md` §3) is the internal representation used once an external message reaches the WMS's Application Layer. Public API request/response DTOs are a related but distinct concept: a DTO is the contract shape exposed to a specific API consumer, which may map to/from the canonical model or directly to/from application-layer commands, depending on the API. Both share the same rule: neither is the raw domain aggregate (CLAUDE.md §18).

## 9. Unresolved Decisions

- Primary API protocol/style for the public and internal API surface (REST as the default, GraphQL only where justified per CLAUDE.md §4 — but no final decision made).
- API versioning mechanism (URL path, header, or content negotiation) and deprecation policy/window length.
- Idempotency key transport mechanism (header convention) and server-side retention period.
- Structured error response schema.
- API gateway technology and whether one is introduced at all at this stage, per CLAUDE.md §28's anti-overengineering guidance — see `architecture-decisions-pending.md`.
- Rate limiting / throttling policy per tenant.
- Whether Inventory's internal command/application API (`RecordReceipt`, `AllocateForOrderLine`, etc. — see `docs/domain/bounded-contexts.md` §5) is expressed using the same DTO/contract conventions as this document's public API principles, or a lighter-weight internal convention appropriate for an in-process, dependency-inverted call in the current modular-monolith architecture — not yet decided.
