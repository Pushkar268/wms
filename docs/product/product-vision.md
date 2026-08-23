# Product Vision

Source: CLAUDE.md §1 (Product Vision), §31 (Current Project Status)

## 1. Purpose

This repository implements an enterprise-grade Warehouse Management System (WMS) intended to support 3PL and general warehousing operations at a scope comparable to established commercial WMS platforms.

## 2. Product Scope (from CLAUDE.md)

The WMS must support:

- 3PL warehouse operations
- Multiple tenants/customers
- Multiple warehouses per tenant/customer
- Ambient, chilled, frozen, and configurable cold-storage environments
- General warehousing
- Retail, FMCG, food, pharma, manufacturing, and other warehouse use cases
- ERP integration from modern and legacy systems
- EDI, API, SFTP, file-based, and event-driven integrations
- IoT devices and industrial automation (AGV/AMR, conveyor, WCS/PLC)
- Barcode/RFID devices
- Operational documents
- Customer reports
- Labels and thermal printing
- 3PL billing
- Customer portal
- Auditability and compliance

## 3. Actors and User Roles

CLAUDE.md does not enumerate specific user roles. The following role set is derived from the functional scope and is marked as an **assumption** pending product approval.

| Role (assumption) | Description |
|---|---|
| Platform Administrator | Manages the platform, 3PL organizations, global configuration. |
| 3PL Operations Manager | Manages warehouses, customers, contracts, SLAs on behalf of the 3PL. |
| Warehouse Manager | Manages a single warehouse's operations, staffing, layout. |
| Warehouse Supervisor | Oversees shift-level inbound/outbound/inventory operations. |
| Warehouse Operator | Executes receiving, putaway, picking, packing, loading, cycle counts (typically via handheld/RF device). |
| Yard/Dock Coordinator | Manages appointments, gate check-in/out, dock assignment, trailer movement. |
| Inventory Controller | Manages adjustments, cycle counts, quarantine, holds, lot/serial control. |
| Quality/Compliance Officer | Manages inspections, cold-chain excursions, quarantine decisions, compliance reporting. |
| Billing Administrator | Manages rate cards, billing rules, invoice generation and review. |
| Customer (Portal User) | Views own inventory, orders, reports, and documents through the customer portal — never another customer's data. |
| Integration/System Account | Non-human actor representing ERP, EDI, IoT, or automation system integrations. |
| Auditor | Read-only access to audit trails, compliance records, and historical transactions. |

**Unresolved decision:** Final role list, role hierarchy, and whether roles are global, tenant-scoped, or warehouse-scoped requires product/business approval. See `docs/architecture/security-architecture.md`.

## 4. Product Principle

Per CLAUDE.md §32, the WMS must be extensible without changing its core warehouse transaction logic. The following must be independently replaceable: ERP, EDI provider, IoT platform, temperature sensors, AGV/AMR vendor, conveyor/WCS, PLC, reporting engine, label engine, email provider, storage provider, authentication provider, and customer-specific integrations.

## 5. Non-Goals (assumption)

The following are **assumed** out of scope unless stated otherwise by the product owner:

- Transportation Management System (TMS) functionality beyond dispatch/manifest generation.
- Full financial/general-ledger accounting (billing generates invoices/data, not GL posting).
- Manufacturing execution system (MES) functionality beyond warehouse-side raw material/finished-goods handling.

**Unresolved decision:** Confirm non-goals with product ownership.

## 6. Current Status

Per CLAUDE.md §31, the project is in the **architecture initialization stage**. No production technology stack is approved. This document set exists to establish product requirements, domain model, bounded contexts, architecture, technology decisions, database strategy, integration strategy, security model, development standards, and testing strategy before implementation begins.
