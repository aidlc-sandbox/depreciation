---
id: DEP-E05-S01
title: Apply a cost adjustment from the Asset Register
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-016, DEP-BR-017, DEP-BR-030, DEP-BR-075, DEP-BR-076, DEP-BR-077, DEP-BR-078, DEP-BR-113, DEP-BR-114, DEP-BR-118, DEP-EX-11, DEP-12, DEP-19.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-004, DEP-AD-007, DEP-AD-008, DEP-AD-010, DEP-AD-011]
tasks:
  - id: DEP-E05-S01-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetCostAdjusted, depreciation-service#getProfile, depreciation-service#getProfileSchedule, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices, depreciation-service#listNoticeExceptions, depreciation-service#getRunReport, depreciation-service#listRunLines]
  - id: DEP-E05-S01-T2
    target: depreciation-app
    operations: [depreciation-service#getProfile, depreciation-service#getProfileSchedule, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices, depreciation-service#getRunReport]
---

# DEP-E05-S01 Apply a cost adjustment from the Asset Register

## Story

As a fixed asset accountant, I want a cost adjustment notified by the Asset Register to change the
cost, the residual value and the depreciation of the asset from its effective period, so that the
following runs depreciate the adjusted base and I can see the change on the profile and in the
run report.

This is the core of DEP-12 (DEP-12.1 and the worked example DEP-EX-11) on the Profile detail,
Schedule view and Run detail screens (DEP-3.2). It builds on the profiles and schedules of
DEP-E02 and the runs of DEP-E03. The adjustments after the planned end period, on fully
depreciated or low-value profiles, and the negative adjustments that hold the profile are in S02
and S03.

## Acceptance criteria

1. **DEP-BR-075, DEP-19.1.** Given the Profile detail of any profile, when an accountant or a supervisor looks for a way to enter a cost adjustment, then none is offered and the service has no operation to enter one; the only way a cost adjustment reaches a profile is the notice "asset cost adjusted" of the Asset Register.
2. **DEP-BR-076, DEP-EX-11.** Given FA-00110808 of LE01 (cost 80,000.00, residual value 4,000.00, 7 years, in service 2024-P05, accumulated depreciation 21,714.24 at the end of 2026-P06), the runs up to 2026-P06 posted and the run of 2026-P07 not posted, when the notice of a cost adjustment of +12,000.00 with effective date 2026-07-01 is received, then it takes effect from 2026-P07.
3. **DEP-BR-076.** Given the same profile with the runs of 2026-P05 and 2026-P06 posted and the run of 2026-P07 not posted, when a notice of +12,000.00 with effective date 2026-05-15 is received, then it takes effect from 2026-P07, the first period whose run is not posted, and the posted period amounts of 2026-P05 and 2026-P06 stay 904.76 each.
4. **DEP-BR-077, DEP-BR-016, DEP-BR-017, DEP-EX-11.** Given the notice of criterion 2 has taken effect, when the profile is shown, then its cost is 92,000.00, its residual value 4,600.00 (5 % of the adjusted cost), its depreciable base 87,400.00 and its remaining depreciable amount at 2026-P07 65,685.76; a new segment starts at 2026-P07 with R = 65,685.76, m = 6 and M = 60, year amount 6,568.58, and the period amount from 2026-P07 is 1,094.76; the planned end period stays 2031-P06.
5. **DEP-BR-077, DEP-EX-11.** Given the profile of criterion 4, when its schedule is shown, then the 2026 depreciation is 11,997.12 (904.76 for P01 to P06 and 1,094.76 for P07 to P12), accumulated depreciation at the end of 2026 is 28,282.80 and the NBV 63,717.20; the years 2027, 2028 and 2030 are 13,137.12, 2029 is 13,137.24 and 2031 (P01 to P06) is 6,568.60; accumulated depreciation at the end of 2031-P06 is 87,400.00 and the NBV 4,600.00.
6. **DEP-BR-077.** Given the same profile with a residual value that the accountant set individually at 4,000.00, when the notice of +12,000.00 takes effect from 2026-P07, then the residual value stays 4,000.00, the depreciable base is 88,000.00, R is 66,285.76, the year amount of the new segment is 6,628.58 and the period amount from 2026-P07 is 1,104.76.
7. **DEP-BR-078, DEP-BR-030.** Given an asset of LE01 with cost 6,000.00, residual value 0.00, straight-line over 5 years, in service in 2025-P03 (first-year amount 600.00 over 10 periods, 60.00 per period) with the runs up to 2025-P06 posted (240.00 depreciated in the first fiscal year), when a notice of +1,200.00 with effective date 2025-07-01 is received, then from 2025-P07 the first-year amount recalculated on the adjusted base of 7,200.00 is 720.00, the year amount of the new segment is 720.00 − 240.00 = 480.00 over m = 6 periods, the period amount is 80.00, the depreciation of 2025 is 720.00 and R at the start of 2026 is 6,480.00.
8. **DEP-BR-114.** Given the notice of criterion 2 has been processed, when the same notice is received a second time, then it is recognised as already processed, the cost stays 92,000.00 and no second segment starts.
9. **DEP-BR-114.** Given a notice of a cost adjustment for an asset that has no profile, when it is received, then it is held and listed as a notice exception, and it is applied once the profile exists.
10. **DEP-BR-113, DEP-19.1.** Given a cost adjustment has been applied, when the Profile detail shows the data of the Asset Register and the copy held by the profile, then the copy shows the adjusted cost and Depreciation has sent no change to the Asset Register.
11. **DEP-BR-118.** Given a cost adjustment is received and later applied, when the audit trail is read, then it holds a record of the notice and a record of its effect with the cost, residual value and period amount before and after, the notice as the cause, the function used and the time; no user can change the records.
12. **DEP-BR-016, DEP-BR-017, DEP-BR-049.** Given the run of 2026-P07 for LE01 is prepared after criterion 2, when its report is shown, then FA-00110808 is listed among the profiles with a recalculation taking effect in the period, with R 65,685.76, m 6, M 60 and the new period amount 1,094.76, and the run line for the asset shows 1,094.76.
13. **DEP-BR-001, DEP-BR-004, DEP-BR-002.** Given an accountant, a supervisor and an auditor authorised for LE01, when each opens the Profile detail of FA-00110808, then each sees the cost adjustment among the changes applied and the notices received; given a user authorised for LE02 only, when they open it, then it is refused; and no role has a control that changes the cost.
14. **DEP-12, DEP-3.2.** Given a profile with an applied cost adjustment, when an accountant opens the Profile detail and the Schedule view, then they see the adjustment with its effective period, reason, and before and after values, and the schedule of criterion 5 with posted and projected periods and year subtotals.

## Tasks

### DEP-E05-S01-T1 Apply cost adjustments from the Asset Register

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetCostAdjusted`, `depreciation-service#getProfile`, `depreciation-service#getProfileSchedule`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`, `depreciation-service#listNoticeExceptions`, `depreciation-service#getRunReport`, `depreciation-service#listRunLines`

The service takes cost adjustments only from the notice of the Asset Register and offers no
function to enter one. It processes each notice once, holds a notice for an asset without profile
until the profile exists, determines the effective period from the effective date and the posting
state of the runs of the legal entity, adds the amount to the cost, recalculates the residual value
from the percentage the profile was created with unless it was set individually, and starts a new
segment at the effective period with its R, m and M, using the first-year recalculation when the
effective period lies in the first fiscal year. The planned end period does not change and posted
periods are not restated. It records the notice and its effect in the audit trail, shows both in
the changes applied and the notices of the profile, shows the adjustment in the run report and
the run lines of the period, and never writes to the Asset Register. Reads are open to the three
roles of the legal entities the user is authorised for and refused for other legal entities.

### DEP-E05-S01-T2 Show cost adjustments on the profile and in the run report

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfile`, `depreciation-service#getProfileSchedule`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`, `depreciation-service#getRunReport`

The Profile detail shows the cost adjustment among the changes applied (effective period, reason,
before and after values) and among the notices received, next to the data of the Asset Register.
The Schedule view shows the new segment's period amounts and the year subtotals. The Run detail
report lists the profile among those with a recalculation. No screen offers a way to enter or
change a cost adjustment, for any role.

## Out of this story

- A cost adjustment after the planned end period, on a fully depreciated or a low-value profile: S02.
- A negative adjustment that holds the profile, and its resolution: S03.
- Notices received while a run is calculated or released: S07.
- Several events for one asset in one period, in order: DEP-E06.
