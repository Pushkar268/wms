# 0012. Observability Stack

## Status

**PROPOSED.** Not approved.

## Context

`docs/adr/architecture-decisions-pending.md` #15 recommended prioritizing correlation-ID/tracing support from day one as the primary evaluation lens, given the cost of retrofitting it into an already-built event-driven system. `docs/domain/domain-decisions.md` A14 requires `event_id`/`correlation_id`/`causation_id` propagation conceptually across every event. This ADR proposes a specific vendor-neutral instrumentation and backend stack, per `docs/architecture/technology-options.md` §15 and `docs/architecture/technology-comparison.md` §15.

## Decision

**Proposed:** OpenTelemetry for instrumentation (traces, metrics, logs) across every layer of the stack, with Prometheus for metrics storage and Grafana for dashboards, self-hosted by default (a managed backend remains a legitimate per-deployment option for confirmed cloud-only Tenants).

## Decision Drivers

- Highest weighted score among observability candidates (4.45/5.00, `docs/architecture/technology-comparison.md` §15).
- **SOURCE-VERIFIED FACT:** OpenTelemetry achieved CNCF Graduated status — the highest CNCF maturity level — on May 11, 2026, following a formal governance review and third-party independent security audit [cncf.io, opentelemetry.io]. This is the strongest single maturity signal identified anywhere in this entire technology evaluation.
- Vendor-neutral instrumentation directly serves CLAUDE.md §32's replaceability principle applied to the observability layer itself — the backend (Prometheus/Grafana, or a managed alternative later) can change without re-instrumenting the application.
- **SOURCE-VERIFIED FACT:** Prometheus is Apache 2.0-licensed [Wikipedia, cross-referenced]. **SOURCE-VERIFIED FACT:** Grafana moved to AGPLv3 in April 2021 [grafana.com/blog] — flagged for legal review before any redistribution scenario, not disqualifying for internal operational use.

## Alternatives

- **A managed/commercial observability backend** (generic category) — reduces self-hosting operational burden, but introduces a vendor dependency at the observability layer and weaker on-prem/hybrid fit; remains a legitimate swap-in behind the same OpenTelemetry instrumentation layer if operational burden proves excessive.

## Consequences

- Instrumentation must begin with the very first service/module built, not retroactively — this is the central lesson driving this ADR's decision drivers, not an optional best practice.
- Grafana's AGPL terms should be confirmed by legal review before any scenario involving redistribution or offering the observability stack as a service to a third party.

## Risks

See `docs/architecture/technology-risk-register.md` R1 (AGPL misapplication risk).

## Reconsideration Triggers

- Self-hosting Prometheus/Grafana at scale proves operationally excessive relative to a managed alternative's cost — low-risk to switch given OpenTelemetry's vendor-neutral instrumentation layer.
- Legal review finds Grafana's AGPL terms genuinely problematic for this product's specific deployment/redistribution model.
