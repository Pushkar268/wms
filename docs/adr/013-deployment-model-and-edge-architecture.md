# 0013. Deployment Model and Edge Architecture

## Status

**PROPOSED.** Not approved.

## Context

`docs/adr/architecture-decisions-pending.md` #16–#17 recommended a portable, containerizable packaging *pattern* over single-cloud-provider-native deployment, and a lightweight local edge-agent *pattern* over a full edge-computing platform, both consistent with CLAUDE.md §27's cloud/on-prem/hybrid requirement and §28's anti-overengineering guidance. This ADR completes both recommendations with specific product-level proposals, per `docs/architecture/technology-options.md` §16–17 and `docs/architecture/technology-comparison.md` §16–17. The two are combined into one ADR because the edge architecture is structurally the same deployment-model decision applied at the warehouse-site scale, not an independent choice.

## Decision

**Proposed:**
1. **Core deployment:** containerized, orchestrator-optional — Kubernetes for cloud/large multi-warehouse operators, a simpler container runtime (e.g., Docker Compose or a comparable lightweight orchestrator) for smaller on-prem single-warehouse sites, using topology-agnostic (twelve-factor-style) container images that work identically in both.
2. **Edge architecture:** a custom, lightweight, containerized local agent per warehouse, built in Go, handling MQTT/OPC-UA telemetry ingestion, print-queue dispatch to the Label Engine, and store-and-forward buffering for disconnected periods — not a full edge-computing platform, with K3s identified as the natural escalation path if the agent's own complexity later grows.

## Decision Drivers

- Highest weighted scores in both categories (4.45/5.00 each, `docs/architecture/technology-comparison.md` §16–17).
- Directly preserves the modular-monolith-first principle's implication that the initial deployment should be a small number of units, not a distributed-systems-scale orchestration footprint mandated everywhere.
- Go's footprint and concurrency-model advantages are a direct, specific fit for the Edge Agent's requirements, independent of whichever language is chosen for the core backend (`docs/adr/008`).
- Minimum-viable-local-footprint sizing directly matches the evaluation criterion already documented in `docs/adr/architecture-decisions-pending.md` #17.

## Alternatives

- **Kubernetes-only** (core deployment) — adequate for larger cloud deployments, disproportionate operational complexity for smaller on-prem sites.
- **VM-based deployment** (no containers) — loses environment-consistency benefits between cloud and on-prem.
- **Fully managed cloud PaaS** — rejected as the sole model, direct conflict with CLAUDE.md §27.
- **K3s at the edge** — not the starting recommendation; reasonable escalation if the Edge Agent's complexity grows beyond a single lightweight process.
- **No dedicated edge layer** — rejected outright, direct conflict with CLAUDE.md §27's explicit connectivity caveat.

## Consequences

- Two deployment topologies (orchestrated and simple) must both be supported and tested, doubling the operational documentation/testing surface relative to a single-topology decision — an accepted, deliberate trade-off in exchange for on-prem-site accessibility.
- The Edge Agent's remote-update mechanism (staged rollout, rollback-capable) must be designed as a first-class concern from initial design, given it will be the component deployed at the largest number of physically-distributed, independently-operated sites.

## Risks

See `docs/architecture/technology-risk-register.md` R9 (operational staffing for self-hosted/edge components), R10 (Edge Agent update-reliability risk).

## Reconsideration Triggers

- The actual mix of cloud-vs-on-prem-vs-hybrid deployments (currently unknown — CLAUDE.md §27 states a capability requirement, not a confirmed usage pattern) turns out to be overwhelmingly one or the other, simplifying to a single topology.
- The number of distinct protocols/adapters needed at the edge grows enough that local orchestration (restart policies, resource isolation between adapters) becomes genuinely necessary, triggering the K3s escalation.
