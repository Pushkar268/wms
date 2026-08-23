# 0011. Identity Platform

## Status

**PROPOSED.** Not approved.

## Context

`docs/architecture/security-architecture.md` §11 leaves open whether customer-portal users require separate identity realms per Tenant/Customer or a shared platform with tenant claims, and whether a managed or self-hosted identity provider is preferred. `docs/adr/architecture-decisions-pending.md` #9 recommended a standards-based (OAuth2/OIDC) *category* over custom-built authentication. This ADR completes that recommendation with a specific product-level proposal, per `docs/architecture/technology-options.md` §9 and `docs/architecture/technology-comparison.md` §9.

## Decision

**Proposed:** Keycloak, self-hosted, using a realm-per-Tenant (or realm-per-large-Customer, where warranted) model.

## Decision Drivers

- Highest weighted score among identity candidates (4.45/5.00, `docs/architecture/technology-comparison.md` §9), driven specifically by the Multi-Tenant/Integration/Edge cluster.
- **SOURCE-VERIFIED FACT:** Apache 2.0-licensed, accepted to CNCF as an Incubating project on April 10, 2023 [cncf.io] — a credible maturity/governance signal and zero licensing cost.
- Realm model natively supports either resolution of the open "separate realms vs. shared platform" question without requiring a platform change later.
- Self-hostable, directly serving CLAUDE.md §27's on-premise/hybrid deployment requirement in a way the three managed alternatives (Auth0, Entra ID, Okta) structurally cannot for disconnected/on-prem warehouse sites.

## Alternatives

- **Auth0, Microsoft Entra ID, Okta** — all strong, fully-managed OAuth2/OIDC/SSO platforms; not selected as the primary recommendation because all three are SaaS-only, which does not natively serve on-prem/disconnected warehouse deployments, and all carry recurring commercial cost that scales with customer-portal user count. Any of the three remains a legitimate alternative for a Tenant/deployment that is confirmed cloud-only.

## Consequences

- Keycloak's own availability becomes a first-class operational concern (HA deployment, upgrade cadence) — authentication is a single point of failure for the entire platform if operated carelessly.
- The realm-per-Tenant/Customer granularity decision itself remains open and should be resolved during implementation design, informed by (but not blocked by) B5 (shared warehouse) and B6 (Location segregation) — Keycloak's model accommodates either outcome.

## Risks

Operational burden of self-hosting an identity platform (staffing/expertise requirement) — captured generally in `docs/architecture/technology-risk-register.md` R9.

## Reconsideration Triggers

- The organization strongly prefers a fully-managed identity service and is willing to accept a cloud-only or more complex hybrid identity story for on-prem sites.
- Keycloak's CNCF trajectory stalls materially or its governance/maintenance signal weakens.
