---
id: DEP-E05-S02
title: Cost adjustment after the planned end period or on a low-value asset
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-014, DEP-BR-080, DEP-BR-098, DEP-BR-111, DEP-BR-112, DEP-BR-114, DEP-BR-118, DEP-12.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-006, DEP-AD-007, DEP-AD-008, DEP-AD-010]
tasks:
  - id: DEP-E05-S02-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetCostAdjusted, depreciation-service#getProfile, depreciation-service#listProfileAppliedChanges, depreciation-service#listRunLines, depreciation-service#getRunReport, depreciation-service#publishDepreciationProfileStateChanged]
  - id: DEP-E05-S02-T2
    target: depreciation-app
    operations: [depreciation-service#getProfile, depreciation-service#listProfileAppliedChanges, depreciation-service#getRunReport]
---

# DEP-E05-S02 Cost adjustment after the planned end period or on a low-value asset

## Story

As a fixed asset accountant, I want a cost adjustment on an asset that is already fully
depreciated, past its planned end period, or treated as low-value, to be depreciated in full in
the period it takes effect, so that the asset is depreciated for its adjusted cost without
restating any posted period.

This realises DEP-BR-080 and the low-value sentence of DEP-BR-098 (DEP-12.1) on the Profile
detail and Run detail screens. It uses the cost adjustment of S01, the `FULLY_DEPRECIATED` state
and the low-value profiles of DEP-E02 and DEP-E03. A profile that DEP-BR-080 sets back to
`ACTIVE` is in the scope of the run of the period in which the adjustment takes effect, as the
epic's assumption Q6 states.

## Acceptance criteria

1. **DEP-BR-080, DEP-BR-014.** Given an asset of LE01 with cost 6,000.00, residual value percentage 5 % (residual value 300.00), straight-line over 5 years, in service in 2020-P03, planned end period 2025-P06, state `FULLY_DEPRECIATED` with accumulated depreciation 5,700.00, and the run of 2026-P03 not posted, when the notice of a cost adjustment of +600.00 with effective date 2026-03-10 is received, then the adjustment takes effect from 2026-P03, the cost is 6,600.00, the residual value 330.00, the depreciable base 6,270.00 and the remaining depreciable amount 570.00, and the profile is `ACTIVE`.
2. **DEP-BR-080.** Given the profile of criterion 1 is `ACTIVE`, when the run of 2026-P03 is prepared, then the profile is in the run and its period amount is 570.00, the whole remaining depreciable amount, with no amount calculated for the planned end period or periods before 2026-P03.
3. **DEP-BR-080, DEP-BR-014.** Given the run of 2026-P03 of criterion 2 is posted, when the profile is shown, then it is `FULLY_DEPRECIATED` again with accumulated depreciation 6,270.00 and NBV 330.00, and the periods before 2026-P03 are unchanged.
4. **DEP-BR-098, DEP-BR-080.** Given FA-00140001 of LE01 (`OFFC`, eligible, cost 480.00, residual value percentage 0 %, low-value treatment Yes, `FULLY_DEPRECIATED` after the run of 2026-P05 with accumulated depreciation 480.00) and the run of 2026-P08 not posted, when the notice of a cost adjustment of +100.00 with effective date 2026-08-01 is received, then the cost is 580.00, the profile is `ACTIVE`, and the run of 2026-P08 depreciates 100.00 in full for it.
5. **DEP-BR-098.** Given the profile of criterion 4, when the adjusted cost of 580.00 exceeds the threshold of 500.00, then the low-value treatment stays Yes: the decision made at creation is not revisited, and after the posting of 2026-P08 the profile is `FULLY_DEPRECIATED` with accumulated depreciation 580.00 and NBV 0.00.
6. **DEP-BR-080, DEP-BR-114.** Given the notice of criterion 1 was processed, when it is received a second time, then it has no further effect: the remaining depreciable amount stays 570.00 and the profile is not depreciated twice.
7. **DEP-BR-111, DEP-BR-112.** Given the profile of criterion 1 is set to `ACTIVE`, when the change has been recorded, then one `DepreciationProfileStateChanged` event with asset identifier, legal entity, old state `FULLY_DEPRECIATED`, new state `ACTIVE`, effective period 2026-P03 and the reason is published once, after the change was recorded; a duplicate notice publishes none.
8. **DEP-BR-049, DEP-BR-080.** Given the run of 2026-P03 of criterion 2 is calculated, when its report is shown, then the profile is listed among the profiles with a recalculation taking effect in the period, with the remaining depreciable amount 570.00 and the new period amount 570.00.
9. **DEP-BR-118.** Given the adjustment of criterion 1, when the audit trail is read, then it holds the record of the notice and of its effect with the state, cost, residual value and remaining depreciable amount before and after, and the adjustment appears in the changes applied to the profile.
10. **DEP-BR-001, DEP-BR-004, DEP-BR-002.** Given an accountant, a supervisor and an auditor authorised for LE01, when each opens the Profile detail of the profile of criterion 1, then each sees the state change and the adjustment, no role has a control to change them, and a user authorised for LE02 only is refused.
11. **DEP-BR-080.** Given the Profile detail of the profile of criterion 1 after criterion 3, when an accountant opens it, then it shows the profile `FULLY_DEPRECIATED` with the history of the state change and the period amount 570.00 entered for 2026-P03.

## Tasks

### DEP-E05-S02-T1 Depreciate a late cost adjustment in full

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetCostAdjusted`, `depreciation-service#getProfile`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listRunLines`, `depreciation-service#getRunReport`, `depreciation-service#publishDepreciationProfileStateChanged`

When the notice takes effect after the planned end period of the profile, or on a
`FULLY_DEPRECIATED` profile, the service sets the profile back to `ACTIVE`, adjusts the cost and
the residual value as in S01, puts the profile in the scope of the run of the effective period
and depreciates the whole remaining depreciable amount in that period; the profile becomes
`FULLY_DEPRECIATED` again at the posting of that run. It does the same for a low-value profile
without revisiting its low-value treatment. It publishes the change of state once, records the
notice and its effect in the audit trail and the changes applied, and shows the recalculation in
the run report and the run lines. It refuses the other legal entities.

### DEP-E05-S02-T2 Show the reactivated profile

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfile`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#getRunReport`

The Profile detail shows the profile `ACTIVE` after the notice and `FULLY_DEPRECIATED` again after
the posting, with the state history and the cost adjustment among the changes applied. The Run
detail report lists the profile among those with a recalculation and shows the amount of the
period.

## Out of this story

- A negative adjustment on a fully depreciated profile, which holds it: S03.
- The normal adjustment of an active profile: S01.
