---
id: DEP-E05-S01
title: Cost adjustment from the Asset Register changes the depreciation
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-016, DEP-BR-017, DEP-BR-030, DEP-BR-075, DEP-BR-076, DEP-BR-077, DEP-BR-078, DEP-BR-113, DEP-BR-114, DEP-BR-118, DEP-EX-11, DEP-12, DEP-19.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-007, DEP-AD-010]
tasks:
  - id: DEP-E05-S01-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetCostAdjusted, depreciation-service#getProfile, depreciation-service#getProfileSchedule, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices, depreciation-service#listNoticeExceptions]
  - id: DEP-E05-S01-T2
    target: depreciation-app
    operations: [depreciation-service#getProfile, depreciation-service#getProfileSchedule, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices]
---

# DEP-E05-S01 Cost adjustment from the Asset Register changes the depreciation

## Story

As a fixed asset accountant, I want a cost adjustment notified by the Asset Register to change the
cost, the residual value and the depreciation of the profile from its effective period, so that
the following runs depreciate the adjusted base and I can see the change on the profile.

This is the first story of the epic. It realises DEP-12 and the cost adjustment notice of DEP-19.1,
on the Profile detail and Schedule view of DEP-3.2. It relies on the profiles of DEP-E02, the
runs of DEP-E03 and the segments of DEP-E04. The adjustments that hold a profile, reach a profile
past its planned end period or a low-value asset are S02.

## Acceptance criteria

1. **DEP-BR-075.** Given any user of any role, when they look for a way to enter a cost adjustment, then neither the application nor the service offers one, and the only way a cost adjustment reaches a profile is the notice of the Asset Register.
2. **DEP-BR-076.** Given the run of period 2026-P07 of LE01 is not posted, when the Asset Register notifies a cost adjustment of asset FA-00110808 with effective date 2026-07-15, then the adjustment takes effect from 2026-P07.
3. **DEP-BR-076.** Given the runs up to 2026-P07 are posted and the run of 2026-P08 is not, when a cost adjustment with effective date 2026-07-15 is notified, then it takes effect from 2026-P08, and the depreciation posted for 2026-P07 and earlier periods is not restated.
4. **DEP-BR-077, DEP-BR-016, DEP-BR-017, DEP-EX-11.** Given asset FA-00110808 of LE01, straight-line, cost 80,000.00, residual value 4,000.00 (5 % of cost), useful life 7 years, in service 2024-05-06, accumulated depreciation 21,714.24 at the end of 2026-P06 and the run of 2026-P07 not posted, when the notice of a cost adjustment of +12,000.00 with effective date 2026-07-01 and reason "upgrade" is processed, then the cost is 92,000.00, the residual value 4,600.00, the depreciable base 87,400.00, a new segment starts in 2026-P07 with R = 65,685.76, m = 6 and M = 60, the period amount is 1,094.76 from 2026-P07, and the planned end period stays 2031-P06.
5. **DEP-EX-11, DEP-BR-077.** Given the profile of criterion 4, when its schedule is viewed, then it shows for 2026 the period amounts 904.76 (P01-P06) and 1,094.76 (P07-P12), depreciation in the year 11,997.12, accumulated 28,282.80 and NBV 63,717.20 at year end; for 2027 and 2028, 1,094.76 per period, 13,137.12 in the year; for 2029, 1,094.77 per period and 13,137.24; for 2030, 13,137.12; for 2031, 1,094.77 in P01-P05 and 1,094.75 in P06, the planned end period, 6,568.60 in the year, accumulated 87,400.00 and NBV 4,600.00.
6. **DEP-BR-077.** Given a profile whose residual value was set individually to 4,000.00, when a cost adjustment of +12,000.00 takes effect, then the cost rises by 12,000.00 and the residual value stays 4,000.00.
7. **DEP-BR-078, DEP-BR-030.** Given a straight-line profile with cost 24,000.00, residual value 0.00, useful life 4 years, in service in 2026-P03, whose runs of 2026-P03 to 2026-P06 are posted at 300.00 each (1,200.00 depreciated in the first fiscal year), when a cost adjustment of +6,000.00 takes effect in 2026-P07, then the year amount of the new segment is 3,750.00 (the first-year amount on the adjusted base, 30,000.00 / 4 / 2) less 1,200.00, that is 2,550.00, and the period amount is 425.00 for each of 2026-P07 to 2026-P12.
8. **DEP-BR-114.** Given a cost adjustment notice already processed, when the same notice is received again, then it is recognised and has no further effect on cost, residual value or schedule.
9. **DEP-BR-114.** Given a cost adjustment notice for an asset that has no profile, when it is received, then it is held, listed as an exception of the legal entity, and applied once the profile exists.
10. **DEP-BR-113.** Given a cost adjustment applied to a profile, when the profile is viewed, then the asset data received from the Asset Register is unchanged, and no function of the application or the service changes data owned by the Asset Register.
11. **DEP-BR-118, DEP-12.** Given a cost adjustment applied to a profile, when the profile's applied changes, notices and audit trail are read, then the notice appears as processed, the applied change shows the effective period and the before and after cost, residual value and segment values, and the audit record names the notice as cause with the time.
12. **DEP-BR-001, DEP-BR-004.** Given an accountant, a supervisor and an auditor, when each opens the profile after the adjustment, then each sees the applied change, and none has a function to apply, undo or edit it.
13. **DEP-BR-002.** Given a user authorised only for LE01, when the user asks for a profile of LE02, then the request is refused and nothing of LE02 is shown.

## Tasks

### DEP-E05-S01-T1 Apply cost adjustment notices

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetCostAdjusted`, `depreciation-service#getProfile`, `depreciation-service#getProfileSchedule`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`, `depreciation-service#listNoticeExceptions`

The service takes the cost adjustment notice of the Asset Register, positive or negative, with its
amount, effective date and reason, and recognises a notice it already processed without further
effect. It holds a notice for an asset without profile as an exception until the profile exists. It
finds the effective period (the period of the effective date if its run is not posted, otherwise the
first period of the legal entity whose run is not posted), adds the amount to the cost, recalculates
the residual value from the percentage of the category parameters of creation unless it was set
individually, and starts a new segment at the effective period with the first-year allocation of
DEP-BR-030 when it falls in the first fiscal year, keeping the planned end period. Posted periods are
never restated and the data of the Asset Register is never changed. The schedule, the applied
changes, the notices and the audit trail show the adjustment. It offers no way to enter a cost
adjustment, and it answers the three roles for their legal entities only, refusing any other.

### DEP-E05-S01-T2 Show the adjustment on the profile

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfile`, `depreciation-service#getProfileSchedule`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`

On the Profile detail the user reads the cost and residual value after the adjustment, the changes
applied with their effective period and before and after values, and the notices received with
their status. On the Schedule view the user sees the new segment's period amounts and the year
subtotals. The screens are read only for every role and offer no control to enter a cost
adjustment, and they offer the user's authorised legal entities only.

## Out of this story

- A negative adjustment that holds the profile, an adjustment after the planned end period or on a fully depreciated or low-value profile, and the resolution of a hold: S02.
- Adjustments received while a run is open: S06.
- Several events in one period for one asset: DEP-E06.
