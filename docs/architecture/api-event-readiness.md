# API / Event Readiness Assessment

Source: `docs/api/api-principles.md`, `docs/api/command-catalogue.md`, `docs/architecture/event-architecture.md`, `docs/architecture/event-catalogue.md`, `docs/architecture/integration-contracts.md`. Verifies the conceptual API/event layer's readiness for technology selection and, later, contract design. No contract is implemented here.

## Verification Checklist

| Item | Status | Evidence | Gap (if any) |
|---|---|---|---|
| **Command ownership** | Ready | Every command in `command-catalogue.md` states its owning context explicitly; cross-context calls (e.g., Outbound → Inventory) are marked with **calls** annotations | None |
| **Command naming** | Ready, with one open reconciliation | Consistent verb-noun pattern (`RecordReceipt`, `AllocateInventory`, `ApplyQuarantine`) throughout | `domain-model.md` historically used `AllocateForOrderLine`; `command-catalogue.md` uses `AllocateInventory` — the catalogue's naming is authoritative going forward per this review, but the two names have not been reconciled by editing `domain-model.md` (a minor cross-document naming drift, not a semantic contradiction) |
| **Synchronous authoritative commands** | Ready | Every Inventory-affecting command is explicitly synchronous, command-then-event, per `bounded-contexts.md` §5 and restated in every command's definition | None |
| **Post-commit events** | Ready | Category A of `event-catalogue.md` fully enumerates Inventory's own post-commit events with triggering command mapping | None |
| **Workflow events** | Ready | Category B fully enumerates workflow-completion events per owning context | None |
| **Event authority** | Ready (principle) / Pending (Billing specifics) | A13 states the general rule; applied explicitly per event in Categories A/B's "Authoritative for" column | B9's per-fact mapping remains open (tracked, not a readiness gap) |
| **Billing event authority** | Partially ready | `event-catalogue.md` §H provides the mapping table structure with several cells explicitly marked "Pending B9" | Cannot be completed without B9; the *structure* to hold the answer is ready |
| **`causation_id`** | Conceptually ready | A14; every event's envelope fields section requires it | Not implemented — awaiting event-platform technology selection |
| **`correlation_id`** | Conceptually ready | Required since the original `event-architecture.md`; restated in every catalogue entry | Same as above |
| **Idempotency** | Ready (principle) / Deferred (mechanism) | Every command in `command-catalogue.md` states its idempotency-key basis; `domain-invariants.md` Invariants 19/20 state the rule | Key storage/TTL mechanism is a named pending technology decision (`architecture-decisions-pending.md`) |
| **Retries** | Ready (principle) | `integration-contracts.md` §3 states the cross-cutting requirement per integration category | Retry/backoff parameters are technology/operational decisions, correctly deferred |
| **Deduplication** | Ready (principle) | Same idempotency mechanism covers this; `integration-contracts.md` §3 "Duplicate detection" row | Same deferral as Retries |
| **Ordering** | Ready (principle) / Open (guarantee level) | `event-architecture.md` §7 states per-aggregate ordering should be preserved where business logic depends on it; explicitly flags cross-aggregate ordering as not assumed | Exact ordering guarantee depends on the eventing technology chosen — correctly listed as a technology-selection input, not a design gap |
| **Versioning** | Ready (principle) / Open (mechanism) | `api-principles.md` §3 states the versioning requirement (breaking vs. additive, deprecation window) | URL/header/content-negotiation mechanism is a named pending technology decision |
| **Contract ownership** | Ready | Every command and event has exactly one owning context; DTO-vs-domain-aggregate separation is stated in `api-principles.md` §1, §6 | None |
| **External integration boundaries** | Ready | `integration-contracts.md` covers all 15 named external-system categories with the canonical pattern applied per category | None |
| **Canonical integration model** | Ready (principle) | `integration-architecture.md` §3 defines the model's role; `integration-contracts.md` applies it per category | Concrete canonical schemas (field-level) are not yet defined — correctly deferred to post-technology-selection contract design |
| **Dead-letter handling** | Ready (principle) | `integration-contracts.md` §3 "Dead-letter" row; `event-catalogue.md` Category C includes `IntegrationMessageDeadLettered` | Mechanism/technology deferred |
| **Reconciliation** | Ready (principle) / Open (frequency) | `integration-architecture.md` §9; `integration-contracts.md` §3 "Reconciliation" row | Frequency/scope per integration explicitly listed as unresolved — appropriately business/operational, not architectural |

## Missing Contracts Identified (Not Implemented)

The following are genuine gaps — named here per instruction, not filled:

1. **Field-level canonical model schemas** for each integration category (Canonical PurchaseOrder, Canonical ASN, etc.) — only the *existence and role* of the canonical model is defined; exact field lists are not.
2. **Request/response DTO shapes** for the public/partner API surface — `api-principles.md` states the *rule* (DTOs required, never raw domain objects) but no DTO is defined for any specific command/query.
3. **Structured error response schema** — flagged as an open item in `api-principles.md` §9 previously; still open.
4. **Event schema versioning/evolution policy** (additive-only vs. deprecation windows) — flagged open in `event-architecture.md` §10.
5. **`RecordBillableEvent`'s rule-matching contract** — depends entirely on B9; cannot be specified until the billable-event catalogue exists.
6. **Non-command supplementary API surface** — e.g., a carrier tracking-webhook-driven Shipment status update (noted in `integration-contracts.md` §2 "Webhooks") has no corresponding entry in `command-catalogue.md`, since it's informational rather than a core workflow transition. This should be added to the command catalogue in a follow-up pass for completeness, though it does not block technology selection.

## Readiness Verdict

The API/event layer is **ready for technology selection** (the principles and conceptual contracts are sufficient to evaluate backend frameworks, API gateways, message brokers, and event platforms against). It is **not ready for contract implementation** — field-level DTO and canonical-model schemas do not exist yet, correctly, since CLAUDE.md §26 and this review's own scope prohibit inventing them before technology and (for the Billing-related contracts) B9 are resolved.
