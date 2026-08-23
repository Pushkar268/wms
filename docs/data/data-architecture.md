# Data Architecture

Source: CLAUDE.md §5, §11, §17, §19

## 1. Principle

Database design must reflect the domain (CLAUDE.md §19). The system must not create one enormous generic table to represent unrelated warehouse concepts (CLAUDE.md §19, explicit anti-pattern). Data ownership follows the bounded-context boundaries defined in `docs/domain/bounded-contexts.md` — each context owns its own persistence, and no context reaches directly into another context's tables.

## 2. Data Ownership by Context (Revised)

Per `docs/domain/bounded-contexts.md` (authoritative), each bounded context owns its domain model and, by extension, its persisted data:

- **Master Data** owns Organization/Tenant/Customer/Warehouse/Zone/Location/Product/UOM/Packaging and Product-level tracking *configuration* (lot-trackable, serial-trackable, shelf-life rules, FEFO/FIFO configuration) — it is the authoritative system of record. **Correction:** other contexts may hold their own read-only projections of Master Data attributes for performance, resilience, reporting, and integration purposes; "never duplicated" is too strong a statement and has been replaced by the projection rules in `docs/domain/bounded-contexts.md` §7 (a projection is refreshed from Master Data, never written back to, and never used as the basis for a Master-Data-altering decision).
- **Inventory** owns the Inventory Transaction ledger, the derived Inventory Balance view, and the actual warehouse traceability *instances*: Lot/Batch, Serial, LPN/HU, Pallet, Allocation/Reservation, and Hold/Quarantine. **Correction:** these instance entities were previously implied to belong to whichever context created them (e.g., Inbound for LPN/HU); they are Inventory-owned regardless of which context requested their creation (`docs/domain/bounded-contexts.md` §6).
- **Inbound, Outbound, Yard, Cold Chain, 3PL/Billing** own their respective workflow/intent entities as described in `docs/domain/domain-model.md` (e.g., Outbound owns Order/Order Line/Wave — fulfillment *intent* — not the Allocation/Reservation record itself, which Inventory owns; see `docs/domain/bounded-contexts.md` §11).
- Integration, Reporting, Documents, and Labels are largely consumers of other contexts' data (via post-commit events or read models) rather than primary owners, except for their own generic-domain records (e.g., dead-letter messages, report history, document repository, print queue state).

**Correction — two distinct cross-context data-access mechanisms, not one:** Cross-context data access happens through (a) synchronous command/application-API calls, or (b) post-commit domain/integration events (see `docs/architecture/event-architecture.md`) — never through shared database tables or cross-context joins at the storage layer. These two mechanisms are **not interchangeable**: any operation that authoritatively mutates another context's data (most importantly, anything touching Inventory's persistence) must use mechanism (a); events (b) are for notifying other contexts after such a mutation has already committed, and must never be the means by which the owning context's data is itself changed. This preserves the modular architecture's ability to later extract a context into an independent service without a database migration blocking the move (CLAUDE.md §3) — in the current modular-monolith default, mechanism (a) is an in-process call, not a network request (see `docs/domain/bounded-contexts.md` §1, §5).

## 3. Database Design Principles (CLAUDE.md §19, verbatim)

- proper foreign keys where appropriate
- indexes based on actual access patterns
- unique constraints
- transactional integrity
- optimistic/pessimistic concurrency where appropriate
- migrations
- audit strategy
- tenant-aware indexing

**Production database structure must never be modified manually without a migration** (CLAUDE.md §19) — schema changes always go through a versioned migration mechanism (technology not yet chosen).

## 4. Inventory Integrity (CLAUDE.md §11, cross-reference `domain-model.md` §5)

Inventory correctness is one of the highest-priority requirements in the entire system. Data-architecture implications:

