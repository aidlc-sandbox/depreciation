---
id: DEP-E02
title: Profiles and their schedules
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-005, DEP-BR-006, DEP-BR-007, DEP-BR-008, DEP-BR-009, DEP-BR-010, DEP-BR-011, DEP-BR-012, DEP-BR-013, DEP-BR-014, DEP-BR-015, DEP-BR-016, DEP-BR-017, DEP-BR-018, DEP-BR-019, DEP-BR-020, DEP-BR-021, DEP-BR-022, DEP-BR-023, DEP-BR-024, DEP-BR-025, DEP-BR-026, DEP-BR-027, DEP-BR-028, DEP-BR-029, DEP-BR-030, DEP-BR-034, DEP-BR-035, DEP-BR-037, DEP-BR-097, DEP-BR-098, DEP-BR-101, DEP-BR-103, DEP-BR-111, DEP-BR-112, DEP-BR-113, DEP-BR-114, DEP-BR-115, DEP-BR-118, DEP-BR-122, DEP-BR-123, DEP-EX-01, DEP-EX-02, DEP-EX-03, DEP-EX-04, DEP-EX-05, DEP-EX-06, DEP-EX-14, DEP-UF-01, DEP-UF-02, DEP-UF-03, DEP-4, DEP-5, DEP-6, DEP-7.3, DEP-16.1, DEP-16.3, DEP-16.5, DEP-18.1.1, DEP-19.1]
needs: [DEP-E01]
---

# DEP-E02 Profiles and their schedules

## Goal

At the end of this epic every asset the Asset Register capitalises gets exactly one
depreciation profile, with the method, useful life, rate and residual value of its category
parameters, its depreciable base, its planned end period and its state. A fixed asset accountant
finds it in the profile list, opens its detail, and reads in the schedule view the depreciation
it will receive period by period, by straight-line or declining balance with the half-year
convention, the rounding rules and the low-value treatment, up to its planned end period. The
accountant amends a profile before its first depreciation and resolves a pending one. The
Functional Expert verifies the schedules against the worked examples to the cent.

## Scope

- Creation on the capitalisation notice of the Asset Register: one profile per asset, a second
  notice reported as an exception, each notice processed once, nothing changed in the asset
  master data (DEP-4.1: DEP-BR-005, DEP-BR-006, DEP-BR-007; DEP-19.1: DEP-BR-113,
  DEP-BR-114).
- Parameters copied from the category version valid at the in-service date and kept when later
  versions come (DEP-BR-007, DEP-BR-034); profiles `PENDING` where parameters or mapping are
  missing, `NOT_DEPRECIATED` for method `NONE`, `FULLY_DEPRECIATED` for a zero depreciable
  base, `ACTIVE` otherwise, including an in-service date in a future period (DEP-BR-008,
  DEP-BR-035, DEP-BR-101, DEP-BR-103, DEP-BR-014).
- The amounts of the profile: depreciable base, residual value from the percentage or set
  individually, accumulated depreciation and NBV, remaining depreciable amount (DEP-4.2:
  DEP-BR-010, DEP-BR-011, DEP-BR-012, DEP-BR-013).
- The calculation of depreciation by the methods `SL` and `DB` with the switch to straight-line,
  segments with R, m and M, rounding and allocation to periods, the absorption of the rounding
  difference in the planned end period (DEP-5: DEP-BR-015, DEP-BR-016, DEP-BR-017,
  DEP-BR-018, DEP-BR-019, DEP-BR-020, DEP-BR-021, DEP-BR-022, DEP-BR-023, DEP-BR-024,
  DEP-BR-025), the first period, the half-year convention, the planned end period and the
  first-year allocation (DEP-6: DEP-BR-026, DEP-BR-027, DEP-BR-028, DEP-BR-029,
  DEP-BR-030), and the period that contains each date (DEP-BR-037).
- Low-value assets decided at creation and depreciated in full in the period of entry into
  service; the accountant may remove the treatment before the first depreciation (DEP-16.1:
  DEP-BR-097, DEP-BR-098).

  > **Assumption Q3.** The low-value threshold is held as a system parameter of 500.00 with a valid-from date, set at cut-over; this Run brings no user function to change it, since DEP-3.3 lists none, and a change is made by the four-eyes procedure of the operating team outside the application.

- Amendment of method, useful life, rate, residual value and low-value treatment until the first
  run that depreciates the asset is posted; resolution of a `PENDING` profile once its
  parameters and mapping exist (DEP-BR-009, DEP-BR-008; DEP-UF-02, DEP-UF-03).
- Screens Profile list, Profile detail and Schedule view (DEP-3.2, DEP-UF-01), with the
  projected future periods of each profile.
- The events `DepreciationProfileCreated` and `DepreciationProfileStateChanged` (DEP-BR-111,
  DEP-BR-112); the audit trail of every creation, amendment, resolution and notice
  (DEP-BR-118); roles and access (DEP-BR-001, DEP-BR-002, DEP-BR-004).
- Notices received at the volumes of DEP-BR-115 (up to 20,000 new profiles in December), and
  processed in the order received after any unavailability (DEP-BR-122); business dates
  without time (DEP-BR-123).

## Acceptance examples

DEP-EX-01, DEP-EX-02, DEP-EX-03, DEP-EX-04, DEP-EX-05 and DEP-EX-06, reproduced by the
schedule view of the profile; DEP-EX-14 for the low-value decision and the depreciation of
period 2026-P05 (the state after the run is DEP-E03's).

## Out of this epic

- Posting the scheduled amounts through a run, catch-up of a resolved profile and the `HELD`
  state: DEP-E03.
- Changes to a profile after its first depreciation: changes in estimate in DEP-E04, cost
  adjustments in DEP-E05.
- The inquiry as at the end of a past period and exports: DEP-E07.
