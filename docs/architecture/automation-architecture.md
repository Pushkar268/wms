# Automation Architecture

Source: CLAUDE.md §1, §2, §4 (Automation), §8, §27, §32

## 1. Principle

The WMS must not depend directly on a specific AGV vendor, PLC vendor, conveyor vendor, or sensor manufacturer (CLAUDE.md §8). Automation and IoT are integrated exclusively through adapters/providers/gateways — never embedded in WMS domain logic (CLAUDE.md §2, §8).

## 2. Scope (CLAUDE.md §4, verbatim)

- AGV (Automated Guided Vehicles)
- AMR (Autonomous Mobile Robots)
- Conveyor
- Sorter
- WCS (Warehouse Control System)
- PLC (Programmable Logic Controller)
- Automation tasks
- Device status
- Device events

## 3. Integration Pattern (CLAUDE.md §8, verbatim)

```
WMS Task
    ->
Automation Interface
    ->
WCS/AGV Adapter
    ->
Physical Equipment
```

Layering:

- **WMS Task**: a domain-level task already modeled by a core context (e.g., a Putaway Task from Inbound, a Pick Task from Outbound) — automation does not introduce a parallel task model; it executes existing WMS tasks physically.
- **Automation Interface**: a WMS-owned port (interface) describing what the domain needs from automation in vendor-neutral terms (e.g., "move LPN X from Location A to Location B," "sort carton Y to lane Z"), with no knowledge of the physical execution mechanism.
- **WCS/AGV Adapter**: infrastructure-layer implementation of the Automation Interface for a specific vendor/protocol. A conveyor vendor's proprietary protocol, a specific AGV fleet manager's API, or a PLC's native protocol are all encapsulated here.
- **Physical Equipment**: outside the WMS entirely.

## 4. Automation Task Lifecycle (conceptual)

```
Core context creates WMS Task (e.g., Pick Task)
  → Automation context receives task via Automation Interface (if the task is eligible for automated execution —
     eligibility itself is configuration, per CLAUDE.md §6, not hard-coded per warehouse)
  → Automation Task created, Device Assignment made
  → Device executes physically; WCS/AGV Adapter normalizes Device Status/Device Event telemetry
  → Automation Task completion reported back to originating core context (e.g., PickCompleted event)
  → Core context proceeds exactly as if the task had been completed manually
     (the core context's domain logic has no branch for "was this automated")
```

This ensures a warehouse can mix manual and automated execution of the same task types without core domain logic knowing the difference — a direct consequence of CLAUDE.md §2's "changing an external technology must NOT require changes to core warehouse transaction logic," applied to execution method rather than just vendor.

## 5. Device Status and Telemetry

Device Status/Device Event data is normalized by the adapter into a WMS-owned representation before reaching the Automation bounded context. Raw vendor telemetry formats, proprietary protocols, and device-specific error codes never propagate beyond the adapter boundary.

## 6. WCS Relationship

A WCS (Warehouse Control System) is itself often an orchestration layer for conveyor/sorter/PLC equipment. Where a WCS is present, the WMS integrates with the WCS as a single automation adapter target rather than integrating with each piece of equipment individually — the WCS is treated as "the vendor" from the WMS's perspective. This is an **architectural interpretation**, not stated explicitly in CLAUDE.md, but consistent with §8's inclusion of WCS alongside AGV/PLC as an adapter target.

## 7. Edge Architecture Considerations (CLAUDE.md §27)

Automation equipment is physically on-premise and often requires low-latency, locally-resilient control regardless of WMS cloud connectivity. Implications:

- The Automation Interface/Adapter layer may need to run at the edge (on-premise) even if the broader WMS is cloud-hosted, to avoid making physical equipment control dependent on wide-area network availability.
- Automation task completion events must be reliably delivered back to the core WMS once connectivity is available, even if there was a temporary disconnection — reinforcing the idempotency and retry requirements of CLAUDE.md §10 and §22.
- No specific edge deployment technology is chosen at this stage — see `architecture-decisions-pending.md` (Edge architecture, Deployment model).

## 8. Failure Handling

Automation/device failures (equipment fault, communication timeout, task rejected by device) must not corrupt the underlying WMS Task or Inventory state — consistent with CLAUDE.md §7's integration-failure principle applied to automation. A failed automation task should result in the WMS Task reverting to a state where it can be retried, reassigned to a human operator, or escalated — never left in an ambiguous or silently-lost state (CLAUDE.md §22, "never silently swallow errors").

## 9. Unresolved Decisions

- Specific automation integration protocol/framework (e.g., a standard like MHI/OPC-UA-derived protocols, vendor SDKs, or a custom adapter framework) — see `architecture-decisions-pending.md`.
- Whether the Automation Interface is a synchronous request/response contract, an asynchronous command/event contract, or both depending on equipment class — likely varies by automation type (conveyor sortation may be near-real-time; AGV task assignment may be async); not yet decided.
- Edge deployment/runtime model for on-premise automation adapters.
- Task-eligibility configuration model (how a warehouse configures which tasks are automation-eligible vs. manual-only).
- Fallback/manual-override workflow when automation equipment is unavailable.
