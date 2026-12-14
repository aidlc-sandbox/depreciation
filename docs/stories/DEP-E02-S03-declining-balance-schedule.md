---
id: DEP-E02-S03
title: Declining-balance schedule with the switch to straight-line
epic: DEP-E02
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-015, DEP-BR-016, DEP-BR-017, DEP-BR-019, DEP-BR-020, DEP-BR-021, DEP-BR-022, DEP-BR-023, DEP-BR-024, DEP-BR-025, DEP-BR-027, DEP-BR-029, DEP-BR-030, DEP-EX-03, DEP-EX-04, DEP-UF-01, DEP-5, DEP-6]
decisions: [DEP-AD-001, DEP-AD-007, DEP-AD-010]
tasks:
  - id: DEP-E02-S03-T1
    target: depreciation-service
    operations: [depreciation-service#getProfileSchedule, depreciation-service#getProfile]
  - id: DEP-E02-S03-T2
    target: depreciation-app
    operations: [depreciation-service#getProfileSchedule, depreciation-service#getProfile]
---

# DEP-E02-S03 Declining-balance schedule with the switch to straight-line

## Story

As a fixed asset accountant, I want the schedule view to give a declining-balance profile its
depreciation period by period, with the year in which it switches to straight-line, so that I
can check it against the specification to the cent.

This realises DEP-UF-01 on the Schedule view for method `DB` (DEP-5.4, DEP-BR-029). It reuses
the segments, the first-year convention and the rounding that S02 delivers.

## Acceptance criteria

1. **DEP-BR-027, DEP-BR-019, DEP-BR-020, DEP-BR-022, DEP-BR-023, DEP-EX-03.** Given FA-00050302, `DB` with rate 40 %, cost 25,000.00, residual value 1,250.00 (5 %), base 23,750.00, life 5 years, in service 2025-04-15, when its schedule is read, then it shows planned end period 2030-P06 and, per fiscal year, R at the start / year amount / period amount / depreciation in the year / accumulated / NBV: 2025 (P04 to P12, 9 periods) 23,750.00 / 4,750.00 / 527.78 / 4,750.02 / 4,750.02 / 20,249.98; 2026 18,999.98 / 7,599.99 / 633.33 / 7,599.96 / 12,349.98 / 12,650.02; 2027 11,400.02 / 4,560.01 / 380.00 / 4,560.00 / 16,909.98 / 8,090.02; 2028 6,840.02 / 2,736.01 / 228.00 / 2,736.00 / 19,645.98 / 5,354.02; 2029 4,104.02 / 2,736.01 / 228.00 / 2,736.00 / 22,381.98 / 2,618.02; 2030 (P01 to P06) 1,368.02 / 1,368.02 / 228.00, with 228.02 in 2030-P06 / 1,368.02 / 23,750.00 / 1,250.00.
2. **DEP-BR-020, DEP-EX-03.** Given the schedule of criterion 1, when the years are read, then 2025 to 2028 apply `DB` (in 2028 the declining-balance and straight-line amounts are equal before rounding at 2,736.008, so the declining-balance amount is kept), 2029 applies straight-line as the switch, 2030 applies straight-line, and the profile shows that it has switched to straight-line. In the schedule, the segments of 2025 to 2028 state the method applied `DECLINING_BALANCE`, the segments of 2029 and 2030 state `STRAIGHT_LINE_AFTER_SWITCH`, only the 2029 segment is marked as the one that switched, and each of the six segments gives the declining-balance and the straight-line year amounts that were compared, rounded half-up to two decimals as DEP-EX-03 shows them.
3. **DEP-BR-020.** Given a profile that has switched to straight-line, when later segments are calculated, then the straight-line amount is used for each without comparing again.
4. **DEP-BR-020.** Given the same R, m and M, when the declining-balance amount before rounding is lower than the straight-line amount, then the straight-line amount is used; when they are equal, the declining-balance amount is used; the comparison is made before rounding.
5. **DEP-BR-022, DEP-BR-027, DEP-EX-04.** Given the profile of criterion 1, when the periods of 2025 are read, then each of 2025-P04 to 2025-P12 shows 527.78, with accumulated 527.78, 1,055.56, 1,583.34, 2,111.12, 2,638.90, 3,166.68, 3,694.46, 4,222.24 and 4,750.02 and NBV 24,472.22, 23,944.44, 23,416.66, 22,888.88, 22,361.10, 21,833.32, 21,305.54, 20,777.76 and 20,249.98.
6. **DEP-BR-029, DEP-BR-027.** Given an asset with cost 10,000.00, residual value 0.00, method `DB` with rate 10 %, life 5 years, in service 2025-01-10, when its schedule is read, then half the declining-balance full annual amount (500.00) is lower than half the straight-line one (1,000.00), so the first fiscal year is 1,000.00 over 12 periods of 83.33, 2025 shows depreciation 999.96, and the profile has switched to straight-line from its first fiscal year.
7. **DEP-BR-016, DEP-BR-017, DEP-BR-025, DEP-BR-021, DEP-BR-024.** Given the profile of criterion 1, when its segments are read, then each shows R, m, M, year amount and period amount; no period amount exceeds the remaining depreciable amount at its start; and the NBV never falls below the residual value.
8. **DEP-BR-015, DEP-BR-020.** Given a `DB` profile in its last fiscal year, when its schedule is read, then it has switched at the latest in that year, because m equals M.
9. **DEP-BR-001, DEP-BR-004, DEP-BR-002, DEP-UF-01.** Given an accountant, a supervisor and an auditor of LE01 and a user of LE02 only, when each opens the Schedule view of the profile of criterion 1, then the first three see it, the auditor with no control that changes data, and the user of LE02 is refused.
10. **DEP-3.2, DEP-UF-01.** Given a `DB` profile, when an authorised user opens the Schedule view, then each fiscal year shows the method applied to it (declining balance, straight-line, or straight-line by switch, the latter marked as the year of the switch) and the declining-balance and straight-line amounts compared.

## Tasks

### DEP-E02-S03-T1 Calculate the declining-balance schedule of a profile

**Target:** depreciation-service · **Operations:** `depreciation-service#getProfileSchedule`, `depreciation-service#getProfile`

For a profile of method `DB` the service calculates the declining-balance year amount of a
segment as R times the rate times m divided by 12 and the straight-line year amount on the same
R, m and M, compares them before rounding, and takes the straight-line amount when it is
higher, from then on for every later segment. In the first fiscal year it compares half the
declining-balance full annual amount with half the straight-line full annual amount and takes
half of the higher, switching from the first year if the straight-line half is higher. It
rounds, allocates, absorbs the difference in the planned end period and limits the amounts
exactly as for straight-line. It records on the profile that it has switched and answers, per
segment, the method that was applied (`DECLINING_BALANCE`, or `STRAIGHT_LINE_AFTER_SWITCH` from the
switch on), whether the segment is the one where it switched, and the declining-balance and
straight-line year amounts it compared.

### DEP-E02-S03-T2 Method applied on the Schedule view

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfileSchedule`, `depreciation-service#getProfile`

The Schedule view shows for a `DB` profile, per fiscal year, the method applied (declining
balance, straight-line, or straight-line by switch, the year of the switch marked), and the declining-balance and
straight-line amounts compared, next to the year amount and the other columns of S02, and the profile detail shows that the profile has switched to straight-line.

## Out of this story

- Straight-line and the first-year convention: S02. Low-value assets: S04.
- Changing the method or the rate of a profile: before its first depreciation S05, after it DEP-E04.
