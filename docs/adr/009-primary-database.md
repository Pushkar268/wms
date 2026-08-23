# 0009. Primary Database

## Status

**PROPOSED.** Not approved.

## Context

`docs/adr/architecture-decisions-pending.md` #3 already recommended a relational/ACID-compliant *category* for the core transactional store, given CLAUDE.md §11 and §19's emphasis on transactional integrity, foreign keys, and concurrency control. This ADR completes that recommendation with a specific product-level proposal, informed by the full evaluation in `docs/architecture/technology-options.md` §3 and scored in `docs/architecture/technology-comparison.md` §3.

## Decision

**Proposed:** PostgreSQL as the primary transactional database for all bounded-context data (Inventory, Inbound, Outbound, Master Data, 3PL/Billing, etc.), using its native row-level security (RLS) as the leading candidate mechanism for the still-open multi-tenant database-isolation question (`docs/architecture/multi-tenancy.md` §8), and JSONB columns as the flexible-schema accommodation for the still-pending LPN/HU content-shape decision (B1/B2) without forcing that decision now.

## Decision Drivers

- Highest weighted score of any candidate evaluated in this entire assessment (5.00/5.00, `docs/architecture/technology-comparison.md` §3).
- **SOURCE-VERIFIED FACT:** permissive PostgreSQL License, OSI-approved, no copyleft obligations [opensource.org] — zero licensing risk, directly satisfying CLAUDE.md §26.
- MVCC concurrency model directly serves Invariant 13/18 (no over-allocation under concurrent access).
- Native RLS support directly addresses the highest-priority open architectural decision blocking database technology criteria (`docs/architecture/architecture-consistency-report.md` checkpoint #31).
- Extension ecosystem (e.g., TimescaleDB) provides a credible path for Cold Chain Temperature Reading time-series data without introducing a separate database technology prematurely.

## Alternatives

- **SQL Server** — strong technical fit, weaker on licensing/lock-in (commercial per-core/CAL licensing model).
- **Oracle Database** — rejected specifically for vendor lock-in and licensing cost, the most severe of any candidate evaluated (scored 1/5 on Commercial/Longevity, the evaluation's disqualifying-flag threshold, per `docs/architecture/technology-comparison.md` §3's note).
- **MySQL** — adequate, but weaker native RLS and JSON tooling than PostgreSQL for this system's specific open decisions.
- **CockroachDB** — a credible future horizontal-scale-out path (PostgreSQL-wire-compatible), explicitly not the starting recommendation given no confirmed transaction-volume target exists yet.

## Consequences

- The exact RLS policy design is a security-critical implementation task, not merely a schema-design task (`docs/architecture/technology-risk-register.md` R15) — must be treated accordingly.
- The Inventory Transaction ledger's append-only growth (Invariant 5) requires a partitioning strategy to be designed early, even if not activated immediately (`docs/architecture/technology-tco.md` §2).
- The aggregate/consistency boundary decision (`docs/adr/002-inventory-consistency-boundary.md`) remains a separate, unresolved prerequisite for finalizing how PostgreSQL's concurrency-control features (row-level locking vs. optimistic concurrency) are actually applied — this ADR proposes the engine, not the concurrency strategy built on it.

## Risks

See `docs/architecture/technology-risk-register.md` R5 (aggregate-boundary dependency), R8 (ledger growth), R15 (RLS correctness).

## Reconsideration Triggers

- A confirmed transaction-volume target emerges that a single well-tuned PostgreSQL instance (with read replicas) cannot plausibly serve — triggers evaluation of CockroachDB or a PostgreSQL-compatible distributed layer as an escalation, not necessarily a replacement.
- RLS proves operationally or performance-insufficient for the tenant-isolation requirement during implementation — triggers re-evaluation of application-only enforcement or schema-per-tenant as the mechanism, without necessarily changing the database engine itself.
