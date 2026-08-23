# WMS - Warehouse Management System

## 1. Product Vision

This repository contains an enterprise-grade Warehouse Management System (WMS) designed to support:

- 3PL warehouse operations
- Multiple tenants/customers
- Multiple warehouses per tenant/customer
- Ambient, chilled, frozen, and configurable cold-storage environments
- General warehousing
- Retail, FMCG, food, pharma, manufacturing, and other warehouse use cases
- ERP integration from modern and legacy systems
- EDI, API, SFTP, file-based, and event-driven integrations
- IoT devices and industrial automation
- AGV/AMR
- Conveyor systems
- WCS/PLC integrations
- Barcode/RFID devices
- Operational documents
- Customer reports
- Labels and thermal printing
- 3PL billing
- Customer portal
- Auditability and compliance

The product should be capable of evolving into an enterprise WMS comparable in scope to established commercial WMS platforms.

---

# 2. Core Architectural Principle

The WMS core must remain independent from external systems.

The following must be implemented through well-defined APIs, events, adapters, providers, or integration boundaries:

- ERP integrations
- EDI
- SFTP/file integrations
- IoT
- Temperature sensors
- AGV
- AMR
- Conveyor
- Sorter
- PLC
- WCS
- RFID
- Printers
- Reporting engines
- Label engines
- Email providers
- Customer-specific integrations

Changing an external technology must NOT require changes to core warehouse transaction logic.

Example:

ERP A -> Integration Adapter -> Canonical WMS Model

ERP B -> Integration Adapter -> Canonical WMS Model

Legacy ERP -> Integration Adapter -> Canonical WMS Model

The WMS core must not contain ERP-specific business logic.

---

# 3. Architecture Philosophy

Use:

- Domain-driven design where appropriate
- Clear bounded contexts
- Modular architecture
- Clean architecture principles
- API-first design
- Event-driven integration where appropriate
- Strong separation of domain, application, infrastructure, and presentation concerns
- Dependency inversion
- Configuration over customer-specific code

Do NOT introduce microservices merely because they are fashionable.

Start with a well-structured modular architecture unless there is a concrete operational reason to extract a service.

Services may be extracted later when justified by:

- independent scaling
- deployment independence
- fault isolation
- integration boundaries
- workload characteristics
- organizational ownership

---

# 4. WMS Core Bounded Contexts

The initial domain should be organized around clear business capabilities.

Expected contexts include:

## Master Data

- Organization
- Tenant
- Customer
- Supplier
- Warehouse
- Zone
- Location
- Dock
- Door
- Equipment
- Product
- UOM
- Packaging
- Lot
- Batch
- Serial number
- Inventory attributes

## Inbound

- Purchase Order
- ASN
- Appointment
- Vehicle arrival
- Dock assignment
- Receiving
- Pre-tally
- Quality inspection
- GRN
- LPN/HU creation
- Putaway

## Inventory

- Inventory balance
- Inventory transaction
- LPN/HU
- Pallet
- Lot/batch
- Serial
- Allocation
- Reservation
- Holds
- Quarantine
- Inventory adjustment
- Cycle counting
- Stock transfer
- Replenishment
- FEFO/FIFO rules
- Expiry management

## Outbound

- Sales order
- Customer order
- Wave
- Allocation
- Pick task
- Picking
- Replenishment
- Packing
- Cartonization
- Shipping
- Loading
- Dispatch
- Manifest

## Yard

- Yard
- Gate
- Vehicle
- Trailer
- Appointment
- Dock
- Loading/unloading
- Yard movement

## 3PL

- Customer account
- Contracts
- SLA
- Service rules
- VAS
- Customer-specific configuration
- Billing rules
- Rate cards

## Cold Chain

- Temperature zones
- Temperature ranges
- Temperature sensors
- Temperature readings
- Excursions
- Alerts
- Quarantine
- Product/lot impact analysis
- Cold-chain audit trail

## Automation

- AGV
- AMR
- Conveyor
- Sorter
- WCS
- PLC
- Automation tasks
- Device status
- Device events

## Integration

- REST
- SOAP
- GraphQL where justified
- EDI
- SFTP
- CSV
- XML
- JSON
- Webhooks
- Message queues
- ERP adapters
- Integration monitoring
- Retry
- Dead-letter handling
- Idempotency

