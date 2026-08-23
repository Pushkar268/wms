# Cold Chain Architecture

Source: CLAUDE.md §1, §2, §4 (Cold Chain), §8, §13

## 1. Principle

Cold storage is modeled as a **configurable capability** of the WMS, not as a separate hard-coded WMS or a special-cased warehouse type (CLAUDE.md §13). Any warehouse/zone can be configured with temperature requirements; the core warehouse transaction logic (receiving, putaway, picking, inventory) is identical regardless of temperature class — only the configured constraints differ.

> **Consistency update:** This document has been revised to align with the ownership decomposition in `docs/domain/bounded-contexts.md` §10: Temperature Zone configuration belongs to Master Data, Temperature Range/business rules/excursion/alert/impact-analysis belong to Cold Chain, and device identity/telemetry normalization belong to Integration/Automation adapters. Where Cold Chain needs an inventory-affecting action (quarantine), it now explicitly calls Inventory's command API rather than "triggering" a mutation via an event.

## 2. Configurable Temperature Zones (CLAUDE.md §13, verbatim)

- Ambient
- Chilled
- Frozen
- Deep Frozen
- Pharmaceutical
- Custom ranges

These are configuration values, not hard-coded enum branches in domain logic — consistent with CLAUDE.md §6 (configuration over custom code). **Ownership (revised):** The Zone entity and its type/configuration are owned by **Master Data** (as a Zone attribute) — Cold Chain does not own the Zone record itself, only the Temperature Range business rule attached to it (§3).

## 3. Temperature Rule Configuration (CLAUDE.md §13, verbatim)

Each temperature rule (per Zone, and optionally per Product class) supports:

- minimum temperature
- maximum temperature
- duration threshold
- warning threshold
- critical threshold

**Ownership:** The Temperature Range/business rule is owned by **Cold Chain**, referencing a Master Data Zone by ID.

## 4. Domain Model (Revised — Separation of Concerns)

Per `docs/domain/bounded-contexts.md` §10, the previous single "Temperature Sensor → Temperature Reading" node conflated device identity, vendor telemetry, and business rules. The corrected separation:

```
Master Data:        Zone (type/configuration)
Cold Chain:          Temperature Range (business rule, references Zone by ID)
Cold Chain:          Sensor device identity (thin registration: sensor ID ↔ Zone/Location — NOT protocol/vendor detail)
Integration/Automation adapter:  vendor protocol handling (MQTT/HTTP/Modbus/OPC-UA/proprietary) → normalized Temperature Reading
Cold Chain:          Temperature Reading (consumed, normalized shape only)
                        └─ Excursion (raised when Reading breaches Range beyond duration threshold — Cold Chain business rule)
                             ├─ Alert (notification, via generic notification port)
                             ├─ Impact Analysis (Cold Chain business rule, correlates against Inventory's data)
                             └─ Quarantine request → Inventory.ApplyQuarantine (command)
```

Cross-reference: `docs/domain/domain-model.md` §8 has been updated to match this same decomposition.

## 5. Sensor Integration Boundary (CLAUDE.md §2, §8)

Temperature sensors are external devices and must never be integrated directly into WMS domain logic. The required layering (CLAUDE.md §8, verbatim):

```
Temperature Sensor
    ->
IoT Gateway
    ->
Device Integration Layer
    ->
Event/Telemetry Platform
    ->
Cold Chain Application
    ->
WMS
```

