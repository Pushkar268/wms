# Architecture Review Status

Source: this documentation-only refinement pass following the Architecture Discovery and Domain Decision phases. Covers Phases 1–11 as scoped by the task instructions for this pass.

---

## 1. Documents Reviewed

CLAUDE.md; `docs/domain/domain-decisions.md`; `docs/domain/bounded-contexts.md`; `docs/domain/domain-model.md`; `docs/domain/core-entities.md`; `docs/domain/container-model.md`; `docs/architecture/event-architecture.md`; `docs/architecture/application-architecture.md`; `docs/architecture/integration-architecture.md`; `docs/architecture/security-architecture.md`; `docs/architecture/multi-tenancy.md`; `docs/architecture/cold-chain-architecture.md`; `docs/architecture/automation-architecture.md`; `docs/architecture/reporting-architecture.md`; `docs/architecture/label-architecture.md`; `docs/data/data-architecture.md`; `docs/api/api-principles.md`; all seven ADRs under `docs/adr/`.

**Phase 1 findings** (contradictions, ambiguity, gaps identified before any file was modified):
- A self-contradictory sentence in `domain-model.md` §3 ("referenced, never duplicated... though other contexts may hold their own read-only projections") — corrected in this pass.
- Missing entity/lifecycle detail for Dock Assignment and Loading/Unloading (ownership was resolved in the prior pass, but no state model existed) — resolved by `docs/domain/lifecycle-specifications.md` §4.
- No formal state/lifecycle model existed anywhere for any of the seven core workflows — resolved by `docs/domain/lifecycle-specifications.md`.
- No explicit invariant statements existed anywhere (concurrency, tenant isolation, genealogy, etc. were described narratively but not as discrete, enforceable rules) — resolved by `docs/domain/domain-invariants.md`.
- No command-level API boundary existed (only prose mentions of command names like `RecordReceipt`) — resolved by `docs/api/command-catalogue.md`.
- No formal event contracts existed beyond the illustrative list in `event-architecture.md` — resolved by `docs/architecture/event-catalogue.md`, including the explicit Billing authoritative-source mapping required by A13/A14.
- No per-category integration contract detail existed for the full list of external system types (AGV/AMR/WCS/PLC/carriers/etc. individually) — resolved by `docs/architecture/integration-contracts.md`.
- No document/label catalogue existed at the level of individual documents/labels with source/format/access detail — resolved by `docs/architecture/document-catalogue.md` and `docs/architecture/label-catalogue.md`.
- Dependency between pending decisions was previously implicit — e.g., B1 and B2 (mixed-SKU, mixed-lot) were listed separately without stating they should be decided together; this was already noted in the decision register from the prior pass and is preserved, not re-litigated.

---

## 2. New Documents Created

- `docs/domain/lifecycle-specifications.md`
- `docs/domain/domain-invariants.md`
- `docs/api/command-catalogue.md`
- `docs/architecture/event-catalogue.md`
- `docs/architecture/integration-contracts.md`
- `docs/architecture/document-catalogue.md`
- `docs/architecture/label-catalogue.md`
- `docs/architecture/architecture-review-status.md` (this document)

No new ADRs were created (see §5 below).

---

## 3. Existing Documents Modified

- `docs/domain/domain-decisions.md` — added a companion-documents pointer, added A16 (Warning-level Cold Chain event, approved), added a Packing-ambiguity sub-note under B9 (business decision unchanged), added four new items to Open Domain Questions (SLA/VAS entity definitions, sensor telemetry-gap detection, cross-customer ownership-transfer command, return-receipt sub-typing).
- `docs/domain/domain-model.md` — corrected the self-contradictory Master Data replication sentence in §3.

No other previously-existing document required modification — the review found the existing decision set (A1–A15, B1–B10) internally consistent and did not contradict it anywhere.

---

## 4. Approved Decisions Relied Upon

