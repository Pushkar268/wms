# Label Architecture

Source: CLAUDE.md §1, §2, §4 (Labels), §15, §32

## 1. Principle

Labels are a specialized printing capability, kept architecturally separate from normal reporting (CLAUDE.md §15) even though both share the "template-driven, externally rendered" pattern described in `docs/architecture/reporting-architecture.md`. Label engines are external, replaceable components integrated via adapters (CLAUDE.md §2, §32), never embedded in core WMS domain logic.

## 2. Why Labels Are Separate From Reporting (CLAUDE.md §15)

Labels differ from reports/documents in ways that justify a distinct bounded context and adapter surface:

- Output format is highly specialized (ZPL and similar thermal-printer languages, fixed physical dimensions) rather than general-purpose document formats (PDF/XLSX/CSV).
- Delivery target is a physical thermal printer at a specific warehouse location, not email/portal/preview.
- Timing is typically real-time/synchronous to a warehouse operation (e.g., print an LPN label the moment an LPN is created), not scheduled/batch like most reports.
- Content standards are barcode/symbology-specific (SSCC, GS1, barcode, QR, DataMatrix) with strict encoding correctness requirements.

## 3. Scope (CLAUDE.md §4, §15, verbatim)

- pallet labels
- LPN labels
- carton labels
- shipping labels
- product labels
- SSCC (Serial Shipping Container Code)
- GS1 (barcode standards)
- barcode
- QR
- DataMatrix
- ZPL (Zebra Programming Language, or equivalent thermal print languages)
- thermal printers
- print queues

## 4. Label Generation Pattern

**Consistency note (see `docs/domain/bounded-contexts.md` §6):** `LPNCreated` is Inventory's own post-commit event, published only after Inventory's `RecordReceipt` command (called by Inbound) has committed the LPN/HU instance — Inventory owns LPN/HU instances, not Inbound. This was already the correct attribution in this document and required no change; it is restated here for traceability with the corrected domain model.

```
Core Bounded Context (Inventory: LPNCreated, published after RecordReceipt commits; Outbound: ShipmentReady; etc.)
    │  (LabelRequested event or direct application-layer request — see event-architecture.md)
    ▼
Label Bounded Context
    │  (template resolution: which label template applies, per tenant/customer/warehouse/label-type config)
    ▼
Label Rendering Adapter  (vendor-specific: ZPL generation or other, replaceable)
    │
    ▼
Print Routing  (see §5)
    │
    ▼
Physical Thermal Printer
```

`LabelRequested` is explicitly named as an example event in CLAUDE.md §9, confirming label generation is event-driven from core contexts rather than embedded in them.

## 5. Printer Routing (CLAUDE.md §15, verbatim)

Two routing concepts are specified:

**Location-based routing:**
```
Warehouse
  -> Zone
      -> Printer
```

**Print pipeline:**
```
Document/Label
  -> Print Queue
      -> Edge/Print Agent
          -> Physical Printer
```

The **Edge/Print Agent** is significant: it implies a local, on-premise component responsible for actually dispatching print jobs to physical printers, decoupled from the core WMS (which may be cloud-hosted). This is consistent with CLAUDE.md §27's requirement that not every warehouse has continuous connectivity — printing must be able to happen locally even if the core WMS is remote, provided the print job has already reached the local Print Queue/Edge Agent.

## 6. Template-Driven Generation (CLAUDE.md §15, §6)

Label generation must be template driven. A customer requiring a different label layout, additional fields, or a different barcode symbology is satisfied through label template configuration — never through customer-specific code branches (CLAUDE.md §6).

## 7. Tenant Isolation

Label templates, print queue assignments, and printer routing configuration are tenant/customer/warehouse-scoped, consistent with CLAUDE.md §5's requirement that every data access path consider tenant context — including physical output like labels, which must never be misrouted to the wrong warehouse/zone printer or contain another customer's data.

## 8. Replaceable Engine Principle (CLAUDE.md §32)

The label engine is named explicitly in CLAUDE.md §32 as a component that must be independently replaceable. The Label bounded context owns template resolution and label-content assembly (vendor-neutral); the Label Rendering Adapter owns translation to a specific print language/protocol (e.g., ZPL) and is the only layer aware of a specific printer technology.

## 9. Unresolved Decisions

- Specific label rendering/print technology and Edge/Print Agent implementation — see `architecture-decisions-pending.md`.
- Print Queue technology (message queue, dedicated print spooler, or both) — relates to the message broker decision in `architecture-decisions-pending.md`.
- Label template format and template management/versioning approach.
- Failure/retry behavior for a print job that fails at the physical printer (paper out, printer offline) — requires operational input.
- Whether label rendering (ZPL generation) happens centrally (core WMS) and only dispatch happens at the edge, or whether rendering itself happens at the Edge/Print Agent for offline resilience — not yet decided; has implications for the offline/edge architecture referenced in `system-architecture.md` §4.