## Reporting

- Customer reports
- Operational reports
- Management reports
- Scheduled reports
- Report subscriptions
- Report exports
- Report delivery

## Documents

- Pre-tally sheet
- Picking slip
- Putaway sheet
- GRN
- Packing slip
- Loading sheet
- Dispatch manifest
- Cycle count sheet
- Document repository
- Document versioning

## Labels

- Pallet label
- LPN label
- Carton label
- Shipping label
- Product label
- SSCC
- GS1
- Barcode
- QR
- DataMatrix
- ZPL
- Thermal printing
- Print queues

## Billing

- Storage
- Receiving
- Putaway
- Picking
- Packing
- Dispatch
- VAS
- Returns
- Cold storage
- Customer-specific billing rules
- Rate cards
- Invoice generation

---

# 5. Multi-Tenant / 3PL Requirements

Multi-tenancy is a first-class requirement.

The system must support structures such as:

Platform
  -> 3PL Organization
      -> Customer
          -> Warehouse
              -> Zones
                  -> Locations

A customer must never be able to access another customer's data.

Tenant isolation must be enforced at:

- API layer
- application/service layer
- database layer where appropriate
- authorization layer
- background jobs
- events
- reports
- file/document access
- integrations

Never rely only on frontend filtering for tenant security.

Every data access path must consider tenant context.

---

# 6. Configuration Over Custom Code

Customer-specific behavior should be implemented using:

- configuration
- rules
- workflows
- templates
- mappings
- feature flags
- rate cards
- integration configuration
- document templates
- label templates

Avoid:

if customer == "CUSTOMER_A"

or other hard-coded customer-specific branches.

If a customer requires unique behavior, first determine whether the behavior belongs in:

- configuration
- rule engine
- workflow
- adapter
- plugin/provider
- extension point

---

# 7. ERP and Integration Architecture

The WMS must be ERP agnostic.

Never put SAP, Oracle, Microsoft Dynamics, or legacy ERP-specific logic directly inside WMS domain services.

Use:

External System
    ->
Integration Adapter
    ->
Canonical Integration Model
    ->
WMS Application Layer
    ->
WMS Domain

The same principle applies to outbound WMS events.

All external integrations must consider:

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

Integration failures must not corrupt warehouse transactions.

---

# 8. IoT and Automation Architecture

IoT and automation must not be embedded directly into WMS domain logic.

Use adapters/providers/gateways.

Example:

Temperature Sensor
    ->
IoT Gateway
    ->
Device Integration Layer
    ->
Event/Telemetry Platform
    ->
Cold Chain Application
    ->
WMS

Example:

WMS Task
    ->
Automation Interface
    ->
WCS/AGV Adapter
    ->
Physical Equipment

The WMS must not depend directly on a specific AGV vendor, PLC vendor, conveyor vendor, or sensor manufacturer.

---

# 9. Event-Driven Design

Use domain events and integration events where they provide clear value.

Examples:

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

Distinguish carefully between:

- domain events
- application events
- integration events

External consumers must not be coupled directly to internal domain objects.

---

# 10. Idempotency

All external commands and integration handlers must consider duplicate delivery.

Examples:

- duplicate ASN
- duplicate receiving message
- duplicate shipment message
- duplicate inventory update
- duplicate webhook
- duplicate ERP response
- duplicate automation response

Operations that may be retried must be designed to be idempotent where appropriate.

---

# 11. Inventory Integrity

Inventory correctness is one of the highest-priority requirements.

Inventory transactions must be:

- atomic
- auditable
- traceable
- concurrency safe

Never modify inventory balances without creating the appropriate transaction/audit record.

Support traceability across:

Product
-> Lot/Batch
-> Serial where applicable
-> LPN/HU
-> Pallet
-> Location
-> Warehouse
-> Customer/Tenant

Inventory operations must be tested for concurrent users and competing allocations.

---

# 12. FEFO / FIFO / Expiry

The system must support configurable inventory allocation strategies including:

- FIFO
- FEFO
- LIFO only where explicitly configured
- customer-specific allocation rules
- lot restrictions
- expiry rules
- shelf-life requirements
- quality status
- quarantine status

Do not assume all warehouses use the same allocation strategy.