- Inventory Balance must be modeled and enforced as a **derived/materialized view** of the Inventory Transaction ledger — never independently writable. This may be implemented as an actual database view/materialized view, or as an application-enforced invariant (write path always goes through transaction-then-balance-update in the same unit of work) — technology-specific decision deferred, but the *invariant* is a firm architectural requirement regardless of implementation.
- Inventory Transactions must be **atomic** (a transaction and its effect on balance succeed or fail together — no partial application), **auditable** (immutable, append-only), **traceable** (full chain: Product → Lot/Batch → Serial → LPN/HU → Pallet → Location → Warehouse → Customer/Tenant), and **concurrency-safe** (correct behavior under concurrent users and competing allocations, per CLAUDE.md §11).
- Concurrency control (optimistic or pessimistic, per entity/operation — CLAUDE.md §19) must specifically address competing allocation scenarios (e.g., two orders both trying to allocate against the last unit of available stock) — this is called out as a required test scenario in CLAUDE.md §20 ("concurrency tests," "inventory integrity tests") and must be a designed-for data-layer concern, not an incidental property. The exact consistency/concurrency boundary (aggregate scope) is deliberately not fixed by this document — see `docs/domain/domain-decisions.md` A10 and `docs/adr/002-inventory-consistency-boundary.md`.
- Inventory Transaction conceptually supports a `reverses_transaction_id`-style relationship (approved, no schema committed — `docs/domain/domain-decisions.md` A11) and `split`/`merge` as recognized operation types alongside the existing transaction types (approved, no schema committed — `docs/domain/domain-decisions.md` A12, `docs/adr/006-inventory-split-merge-genealogy.md`). These are noted here as data-architecture-relevant future obligations, not implemented.

## 5. Tenant-Aware Indexing and Isolation (CLAUDE.md §5, §19)

**Instance-level tenant fields (approved — see `docs/domain/domain-decisions.md` A5):** Lot/Batch, Serial, Allocation/Reservation, and Hold/Quarantine each carry explicit `tenant_id`/`customer_id`/`warehouse_id` fields directly, rather than relying solely on derivation via `product_id`/`lpn_id` joins — see `docs/domain/core-entities.md` §4 for the field-level detail and per-entity ownership semantics.

Every table holding tenant-scoped data carries tenant (and, where applicable, customer/warehouse) identifiers as part of its primary access pattern — not as an afterthought column. Indexing strategy must support efficient tenant-scoped queries as the default access pattern, since virtually all operational queries are tenant-scoped (CLAUDE.md §5). See `docs/architecture/multi-tenancy.md` §6 for the open question of whether tenant isolation is additionally enforced at the database engine level (e.g., row-level security) versus purely at the application layer — not yet decided.

## 6. Audit Data (CLAUDE.md §17, cross-reference `core-entities.md` §8)

Audit records are a distinct, protected category of data:

- Must not be casually deletable (CLAUDE.md §17) — implies restricted delete/update privileges, possibly append-only storage semantics, distinct from normal operational tables where updates/deletes are routine.
- Must capture who/what/when/tenant/warehouse/previous value/new value/source/correlation ID/reason for business-critical operations (inventory adjustments, receiving changes, allocation, picking, shipment changes, master data changes, billing changes, configuration changes, user/role changes, integration activity — CLAUDE.md §17, verbatim).
- Retention policy is not specified in CLAUDE.md and is an **unresolved decision**, likely to vary by data category and applicable compliance regime (e.g., pharma cold-chain audit data may have longer/regulated retention than general operational audit data — see `docs/architecture/cold-chain-architecture.md` §9).

## 7. Migrations (CLAUDE.md §19)

All schema changes go through versioned, reviewable migrations. No manual production schema changes. This applies uniformly across all bounded contexts' data stores, regardless of whether they share a single database or are physically separated (an open question — see §8 below).

## 8. Unresolved Decisions

**See `docs/domain/domain-decisions.md` for the authoritative register of domain-level decisions.**

- Physical database technology/technologies — see `architecture-decisions-pending.md`.
- Single shared database (with logical/schema-level separation per context) vs. database-per-context vs. database-per-tenant — no decision made; must balance CLAUDE.md §19's domain-reflecting design against §28's anti-overengineering guidance and §3's default-to-modular-monolith stance (a single database is the natural starting point for a modular monolith, but is not yet confirmed).
- Concrete tenant-isolation-at-the-database-layer mechanism (row-level security vs. application-enforced scoping vs. schema/database-per-tenant) — see `docs/architecture/multi-tenancy.md` §8.
- Optimistic vs. pessimistic concurrency control choice per entity, particularly for Inventory Balance/Allocation under contention.
- Audit data retention policy, and whether audit data lives in the same store as operational data or a separate append-only/immutable store.
- Whether Inventory Balance is a database view, materialized view, or an application-maintained projection table — pending database technology decision.
- Migration tooling/technology.
- Storage location and retention for Inventory's command-API idempotency keys (required per `docs/domain/bounded-contexts.md` §5's "idempotent where applicable" invariant) — not yet specified.
