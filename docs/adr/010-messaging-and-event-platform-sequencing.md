# 0010. Messaging and Event Platform Sequencing

## Status

**PROPOSED.** Not approved.

## Context

`docs/adr/architecture-decisions-pending.md` #5–#6 already recommended evaluating Message Broker and Event Platform together and favored an in-process + outbox *pattern* as the modular-monolith-first starting point. This ADR completes that recommendation with specific product-level proposals for the escalation path, per `docs/architecture/technology-options.md` §5–6 and `docs/architecture/technology-comparison.md` §5–6.

## Decision

**Proposed:** a three-stage sequencing, not a single fixed technology:

1. **Now:** in-process domain-event dispatch plus a durable outbox table in PostgreSQL (`docs/adr/009`) for application/integration events — no dedicated broker.
2. **When cross-process/cross-service messaging is genuinely needed** (e.g., service extraction, or integration volume exceeding synchronous-adapter capacity): introduce RabbitMQ.
3. **When high-volume event streaming is genuinely needed** (most plausibly Cold Chain telemetry-adjacent volume, or a future event-sourcing-style replay requirement): introduce vanilla Apache Kafka (not the Confluent Platform distribution, to avoid its mixed Apache 2.0/Confluent Community License model).

## Decision Drivers

- The in-process+outbox option scored highest today (4.20/5.00) specifically *because* no confirmed message-volume target exists and the architecture is explicitly modular-monolith-first — this is a scoring outcome, not an assumption.
- RabbitMQ (MPL-2.0, **SOURCE-VERIFIED FACT**) and Kafka (Apache 2.0 for core, **SOURCE-VERIFIED FACT**) both carry clean, low-risk licensing.
- Sequencing by demonstrated need directly matches CLAUDE.md §28's anti-overengineering principle, avoiding the specific risk (R14, `docs/architecture/technology-risk-register.md`) of introducing Kafka's operational complexity before it is warranted.

## Alternatives

- **NATS** — considered for edge-specific messaging use, not selected as the core platform's primary broker given a smaller enterprise-integration ecosystem than RabbitMQ/Kafka.
- **Kafka-first** (skipping the outbox/RabbitMQ stages) — rejected as premature given no confirmed volume justifies its operational complexity today.

## Consequences

- The event envelope contract (`event_id`/`correlation_id`/`causation_id`, per `docs/domain/domain-decisions.md` A14) must be designed rigorously at the outbox stage so that migrating to RabbitMQ or Kafka later is a transport change, not a contract rewrite.
- The one-authoritative-source-per-fact rule (A13) and its Billing application (B9, once resolved) must be enforced at the application layer regardless of which stage this sequencing is at — the broker/platform choice does not itself enforce this rule.

## Risks

See `docs/architecture/technology-risk-register.md` R7 (Billing double-derivation if B9 resolves late), R14 (premature Kafka introduction).

## Reconsideration Triggers

- A service-extraction decision is made (`docs/architecture/system-architecture.md` §5, §7), directly triggering the RabbitMQ stage.
- Cold Chain telemetry volume or another high-volume streaming need is confirmed, directly triggering the Kafka stage.
- B9 resolves and reveals a billing-event volume/latency requirement that changes this sequencing's timing.
