# Event Catalogue

Source: `docs/architecture/event-architecture.md`, `docs/domain/domain-decisions.md` A13 (one authoritative event source per fact) and A14 (event causation), `docs/api/command-catalogue.md`. Canonical domain/integration events, organized by category. No transport/serialization technology is chosen.

**Numbering note:** This phase's task prompt referred to these rules as "A12/A13." The existing, previously-approved decision register (`docs/domain/domain-decisions.md`) numbers them **A13** (event authority) and **A14** (event causation). This document uses the register's existing numbering to avoid introducing a renumbering contradiction across the many files that already cite A13/A14 — see the final consistency report for this note.

**Envelope fields common to every event below** (not repeated per row): `event_id`, `correlation_id`, `causation_id`, `occurred_at`, `tenant_id`. `customer_id` and `warehouse_id` are included where the underlying fact carries that scope (noted per event where it might not, e.g., a platform-level event).

**The A13/A14 rule, applied throughout this catalogue:** A downstream consumer must never derive the same billable business fact independently from two event streams. Category A (Inventory authoritative events) and Category B (Workflow-completion events) can both legitimately exist for one physical occurrence — every event below states explicitly whether consumers may treat it as authoritative for a given purpose, and the Billing mapping table (§H) makes this explicit per billable fact.

---

## A. Inventory Authoritative Events

Published only after the corresponding Inventory command has committed (`docs/domain/bounded-contexts.md` §5). These are the only events that may be treated as authoritative for **inventory state** by any consumer.

| Event | Owning context | Authoritative fact | Triggering command | Payload concept | customer_id | warehouse_id | Idempotency/dedup | Consumers | Authoritative for |
|---|---|---|---|---|---|---|---|---|---|
| `InventoryReceived` | Inventory | Goods physically received and recorded | `RecordReceipt` | Product, Lot/Serial refs, LPN ref, quantity, source GRN line | Yes | Yes | Consumer dedups on `event_id`; safe to reprocess idempotently | Billing, Reporting, Documents, Labels | Inventory state (receipt fact) |
| `InventoryPutAway` | Inventory | Location assignment committed | `RecordPutaway` | LPN ref, target Location | Yes | Yes | Same | Reporting, Labels | Inventory state (location fact) |
| `InventoryMoved` | Inventory | Inventory relocated within a Warehouse | `MoveInventory` | LPN/loose ref, source/target Location | Yes | Yes | Same | Reporting | Inventory state (location fact) |
| `InventoryAllocated` | Inventory | Stock authoritatively committed to an Order Line | `AllocateInventory` | Order Line ref, Product, Lot ref, quantity, strategy used | Yes | Yes | Same | Reporting | Inventory state (allocation fact) — **not** Billing-authoritative unless B9 designates it so |
| `InventoryAllocationReleased` | Inventory | Prior allocation released | `ReleaseAllocation` | Allocation ref | Yes | Yes | Same | Reporting | Inventory state |
| `InventoryPicked` | Inventory | Inventory debited via confirmed pick | `RecordPick` | Pick Task ref, Product, Lot ref, LPN ref, quantity | Yes | Yes | Same | Billing, Reporting, Documents, Labels | Inventory state (pick fact) |
| `InventoryPacked` | Inventory | Inventory-affecting repack during packing | `RecordPack` | Source/target LPN refs, content | Yes | Yes | Same | Reporting, Labels | Inventory state |
| `InventoryHeld` | Inventory | Hold applied | `ApplyHold` | Scope, reason | Yes | Yes | Same | Reporting | Inventory state |
| `InventoryHoldReleased` | Inventory | Hold released | `ReleaseHold` | Hold ref, releasing actor, reason | Yes | Yes | Same | Reporting | Inventory state |
| `InventoryQuarantined` | Inventory | Quarantine applied | `ApplyQuarantine` | Scope, reason, source ref (e.g., Excursion ID) | Yes | Yes | Same | Billing (returns/cold-chain-related), Reporting, Cold Chain (its own confirmation) | Inventory state |
| `InventoryQuarantineReleased` | Inventory | Quarantine released | `ReleaseQuarantine` | Quarantine ref, disposition ref, releasing actor, reason | Yes | Yes | Same | Reporting | Inventory state |
| `InventoryAdjusted` | Inventory | Quantity/quality correction applied | `AdjustInventory` | Scope, quantity delta, reason | Yes | Yes | Same | Billing, Reporting | Inventory state |
| `InventoryTransactionReversed` | Inventory | A prior transaction formally reversed | `ReverseTransaction` | Target transaction ref, reason | Yes | Yes | Reject a second reversal of the same target (Invariant 6) — not a benign dedup case | Reporting | Inventory state |
| `InventorySplit` | Inventory | One LPN transformed into multiple | `RecordSplit` | Source LPN ref, target LPN refs/content | Yes | Yes | Same | Reporting, Labels | Inventory state — **conceptual, schema deferred** (A12 prior register) |
| `InventoryMerged` | Inventory | Multiple LPNs combined into one | `RecordMerge` | Source LPN refs, target LPN ref/content | Yes | Yes | Same | Reporting, Labels | Inventory state — conceptual, schema deferred |
| `InventoryTransferred` | Inventory | Cross-warehouse movement committed | `TransferInventory` | LPN/loose ref, source/target Warehouse | Yes | Yes (both) | Same | Reporting, Billing (per-warehouse storage) | Inventory state |
| `LPNCreated` | Inventory | New LPN/HU instance created | `CreateLPN` | LPN ref, content, initial Location | Yes | Yes | Same | Labels (`LabelRequested` trigger), Reporting | Inventory state |

