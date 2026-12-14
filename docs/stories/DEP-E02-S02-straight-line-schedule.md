---
id: DEP-E02-S02
title: Straight-line schedule with the half-year convention
epic: DEP-E02
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-013, DEP-BR-015, DEP-BR-016, DEP-BR-017, DEP-BR-018, DEP-BR-021, DEP-BR-022, DEP-BR-023, DEP-BR-024, DEP-BR-025, DEP-BR-026, DEP-BR-027, DEP-BR-028, DEP-BR-030, DEP-EX-01, DEP-EX-02, DEP-EX-05, DEP-UF-01, DEP-5, DEP-6]
decisions: [DEP-AD-001, DEP-AD-004, DEP-AD-007, DEP-AD-010]
tasks:
  - id: DEP-E02-S02-T1
    target: depreciation-service
    operations: [depreciation-service#getProfileSchedule]
  - id: DEP-E02-S02-T2
    target: depreciation-app
    operations: [depreciation-service#getProfileSchedule, depreciation-service#getProfile]
---

# DEP-E02-S02 Straight-line schedule with the half-year convention

## Story

As a fixed asset accountant, I want to read in the schedule view the depreciation a straight-line
profile will receive period by period up to its planned end period, so that I can check it
against the specification to the cent before the first run.

This realises DEP-UF-01 on the Schedule view (DEP-3.2) for method `SL`, with the first-year
convention of DEP-6, the segments of DEP-5.2, the rounding of DEP-5.5 and the absorption of the
rounding difference in the planned end period. It uses the profiles S01 creates. The declining
balance method is S03 and low-value assets are S04.

## Acceptance criteria

1. **DEP-BR-018, DEP-BR-021, DEP-BR-022, DEP-BR-027, DEP-BR-026, DEP-BR-028, DEP-EX-01.** Given FA-00010231, `SL`, cost 12,000.00, residual value 0.00, life 5 years, in service 2025-03-10, when its schedule is read, then it shows planned end period 2030-P06 and, per fiscal year: 2025 P03 to P12 (10 periods) year amount 1,200.00, period amount 120.00, accumulated 1,200.00, NBV 10,800.00; 2026, 2027, 2028 and 2029 year amount 2,400.00 and period amount 200.00, accumulated 3,600.00, 6,000.00, 8,400.00 and 10,800.00, NBV 8,400.00, 6,000.00, 3,600.00 and 1,200.00; 2030 P01 to P06 year amount 1,200.00, period amount 200.00, accumulated 12,000.00, NBV 0.00.
2. **DEP-BR-021, DEP-BR-022, DEP-BR-023, DEP-BR-025, DEP-EX-02.** Given FA-00020417, `SL`, cost 10,000.00, residual value 500.00 (5 %), base 9,500.00, life 7 years, in service 2025-08-20, when its schedule is read, then it shows planned end period 2032-P06 and, per fiscal year, year amount / depreciation in the year / accumulated / NBV: 2025 678.57 / 678.55 / 678.55 / 9,321.45; 2026 1,357.15 / 1,357.20 / 2,035.75 / 7,964.25; 2027 1,357.14 / 1,357.20 / 3,392.95 / 6,607.05; 2028 1,357.12 / 1,357.08 / 4,750.03 / 5,249.97; 2029 1,357.13 / 1,357.08 / 6,107.11 / 3,892.89; 2030 1,357.16 / 1,357.20 / 7,464.31 / 2,535.69; 2031 1,357.13 / 1,357.08 / 8,821.39 / 1,178.61; 2032 678.61 / 678.61 / 9,500.00 / 500.00.
3. **DEP-BR-022, DEP-BR-023, DEP-EX-02.** Given the schedule of criterion 2, when its periods are read, then 2025-P08 to 2025-P12 each show 135.71 (accumulated 135.71, 271.42, 407.13, 542.84, 678.55; NBV 9,864.29, 9,728.58, 9,592.87, 9,457.16, 9,321.45), 2032-P01 to 2032-P05 each show 113.10 (accumulated 8,934.49, 9,047.59, 9,160.69, 9,273.79, 9,386.89) and 2032-P06 shows 113.11 with accumulated 9,500.00 and NBV 500.00.
4. **DEP-BR-016, DEP-BR-017, DEP-BR-018, DEP-EX-02.** Given the schedule of criterion 2, when the segment of fiscal year 2026 is read, then it shows R 8,821.45, m 12, M 78, year amount 1,357.15 and period amount 113.10, and the 2025 segment shows first period 2025-P08, m 5 and year amount 678.57.
5. **DEP-BR-025.** Given the schedule of criterion 2, when the sum of the period amounts of a year differs from its year amount (2026: 1,357.20 against 1,357.15), then the difference is not corrected within the year but is taken into R of the next segment.
6. **DEP-BR-027, DEP-BR-030, DEP-BR-026, DEP-EX-05.** Given FA-00031001 and FA-00031002, `SL`, cost 6,000.00 each, residual value 0.00, life 5 years, in service 2025-01-02 and 2025-12-30, when their schedules are read, then the first starts in 2025-P01 with 12 periods of 50.00, the second starts in 2025-P12 with one period of 600.00, both show depreciation 600.00 in 2025 and 1,200.00 in 2026, and both planned end period 2030-P06.
7. **DEP-BR-024, DEP-BR-023.** Given an asset with cost 0.01, `SL`, life 1 year, no residual value, in service 2025-P12, when its schedule is read, then 2025-P12 shows 0.01, accumulated 0.01 equals the depreciable base, and no later period shows more than 0.00; and in no schedule does a period amount exceed the remaining depreciable amount at the start of its period.
8. **DEP-BR-013, DEP-BR-017.** Given a profile whose in-service date is in a future period of 2027, when its schedule is read, then the periods before its in-service period show no depreciation and its first segment starts in the in-service period with R equal to the depreciable base.
9. **DEP-BR-015, DEP-3.2.** Given a profile in state `PENDING` or `NOT_DEPRECIATED`, when its schedule is read, then it has no periods.
10. **DEP-BR-001, DEP-BR-004, DEP-UF-01.** Given an accountant, a supervisor and an auditor of LE01, when each opens the Schedule view of a profile, then all three see it; the auditor sees no control that changes data.
11. **DEP-BR-002.** Given a user authorised for LE01 only, when they ask for the schedule of a profile of LE02, then it is refused.
12. **DEP-3.2, DEP-UF-01.** Given a profile, when an authorised user opens the Schedule view, then it shows the periods up to the planned end period grouped by fiscal year with the year amount, the depreciation in the year, the accumulated depreciation and the NBV at year end, each period showing its amount, accumulated depreciation, NBV and whether it is posted, calculated or projected; as long as no run has been posted every period is projected.

> **Assumption Q6.** The schedule of the Contract carries, per segment, R, m, M, the year amount and the period amount, but not the method applied (`DB`, `SL`, switched), which DEP-EX-03 gives per fiscal year. I assume each segment of the schedule also states the method applied; see the Gap on the Contract in the pull request.

## Tasks

### DEP-E02-S02-T1 Calculate the straight-line schedule of a profile

**Target:** depreciation-service · **Operations:** `depreciation-service#getProfileSchedule`

The service calculates, for a profile of method `SL`, the periods from the period of entry into
service to the planned end period. The first fiscal year is one segment bearing half the
depreciable base divided by the useful life, rounded half-up, divided evenly over the periods
from the in-service period to period 12. Every later fiscal year is a segment whose year amount
is R times m divided by M, rounded half-up and divided evenly by m, rounded half-up; R is the
base less the accumulated depreciation of the schedule so far, so differences of rounding
carry forward. The planned end period takes the remaining depreciable amount, and no period
amount exceeds the remaining depreciable amount. It returns the periods with amounts,
accumulated depreciation and NBV, the year subtotals and the segments with R, m and M, and
nothing for a profile that is not depreciated. It refuses legal entities that do not fit the
user and gives the auditor reading only.

### DEP-E02-S02-T2 Schedule view screen

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfileSchedule`, `depreciation-service#getProfile`

From the Profile detail the user opens the Schedule view of a profile and sees, per fiscal year,
the year amount, the depreciation in the year, the accumulated depreciation and the NBV at year
end, and can expand the year into its periods, each marked posted, calculated or projected.
The profile's identification and planned end period are shown above the schedule. A profile
without depreciation shows that it has no periods.

## Out of this story

- Declining balance and the switch to straight-line: S03. Low-value assets: S04.
- The posted and calculated periods come from the runs of DEP-E03; until then every period is projected.
- Recalculation after an amendment: S05; after changes in estimate, cost adjustments and disposals: DEP-E04, DEP-E05, DEP-E06.