A1 (LPN/HU unified), A2 (Pallet contains LPN), A3 (Carton alias), A4 (loose inventory), A5 (tenant/customer/warehouse fields), A6 (Yard owns Appointment/Dock Assignment/Loading-Unloading), A7 (Master Data owns Dock/Door), A8/A9 in this pass's numbering — mapped to the register's A9 (Return Authorization first-class) and A10 (Transaction authoritative, Balance derived, aggregate boundary deferred) — A10 (conceptual reversal), A11 (conceptual split/merge), A13 (one authoritative event source per fact), A14 (event causation), A15 (persistable Impact Analysis), and the newly-added A16 (Warning-level Cold Chain event). All were applied without modification to their substance; this pass only elaborated them into lifecycles, invariants, commands, and events.

**Numbering note:** This phase's task prompt used a compressed A1–A15 numbering that does not exactly match the existing register's A1–A16 numbering (e.g., the prompt's "A9. Inventory Transaction is authoritative... A10. reversal... A11. split/merge... A12. one authoritative event source... A13. causation... A14. Cold Chain Impact Analysis... A15. modular-monolith-first" versus the register's actual A9=Return Authorization, A10=Inventory Ledger, A11=Reversal, A12=Split/Merge, A13=Event Authority, A14=Event Causation, A15=Impact Analysis). The existing register's numbering was preserved throughout this pass's new documents (rather than silently renumbering it) to avoid breaking the many existing cross-references to A9–A15 across `bounded-contexts.md`, `domain-model.md`, `core-entities.md`, and the ADRs. This is flagged explicitly rather than silently reconciled, since the two numbering schemes could otherwise cause confusion in a future pass.

---

## 5. Business Decisions Still Pending

B1 (mixed-SKU LPN/HU), B2 (mixed-lot LPN/HU), B3 (Lot vs. Batch), B4 (Reservation vs. Allocation staging), B5 (final shared-warehouse confirmation), B6 (Location segregation default policy), B7 (Repair workflow depth), B8 (RTV destination-Party model), B9 (billable-event catalogue and per-fact authoritative source — now including the explicit Packing ambiguity), B10 (Cold Chain retention periods). **None were decided by this pass.** Every lifecycle, command, and event definition that depends on one of these is explicitly flagged inline in the new documents (see §9 below for the consolidated list of blocked items).

---

## 6. Contradictions Found and Corrected

1. Self-contradictory Master Data replication sentence in `domain-model.md` §3 (see §3 above) — corrected.
2. No other live contradictions were found in the swept terms (LPN/HU, Pallet, Carton, Lot/Batch, Serial, Inventory Transaction, Inventory Balance, Appointment, Dock, Loading/Unloading, Reservation/Allocation, Return Authorization, RTV, Repair, Cold Chain, Impact Analysis, Inventory events, Workflow events, Billing events, tenant_id, customer_id, warehouse_id, correlation_id, causation_id, Customer Portal, Master Data replication, ERP independence, IoT independence, automation independence) — all prior corrections from the previous pass remain intact and consistent with the new documents built on top of them.

---

## 7. Remaining Contradictions