---

## B. Workflow-Completion Events

Published by the *initiating* context (not Inventory) to describe its own business-process milestone. **Not authoritative for inventory state** — see the A12/A13 rule. Legitimately consumed by consumers with no interest in inventory mechanics (e.g., customer notifications).

| Event | Owning context | Authoritative fact | Triggering command | Payload concept | customer_id | warehouse_id | Consumers | Authoritative for |
|---|---|---|---|---|---|---|---|---|
| `ASNCreated` | Inbound | ASN registered | `CreateASN` | ASN ref, expected lines | Yes | If known | Reporting, Documents | Inbound workflow state only |
| `AppointmentScheduled` | Yard | Appointment booked | `ScheduleAppointment`/`CreateAppointment` | Appointment ref, window | If applicable | Yes | Reporting, Inbound/Outbound (reference) | Yard workflow state only |
| `VehicleArrived` | Yard | Vehicle checked in | `RegisterVehicleArrival` | Vehicle/Appointment ref | If applicable | Yes | Reporting | Yard workflow state only |
| `DockAssigned` | Yard | Dock assignment made | `AssignDock` | Appointment ref, Dock/Door ref | If applicable | Yes | Reporting | Yard workflow state only |
| `UnloadingCompleted` | Yard | Physical unloading finished | `RecordUnloading` | Dock Assignment ref, ASN ref | Yes | Yes | Inbound (reference), Reporting | Yard workflow state only |
| `PreTallyCompleted` | Inbound | Pre-tally count recorded | `RecordPreTally` | Counted quantities | Yes | Yes | Reporting, Documents | Inbound workflow state only |
| `GRNCompleted` | Inbound | GRN formally closed | `CompleteGRN` | GRN ref, lines | Yes | Yes | Billing (**not** the primary source — see §H), Documents, Reporting | Inbound workflow state only — causally linked to `InventoryReceived` via `causation_id` |
| `PutawayTaskCreated` | Inbound | Putaway task generated | `CreatePutawayTask` | LPN ref, suggested Location | Yes | Yes | Reporting | Inbound workflow state only |
| `PutawayCompleted` | Inbound | Putaway workflow step confirmed | `ConfirmPutaway` | Putaway Task ref | Yes | Yes | Documents, Reporting | Inbound workflow state only — causally linked to `InventoryPutAway` |
| `OrderCreated` | Outbound | Order registered | `CreateOrder` | Order lines | Yes | If known | Reporting, Documents | Outbound workflow state only |
| `OrderReleased` | Outbound | Order released for fulfillment planning | `ReleaseOrder` | Order ref | Yes | Yes | Reporting | Outbound workflow state only |
| `WaveReleased` | Outbound | Wave released | `CreateWave` | Wave ref, Order Lines | No (Wave spans Order Lines, possibly multi-customer if shared warehouse) | Yes | Reporting | Outbound workflow state only |
| `PickTaskCreated` | Outbound | Pick task generated | `CreatePickTasks` | Task ref, Location/LPN | Yes | Yes | Reporting, Labels | Outbound workflow state only |
| `PickCompleted` | Outbound | Pick workflow step confirmed | `ConfirmPick` | Pick Task ref | Yes | Yes | Billing (**not** the primary source — see §H), Documents, Reporting | Outbound workflow state only — causally linked to `InventoryPicked` |
| `PackingCompleted` | Outbound | Packing workflow step finished | `CompletePacking` | Packing workflow ref | Yes | Yes | Billing, Documents, Reporting | Outbound workflow state only |
| `ShipmentStaged` | Outbound | Shipment staged | `StageShipment` | Shipment ref | Yes | Yes | Reporting | Outbound workflow state only |
| `LoadingCompleted` | Yard | Physical loading finished | `RecordLoading` | Dock Assignment ref, Shipment ref | Yes | Yes | Outbound (reference), Billing, Documents, Reporting | Yard workflow state only |
| `ShipmentDispatched` | Outbound | Vehicle departed with Shipment | `DispatchShipment` | Shipment ref, timestamp | Yes | Yes | Billing, Documents, Reporting, Labels | Outbound workflow state only |
| `ShipmentCompleted` | Outbound | Shipment workflow closed | `CompleteShipment` | Shipment ref | Yes | Yes | Reporting | Outbound workflow state only |
| `OrderClosed` | Outbound | Order workflow closed | `CompleteShipment` (side effect) | Order ref | Yes | Yes | Reporting | Outbound workflow state only |
| `AppointmentCompleted` | Yard | Appointment closed | `GateOut` | Appointment ref | If applicable | Yes | Reporting | Yard workflow state only |
| `VehicleDeparted` | Yard | Vehicle gate-out recorded | `GateOut` | Vehicle ref | If applicable | Yes | Reporting | Yard workflow state only |
| `ReturnAuthorizationCreated` | Outbound | Return Authorization registered | `CreateReturnAuthorization` | RA ref, original Shipment ref | Yes | If known | Reporting, Documents | Returns workflow state only |
| `ReturnAuthorizationApproved`/`Rejected` | Outbound | RA decision recorded | `ApproveReturn` | RA ref, decision | Yes | If known | Reporting | Returns workflow state only |
| `ReturnReceived` | Inbound/Outbound (Returns workflow) | Return goods received | `ReceiveReturn` | RA ref | Yes | Yes | Billing, Reporting | Returns workflow state only — causally linked to `InventoryReceived` |
| `ReturnInspectionCompleted` | Inbound | Return inspection finished | `InspectReturn` | RA ref, condition | Yes | Yes | Reporting, Documents | Returns workflow state only |
| `ReturnDispositionApplied` | Outbound/Returns | Disposition decision recorded | `ApplyDisposition` | RA ref, decision, reason | Yes | Yes | Billing, Reporting | Returns workflow state only |
| `ReturnAuthorizationClosed` | Outbound | RA workflow closed | (completion) | RA ref | Yes | Yes | Reporting | Returns workflow state only |
| `RTVRequested`/`Approved`/`Rejected` | Inbound/Outbound | RTV workflow milestones | `CreateRTVRequest`, `ApproveRTV` | RTV ref | Yes | Yes | Reporting | RTV workflow state only — **pending B8** |
| `RTVCompleted` | Outbound | RTV workflow closed | (completion) | RTV ref | Yes | Yes | Billing, Reporting | RTV workflow state only — pending B8 |

