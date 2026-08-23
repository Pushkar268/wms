# Functional Scope

Source: CLAUDE.md §1, §4

This document enumerates the functional scope organized by bounded context, as a companion to `docs/domain/bounded-contexts.md`. It answers "what must the system do," not "how."

## 1. Master Data

Organization, Tenant, Customer, Supplier, Warehouse, Zone, Location, Dock, Door, Equipment, Product, UOM, Packaging, Lot, Batch, Serial number, Inventory attributes.

## 2. Inbound

Purchase Order, ASN, Appointment, Vehicle arrival, Dock assignment, Receiving, Pre-tally, Quality inspection, GRN, LPN/HU creation, Putaway.

## 3. Inventory

Inventory balance, Inventory transaction, LPN/HU, Pallet, Lot/batch, Serial, Allocation, Reservation, Holds, Quarantine, Inventory adjustment, Cycle counting, Stock transfer, Replenishment, FEFO/FIFO rules, Expiry management.

## 4. Outbound

Sales order, Customer order, Wave, Allocation, Pick task, Picking, Replenishment, Packing, Cartonization, Shipping, Loading, Dispatch, Manifest.

## 5. Yard

Yard, Gate, Vehicle, Trailer, Appointment, Dock, Loading/unloading, Yard movement.

## 6. 3PL

Customer account, Contracts, SLA, Service rules, VAS (value-added services), Customer-specific configuration, Billing rules, Rate cards.

## 7. Cold Chain

Temperature zones, Temperature ranges, Temperature sensors, Temperature readings, Excursions, Alerts, Quarantine, Product/lot impact analysis, Cold-chain audit trail.

## 8. Automation

AGV, AMR, Conveyor, Sorter, WCS, PLC, Automation tasks, Device status, Device events.

## 9. Integration

REST, SOAP, GraphQL (where justified), EDI, SFTP, CSV, XML, JSON, Webhooks, Message queues, ERP adapters, Integration monitoring, Retry, Dead-letter handling, Idempotency.

## 10. Reporting

Customer reports, Operational reports, Management reports, Scheduled reports, Report subscriptions, Report exports, Report delivery.

## 11. Documents

Pre-tally sheet, Picking slip, Putaway sheet, GRN, Packing slip, Loading sheet, Dispatch manifest, Cycle count sheet, Document repository, Document versioning.

## 12. Labels

Pallet label, LPN label, Carton label, Shipping label, Product label, SSCC, GS1, Barcode, QR, DataMatrix, ZPL, Thermal printing, Print queues.

## 13. Billing

Storage, Receiving, Putaway, Picking, Packing, Dispatch, VAS, Returns, Cold storage, Customer-specific billing rules, Rate cards, Invoice generation.

## 14. Customer Portal (assumption of scope, per CLAUDE.md §1 "Customer portal")

CLAUDE.md names "Customer portal" as required scope but does not detail its functionality. Based on the contexts above, the portal is assumed to expose, per-customer and tenant-isolated:

- Inventory visibility (balances, lots, holds)
- Order visibility and status (inbound ASNs, outbound orders)
- Report access and subscriptions
- Document access (GRN, packing slip, dispatch manifest, invoices)
- Billing/invoice visibility

**Unresolved decision:** Whether the portal supports order creation/editing (write access) or is read-only, and which roles/features it exposes, requires product approval.

## 15. Cross-Cutting Functional Requirements

These apply across all contexts above, per CLAUDE.md §5–§29:

- Multi-tenant isolation at every layer
- Configuration-driven customer-specific behavior (no hard-coded branching)
- ERP/IoT/automation/reporting/label engine independence via adapters
- Idempotent handling of external and retried operations
- Full inventory traceability (Product → Lot/Batch → Serial → LPN/HU → Pallet → Location → Warehouse → Tenant)
- Configurable FIFO/FEFO/LIFO and expiry/quality-based allocation
- Auditability of all business-critical operations
- Observability (logging, metrics, tracing, correlation IDs) for all integrations
