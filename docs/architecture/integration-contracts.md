# Integration Contract Principles

Source: `docs/architecture/integration-architecture.md`, `docs/architecture/automation-architecture.md`, `docs/architecture/cold-chain-architecture.md`, `docs/architecture/label-architecture.md`, CLAUDE.md §2, §7, §8, §10, §22. This document applies the canonical integration pattern to each named external-system category. No vendor-specific implementation or technology is chosen.

## 1. The Canonical Pattern (restated, applied uniformly)

Every external system integration, regardless of category, follows the same shape:

```
External System
    │
    ▼
Adapter                      (protocol/vendor-specific; the ONLY layer aware of the external system's shape)
    │
    ▼
Canonical Model               (vendor-neutral, WMS-defined; the only shape the Application Layer accepts)
    │
    ▼
Application Command/API        (validation, idempotency, authorization)
    │
    ▼
Domain                        (business rules; no knowledge of the originating system)
    │
    ▼
Committed State                (via the owning context's authoritative persistence — Inventory's command API if inventory-affecting, per `docs/domain/bounded-contexts.md` §5)
    │
    ▼
Event                         (post-commit, per `docs/architecture/event-catalogue.md`)
    │
    ▼
Outbound Adapter               (translates the event to the target external system's shape, if an outbound integration is needed)
```

**Explicit prohibition (CLAUDE.md §2, §7):** No external system — ERP, EDI partner, AGV/AMR fleet manager, WCS, PLC, sensor gateway, printer, carrier system — may write directly to WMS domain state. Every external interaction passes through an Adapter → Canonical Model → Application Command boundary. There is no exception for "trusted" or "real-time" integrations; low-latency requirements are addressed by adapter/edge placement (§9 below), not by bypassing the command boundary.

## 2. Per-Category Application

### ERP

- **Adapter:** ERP-specific (SAP/Oracle/Dynamics/legacy — CLAUDE.md §7 names these explicitly as never appearing beyond the adapter).
- **Canonical model:** Canonical PurchaseOrder, Canonical SalesOrder, Canonical InventorySnapshot (outbound), per `docs/architecture/integration-architecture.md` §3.
- **Application command:** `CreateASN` (from a canonical ASN/PO confirmation), `CreateOrder` (from a canonical Sales Order).
- **Outbound direction:** Inventory Balance snapshots, GRN/Shipment confirmations translated to ERP-specific outbound messages by the same adapter (bidirectional adapter, or a paired inbound/outbound adapter pair — not decided).
- **Category-specific notes:** Legacy ERPs are more likely batch/file-based (see SFTP/file below) than real-time API-based; the adapter, not the domain, absorbs this difference (`docs/architecture/integration-architecture.md` §5).

### WMS-to-WMS