None identified. The one internal numbering discrepancy noted in §4 (this pass's prompt vs. the existing register) is a **documentation-authoring artifact**, not a substantive contradiction — both numbering schemes refer to the same decided substance; only the labels differ, and the register's existing labels were kept authoritative.

---

## 8. Architectural Risks

- **Cold-chain freshness gap (carried forward, not newly introduced):** Impact Analysis's static entity-list quarantine does not automatically cover inventory arriving in an affected Location after the analysis window closes — still unresolved, now explicitly named in `docs/domain/lifecycle-specifications.md` §5's Exceptions table.
- **Sensor telemetry-gap blind spot (newly surfaced):** a sensor going silent (as opposed to reporting an out-of-range value) has no defined detection path — a genuine monitoring gap for cold-chain compliance, flagged as an Open Domain Question, not yet resolved.
- **Billing double-derivation risk remains live in practice:** A13/A14 establish the rule and the causation mechanism conceptually, but until B9 is resolved and `causation_id` is actually implemented in a technology, nothing *enforces* the one-authoritative-source rule beyond documentation discipline — this is a design-time risk that becomes a runtime risk the moment implementation begins without B9 resolved first.
- **Packing's authoritative-source ambiguity (newly surfaced):** flagged explicitly in the event catalogue rather than silently resolved — if implementation proceeds before B9 addresses this specifically, there is a concrete risk of double-billing or under-billing packing-related charges.
- **RTV's structural dependency on B8:** the entire RTV lifecycle (`docs/domain/lifecycle-specifications.md` §7) is built on the *assumption* that Shipment will gain a generic destination Party — if B8 resolves differently (a parallel RTV structure), a meaningful portion of this pass's RTV documentation will need rework, not just extension.
- **Cross-customer ownership-transfer gap (newly surfaced):** Invariant 21 in `docs/domain/domain-invariants.md` names a case (authorized transfer of goods ownership between Customers within a shared warehouse) that has no corresponding command — if this is ever a real business need, it is currently unrepresentable, and if it is never a real need, the invariant's "except through an explicit, authorized... operation" clause is presently vacuous (there is no such operation to except).

---

## 9. Items Blocked by B1–B10

| Decision | What is blocked |
|---|---|
| B1/B2 | LPN/HU content schema (`docs/domain/container-model.md`); label/document content shape for mixed containers (`document-catalogue.md`, `label-catalogue.md`) |
| B3 | Lot/Batch traceability schema; whether GRN/Receipt commands need a second identifier field |
| B4 | Inventory lifecycle's Allocation/Reservation staging (`lifecycle-specifications.md` §2, §3); `ReserveInventory`/`ReleaseReservation` commands' active status (`command-catalogue.md`) |
| B5 | Warehouse schema's `customer_id` field finality (architecturally recommended, not yet confirmed) |
| B6 | Location/Zone segregation default policy value; Invariant 23's enforcement default |
| B7 | Repair lifecycle and `StartRepair`/`CompleteRepair` command shape (`lifecycle-specifications.md` §6, `command-catalogue.md`) |
| B8 | Entire RTV lifecycle (`lifecycle-specifications.md` §7), RTV commands, RTV document (`document-catalogue.md`) |
| B9 | Billing's per-fact authoritative-source mapping (`event-catalogue.md` §H); Storage, VAS, Cold Storage, and Packing rows explicitly unresolved; `RecordBillableEvent` command's rule-matching behavior |
| B10 | Cold Chain document/report retention (`document-catalogue.md`); Impact Analysis and Excursion record lifecycle beyond closure |

---

## 10. Recommended Next Documentation Phase

Given the density of B1–B10 dependencies now made explicit across seven new documents, the highest-leverage next step is **not** further architectural elaboration but **securing product-owner decisions on B1–B10** — specifically B1/B2 and B4 first, since they have the broadest downstream schema impact (touching Inventory, Outbound, Labels, Documents, Reporting, and Billing simultaneously, per `docs/adr/003-container-model-lpn-hu.md` and `docs/adr/005-reservation-vs-allocation.md`). Once even a subset of B1–B10 resolves, a follow-up documentation pass should:
1. Update the affected lifecycle/command/event definitions to remove their "(pending B#)" qualifiers and state the settled model directly.
2. Only then proceed to the next natural documentation layer — a formal API contract specification (request/response DTO shapes, per `docs/api/api-principles.md`'s existing principles) and a testing-strategy document (referenced but not yet created, per CLAUDE.md §20) — both of which are more productive once the container-model and reservation/allocation questions are settled, since both would otherwise need significant rework.

No application code, UI, database schema, message broker, cache, cloud provider, IoT platform, reporting engine, label engine, Docker configuration, infrastructure, or deployment manifest was created or selected at any point in this pass.