---

# 13. Cold Store

Cold storage must be modeled as a configurable capability, not as a separate hard-coded WMS.

Support configurable temperature zones such as:

- Ambient
- Chilled
- Frozen
- Deep Frozen
- Pharmaceutical
- Custom ranges

Temperature rules must support:

- minimum temperature
- maximum temperature
- duration threshold
- warning threshold
- critical threshold

A temperature excursion should be able to identify potentially affected:

- warehouse
- zone
- location
- LPN
- pallet
- product
- lot
- inventory

---

# 14. Reporting and Documents

Reports and operational documents must not contain business transaction logic.

Use a reporting/document abstraction.

Customer Reports include:

- inventory
- stock aging
- SLA
- billing
- cold chain
- operations
- activity
- customer-specific reports

Operational Documents include:

- pre-tally sheet
- picking slip
- putaway sheet
- GRN
- packing slip
- loading sheet
- dispatch manifest
- cycle count sheet

Reports/documents must support:

- preview
- PDF
- XLSX
- CSV
- printing
- email
- scheduled delivery
- report history
- document repository

Report generation must not change WMS transaction state.

---

# 15. Label Architecture

Labels are a specialized printing capability.

Keep label generation separate from normal reporting.

Support:

- pallet labels
- LPN labels
- carton labels
- shipping labels
- SSCC
- GS1
- barcode
- QR
- DataMatrix
- ZPL
- thermal printers

Label generation must be template driven.

The system should support printer routing such as:

Warehouse
-> Zone
-> Printer

and:

Document/Label
-> Print Queue
-> Edge/Print Agent
-> Physical Printer

---

# 16. Security

Security is mandatory.

Use established authentication and authorization mechanisms.

Support where required:

- RBAC
- ABAC where justified
- SSO
- OAuth/OIDC
- SAML where required
- API authentication
- service-to-service authentication
- secret management
- encryption
- audit logs

Never expose tenant data across authorization boundaries.

Never commit secrets, tokens, passwords, API keys, certificates, or private credentials.

---

# 17. Auditability

Important business operations must be auditable.

Audit information should include, where appropriate:

- who
- what
- when
- tenant
- warehouse
- previous value
- new value
- source
- correlation ID
- reason

Examples:

- inventory adjustments
- receiving changes
- allocation
- picking
- shipment changes
- master data changes
- billing changes
- configuration changes
- user/role changes
- integration activity

Audit records should not be casually deleted.

---

# 18. API Standards

APIs must be:

- versioned
- documented
- consistent
- secure
- idempotent where appropriate
- backward compatible where possible

Do not expose internal database entities directly as public API contracts.

Use explicit request/response DTOs or equivalent contracts.

External API contracts should be treated as products and evolved carefully.

---

# 19. Database Principles

Database design must reflect the domain.

Do not create one enormous generic table to represent unrelated warehouse concepts.

Use:

- proper foreign keys where appropriate
- indexes based on actual access patterns
- unique constraints
- transactional integrity
- optimistic/pessimistic concurrency where appropriate
- migrations
- audit strategy
- tenant-aware indexing

Never modify production database structure manually without a migration.

---

# 20. Testing Requirements

Business-critical functionality must have automated tests.

Testing should include:

- unit tests
- integration tests
- API tests
- contract tests
- end-to-end tests
- concurrency tests
- multi-tenant isolation tests
- integration failure tests
- retry/idempotency tests
- inventory integrity tests
- performance tests

Important warehouse scenarios must be represented as executable tests.

Do not consider a feature complete merely because the UI works.

---

# 21. Observability

Production systems must provide:

- structured logging
- metrics
- tracing where appropriate
- correlation IDs
- integration monitoring
- job monitoring
- error tracking
- health checks

Every external integration should be diagnosable.

A support user should be able to determine:

Request
-> WMS
-> Integration
-> External System
-> Response

using correlation information.

---

# 22. Error Handling

Never silently swallow errors.

Errors should be:

- logged
- classified
- observable
- actionable

External integration failures should support appropriate retry strategies.

Do not retry non-idempotent operations blindly.

---

# 23. Background Jobs

Background processing should be designed for:

- retry
- idempotency
- monitoring
- cancellation where appropriate
- dead-letter handling
- failure recovery