- **Adapter:** A peer-WMS adapter, relevant for a Customer or Tenant operating more than one WMS instance (e.g., a legacy WMS at one facility, this platform at another) that must exchange inventory/order state.
- **Canonical model:** The same Canonical Integration Model used for ERP (a peer WMS is, from this platform's perspective, just another external system producing/consuming canonical messages) — no separate "WMS-to-WMS" canonical shape is introduced.
- **Application command:** Same as ERP, depending on message type (order, inventory snapshot, shipment confirmation).
- **Category-specific notes:** Tenant isolation is especially important here — a WMS-to-WMS integration credential must be scoped to exactly the Tenant/Customer relationship it represents, never a platform-wide credential (`docs/architecture/security-architecture.md` §5).

### EDI

- **Adapter:** EDI-standard-specific (e.g., ANSI X12 850/856/810-equivalent document types — no specific standard version is chosen here).
- **Canonical model:** Each EDI document type maps to a corresponding canonical model (PO, ASN, Invoice-related, etc.).
- **Application command:** Same as ERP, since EDI is fundamentally an ERP/trading-partner integration mechanism.
- **Category-specific notes:** EDI control numbers are the natural idempotency key for duplicate-detection (§8 below); EDI is inherently a file/batch-oriented protocol in most trading-partner relationships, reinforcing the SFTP/file category's relevance even for EDI-labeled integrations.

### SFTP / File Integration

- **Adapter:** File-format-specific (CSV/XML/JSON, fixed-width, or EDI-over-SFTP), including polling/watch logic for new files.
- **Canonical model:** Same canonical models as ERP/EDI, populated by parsing the file content.
- **Application command:** Same as ERP, per document type parsed.
- **Category-specific notes:** Inherently batch, not real-time; the adapter must handle partial-file failures (a file with 100 lines where line 47 is malformed) per the partial-failure principle (§8 below) — reject the whole file, or process valid lines and quarantine invalid ones, is a per-integration configuration choice, not a platform-wide rule (`docs/architecture/integration-architecture.md` §8).

### REST APIs

- **Adapter:** The WMS's own public/partner API surface acts as the "adapter" in the inbound direction (a REST client calling in) and consumes canonical/command shapes directly — see `docs/api/api-principles.md` for the API-layer-specific principles (versioning, DTOs, idempotency headers).
- **Canonical model:** For inbound REST calls from partner systems, request DTOs are mapped to the same canonical models where applicable (e.g., a partner creating an ASN via REST uses the same underlying `CreateASN` command as an EDI-originated ASN).
- **Application command:** Direct mapping from API request to the relevant command in `docs/api/command-catalogue.md`.
- **Category-specific notes:** REST is the one category where the "external system" may effectively be a thin client with no independent business logic (e.g., a mobile app) — the same rule still applies: the client never mutates domain state directly, only via the command API exposed as REST.

### Webhooks

- **Adapter:** Webhook-receiver adapter, specific to each webhook-emitting external system's payload shape (e.g., a carrier's tracking-update webhook, a payment processor's confirmation).
- **Canonical model:** A canonical shape per webhook type (e.g., Canonical Carrier Tracking Update).
- **Application command:** Varies by webhook purpose — e.g., a carrier tracking webhook might update a Shipment's tracking status (an Outbound-owned, non-inventory-affecting update, not listed in the core command catalogue since it's a supplementary/informational update, not a core workflow transition).
- **Category-specific notes:** Webhooks are inherently push/async and commonly retried by the sender on failure to acknowledge — the adapter must acknowledge quickly and process asynchronously to avoid the sender's retry policy causing duplicate processing (dedup per §8 below is essential here specifically).

### Asynchronous Messaging

- **Adapter:** A message-broker-specific adapter (technology not chosen) that both consumes inbound integration messages and publishes outbound integration events.
- **Canonical model:** Same canonical models as the other categories — asynchronous messaging is a *transport* choice, not a distinct integration category with its own canonical shapes.
- **Application command:** Same mapping principle as ERP/EDI/file, depending on message content.
- **Category-specific notes:** This category is also how the WMS's own outbound integration events (Category C in `docs/architecture/event-catalogue.md`) are published to external consumers — the outbound adapter direction of the canonical pattern.

### IoT Telemetry

- **Adapter:** IoT Gateway / Device Integration Layer, per `docs/architecture/cold-chain-architecture.md` §5 (verbatim CLAUDE.md §8 pipeline: Temperature Sensor → IoT Gateway → Device Integration Layer → Event/Telemetry Platform → Cold Chain Application → WMS).
- **Canonical model:** Normalized Temperature Reading (sensor_id, location/zone, value, unit, recorded_at) — no vendor protocol (MQTT, HTTP, Modbus, OPC-UA, LoRaWAN, proprietary) ever reaches beyond this layer.
- **Application command:** Telemetry itself does not map to a WMS command (it's a passive data feed, per `RecordTelemetry`'s non-command status in `docs/api/command-catalogue.md`) — it feeds `EvaluateTemperature`, which is Cold Chain's own business-rule evaluation, not an externally-triggered command.
- **Category-specific notes:** High-volume, near-continuous data stream; the adapter/gateway layer likely needs to run at or near the edge for latency and connectivity-resilience reasons (§9 below).

### AGV / AMR

