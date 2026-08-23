# Architecture Decision Records

Source: CLAUDE.md §25

## Purpose

Per CLAUDE.md §25, significant technology and architecture decisions must be documented as ADRs. Examples explicitly named:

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

Major technology/architecture decisions must not be made silently during feature implementation (CLAUDE.md §25). Each such decision is first captured as a **pending decision** in [`architecture-decisions-pending.md`](./architecture-decisions-pending.md), and once approved, is recorded here as a formal ADR.

## Status

No ADRs have been finalized yet. The project is in the architecture-discovery stage (CLAUDE.md §31) — no production technology stack has been approved. See `architecture-decisions-pending.md` for the full list of decisions awaiting approval.

## ADR Process (proposed)

1. A decision is identified and added to `architecture-decisions-pending.md` with options, evaluation criteria, and (if justified) a recommendation.
2. The decision is reviewed and approved by the appropriate stakeholders (per CLAUDE.md §26, technology selection must evaluate alternatives, operational impact, licensing, scalability, maintenance, integration capability, and vendor lock-in before being finalized).
3. Once approved, an ADR is added to this directory following the naming convention `NNNN-title.md` (e.g., `0001-database-selection.md`), and the corresponding entry in `architecture-decisions-pending.md` is marked resolved and linked to the ADR.
4. ADRs are not deleted when superseded — a new ADR supersedes an old one and both remain in history, per standard ADR practice. (This convention is not stated explicitly in CLAUDE.md; it is a standard ADR practice adopted here as a **recommendation**, consistent with CLAUDE.md §17's general principle that audit/decision history should not be casually deleted.)

## Template (proposed)

```
# NNNN. <Decision Title>

## Status
Proposed | Accepted | Superseded by NNNN

## Context
<the problem, forces, and constraints from CLAUDE.md driving this decision>

## Decision
<what was decided>

## Alternatives Considered
<options evaluated and why they were not chosen — per CLAUDE.md §26>

## Consequences
<operational impact, tradeoffs accepted, follow-up decisions required>
```

**Unresolved decision:** This process and template are proposed defaults, not mandated by CLAUDE.md in this level of detail. They should be confirmed with the team before the first ADR is written.