Examples:

- report generation
- scheduled reports
- email delivery
- ERP synchronization
- EDI processing
- IoT processing
- billing
- document generation

---

# 24. Development Workflow

Before implementing a significant feature:

1. Understand the business requirement.
2. Identify the bounded context.
3. Identify affected domain objects.
4. Identify integration boundaries.
5. Identify security/tenant implications.
6. Identify database changes.
7. Identify API changes.
8. Identify events.
9. Identify tests.
10. Implement the smallest correct change.
11. Run tests.
12. Review architecture impact.
13. Update documentation.

Do not immediately start coding when a requirement is ambiguous.

Ask focused clarification questions when necessary.

---

# 25. Architecture Decision Records

Significant technology and architecture decisions must be documented as ADRs.

Examples:

- database selection
- frontend framework
- backend framework
- messaging platform
- cache
- object storage
- authentication
- reporting engine
- label engine
- IoT protocol
- integration framework
- deployment architecture

Do not silently make major architectural decisions during feature implementation.

---

# 26. Technology Selection Rule

Do not assume technologies before architecture has been evaluated.

When selecting a technology:

- explain the problem
- identify alternatives
- evaluate operational impact
- evaluate licensing
- evaluate scalability
- evaluate maintenance
- evaluate integration capability
- evaluate vendor lock-in
- document the decision

Prefer mature, well-supported technologies for core WMS functionality.

---

# 27. Cloud and On-Premise

The architecture should support deployment in:

- cloud
- private cloud
- on-premise
- hybrid environments

Do not assume that every warehouse has continuous internet connectivity.

Edge capabilities may be required for:

- printers
- scanners
- IoT
- automation
- local integrations

---

# 28. Do Not Overengineer

Do not introduce:

- unnecessary microservices
- unnecessary abstractions
- unnecessary frameworks
- unnecessary event buses
- unnecessary distributed transactions

Solve the business problem with the simplest architecture that satisfies the requirements.

However, do not compromise:

- tenant isolation
- inventory integrity
- auditability
- security
- integration boundaries
- extensibility

---

# 29. Definition of Done

A significant feature is not complete until:

- business logic is implemented
- authorization is implemented
- tenant isolation is verified
- database migrations exist
- APIs are documented
- events are documented where applicable
- automated tests exist
- error handling exists
- audit requirements are addressed
- observability is addressed
- documentation is updated

---

# 30. Claude Code Working Rules

Claude Code must:

1. Read CLAUDE.md before making architectural changes.
2. Inspect the existing repository before creating new structures.
3. Reuse existing abstractions when appropriate.
4. Avoid duplicating business logic.
5. Avoid hard-coded customer-specific behavior.
6. Avoid ERP-specific logic inside WMS core.
7. Avoid device-specific logic inside WMS core.
8. Avoid modifying unrelated modules.
9. Prefer small, reviewable changes.
10. Write tests for business-critical behavior.
11. Explain significant architectural decisions.
12. Never commit secrets.
13. Never disable security checks merely to make tests pass.
14. Never remove tests simply because they fail after a change.
15. Never hide errors.
16. Preserve backward compatibility unless a breaking change is explicitly approved.
17. Before major implementation, identify the affected bounded contexts.
18. When requirements conflict with this document, stop and explain the conflict rather than silently violating the architecture.

---

# 31. Current Project Status

The repository is currently at the architecture initialization stage.

No production technology stack has been approved yet.

Do not generate the complete application until the architecture and technology decisions have been documented and approved.

The immediate objective is to establish:

1. Product requirements
2. Domain model
3. Bounded contexts
4. Architecture
5. Technology decisions
6. Database strategy
7. Integration strategy
8. Security model
9. Development standards
10. Testing strategy

After these are established, implementation can proceed incrementally.

---

# 32. Primary Product Principle

The WMS must be extensible without changing its core warehouse transaction logic.

The following should be replaceable independently:

- ERP
- EDI provider
- IoT platform
- temperature sensors
- AGV vendor
- AMR vendor
- conveyor/WCS
- PLC
- reporting engine
- label engine
- email provider
- storage provider
- authentication provider
- customer-specific integrations

The core WMS should operate against stable internal contracts and domain concepts.

This principle must guide all future implementation decisions.