- **Adapter:** WCS/AGV Adapter, per `docs/architecture/automation-architecture.md` §3 (verbatim CLAUDE.md §8 pipeline: WMS Task → Automation Interface → WCS/AGV Adapter → Physical Equipment).
- **Canonical model:** Normalized Automation Task / Device Status / Device Event, vendor-neutral.
- **Application command:** The WMS Task (e.g., a Pick Task) already exists via the owning context's own command (`CreatePickTasks`); the Automation Interface issues a vendor-neutral instruction ("move LPN X from A to B"), and task completion reported back triggers the owning context's confirmation command (`ConfirmPick` → `RecordPick`), per `docs/domain/bounded-contexts.md` §5 — the AGV/AMR adapter itself never calls Inventory's commands directly.
- **Category-specific notes:** Fleet-manager APIs (the common integration point for a group of AGVs/AMRs) are treated as "the vendor" — the WMS integrates with the fleet manager, not with individual vehicles.

### WCS

- **Adapter:** Treated as a single automation adapter target, per `docs/architecture/automation-architecture.md` §6 — a WCS is itself often an orchestration layer for conveyor/sorter/PLC equipment, so the WMS integrates with the WCS once rather than with each piece of equipment individually.
- **Canonical model / application command:** Same as AGV/AMR.
- **Category-specific notes:** — 

### Conveyor / Sorter

- **Adapter:** Typically reached via the WCS adapter above (equipment orchestrated by a WCS) rather than a direct WMS-to-conveyor integration; a direct integration (no intervening WCS) follows the same Automation Interface pattern independently.
- **Canonical model / application command:** Same as AGV/AMR.
- **Category-specific notes:** Sortation decisions (e.g., "sort carton Y to lane Z") are a real-time/near-real-time automation interface use case — see the open question in `docs/architecture/automation-architecture.md` §9 on synchronous vs. asynchronous contract shape per equipment class.

### PLC

- **Adapter:** PLC-native-protocol adapter, typically reached via the WCS adapter, following the same pattern as Conveyor/Sorter.
- **Canonical model / application command:** Same as AGV/AMR.
- **Category-specific notes:** PLCs are the lowest-level automation category named in CLAUDE.md §8; direct WMS-to-PLC integration (bypassing a WCS) is architecturally supported by the same Automation Interface pattern but is expected to be uncommon in practice.

### Printers

- **Adapter:** Label Rendering Adapter + Edge/Print Agent, per `docs/architecture/label-architecture.md` §5.
- **Canonical model:** A canonical Label content shape (template-resolved, vendor-neutral) — translated to a vendor-specific print language (ZPL or equivalent) only by the Label Rendering Adapter, at or near the edge.
- **Application command:** `LabelRequested` (Category G event, per `docs/architecture/event-catalogue.md`) triggers label generation; printing itself is not modeled as an inbound "command" from the printer (printers are output-only in this architecture — no printer-originated inbound integration exists, other than status/error feedback, which is a supplementary concern not covered by the core command catalogue).
- **Category-specific notes:** This is the one integration category where the "outbound adapter" step of the canonical pattern is the primary and most latency-sensitive path — see `docs/architecture/label-architecture.md` §5's Edge/Print Agent discussion.

### External Carrier / Shipping Systems

- **Adapter:** Carrier-API-specific (rate shopping, label generation if outsourced to the carrier, tracking updates).
- **Canonical model:** Canonical Shipment/Manifest shape for outbound (WMS → carrier), Canonical Tracking Update for inbound (carrier → WMS, often via webhook — see Webhooks above).
- **Application command:** Outbound: triggered by `DispatchShipment`'s manifest generation (a Documents-context concern, read-only, per `docs/architecture/document-catalogue.md`). Inbound: tracking updates are supplementary, non-authoritative for Shipment state (Shipment's own lifecycle, per `docs/domain/lifecycle-specifications.md` §3, is driven by WMS-internal commands, not carrier tracking events).
- **Category-specific notes:** Carrier integrations commonly also handle label generation (carrier-provided shipping labels) — this overlaps with the Labels/Printers category; the two are architecturally the same pattern applied to a carrier-hosted rendering step instead of a local Label Rendering Adapter.

## 3. Cross-Cutting Requirements (Applied to Every Category Above)

Per CLAUDE.md §7 (verbatim list) and §22:

| Requirement | Conceptual treatment |
|---|---|
| **Idempotency** | Every inbound adapter derives or accepts an idempotency key (external message ID, EDI control number, webhook delivery ID, or content hash where no natural key exists) before invoking an Application Command; duplicate delivery must not double-apply (Invariant 19/20, `docs/domain/domain-invariants.md`). |
| **Retries** | Retriable failures (transient network/timeout) are retried per a policy defined per integration (frequency/backoff not specified — technology-dependent); non-idempotent operations are never blindly retried (CLAUDE.md §22). |
| **Timeout** | Every adapter call to an external system has an explicit timeout; a timed-out call is treated as an unknown outcome (not silently assumed successful or failed) and reconciled (see Reconciliation below). |
| **Circuit breaking (conceptual)** | An adapter experiencing sustained failures against one external system stops attempting new calls for a cooldown period, to avoid cascading failure into the WMS core — the exact mechanism (client-side circuit breaker pattern, technology TBD) is not chosen here. |
| **Dead-letter** | A message that fails processing after exhausting retries is captured with enough context (correlation ID, raw payload reference, failure reason) for manual/automated reconciliation, per `docs/architecture/integration-architecture.md` §9. |
| **Replay** | Dead-lettered or historically-received messages can be reprocessed on demand (e.g., after a bug fix) without re-triggering side effects already applied — relies on the same idempotency mechanism as ordinary duplicate handling. |
| **Reconciliation** | Periodic reconciliation jobs (e.g., inventory snapshot comparison against ERP) run as background jobs per CLAUDE.md §23, not ad hoc scripts; frequency/scope per integration is unresolved (`docs/architecture/integration-architecture.md` §12). |
| **Ordering** | Ordering guarantees are explicit per integration channel; the Application Layer never assumes in-order delivery unless the channel guarantees it (`docs/architecture/integration-architecture.md` §8). |
| **Duplicate detection** | Same mechanism as Idempotency above — detection happens at the Adapter or Application Layer before a command's effects are applied. |
| **Partial failure** | Handled at the granularity that makes business sense per document type (accept valid lines, quarantine invalid ones, vs. all-or-nothing) — a per-integration configuration, not a platform-wide rule (`docs/architecture/integration-architecture.md` §8, still open). |
| **Audit** | Every inbound/outbound integration message is audit-logged (source, correlation ID, outcome) per CLAUDE.md §17, in addition to the audit trail produced by whatever Application Command it triggers. |
| **Correlation** | `correlation_id` (and `causation_id` where a chain of resulting events exists) propagates from the external message through the Adapter, Application Command, resulting domain event(s), and any outbound adapter response — supporting the "Request → WMS → Integration → External System → Response" diagnosability requirement (CLAUDE.md §21). |
| **Tenant isolation** | Every adapter resolves and validates a Tenant/Customer context for the message before invoking any Application Command; no integration path is exempt from tenant scoping (`docs/architecture/multi-tenancy.md` §3). |
| **Credential isolation** | Integration credentials (API keys, EDI trading-partner IDs, IoT gateway certificates, automation fleet-manager credentials, printer/carrier API keys) are scoped per Tenant/integration, never shared across Tenants (`docs/architecture/security-architecture.md` §5). |

## 4. Explicit Prohibition Restated

No external system in any category above may:
- Write directly to Inventory Balance, Inventory Transaction, or any other domain-owned persistence.
- Bypass the Application Command layer, even for "read-only" operations that might seem safe (a read must still resolve tenant context and respect authorization, per `docs/architecture/multi-tenancy.md` §4).
- Cause a domain event to be published without a corresponding committed state change having occurred first (the same command-then-event rule that applies internally, per `docs/architecture/event-architecture.md` §1, applies without exception to integration-originated commands as well).

## 5. Unresolved / Deferred

- Specific integration framework/middleware technology (`docs/adr/architecture-decisions-pending.md`, Integration Framework).
- Per-category retry/backoff policy parameters.
- Reconciliation job frequency and scope per integration.
- Whether AGV/AMR/WCS/Conveyor/Sorter/PLC integration is synchronous, asynchronous, or mixed per equipment class (`docs/architecture/automation-architecture.md` §9).
- Edge deployment model for IoT Gateway and Print Agent adapters (`docs/adr/architecture-decisions-pending.md`, Edge Architecture).
