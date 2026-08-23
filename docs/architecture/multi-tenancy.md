# Multi-Tenancy Architecture

Source: CLAUDE.md §5

## 1. Principle

Multi-tenancy is a first-class requirement, not an afterthought. A customer must never be able to access another customer's data, under any circumstance (CLAUDE.md §5).

## 2. Tenancy Hierarchy (CLAUDE.md §5, verbatim)

```
Platform
  -> 3PL Organization
      -> Customer
          -> Warehouse
              -> Zones
                  -> Locations
```

This hierarchy is the backbone of every data model in the system (see `docs/domain/domain-model.md` §2). "Tenant" in this document refers to the 3PL Organization level; "Customer" is a nested scope within a Tenant. Both levels require isolation enforcement — a 3PL Organization must not see another 3PL Organization's data, and within a Tenant, a Customer must not see another Customer's data.

## 3. Enforcement Layers (CLAUDE.md §5, verbatim list)

Tenant isolation must be enforced at every one of the following layers independently — no single layer is trusted as the sole boundary:

| Layer | Enforcement mechanism (conceptual) |
|---|---|
| API layer | Every request resolves and validates tenant/customer context (e.g., from authenticated principal, never from a client-supplied unvalidated parameter alone) before reaching application logic |
| Application/service layer | Every use case receives and enforces tenant/customer scope as part of its authorization check, independent of API-layer checks (defense in depth) |
| Database layer, where appropriate | Data access is scoped by tenant/customer identifiers; cross-tenant queries are structurally prevented or require explicit, audited elevated privilege |
| Authorization layer | Role/permission evaluation always includes tenant/customer/warehouse scope (see `security-architecture.md` §3) |
| Background jobs | Jobs operating on tenant data carry and enforce tenant scope; a job must never iterate "all data" without tenant partitioning unless it is an explicitly platform-level job |
| Events | Domain/application/integration events carry tenant/customer context; consumers must not process an event outside its declared tenant scope without explicit cross-tenant authorization (e.g., platform-level analytics) |
| Reports | Report generation and delivery is scoped to the requesting tenant/customer; scheduled reports are bound to their owning tenant/customer at creation time |
| File/document access | Generated documents, labels, and uploaded files are stored and retrieved with tenant/customer-scoped access control — never a shared, unscoped file namespace |
| Integrations | Integration adapters and canonical models carry tenant/customer context end-to-end; a single integration credential must not implicitly span multiple tenants (see `security-architecture.md` §5) |

**Explicit rule (CLAUDE.md §5):** "Never rely only on frontend filtering for tenant security." Frontend/UI-layer filtering is a UX convenience, never a security boundary.

## 4. Every Data Access Path Must Consider Tenant Context (CLAUDE.md §5)

This is stated as an absolute requirement, not a guideline. Practically, this means:

- No entity or table is exempt from tenant scoping except genuinely platform-global reference data (if any exists — to be identified explicitly, not assumed by omission).
- No API endpoint, background job, or report is exempt from tenant-scope validation "because it's internal" or "because it's read-only."
- New code paths introduced for any feature must be reviewed against this requirement before being considered complete (see CLAUDE.md §29, Definition of Done: "tenant isolation is verified").

## 5. Warehouse-Level Scoping

Below Customer, Warehouse is also a meaningful isolation/scoping boundary for operational staff (e.g., a Warehouse Operator should typically only act within their assigned warehouse), though CLAUDE.md does not state this as an isolation *requirement* the way Customer-level isolation is stated. This is treated as an **assumption**, consistent with typical 3PL operations, and reflected in the role model in `docs/product/product-vision.md` §3.

## 6. Shared vs. Dedicated Warehouses (recommended, pending final business confirmation)

CLAUDE.md's hierarchy diagram places Warehouse directly under Customer, which could be read as "each warehouse belongs to one customer." However, real 3PL operations commonly share a single physical warehouse across multiple customers (with Zones/Locations dedicated per customer). **The shared-warehouse model is now the documented architectural recommendation** — see `docs/domain/domain-decisions.md` B5 and `docs/adr/001-shared-warehouse-model.md` — because it is the more general case and matches CLAUDE.md's 3PL framing; `customer_id` is recommended to live at the Inventory-instance level (already required per `docs/domain/domain-decisions.md` A5) and, where segregation is needed, at Zone/Location (`docs/domain/domain-decisions.md` B6), not as a mandatory field on Warehouse. **This remains pending final product-owner confirmation**, since it is ultimately a product-positioning decision — see the ADR for the full rationale.

## 7. Tenant Isolation Testing (cross-reference, CLAUDE.md §20)

Multi-tenant isolation tests are explicitly required as a category of automated testing (CLAUDE.md §20) — not optional or covered incidentally by functional tests. See `docs/architecture/... ` (testing strategy is referenced across documents; a dedicated testing-strategy document is out of scope for this documentation set per the current task but multi-tenant isolation testing must be planned for when test strategy is formalized).

## 8. Unresolved Decisions

**See `docs/domain/domain-decisions.md` for the authoritative register of domain-level decisions.**

- Whether Warehouses are dedicated-per-customer or shared-across-customers (see §6 above) — architecturally recommended as shared (`docs/domain/domain-decisions.md` B5), pending final business confirmation; this remains the single highest-impact open modeling question for multi-tenancy and should be confirmed before data architecture is finalized.
- Customer segregation at Location/Zone level — see `docs/domain/domain-decisions.md` B6 (architecture recommends a configurable policy with hard platform safety constraints).
- Concrete database-layer isolation mechanism (row-level security, schema-per-tenant, database-per-tenant, or application-enforced scoping only) — no technology or pattern decision made yet; see `architecture-decisions-pending.md` (database decision) and `docs/data/data-architecture.md`.
- Whether any data is legitimately platform-global (e.g., a shared product catalog reference, carrier reference data) and therefore intentionally exempt from tenant scoping — to be identified explicitly rather than assumed.
- Cross-tenant platform-level operations (e.g., platform admin support access, cross-tenant analytics) and how they are authorized and audited without weakening the isolation guarantee.
