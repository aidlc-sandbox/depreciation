---
id: DEP-PLAN
epics: [DEP-E01, DEP-E02, DEP-E03, DEP-E04, DEP-E05, DEP-E06, DEP-E07]
---

# DEP Plan: Depreciation

This Run delivers the Depreciation bounded context of specification version 2.3: profiles
created from the capitalisations of the Asset Register, monthly depreciation by straight-line
and declining balance, the periodic run with four-eyes release and posting to the general
ledger, changes in estimate, the effect of the events of an asset's life, and inquiries and
projections. The order follows the life of the money: first the set-up a profile needs, then
the profile and its schedule, then the run that posts it, which lets the organisation close
periods with the target solution; the changes that alter a profile after its first
depreciation follow, and the inquiries over all of it come last.

## Epics

| Order | Epic | Delivers | Needs |
| --- | --- | --- | --- |
| 1 | [DEP-E01 Category parameters, account mapping and periods](epics/DEP-E01-category-parameters-mapping-periods.md) | An accountant proposes and a different supervisor approves category parameters and account mappings per legal entity; fiscal periods follow General Accounting; the audit trail shows every decision | none |
| 2 | [DEP-E02 Profiles and their schedules](epics/DEP-E02-profiles-and-schedules.md) | Every capitalised asset gets one profile; the accountant reads its depreciation period by period in the schedule view, amends it before its first depreciation and resolves a pending one | DEP-E01 |
| 3 | [DEP-E03 Periodic run and posting](epics/DEP-E03-periodic-run-and-posting.md) | An accountant prepares the run of a legal entity and period, a different supervisor releases it, and it is posted in balanced batches, with catch-up, exceptions, rejected batches and migrated profiles | DEP-E01, DEP-E02 |
| 4 | [DEP-E04 Changes in estimate](epics/DEP-E04-changes-in-estimate.md) | An accountant proposes and simulates a change in estimate for one profile or a selection; once a different supervisor approves it, depreciation is recalculated prospectively | DEP-E02, DEP-E03 |
| 5 | [DEP-E05 Cost adjustments, transfers and suspension](epics/DEP-E05-cost-adjustments-transfers-suspension.md) | Cost adjustments, transfers within a legal entity, taking out of use and return to use from the Asset Register change depreciation as the specification requires, late suspensions reversed | DEP-E02, DEP-E03, DEP-E04 |
| 6 | [DEP-E06 Disposals](epics/DEP-E06-disposals.md) | Full and partial disposals, late disposal notices and transfers between legal entities are depreciated, derecognised and posted; several events in one period apply in order | DEP-E02, DEP-E03, DEP-E04, DEP-E05 |
| 7 | [DEP-E07 Inquiries, projections and exports](epics/DEP-E07-inquiries-projections-exports.md) | Asset history as at any past period, balances reconciled with the general ledger, projections by period or year, and exports of every result | DEP-E02, DEP-E03, DEP-E04, DEP-E05, DEP-E06 |

## Coverage

- **DEP-E01** takes sections DEP-7.1, DEP-8.3 and DEP-10.1: the category parameters, the
  account mapping and the fiscal periods.
- **DEP-E02** takes sections DEP-4, DEP-5 and DEP-6, the creation side of DEP-7.1 and
  sections DEP-16.1, DEP-16.3 and DEP-16.5: everything needed to create a profile and
  calculate its schedule.
- **DEP-E03** takes section DEP-9, section DEP-10.2 and sections DEP-16.2 and DEP-16.4, the
  posting of low-value assets, and the operational requirements of a run (run window, restart).
- **DEP-E04** takes section DEP-11 and the simulation of DEP-17.2.
- **DEP-E05** takes sections DEP-12, DEP-13 (within a legal entity) and DEP-14.
- **DEP-E06** takes section DEP-15, the transfer between legal entities of DEP-13 and section
  DEP-16.6, which needs every kind of event delivered before it.
- **DEP-E07** takes section DEP-17 except the simulation, and the reconciliation and retention
  of DEP-20.

Rules shared by several epics, because they constrain each one:

- Roles, access by legal entity, auditor read-only access and the audit trail (DEP-BR-001,
  DEP-BR-002, DEP-BR-004, DEP-BR-118) are in every epic; the four-eyes principle
  (DEP-BR-003) is in the three epics that have an approval: DEP-E01, DEP-E03 and DEP-E04.
- The publication of events (DEP-BR-111, DEP-BR-112) is in every epic that changes something
  an event reports: DEP-E01, DEP-E02, DEP-E03, DEP-E04, DEP-E05 and DEP-E06.
- The segment rules (DEP-BR-016, DEP-BR-017) are in DEP-E02, and again in DEP-E04, DEP-E05
  and DEP-E06, each of which starts new segments.
- Profile states (DEP-BR-014) are in each epic that brings states: DEP-E02 (creation),
  DEP-E03 (`HELD`, `FULLY_DEPRECIATED`), DEP-E05 (`SUSPENDED`) and DEP-E06 (`CLOSED`).
- Events received during a run and profiles locked by a released run (DEP-BR-056,
  DEP-BR-057) are in DEP-E03 and in each epic whose changes can arrive during a run.
- Notices processed once (DEP-BR-114) are in each epic that receives notices: DEP-E02,
  DEP-E05 and DEP-E06.
- The non-functional rules sit with the behaviour they measure: volumes (DEP-BR-115) in
  DEP-E02, DEP-E03, DEP-E04 and DEP-E07; response times (DEP-BR-117) in DEP-E03 and
  DEP-E07; availability (DEP-BR-122) in DEP-E02 and DEP-E03; retention (DEP-BR-119) in
  DEP-E03 and DEP-E07.

## Not in this Run

Every rule of the specification is covered. What section DEP-1.3 puts out of scope (asset
master data, journals and the chart of accounts, proceeds and results of disposals, tax books,
leased assets, revaluation and impairment, foreign currency) carries no rule and is in no epic.
