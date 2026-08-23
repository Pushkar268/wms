# Event Architecture

Source: CLAUDE.md §9, §10, §21, §23

## 1. Principle

Domain events and integration events are used "where they provide clear value" (CLAUDE.md §9) — not universally and not as an architectural default for every state change. This is consistent with CLAUDE.md §28's anti-overengineering guidance against unnecessary event buses.

**Critical correction:** Events communicate facts that have already happened — they are never the mechanism by which Inventory (or any other context's authoritative state) is *supposed to eventually get updated*. Per `docs/domain/bounded-contexts.md` §5, any operation that must authoritatively mutate inventory state is invoked as a synchronous command/application-API call to Inventory; Inventory validates, applies the transaction, and commits atomically, and only *after* that commit does it publish an event. The correct shape is:

```
Command → Inventory validation → transaction → commit → event
```

not:

```
Context → event → Inventory eventually mutates state    (INCORRECT — do not use this pattern)
```

This applies specifically to Inventory because CLAUDE.md §11 requires inventory mutations to be atomic, auditable, traceable, and concurrency-safe — properties that an eventually-consistent, event-driven update path cannot guarantee. It does not prohibit events elsewhere; events remain the right tool for notifying downstream, non-authoritative consumers (Billing, Reporting, Documents, Labels, Cold Chain's own alerting) after a state change has already committed. See §5 below for the corrected cross-context flows.

**Event authority rule (approved — see `docs/domain/domain-decisions.md` A13):** A related but distinct risk exists even after the command-then-event correction above: Inventory's own post-commit events (e.g., `InventoryReceived`) and the initiating context's workflow-completion events (e.g., `GRNCompleted`) can both legitimately exist for one underlying occurrence (see §4 below). **Downstream consumers must not independently derive the same business fact from both streams.** For each business fact, exactly one event stream is authoritative for a given consumer's purpose, and that choice must be documented at the point the consumer is designed — not left to implementation discretion. See `docs/adr/007-event-authority-and-billing.md` for the Billing-specific application of this rule (billing's exact per-fact mapping remains a pending business decision, tracked as `docs/domain/domain-decisions.md` B9).

## 2. Event Categories

CLAUDE.md §9 explicitly requires distinguishing between three categories:

| Category | Scope | Consumers | Coupling |
|---|---|---|---|
| Domain event | Within a bounded context | Other aggregates/handlers within the same context | Tight (same transactional/consistency boundary, or near-immediate) |
| Application event | Cross-context, internal to the WMS | Other bounded contexts within the WMS | Loose (async, eventually consistent) |
| Integration event | WMS to/from external systems | External ERPs, EDI partners, downstream consumers | Loose, versioned, contract-governed |

**Critical rule (CLAUDE.md §9):** External consumers must not be coupled directly to internal domain objects. Integration events are a distinct, deliberately-designed contract — never a serialized dump of a domain aggregate.

## 3. Representative Event Catalog (CLAUDE.md §9, verbatim list)

- ASNCreated
- ShipmentReceived
- GRNCompleted
- PutawayTaskCreated
- PutawayCompleted
- InventoryAdjusted
- WaveReleased
- PickTaskCreated
- PickCompleted
- PackingCompleted
- ShipmentLoaded
- ShipmentDispatched
- TemperatureExcursionDetected
- LPNCreated
- LabelRequested

This list is illustrative, not exhaustive. Additional events will be identified per bounded context during detailed design (e.g., cycle count variance events, hold/quarantine events, billing events) — each new event should be classified into one of the three categories above and documented here as it is introduced.

**Correction — two distinct event sets around Inventory:** Per the corrected model in §1 and `docs/domain/bounded-contexts.md` §5, there are now two related but distinct kinds of event in play wherever an operation touches inventory:

1. **Inventory's own post-commit events** — published by Inventory only after one of its commands (`RecordReceipt`, `RecordPutaway`, `AllocateForOrderLine`, `RecordPick`, `ApplyQuarantine`, `AdjustInventory`, etc.) has committed. Candidate names, to be reconciled into a full catalog during detailed design: `InventoryReceived`, `InventoryPutAway`, `InventoryAllocated`, `InventoryReservationReleased`, `InventoryPicked`, `InventoryMoved`, `InventoryQuarantined`, `InventoryQuarantineReleased`, `InventoryAdjusted` (already in the list above), `InventoryTransferred`, `InventoryCycleCounted`.
2. **The calling context's own workflow-completion events** — e.g., `GRNCompleted` (Inbound, published once its own receiving workflow finishes — which includes having successfully called `Inventory.RecordReceipt`), `PickCompleted` (Outbound), `TemperatureExcursionDetected` (Cold Chain, describing the compliance fact, independent of whether a quarantine command was also issued). These remain owned by the calling context, not by Inventory, and describe that context's own process state — not the fact of an inventory mutation.

Both are legitimate; they are not duplicates. A consumer interested purely in inventory state changes (e.g., a stock-ledger export) subscribes to Inventory's post-commit events. A consumer interested in a business process milestone (e.g., "notify the customer their goods were received") subscribes to the owning context's workflow event.

## 4. Event Ownership and Naming

- Each event is owned by exactly one bounded context (the context whose state change it represents) — e.g., `GRNCompleted` is owned by Inbound, `InventoryAdjusted` by Inventory.
- Event names use past-tense, business-meaningful language (as in the catalog above), not technical CRUD terms (`InventoryRowUpdated` is not an acceptable event name).
- Consuming contexts subscribe to events; they never reach into another context's internal state or database.

## 5. Cross-Context Flows (Revised — Commands for Mutation, Events for Notification)

**Correction applied:** This section previously modeled Inbound/Outbound/Cold Chain as *raising events that Inventory consumes to update its state* — e.g., "Inbound: GRNCompleted ──▶ Inventory: creates receipt Inventory Transaction." That is the incorrect pattern described in §1 and has been replaced below with the command-then-event pattern that is now authoritative (`docs/domain/bounded-contexts.md` §5).

```
Inbound calls Inventory.RecordReceipt (command, synchronous)
  ──▶ Inventory validates, commits Inventory Transaction + Balance
  ──▶ Inventory publishes InventoryReceived (post-commit event)
  ──▶ Inbound's own GRN workflow, having received success from the command call,
      completes and publishes GRNCompleted (Inbound's own workflow event)

Inbound calls Inventory.RecordPutaway (command)
  ──▶ Inventory commits the Location update on the Inventory Balance
  ──▶ Inventory publishes InventoryPutAway; Inbound publishes PutawayCompleted

Outbound calls Inventory.AllocateForOrderLine (command, at wave-release/allocation time)
  ──▶ Inventory commits the Allocation/Reservation, applying the configured
      FIFO/FEFO/LIFO/customer-specific strategy
  ──▶ Inventory publishes InventoryAllocated; Outbound publishes WaveReleased /
      PickTaskCreated as its own workflow proceeds

Outbound calls Inventory.RecordPick (command, at pick confirmation)
  ──▶ Inventory commits the pick (debit) Inventory Transaction
  ──▶ Inventory publishes InventoryPicked; Outbound publishes PickCompleted

Cold Chain detects an Excursion (its own business-rule evaluation over normalized
  Temperature Readings — see cold-chain-architecture.md) and, if disposition requires it,
  calls Inventory.ApplyQuarantine (command)
  ──▶ Inventory commits the Hold
  ──▶ Inventory publishes InventoryQuarantined; Cold Chain independently publishes
      TemperatureExcursionDetected to describe the compliance fact (this publication
      does not depend on whether a quarantine command was also issued)

Inventory's post-commit events, and Inbound/Outbound/Cold Chain's own workflow events
  ──▶ Billing: derives Billable Events (async, non-blocking, non-authoritative)
  ──▶ Documents: generates GRN/picking slip/manifest documents (read model)
  ──▶ Labels: LabelRequested triggers print (see label-architecture.md)
```

Billing, Reporting, Documents, and Labels remain event **consumers only** with respect to core operational contexts — they never publish events that core contexts depend on for correctness, and critically, they never sit on the path by which Inventory learns about or applies a mutation (reinforcing their status as generic/supporting contexts per `docs/domain/bounded-contexts.md`).

## 6. Idempotency at the Event Consumer

Per CLAUDE.md §10, event consumers (both internal application-event handlers and external integration-event consumers/publishers) must handle duplicate delivery. At-least-once delivery is assumed as the safe default assumption for any asynchronous event mechanism until a specific technology decision states otherwise; consumers must be idempotent regardless of the underlying delivery guarantee chosen later.

## 7. Ordering

Per-aggregate event ordering (e.g., all events for a given Inventory Balance or a given Order) should be preserved where business logic depends on order (e.g., `PutawayCompleted` before `PickCompleted` for the same LPN). Cross-aggregate/global ordering is not assumed. **Unresolved decision:** exact ordering guarantees depend on the eventing technology chosen (see `architecture-decisions-pending.md`) and must be validated against business scenarios that require it.

## 8. Observability of Events (CLAUDE.md §21)

Every event must carry a correlation ID enabling end-to-end tracing from originating request/transaction through all downstream consumers. This is required for both internal application events and external integration events, supporting the "Request → WMS → Integration → External System → Response" diagnosability requirement (CLAUDE.md §21).

**Event envelope — causation tracking (approved, conceptual — see `docs/domain/domain-decisions.md` A14):** Every event conceptually carries three identifiers, no implementation technology chosen:

- `event_id` — uniquely identifies this event instance.
- `correlation_id` — ties this event to the overall business operation/request it is part of (already required above).
- `causation_id` — identifies the specific command or event that directly caused this event to be published.

The purpose of `causation_id` is to make the event-authority rule (§1) verifiable after the fact: when Inventory's `InventoryReceived` and Inbound's `GRNCompleted` both result from one `RecordReceipt` command, `causation_id` lets a consumer or an auditor prove the two events are facets of one occurrence rather than two independent facts — without it, the event-authority rule is a documentation-only convention with no way to check compliance. Exact serialization/transport of these fields is a technology decision, out of scope here.

## 9. Background Job Relationship

Some event consumers are implemented as background jobs (e.g., report generation triggered by a scheduling event, ERP sync triggered by an application event) — see CLAUDE.md §23 and `docs/architecture/application-architecture.md` §7 for job-specific reliability requirements (retry, dead-letter, cancellation).

## 10. Unresolved Decisions

**See `docs/domain/domain-decisions.md` for the authoritative register of domain-level decisions (A13/A14 approved here; B9's per-fact billing mapping remains pending).**

- Specific event/message transport technology (in-process event bus vs. broker; and if a broker, which one) — see `architecture-decisions-pending.md`.
- Delivery guarantee (at-least-once vs. exactly-once-effective-via-idempotency) — leaning toward at-least-once + idempotent consumers as the safe default, pending technology decision.
- Event schema versioning and evolution policy (additive-only, deprecation windows, etc.).
- Whether domain events within a single bounded context are handled synchronously in-process (same transaction) or async even within a context — likely synchronous/in-process for domain events, async for application/integration events, but not yet decided.
- Full event catalog beyond the illustrative list above (to be completed during detailed design per context), including reconciling Inventory's post-commit event names with each owning context's workflow-completion event names (§4).
- Inventory's command/application API contract shapes (`RecordReceipt`, `AllocateForOrderLine`, etc.) are a separate concern from this document's event catalog and are not yet specified — see `docs/architecture/application-architecture.md` §3 and `docs/api/api-principles.md`.
