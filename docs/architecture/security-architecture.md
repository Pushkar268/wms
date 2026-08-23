# Security Architecture

Source: CLAUDE.md §5, §16, §17, §18

## 1. Principle

Security is mandatory, not optional (CLAUDE.md §16). Tenant data must never be exposed across authorization boundaries, and secrets/tokens/passwords/API keys/certificates/private credentials must never be committed to the repository (CLAUDE.md §16).

## 2. Authentication and Authorization

CLAUDE.md §16 requires support, where applicable, for:

- RBAC (Role-Based Access Control) — baseline requirement
- ABAC (Attribute-Based Access Control) — where justified (e.g., tenant/customer/warehouse-scoped attributes, not just role)
- SSO
- OAuth/OIDC
- SAML where required
- API authentication
- service-to-service authentication
- secret management
- encryption
- audit logs

**Assumption:** RBAC is the baseline mechanism, with ABAC-style scoping layered on top specifically to express tenant/customer/warehouse data boundaries (since a role like "Warehouse Operator" is meaningless without also scoping *which* warehouse). This combination is inferred from the combination of §5 (tenant isolation) and §16 (RBAC/ABAC), not stated verbatim in CLAUDE.md.

## 3. Authorization Model (conceptual)

Every authorization decision must consider, at minimum:

```
Principal (user or service account)
  × Role(s)
  × Tenant scope
  × Customer scope (where applicable)
  × Warehouse scope (where applicable)
  × Action
  × Resource
```

This reflects CLAUDE.md §5's requirement that tenant isolation be enforced at the authorization layer specifically (not just API-level routing), and §30's role list assumption in `docs/product/product-vision.md` §3.

## 4. Tenant Isolation Enforcement (cross-reference)

Security architecture and tenant isolation are closely related but documented separately: this document covers *who can do what*; `docs/architecture/multi-tenancy.md` covers *how tenant boundaries are enforced across every layer*. Per CLAUDE.md §5, tenant isolation must be enforced at: API layer, application/service layer, database layer where appropriate, authorization layer, background jobs, events, reports, file/document access, and integrations — never relying only on frontend filtering.

## 5. Service-to-Service and Integration Authentication

External integrations (ERP, EDI, IoT, automation) authenticate independently of end-user authentication, using service-to-service credentials scoped as narrowly as possible (e.g., per integration/tenant, not a single shared credential across all tenants). This follows from CLAUDE.md §7's requirement that integrations consider authentication/authorization, combined with §5's tenant isolation mandate — a shared integration credential across tenants would violate isolation. Marked as a **strong recommendation**, not an explicit CLAUDE.md statement.

## 6. Secret Management

Per CLAUDE.md §16 and §30 (rule 12): secrets, tokens, passwords, API keys, certificates, and private credentials must never be committed to source control. A dedicated secret management mechanism is required; no specific product is chosen at this stage (see `architecture-decisions-pending.md`).

## 7. Encryption

CLAUDE.md §16 requires encryption support without specifying scope. The following are treated as required, consistent with standard practice for a system holding customer commercial data and PII-adjacent data (contacts, user accounts):

- Encryption in transit (TLS) for all external and, where feasible, internal service communication.
- Encryption at rest for the primary data store and any object/file storage (documents, labels).

**Assumption:** Field-level encryption for specific sensitive fields (if any exist — e.g., customer contract terms) is not specified in CLAUDE.md and is deferred pending a data classification exercise.

## 8. Audit Logging (cross-reference, CLAUDE.md §17)

Security-relevant events (authentication, authorization denials, role/permission changes, configuration changes) are part of the broader audit requirement described in CLAUDE.md §17 and `docs/domain/core-entities.md` §8. Audit records must capture who/what/when/tenant/warehouse/previous value/new value/source/correlation ID/reason, and must not be casually deletable.

## 9. API Security (cross-reference, CLAUDE.md §18)

APIs must be versioned, documented, consistent, secure, and idempotent where appropriate. Internal database entities/domain aggregates are never exposed directly as API contracts — explicit DTOs are required. See `docs/api/api-principles.md`.

## 10. Least Privilege for Automation/Integration Accounts

System/integration accounts (ERP sync, IoT ingestion, automation task completion callbacks) are treated as first-class principals in the authorization model (see `docs/product/product-vision.md` §3 "Integration/System Account" role), scoped to only the tenant/warehouse/action set they require — never given blanket administrative access.

## 11. Unresolved Decisions

- Specific identity/authentication provider or protocol implementation (see `architecture-decisions-pending.md`).
- Final role/permission matrix (which roles can perform which actions at which scope) — requires product/business input, building on the role list in `docs/product/product-vision.md`.
- ABAC policy engine vs. RBAC-with-scoping-parameters as the concrete implementation approach.
- Secret management technology/service.
- Field-level encryption requirements (pending data classification).
- Session/token lifetime, refresh, and revocation policy.
- Whether customer portal users authenticate through the same identity provider/mechanism as internal warehouse staff, or a separate customer-facing identity flow.
