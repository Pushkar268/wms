# 0008. Backend Runtime and Language

## Status

**PROPOSED.** Not approved. Requires product/architecture owner confirmation, ideally informed by actual team-composition/hiring data this evaluation did not have access to (see Risks).

## Context

`docs/adr/architecture-decisions-pending.md` #2 identifies backend language/framework as the highest-impact open technology decision, given its effect on hiring, EDI/legacy-protocol ecosystem fit (CLAUDE.md §7), and concurrency-model suitability for Inventory's atomicity/concurrency-safety requirements (CLAUDE.md §11, `docs/domain/domain-invariants.md` Invariants 13/18). Four candidates were evaluated in `docs/architecture/technology-options.md` §2 and scored in `docs/architecture/technology-comparison.md`: Java+Spring Boot, .NET+ASP.NET Core, Node.js+NestJS, Go.

## Decision

**Proposed:** Java 21 or 25 (LTS) with Spring Boot, deployed on an OpenJDK distribution (Eclipse Temurin, Amazon Corretto, or Azul Zulu — explicitly not Oracle JDK, to avoid Oracle's commercial licensing terms for JDK 17+).

## Decision Drivers

- Weighted score tied with .NET at 4.75/5.00 (`docs/architecture/technology-comparison.md` §2), the highest tie in the entire evaluation.
- Deepest ecosystem for CLAUDE.md §7's legacy-ERP/EDI integration requirement, via Apache Camel/Spring Integration (see `docs/adr/013` is not created for this — Integration Framework is documented as a `technology-recommendations.md` item, contingent on this decision, not a separate ADR, per instruction not to ADR every dependent choice).
- Mature, long-track-record JVM concurrency model, directly relevant to the Inventory command layer's atomicity/concurrency requirements.
- Spring Boot's modular structure maps cleanly onto the bounded-context organization already approved in `docs/domain/bounded-contexts.md`.

## Alternatives

- **.NET 8/10 LTS + ASP.NET Core** — equally strong technically (tied score); not selected as the primary recommendation only because of the marginal EDI/legacy-integration ecosystem-depth difference. This is documented as a **legitimate, close alternative**, not a rejected option — see Reconsideration Triggers.
- **Node.js + NestJS** — rejected as primary: the single-threaded event-loop concurrency model is a genuine architectural mismatch with Invariant 13/18's concurrency-safety requirement for Inventory specifically, not merely a stylistic difference.
- **Go** — rejected for the core backend on ecosystem-breadth grounds (weaker EDI/legacy-protocol library availability); recommended separately for the Edge Architecture component (`docs/adr/013`... not applicable; see `docs/architecture/technology-recommendations.md` §17), where its footprint and concurrency model are direct advantages.

## Consequences

- The Integration Framework decision (Apache Camel) is contingent on this decision — if this ADR is superseded by choosing .NET, the Integration Framework recommendation must be independently re-evaluated for the .NET ecosystem, not carried over.
- Module/package structure should be established early, mapped directly to `docs/domain/bounded-contexts.md`'s bounded contexts, to prevent Spring's configuration flexibility from eroding the modular-monolith boundary discipline.
- OpenJDK distribution choice (not Oracle JDK) must be an explicit, documented decision at implementation time to avoid inadvertent Oracle commercial-licensing exposure.

## Risks

See `docs/architecture/technology-risk-register.md` R3 (hiring-mismatch risk, given this evaluation lacked actual team-composition data) and R4 (Integration Framework contingency).

## Reconsideration Triggers

- Actual team-composition or hiring-market data becomes available and favors .NET.
- An organizational standard-technology mandate not yet stated to this evaluation exists.
- Confirmed target ERP/EDI systems (currently unknown) turn out to have stronger .NET-ecosystem support than Java-ecosystem support specifically.