---

## C. Integration Events

WMS-to/from-external-system events, per `docs/architecture/integration-architecture.md`. Carried via the Canonical Integration Model, never a serialized domain object.

| Event | Owning context | Authoritative fact | Direction | Payload concept | Idempotency/dedup | Consumers | Authoritative for |
|---|---|---|---|---|---|---|---|
| `ERPOrderReceived` (canonical) | Integration | An external ERP order message was ingested | Inbound (external → WMS) | Canonical Order shape | Dedup on external message ID | Outbound (`CreateOrder` triggered) | The fact of ingestion, not the Order itself (Outbound's `OrderCreated` is authoritative for the Order) |
| `ERPInventorySyncRequested`/`Completed` | Integration | Outbound inventory snapshot sent to ERP | Outbound (WMS → external) | Canonical Inventory Snapshot | Dedup on sync run ID | External ERP (outside WMS) | The fact of the sync attempt |
| `EDIDocumentReceived` | Integration | An EDI document (e.g., 850/856/810-equivalent) was ingested | Inbound | Canonical Integration Model per document type | Dedup on EDI control number | Inbound/Outbound (as applicable) | Fact of ingestion |
| `WebhookReceived` | Integration | A webhook payload was ingested | Inbound | Canonical shape per webhook type | Dedup on webhook delivery ID (provider-supplied, where available) or content hash | Relevant context per payload type | Fact of ingestion |
| `IntegrationMessageDeadLettered` | Integration | A message failed processing after retries and was dead-lettered | N/A (failure event) | Original message reference, failure reason, correlation_id | N/A — this event itself must not be lost | Observability/monitoring, Integration reconciliation job | Fact of failure — never a substitute for the original business event |

**Note:** Category C events are deliberately generic here — full per-ERP/EDI/webhook event definitions are out of scope until `docs/architecture/integration-contracts.md` (Phase 6) and the eventual Integration Framework technology decision.

---

## D. Cold-Chain Events

| Event | Owning context | Authoritative fact | Triggering command | Payload concept | customer_id | warehouse_id | Consumers | Authoritative for |
|---|---|---|---|---|---|---|---|---|
| `TemperatureWarningRaised` | Cold Chain | Warning-threshold breach detected (below full Excursion threshold) | `EvaluateTemperature` (implicit) | Sensor, Zone, value | No (Zone-level, not yet customer-specific) | Yes | Reporting, Alerting | Cold Chain state only — **flagged gap, not in the original catalogue, added here for completeness (see final report)** |
| `TemperatureExcursionDetected` | Cold Chain | Confirmed excursion (breach beyond duration threshold) | `CreateExcursion` | Sensor, Zone, severity, breach window | No (Zone-level at detection time; customer scope resolves via Impact Analysis) | Yes | Billing (**not** primary source), Reporting, Documents | Cold Chain workflow state only — causally linked to any resulting `InventoryQuarantined` |
| `ExcursionAlertSent` | Cold Chain | Alert notification dispatched | `AcknowledgeExcursion` | Excursion ref, channel, recipient | No | Yes | Observability | Fact of notification, not a business-state fact |
| `ImpactAnalysisCompleted` | Cold Chain | Impact Analysis run and persisted (A15 prior register) | `RunImpactAnalysis` | Excursion ref, affected-entity list | Derived (multi-customer possible) | Yes | Inventory (via `QuarantineAffectedInventory`), Documents, Reporting | Cold Chain state — the record itself is audit evidence |
| `ExcursionClosed` | Cold Chain | Excursion workflow closed following disposition | `ReleaseAffectedInventory` | Excursion ref, disposition outcome | Derived | Yes | Reporting, Documents | Cold Chain workflow state only |

---

## E. Automation Events

Per `docs/architecture/automation-architecture.md` — normalized by the adapter layer before reaching the Automation bounded context; never vendor-specific.

| Event | Owning context | Authoritative fact | Payload concept | Consumers | Authoritative for |
|---|---|---|---|---|---|
| `AutomationTaskAssigned` | Automation | A WMS Task was assigned to a device | Task ref, Device ref | Reporting (operational visibility) | Automation state only |
| `DeviceStatusChanged` | Automation | Normalized device status transition | Device ref, status | Reporting, Observability | Automation state only — never a substitute for the WMS Task's own completion event |
| `AutomationTaskCompleted` | Automation | Device reports physical task completion | Task ref, outcome | The **owning core context** (Inbound/Outbound), which then calls the relevant Inventory command per `docs/domain/bounded-contexts.md` §5 | Automation state only — **not** authoritative for Inventory; the owning context's subsequent command call (e.g., `ConfirmPick` → `RecordPick`) is what produces the authoritative Inventory event |
| `AutomationTaskFailed` | Automation | Device reports failure/rejection | Task ref, failure reason | Owning core context (for retry/reassignment/escalation, per the Failure Handling rule in `automation-architecture.md` §8) | Automation state only |

---

## F. Billing Events

| Event | Owning context | Authoritative fact | Triggering command | Payload concept | customer_id | warehouse_id | Consumers | Authoritative for |
|---|---|---|---|---|---|---|---|---|
| `RateCardConfigured` | 3PL | Billing rules set/updated for a Contract | `ConfigureRateCard` | Contract ref, rules | Yes | No (Contract-level, may span warehouses) | Billing (internal) | 3PL/Billing configuration state |
| `BillableEventRecorded` (internal — not itself further published, produces the Billable Event record) | 3PL/Billing | A billable fact derived from its single authoritative source | `RecordBillableEvent` | Source event ref, billable-event type, quantity/duration | Yes | Yes | Invoice generation (internal) | Billing state — **see §H for the per-fact source mapping** |
| `InvoiceGenerated` | 3PL/Billing | Invoice created from aggregated Billable Events | `GenerateInvoice` | Customer ref, period, lines | Yes | No (Customer-level, may span warehouses) | Reporting, Documents, Customer Portal (read) | Billing state |
| `InvoiceApproved` | 3PL/Billing | Invoice approved for issuance | `ApproveInvoice` | Invoice ref | Yes | No | Reporting, Documents, Customer Portal (read) | Billing state |

---

## G. Document/Report Events

Per `docs/architecture/reporting-architecture.md` and `docs/architecture/label-architecture.md` — these events **trigger** generation but never represent a mutation of WMS transactional state (CLAUDE.md §14).

| Event | Owning context | Authoritative fact | Triggering source | Payload concept | Consumers | Authoritative for |
|---|---|---|---|---|---|---|
| `LabelRequested` | Labels | A label needs to be printed | Any Category A/B event configured to trigger a label (e.g., `LPNCreated`, `ShipmentDispatched`) | Label type, template ref, target printer/queue | Print Queue/Edge Agent | Fact of the print request, never inventory or order state |
| `DocumentGenerationRequested` | Documents | A document needs to be generated | Any Category A/B event configured to trigger a document (e.g., `GRNCompleted` → GRN document) | Document type, template ref, data source references | Document rendering adapter | Fact of the generation request |
| `ReportScheduledRunTriggered` | Reporting | A scheduled report's generation window has arrived | Schedule configuration (time-triggered, not event-triggered from another context) | Report definition ref, period | Report rendering adapter | Fact of the scheduled trigger |

---

## H. Billing Authoritative-Source Mapping (A13/A14 Applied)

Per `docs/adr/007-event-authority-and-billing.md`, this table is the explicit per-billable-fact mapping the general rule requires. **The full billable-event catalogue is pending B9** — entries below reflect only the billable facts already named in CLAUDE.md §4 (3PL/Billing context); the product owner must confirm/extend this list.

| Billable fact | Authoritative source event | Prohibited duplicate source |
|---|---|---|
| Receiving | `InventoryReceived` (Category A) | `GRNCompleted` (Category B) — must **not** independently trigger a billable receiving event |
| Putaway | `InventoryPutAway` (Category A) | `PutawayCompleted` (Category B) |
| Storage | *(no single triggering event — inherently duration-based)* | **Pending B9** — likely derived from periodic Balance snapshots rather than a single event; mechanism not decided |
| Picking | `InventoryPicked` (Category A) | `PickCompleted` (Category B) |
| Packing | `PackingCompleted` (Category B) — **exception to the general heuristic**, since packing may not always produce an Inventory Transaction | `InventoryPacked` (Category A) — only authoritative on the subset of packing operations that do involve a repack transaction; **this exception must be resolved explicitly in B9**, not left ambiguous |
| Dispatch | `ShipmentDispatched` (Category B) — process-milestone-driven, not inventory-quantity-driven | *(no Category A equivalent exists — dispatch is not itself an Inventory Balance transition)* |
| Returns (receipt) | `InventoryReceived` (Category A, source=return) | `ReturnReceived` (Category B) |
| Returns (disposition-driven, e.g., scrap) | `InventoryAdjusted` (Category A, reason=scrap) | `ReturnDispositionApplied` (Category B) |
| VAS (value-added services) | **Pending B9** — VAS may not touch inventory at all (e.g., re-labeling, kitting without a split/merge); no default heuristic applies cleanly | N/A until B9 resolves |
| Cold storage | **Pending B9** — likely duration-based like Storage, scoped to Cold Chain Zones specifically | N/A until B9 resolves |
| Other contractual services | **Pending B9 entirely — not enumerated** | N/A |

**Explicit statement per instruction:** No final billable-event list is invented here. Entries marked "Pending B9" are placeholders naming the *category* CLAUDE.md already establishes, not a decided mapping. The Packing row's ambiguity is flagged rather than silently resolved, since resolving it either way is itself a business/billing-rules decision, not an architectural one.
