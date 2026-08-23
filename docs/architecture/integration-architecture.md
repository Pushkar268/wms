# Integration Architecture

Source: CLAUDE.md §2, §7, §10, §22, §23, §27

## 1. Principle

The WMS core must be agnostic to any specific external system. Per CLAUDE.md §7: "Never put SAP, Oracle, Microsoft Dynamics, or legacy ERP-specific logic directly inside WMS domain services." This applies equally to EDI trading partners, SFTP/file sources, and any other external system — modern or legacy.

## 2. Canonical Integration Pattern (CLAUDE.md §7, verbatim)

```
External System
    │
    ▼
Integration Adapter        (protocol/vendor-specific: SOAP/REST/EDI/SFTP/CSV/XML/JSON client)
    │
    ▼
Canonical Integration Model  (vendor-neutral representation of the message/document)
    │
    ▼
WMS Application Layer       (use case orchestration, validation, idempotency)
    │
    ▼
WMS Domain                  (business rules, no knowledge of the originating system)
```

Applied per external system:

```
ERP A (e.g., SAP)     ─▶ Adapter A ─┐
ERP B (e.g., Oracle)  ─▶ Adapter B ─┼─▶ Canonical WMS/Integration Model ─▶ Application ─▶ Domain
Legacy ERP (flat file) ─▶ Adapter C ─┘
```

The same principle applies in reverse for outbound WMS events/messages sent to external systems: domain/application events are translated to an external-system-specific format by an adapter, not emitted in vendor-specific shape from the domain.

**Consistency note (see `docs/domain/bounded-contexts.md` §5):** When an inbound integration message ultimately requires an inventory-affecting operation (e.g., an ERP-originated ASN that results in a receipt, or an ERP inventory-adjustment message), the WMS Application Layer step above is where that translates into a synchronous call to Inventory's command/application API (`RecordReceipt`, `AdjustInventory`, etc.) — the integration message itself is never treated as an event that Inventory subscribes to and eventually applies. This keeps the same atomicity/auditability/concurrency-safety guarantees (CLAUDE.md §11) regardless of whether the triggering request originated from internal warehouse operations or an external integration.

## 3. Canonical Integration Model

The Canonical Integration Model is a vendor-neutral, WMS-defined representation of each integration message type (e.g., canonical PurchaseOrder, canonical ASN, canonical SalesOrder, canonical InventorySnapshot). It is:

- Owned by the WMS (Integration bounded context), not by any external system.
- The only shape the WMS Application Layer accepts as integration input.
- Distinct from the internal domain model — the canonical model is a translation/anti-corruption layer artifact, not the domain aggregate itself (domain aggregates may have additional invariants/state not present in an inbound message).

**Assumption:** Canonical models are versioned independently per message type (e.g., `CanonicalASN.v1`) to allow evolution without breaking existing adapters — not stated explicitly in CLAUDE.md, but consistent with §18's API versioning principle applied to integration contracts. Marked as an assumption/recommendation.

## 4. Supported Integration Modes (CLAUDE.md §1, §4 Integration context)

- REST
- SOAP
- GraphQL (only where justified — CLAUDE.md explicitly qualifies this, unlike the others)
- EDI
- SFTP
- CSV / XML / JSON (file-based)
- Webhooks
- Message queues

No specific protocol libraries or frameworks are chosen at this stage.

## 5. Legacy System Integration

Legacy ERPs and trading partners (e.g., file-drop/SFTP-based, fixed-width or flat-file, older EDI standards) are treated identically to modern ERPs at the architecture level: they go through their own Integration Adapter producing the same Canonical Integration Model. The WMS core has no special-case logic for "legacy" versus "modern" systems — the distinction is entirely encapsulated in the adapter (parsing format, connection protocol, polling vs. push, batch vs. real-time).

**Implication:** Legacy integrations are more likely to be batch/file-based/polling rather than real-time/event-driven. The adapter layer must accommodate both interaction styles without leaking that distinction into the Application/Domain layers — both styles ultimately produce the same canonical commands/events consumed by the Application Layer.

## 6. Cross-Cutting Integration Requirements (CLAUDE.md §7, verbatim)

Every external integration must address:

- authentication
- authorization
- retries
- idempotency
- duplicate messages
- ordering
- timeout
- partial failure
- reconciliation
- monitoring
- audit logging
- dead-letter handling

**Integration failures must not corrupt warehouse transactions** (CLAUDE.md §7) — an integration adapter failure or malformed inbound message must fail safely (reject, queue for retry, or dead-letter) rather than partially applying a warehouse transaction.

## 7. Idempotency and Duplicate Handling (CLAUDE.md §10)

All integration handlers must treat inbound messages as potentially duplicated. Examples explicitly named in CLAUDE.md: duplicate ASN, duplicate receiving message, duplicate shipment message, duplicate inventory update, duplicate webhook, duplicate ERP response, duplicate automation response. The Integration Adapter and/or Application Layer must detect duplicates (via message ID, idempotency key, or content hash) before the corresponding use case is invoked with effect.

## 8. Ordering and Partial Failure

- Message ordering guarantees (or lack thereof) must be explicit per integration channel; the Application Layer must not assume in-order delivery unless the channel guarantees it.
- Partial failure (e.g., 8 of 10 ASN lines valid, 2 invalid) must be handled at the granularity that makes business sense (e.g., accept valid lines, reject/quarantine invalid lines for manual reconciliation) rather than all-or-nothing rejection by default, unless business rules require atomicity for a given document type. **Unresolved decision:** exact partial-failure policy per message type requires business input.

## 9. Reconciliation and Dead-Letter Handling

- Failed/rejected messages must be captured (dead-letter) with enough context (correlation ID, raw payload reference, failure reason) to support manual or automated reconciliation.
- Reconciliation processes (e.g., periodic inventory snapshot comparison against ERP) are treated as their own background jobs (CLAUDE.md §23), not ad hoc scripts.

## 10. Monitoring and Observability

Every integration must be diagnosable end-to-end (CLAUDE.md §21): `Request → WMS → Integration → External System → Response`, traceable via correlation ID. See `docs/architecture/event-architecture.md` and the observability section of this document set for detail.

## 11. Edge/Connectivity Considerations (CLAUDE.md §27)

Not every warehouse has continuous internet connectivity. Integration adapters that depend on external connectivity (ERP sync, EDI, cloud-hosted services) must tolerate disconnection: queue outbound messages locally, retry on reconnect, and not block core warehouse transactions (receiving, picking, etc.) on integration availability. This reinforces CLAUDE.md §7's "integration failures must not corrupt warehouse transactions" and extends it to "integration unavailability must not halt warehouse operations."

## 12. Unresolved Decisions

- Specific integration/middleware technology (ESB, iPaaS, custom adapters, message broker) — see `docs/architecture/architecture-decisions-pending.md`.
- Canonical model versioning and schema governance process.
- Per-message-type ordering guarantees and partial-failure policy.
- Reconciliation job frequency and scope per integration.
- Offline/edge queueing mechanism for disconnected warehouses.