Implications:
- The Cold Chain bounded context consumes normalized Temperature Reading events from the Event/Telemetry Platform — it has no knowledge of sensor vendor, protocol (e.g., MQTT, HTTP, Modbus, OPC-UA, LoRaWAN, vendor-proprietary), or device management concerns. **Cold Chain never communicates with a sensor directly**; all protocol handling is confined to the Integration/Automation adapter layer.
- Sensor vendor changes must not require changes to Cold Chain domain logic or excursion rules (reinforcing CLAUDE.md §2 and §32's vendor-independence principle).
- Cold Chain's own device-identity registration (§4) records only the mapping between a sensor ID and a Zone/Location for correlation purposes — it is not a device-management or protocol-configuration record, which remains entirely an adapter/integration concern.

## 6. Excursion Detection and Impact Analysis (CLAUDE.md §13, verbatim)

A temperature excursion must be able to identify potentially affected:

- warehouse
- zone
- location
- LPN
- pallet
- product
- lot
- inventory

This requires the Cold Chain context to correlate a Temperature Reading (sensor + location/zone + time window) against Inventory's spatial/temporal data (what LPNs/pallets/lots were physically present in that location during the excursion window) — an application-level query/correlation across Cold Chain and Inventory read models, not a shared mutable database table.

**Impact Analysis persistence (approved — see `docs/domain/domain-decisions.md` A15):** Each Impact Analysis run is a persistable, retrievable business record — not only an ephemeral calculation. The record captures its inputs (the triggering Excursion, the Reading window analyzed) and outputs (the resolved list of affected warehouse/zone/location/LPN/pallet/product/lot entities), so a compliance audit can retrieve *what was determined affected and when*, independent of the current, possibly-since-changed Excursion/Hold state. Retention duration for this record is not decided here — see `docs/domain/domain-decisions.md` B10.

## 7. Excursion Response Flow

```
Excursion detected (breach beyond duration threshold — Cold Chain business rule evaluation)
  ├─ Alert raised (notification — via a generic notification port, not a hard-coded email/SMS vendor)
  ├─ Impact Analysis performed (affected entities identified, per §6)
  ├─ TemperatureExcursionDetected published (Cold Chain's own workflow-completion event —
  │    describes the compliance fact regardless of whether a quarantine command is also issued)
  └─ If disposition requires it: Cold Chain calls Inventory.ApplyQuarantine (command, synchronous)
       ──▶ Inventory validates and commits the Hold
       ──▶ Inventory publishes its own post-commit event (e.g., InventoryQuarantined)
```

This reuses the Inventory bounded context's Hold/Quarantine capability (see `docs/domain/domain-model.md` §5) rather than duplicating it inside Cold Chain, consistent with CLAUDE.md §30's "avoid duplicating business logic" rule. **Correction:** the quarantine step is a synchronous command call to `Inventory.ApplyQuarantine`, not an event that Inventory subscribes to and eventually acts on — see `docs/domain/bounded-contexts.md` §5 and `docs/architecture/event-architecture.md` §5 for the corrected command-then-event pattern this follows.

## 8. Cold-Chain Audit Trail (CLAUDE.md §13, §17)

All excursion detections, alerts, impact analyses, and quarantine actions are audit-logged per the general audit requirements in CLAUDE.md §17 (who/what/when/tenant/warehouse/previous-new value/source/correlation ID/reason) — cold-chain audit trail is not a separate audit mechanism, but an application of the platform-wide audit requirement to cold-chain-specific events.

## 9. Unresolved Decisions

**See `docs/domain/domain-decisions.md` for the authoritative register (A15 approved here; B10 retention remains pending).**

- Sensor polling vs. push telemetry model, and acceptable telemetry latency for excursion detection to be meaningful (a business/compliance question, not purely technical).
- Whether Temperature Range rules can be set per Product (e.g., a pharma product requiring stricter range than the zone default) in addition to per Zone — CLAUDE.md §13 mentions zones and ranges but does not explicitly state product-level override; treated as a **likely requirement** given the "Product/lot impact analysis" language, but not confirmed.
- Specific IoT/telemetry platform technology — see `architecture-decisions-pending.md`.
- Alert delivery channels and escalation policy (who is notified, how, and within what SLA) — requires compliance/business input.
- Regulatory/compliance retention requirements for cold-chain audit trail (e.g., pharma-specific retention periods) — not stated in CLAUDE.md, requires compliance input.
- Whether Cold Chain's Sensor Device registration (§4) should instead live in Master Data's Equipment entity — carried over from `docs/domain/bounded-contexts.md` §12, unresolved.
- Exact `Inventory.ApplyQuarantine` command contract (parameters needed to express "quarantine everything affected by this excursion" in one call vs. multiple calls per affected entity) — not yet specified.
