# Label Catalogue

Source: `docs/architecture/label-architecture.md`, CLAUDE.md §4 (Labels), §15. No label rendering technology or printer vendor is chosen here — this catalogue defines the conceptual label types, their variable data, and the routing/print pipeline they share.

---

## 1. Label Types

| Label | Triggering event (per `docs/architecture/event-catalogue.md`) | Variable data (conceptual) | Symbology/standard | Source context |
|---|---|---|---|---|
| Pallet label | `LPNCreated` (when the created unit is a Pallet) or an explicit pallet-build action | Pallet ID, Customer, Product summary (if single-content per Model A — pending B1/B2 for mixed-content pallets), Warehouse/Location, creation date | SSCC, GS1, barcode | Inventory |
| LPN/HU label | `LPNCreated` | LPN ID, Product, Lot/Batch ref, Serial ref (if applicable), quantity, Customer, Warehouse | GS1, barcode, QR | Inventory |
| Carton label | `PackingCompleted` (per-carton) — Carton is an LPN/HU alias (A3), so this is structurally the same as an LPN/HU label with carton-specific template content | Carton ID (= LPN ID), contents summary, destination Order/Shipment ref, weight/dimensions (if captured — open question per `docs/domain/container-model.md`) | SSCC, GS1, barcode, DataMatrix | Outbound |
| Shipping label | `ShipmentDispatched` (or staged ahead of dispatch) | Shipment ID, carrier, destination address, tracking number (if carrier-integrated, per `docs/architecture/integration-contracts.md`), Customer | GS1, barcode, QR, carrier-specific formats | Outbound |
| Product label | `ProductCreated` / on-demand relabeling | Product SKU, description, Customer, barcode | Code 128, barcode, QR | Master Data |
| Location label | `LocationCreated` / on-demand relabeling (e.g., warehouse re-slotting) | Location code, Zone, Warehouse | Code 128, QR | Master Data |

## 2. Symbology/Standard Reference (no vendor/technology chosen)

| Standard | Used for | Notes |
|---|---|---|
| SSCC (Serial Shipping Container Code) | Pallet, LPN/HU, Carton labels | GS1-administered container identifier standard |
| GS1 | Pallet, LPN/HU, Carton, Shipping, Product labels | General barcode/data-content standard family |
| Code 128 | Product, Location labels | General-purpose linear barcode |
| QR | Product, Location, Shipping labels (increasingly common for mobile-scan workflows) | 2D matrix code |
| DataMatrix | Carton labels (common for small-item/pharma serialization) | 2D matrix code, dense encoding |
| ZPL (or equivalent thermal print language) | Rendering output for all label types | Not a symbology — the print-language layer that encodes the chosen symbology for a specific thermal printer; confined entirely to the Label Rendering Adapter (`docs/architecture/label-architecture.md` §8) |

## 3. Label Template

- **Definition:** A Label Template resolves, per Tenant/Customer/Warehouse/label-type combination, the layout, fields, and symbology used for a given label (CLAUDE.md §6, §15 — template-driven, never customer-specific code).
- **Variable data binding:** Each template declares which fields from the triggering event's payload (per `docs/architecture/event-catalogue.md`) populate the label — e.g., the LPN/HU label template binds `LPNCreated`'s LPN ID, Product, Lot ref fields to specific label positions.
- **Template version:** Every template change produces a new version; a label already printed references the template version active at print time (for reprint-audit purposes — see §7 below), not necessarily the current version.
- **Tenant/customer template isolation:** A Customer requiring a differently formatted label (e.g., additional compliance fields, a different logo) is satisfied by a Customer-scoped template override, never a code branch — the template-resolution step considers Tenant → Customer → Warehouse → label-type, in that specificity order (most-specific override wins; conceptual resolution order, not a finalized algorithm).

## 4. Printer Routing

Per `docs/architecture/label-architecture.md` §5 (verbatim CLAUDE.md §15 structure):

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

- A label's target printer is resolved from the triggering event's Warehouse/Zone context (e.g., an LPN/HU label prints at the receiving Zone's printer, a Shipping label prints at the outbound staging Zone's printer) — the exact resolution rule (single printer per Zone vs. multiple, load-balanced) is not specified here.
- The Edge/Print Agent is a local, on-premise component (per `docs/architecture/label-architecture.md` §5 and `docs/architecture/integration-contracts.md` §2 "Printers") — it dispatches print jobs to physical printers independent of core WMS connectivity, consistent with CLAUDE.md §27's warehouse-connectivity requirement.

## 5. Print Queue

- **Purpose:** Decouples label generation (which may happen centrally) from physical print dispatch (which happens at the edge), and provides a durable buffer so a print request is not lost if the target printer is temporarily unavailable.
- **Retry:** A failed print job (printer offline, paper out, communication error) is retried per a policy not specified here (frequency/backoff technology-dependent); the operator is notified rather than the job being silently dropped (CLAUDE.md §22).
- **Duplicate print protection:** A print job carries an idempotency key (derived from the triggering event's `event_id`) so that a retried or duplicated `LabelRequested` event does not result in two physical labels being printed for the same LPN/Shipment/etc. without explicit reprint authorization (see below).
- **Reprint authorization:** A deliberate reprint (e.g., a damaged label needs replacing) is a distinct, explicitly authorized action — not the same code path as automatic retry-on-failure. Reprint requires an actor and a reason (per the audit requirement below) and is tracked separately from the original print job so the two are never confused in the audit trail.

## 6. Tenant/Customer Template Isolation (Restated as an Enforcement Point)

Label templates, print queue assignments, and printer routing configuration are Tenant/Customer/Warehouse-scoped (`docs/architecture/label-architecture.md` §7, restating `docs/architecture/multi-tenancy.md` §3's "file/document access" enforcement layer applied to physical label output) — a label must never be misrouted to the wrong Warehouse/Zone printer or render another Customer's data. This is a hard platform safety constraint, analogous to Invariant 23 (Customer Segregation) in `docs/domain/domain-invariants.md`, applied to physical print output rather than physical storage.

## 7. Audit

- Every label print (original and reprint) is logged: label type, triggering event reference, template version used, target printer, actor (for manual reprints), timestamp, and outcome (success/failure).
- Reprint specifically requires the authorizing actor and reason to be captured (per §5 above) — this is treated as a business-critical operation under CLAUDE.md §17's general audit requirement, since an uncontrolled reprint capability could be used to duplicate compliance-relevant labels (e.g., a Pallet SSCC label, which should be unique per physical pallet).

## 8. Unresolved / Deferred

- Specific label rendering/print technology and Edge/Print Agent implementation (`docs/adr/architecture-decisions-pending.md`, Label Engine).
- Print Queue technology.
- Exact printer-resolution algorithm within a Zone (single vs. multiple printers, load balancing).
- Reprint authorization role/permission (which roles may reprint which label types).
- Carton label dimension/weight capture — depends on `docs/domain/container-model.md`'s cartonization open question.
- Mixed-content Pallet/LPN label content shape — depends on B1/B2 (`docs/domain/domain-decisions.md`).
