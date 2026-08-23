# Operational Document Catalogue

Source: `docs/architecture/reporting-architecture.md`, CLAUDE.md §4 (Documents), §14. Every document below is a read model/projection built from committed state — **no document or report may mutate WMS transaction state** (CLAUDE.md §14, enforced architecturally per `docs/architecture/reporting-architecture.md` §3).

**Conventions:** "Transactional" documents are generated at a specific workflow moment (e.g., GRN at receipt completion) and are typically retained as a fixed historical record (versioned, per `docs/architecture/reporting-architecture.md` §6). "Asynchronous" documents are generated on demand or on a schedule, reflecting current/point-in-time state, and are not necessarily tied to one workflow event.

---

## Inbound

| Document | Source context | Read model | Transactional/Async | Output formats | Print/Email/Download | Tenant/customer access | Audit requirements |
|---|---|---|---|---|---|---|---|
| Pre-tally sheet | Inbound | Pre-Tally record + expected ASN lines | Transactional (generated at Pre-Tally start) | PDF, print | Print (warehouse floor), download | Warehouse-internal (not customer-facing) | Standard operational audit — generation logged, not independently versioned beyond the source Pre-Tally record |
| Receiving sheet | Inbound | Receiving Session + GRN-in-progress lines | Transactional | PDF, print | Print, download | Warehouse-internal | Standard operational audit |
| GRN | Inbound | Completed GRN record | Transactional (generated at GRN completion) | PDF, download | Print, email, download; customer portal access | Customer-scoped (the goods' owner); Warehouse-internal | Full audit (CLAUDE.md §17) — GRN is a compliance-relevant document, retained per document repository versioning |
| Putaway sheet | Inbound | Putaway Task + confirmed Location | Transactional | PDF, print | Print (warehouse floor) | Warehouse-internal | Standard operational audit |
| Discrepancy report | Inbound | Pre-Tally vs. ASN vs. GRN variance | Async (generated on demand or scheduled) | PDF, CSV, XLSX | Download, email, scheduled delivery | Customer-scoped, Warehouse-internal | Full audit — discrepancies are audit-relevant for billing and claims |

## Inventory

| Document | Source context | Read model | Transactional/Async | Output formats | Print/Email/Download | Tenant/customer access | Audit requirements |
|---|---|---|---|---|---|---|---|
| Stock report | Inventory (read model) | Inventory Balance projection | Async | PDF, CSV, XLSX | Download, email, scheduled delivery | Customer-scoped | Standard — report generation itself is not a compliance event; underlying data is already audited via Inventory Transactions |
| Inventory movement report | Inventory (read model) | Inventory Transaction ledger, filtered | Async | CSV, XLSX | Download, scheduled delivery | Customer-scoped | Standard |
| Cycle count sheet | Inventory | Cycle Count session + Location/Product scope | Transactional (generated at count initiation) | PDF, print | Print (handheld/RF), download | Warehouse-internal | Full audit — cycle count results feed Inventory Adjustments (CLAUDE.md §17) |
| Hold/quarantine report | Inventory (read model) | Hold/Quarantine records, active and historical | Async | PDF, CSV | Download, scheduled delivery | Customer-scoped, Quality-Compliance Officer role | Full audit — quarantine status is compliance-relevant |
| Traceability report | Inventory (read model) | Full genealogy chain: Product → Lot/Batch → Serial → LPN/HU → Pallet → Location → Warehouse → Customer/Tenant (CLAUDE.md §11) | Async | PDF, CSV | Download, email | Customer-scoped, Quality-Compliance Officer role | Full audit — this is the report a recall/compliance investigation depends on; relies on the genealogy invariants in `docs/domain/domain-invariants.md` §7/11/12 actually holding |

## Outbound

| Document | Source context | Read model | Transactional/Async | Output formats | Print/Email/Download | Tenant/customer access | Audit requirements |
|---|---|---|---|---|---|---|---|
| Picking slip | Outbound | Pick Task(s) for a Wave/Order | Transactional (generated at Wave release / task creation) | PDF, print | Print (warehouse floor/RF) | Warehouse-internal | Standard operational audit |
| Packing slip | Outbound | Confirmed Packing content | Transactional (generated at Packing completion) | PDF, print, download | Print, download; customer portal access | Customer-scoped | Full audit — packing slip often accompanies the physical shipment and is a customer-facing record |
| Staging sheet | Outbound | Staged Shipment content | Transactional | PDF, print | Print (warehouse floor) | Warehouse-internal | Standard operational audit |
| Loading sheet | Yard (source of Loading activity) / Outbound (Shipment context) | Loading/Unloading record + Shipment reference | Transactional | PDF, print | Print (warehouse floor) | Warehouse-internal | Standard operational audit |
| Shipment manifest | Outbound | Completed Shipment + Dispatch confirmation | Transactional (generated at/after Dispatch) | PDF, download | Print, email, download; carrier-facing | Customer-scoped, external carrier | Full audit — manifest is a carrier-facing legal/compliance document |
| Dispatch document | Outbound | Dispatch confirmation | Transactional | PDF, download | Print, email, download | Customer-scoped | Full audit |

## Returns

| Document | Source context | Read model | Transactional/Async | Output formats | Print/Email/Download | Tenant/customer access | Audit requirements |
|---|---|---|---|---|---|---|---|
| Return receipt | Inbound (Returns workflow) | Received Return Authorization lines | Transactional | PDF, download | Print, email, download; customer portal access | Customer-scoped | Full audit |
| Inspection report | Inbound (Returns workflow) | Return Inspection outcome | Transactional | PDF, download | Download, email | Customer-scoped, Quality-Compliance Officer role | Full audit |
| Disposition report | Outbound/Returns workflow | Return Authorization disposition decision | Transactional | PDF, download | Download, email | Customer-scoped | Full audit — disposition decisions are compliance-relevant, especially for scrap/repair outcomes |
| RTV document | Outbound (RTV lifecycle, **pending B8**) | RTV Shipment content | Transactional | PDF, download | Print, email, download; supplier-facing | Customer-scoped (goods owner remains the Customer even though destination is a Supplier — per `docs/domain/lifecycle-specifications.md` §7 note) | Full audit |

## Cold Chain

| Document | Source context | Read model | Transactional/Async | Output formats | Print/Email/Download | Tenant/customer access | Audit requirements |
|---|---|---|---|---|---|---|---|
| Temperature report | Cold Chain (read model) | Temperature Reading time-series | Async | PDF, CSV | Download, scheduled delivery | Customer-scoped (for their affected inventory), Quality-Compliance Officer | Standard — underlying Readings are high-volume telemetry, not individually audit-critical, but the report generation for a compliance purpose should itself be logged |
| Excursion report | Cold Chain | Excursion record(s) | Async / Transactional (generated at Excursion closure, or on demand) | PDF, CSV | Download, email, scheduled delivery | Customer-scoped, Quality-Compliance Officer | Full audit |
| Impact-analysis report | Cold Chain | Persisted Impact Analysis record (A15, prior register) | Transactional (reflects a specific, retained analysis run) | PDF, download | Download, email; regulatory/audit-facing | Customer-scoped, Quality-Compliance Officer, Auditor role | Full audit — this is the primary audit-evidence document for cold-chain compliance; retention duration is **pending B10** |
| Compliance report | Cold Chain (aggregated read model) | Excursions + Impact Analyses + Quarantine/Release actions over a period | Async | PDF, CSV | Download, scheduled delivery | Customer-scoped, Quality-Compliance Officer, Auditor role | Full audit |

## 3PL

| Document | Source context | Read model | Transactional/Async | Output formats | Print/Email/Download | Tenant/customer access | Audit requirements |
|---|---|---|---|---|---|---|---|
| Storage billing report | 3PL/Billing (read model) | Billable Events (storage category — **pending B9**) | Async | PDF, CSV, XLSX | Download, scheduled delivery | Customer-scoped | Full audit — billing-relevant |
| Handling/VAS report | 3PL/Billing (read model) | Billable Events (handling/VAS categories — **pending B9**) | Async | PDF, CSV, XLSX | Download, scheduled delivery | Customer-scoped | Full audit |
| SLA report | 3PL (read model) | SLA definitions (not yet entity-defined, per `docs/domain/domain-decisions.md` prior review) vs. actual operational performance | Async | PDF, CSV | Download, scheduled delivery | Customer-scoped, Billing Administrator | Full audit — **depends on SLA entity definition, an open gap noted in the prior domain review** |
| Customer statement | 3PL/Billing (read model) | Invoice(s) + Billable Event detail for a period | Async | PDF, CSV | Download, email, scheduled delivery; customer portal access | Customer-scoped | Full audit |
| Invoice support report | 3PL/Billing (read model) | Billable Event → Invoice Line traceability, per Billable fact (per §H of `docs/architecture/event-catalogue.md`) | Async | PDF, CSV | Download, email | Customer-scoped, Billing Administrator | Full audit — this report's correctness is entirely dependent on the B9 authoritative-source mapping being resolved and correctly implemented |

---

## Cross-Cutting Requirements

- **No mutation:** Every document above is generated *from* already-committed state (CLAUDE.md §14); no document generation process is a precondition for, or side effect that alters, any WMS transaction.
- **Tenant/customer scoping:** Every document generation, delivery, and stored-history access enforces the same tenant/customer isolation rules as any other data access path (`docs/architecture/multi-tenancy.md` §3, specifically naming "reports" and "file/document access" as independent enforcement layers).
- **Document repository/versioning:** All transactional documents (GRN, packing slip, manifest, dispatch document, return receipt, inspection report, disposition report, RTV document, impact-analysis report) are retained with versioning in the document repository (`docs/architecture/reporting-architecture.md` §6), supporting reprint/regeneration without recomputation and preserving the historical record of what was actually issued at a point in time.
- **Delivery capabilities:** Preview, PDF, XLSX/CSV, printing, email, scheduled delivery, report history — per `docs/architecture/reporting-architecture.md` §4 — apply uniformly; the table above notes only the subset most relevant per document (e.g., a warehouse-floor picking slip is unlikely to need scheduled email delivery, but the capability isn't architecturally precluded).
- **Template-driven:** All documents are template-driven per CLAUDE.md §6/`docs/architecture/reporting-architecture.md` §5 — a customer requiring a different GRN layout is a template configuration, never customer-specific code.
