# 0001. Shared Warehouse Model

## Status

**Recommended — Pending Business Decision** (see `docs/domain/domain-decisions.md` B5). The architecture documents this as the recommended product model; final confirmation must come from the product/business owner before it is treated as Approved.

## Context

CLAUDE.md §1 and §4 describe the product as a 3PL (third-party logistics) WMS supporting "multiple tenants/customers" and "multiple warehouses per tenant/customer." CLAUDE.md §5's tenancy hierarchy diagram places Warehouse directly under Customer:

```
Platform
  -> 3PL Organization
      -> Customer
          -> Warehouse
              -> Zones
                  -> Locations
```

Read literally, this could imply each Warehouse belongs to exactly one Customer (a dedicated-warehouse model). However, real 3PL operations very commonly operate a single physical warehouse on behalf of multiple Customers simultaneously (a shared-warehouse model), with segregation enforced at the Zone/Location/Inventory level rather than at the Warehouse level. This ambiguity has been flagged as an open question across `docs/architecture/multi-tenancy.md` §6, `docs/domain/domain-model.md` §2/§12, and the domain-model review that preceded this ADR.

This decision determines whether `Warehouse.customer_id` is a hard, non-nullable field (dedicated model) or whether Warehouse is customer-agnostic and ownership is expressed only at Zone/Location/Inventory-instance level (shared model).

## Decision

**Proposed:** Adopt the shared-warehouse model as the primary product model. A Warehouse belongs to exactly one Tenant (3PL Organization) but may serve multiple Customers. Customer ownership of goods is represented at the Inventory-instance level (`customer_id` on Inventory Balance, Inventory Transaction, LPN/HU, Pallet, Lot/Batch, Serial — already present or added per `docs/domain/domain-decisions.md` A5) and, where segregation is required, at the Zone/Location level (see `docs/domain/domain-decisions.md` B6, a related but separate decision).

This is documented as the **recommended** model because it is the more general case (a dedicated warehouse is simply a shared warehouse serving exactly one Customer, so the shared model subsumes the dedicated case without loss of capability) and because it matches CLAUDE.md's explicit 3PL framing. It is **not marked Approved** because it is ultimately a product-positioning decision about which market segment(s) the platform targets, which is the product owner's call, not an architectural inference.

## Alternatives Considered

- **Dedicated-only model** (Warehouse has exactly one Customer, `customer_id` non-nullable on Warehouse): Simpler mental model and slightly simpler query patterns, but excludes shared-facility 3PL operations entirely — a significant market restriction given CLAUDE.md's stated 3PL scope. Would require a breaking schema change (adding nullable `customer_id`, pushing ownership down to Zone/Location) if the product later needs to support shared warehouses.
- **Shared-by-default with an optional dedication flag** (a Warehouse *may* be configured as dedicated to one Customer, otherwise shared): Considered as a middle ground; effectively a configuration layer on top of the shared model rather than a structurally different decision. This is compatible with the proposed decision above and does not require separate architectural treatment — a "dedicated" warehouse under the shared model is simply one where every Zone/Location happens to be configured for a single Customer.

## Consequences

- `Warehouse.customer_id` is nullable (or absent); Customer ownership is enforced at Zone/Location (configurable, per B6) and Inventory-instance level (mandatory, per A5).
- Every report, query, and background job that might have assumed "one Warehouse = one Customer" must instead filter/aggregate by Customer at the Inventory-instance or Location level.
- Multi-tenant isolation testing (CLAUDE.md §20) must specifically cover the shared-warehouse case — two Customers' inventory coexisting in one Warehouse without cross-visibility.
- If the product owner instead confirms a dedicated-only model, this ADR should be superseded, and A5/B6's Location-segregation machinery becomes largely unnecessary (simplifying, not complicating, the resulting design) — the shared model is the more conservative choice to design for now, since it can degrade gracefully into a dedicated model, but not the reverse.

## What Would Change This Decision

Explicit product-owner confirmation of the target market segment (shared-facility 3PL vs. dedicated-facility only vs. both) — see `docs/domain/domain-decisions.md` B5 for the tracked business decision.
