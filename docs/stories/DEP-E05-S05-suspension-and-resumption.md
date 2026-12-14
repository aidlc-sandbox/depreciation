---
id: DEP-E05-S05
title: Suspend and resume depreciation with the use of the asset
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-014, DEP-BR-016, DEP-BR-049, DEP-BR-084, DEP-BR-085, DEP-BR-086, DEP-BR-087, DEP-BR-111, DEP-BR-112, DEP-BR-113, DEP-BR-114, DEP-BR-118, DEP-14.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-006, DEP-AD-007, DEP-AD-008, DEP-AD-010]
tasks:
  - id: DEP-E05-S05-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetTakenOutOfUse, depreciation-service#onAssetReturnedToUse, depreciation-service#getProfile, depreciation-service#listProfiles, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices, depreciation-service#listNoticeExceptions, depreciation-service#getRunReport, depreciation-service#listRunLines, depreciation-service#publishDepreciationSuspended, depreciation-service#publishDepreciationResumed]
  - id: DEP-E05-S05-T2
    target: depreciation-app
    operations: [depreciation-service#getProfile, depreciation-service#listProfiles, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices, depreciation-service#getRunReport]
---

# DEP-E05-S05 Suspend and resume depreciation with the use of the asset

## Story

As a fixed asset accountant, I want depreciation to stop when the Asset Register notifies that an
asset is out of use and to resume when it is back in use, with the suspended profiles listed and
counted in the run report, so that depreciation follows use and I can review every change of state
before the supervisor releases the run.

This realises DEP-14.1 (DEP-BR-084, DEP-BR-085, DEP-BR-086, DEP-BR-087) on the Profile list, Profile
detail and Run detail screens (DEP-3.2). It builds on S01 for notices and on the runs of DEP-E03.
The specification has no worked example of a suspension; the figures below are those of two assets
of the kind of DEP-EX-05, in service on 2025-01-02. A late notice that reverses posted periods is S06,
and suspended profiles in projections are DEP-E07.

Figures used. FA-00031001 of LE01 (`ITHW`, cost 6,000.00, residual value 0.00, 5 years, planned end
2030-P06, cost centre 4100): 50.00 per period in 2025, 100.00 per period in 2026, accumulated
depreciation 1,100.00 and NBV 4,900.00 at the end of 2026-P05. FA-00031003 (same category, cost
3,000.00, 5 years, in service 2025-01-02): 25.00 per period in 2025, 50.00 in 2026, accumulated
depreciation 550.00 and NBV 2,450.00 at the end of 2026-P05.

## Acceptance criteria

1. **DEP-BR-084, DEP-BR-014.** Given FA-00031001 is `ACTIVE`, when the notice that it was taken out of use on 2026-05-20, with a reason, is received before the run of 2026-P05 is calculated, then the run of 2026-P05 depreciates it in full (100.00), and the profile is `SUSPENDED` from 2026-P06 with the out-of-use date 2026-05-20, the reason and the first suspended period 2026-P06 recorded.
2. **DEP-BR-085.** Given the profile of criterion 1 is `SUSPENDED` and the runs of 2026-P06, 2026-P07 and 2026-P08 are posted, when the profile is shown, then no depreciation was calculated for those periods, accumulated depreciation is still 1,100.00 and NBV still 4,900.00.
3. **DEP-BR-086.** Given FA-00031001 and FA-00031003 are both `SUSPENDED` from 2026-P06 (out-of-use dates 2026-05-20 and 2026-05-27), when the run of 2026-P06 is prepared, then the run lists each of them without depreciating it, with out-of-use date, reason and first suspended period 2026-P06, and its report shows 2 suspended profiles with a total NBV of 7,350.00 (4,900.00 and 2,450.00) for category `ITHW`.
4. **DEP-BR-086, DEP-14.1.** Given the profiles of criterion 3 became suspended from 2026-P06, when the run report of 2026-P06 is shown, then both are listed among the profiles whose state changed in the period, as suspended.
   > **Assumption Q3.** The text after DEP-BR-088 says the report of "the period in which a profile is suspended or resumes" lists it, without saying whether that is the period that contains the out-of-use date or the first suspended period. Assumed: the first suspended period for a suspension (the period from which the state is `SUSPENDED`) and the period of resumption for a resumption. Alternative: the period that contains the out-of-use date or return-to-use date.
5. **DEP-BR-087, DEP-BR-014.** Given FA-00031001 is `SUSPENDED` with accumulated depreciation 1,100.00, when the notice that it returned to use on 2026-09-15 is received, then the profile is `ACTIVE`, the return-to-use date 2026-09-15 and the period of resumption 2026-P10 are recorded, and depreciation resumes in 2026-P10, the period following the one that contains the return date.
6. **DEP-BR-087, DEP-BR-085.** Given the profile of criterion 5, when the runs of 2026-P10, 2026-P11 and 2026-P12 are posted, then 2026-P06 to 2026-P09 have no depreciation and are not caught up, each of the three periods depreciates 108.89, the depreciation of 2026 is 826.67 in total (500.00 for P01 to P05 and 326.67 for P10 to P12), and accumulated depreciation at the end of 2026 is 1,426.67 and NBV 4,573.33.
   > **Decided (Clarification of DEP-BR-087).** The resumption is a recalculation: the segment in force ends with 2026-P05 and a new segment starts at 2026-P10 (DEP-BR-016) with R = 4,900.00 (unchanged by the suspension, DEP-BR-085), m = 3 (2026-P10 to P12), M = 45 (2026-P10 to the unchanged planned end period 2030-P06), year amount 4,900.00 × 3 / 45 = 326.67 and period amount 108.89. The suspended periods are not caught up and the planned end period does not move.
7. **DEP-BR-087, DEP-BR-049.** Given the resumption of criterion 5, when the run report of 2026-P10 is shown, then FA-00031001 is among the profiles whose state changed in the period, as resumed, is no longer in the list of suspended profiles, and is listed among the recalculations with R 4,900.00, m 3, M 45 and the new period amount 108.89.
8. **DEP-BR-087.** Given an asset taken out of use on 2026-05-10 and returned to use on 2026-05-25, both notices processed, when the runs of 2026-P05 and 2026-P06 are calculated, then no period is suspended, the profile is `ACTIVE`, and 2026-P06 is depreciated 100.00 as in the general rules.
9. **DEP-BR-084, DEP-BR-014.** Given a profile that is not `ACTIVE` (for example `PENDING`, `HELD` or `FULLY_DEPRECIATED`), when a notice that the asset was taken out of use is received, then the profile is not suspended, it stays in its state, and the notice is listed as a notice exception to the accountant.
   > **Assumption Q5.** DEP-BR-014 allows `SUSPENDED` only from `ACTIVE` and DEP-BR-114 only speaks of notices for an asset without profile. Assumed: a notice that cannot be applied to the state of the profile is held and reported as a notice exception, not applied and not dropped. Alternative: it is applied to a `FULLY_DEPRECIATED` profile as well.
10. **DEP-BR-111, DEP-BR-112.** Given the suspension of criterion 1 has been recorded, when it is published, then one `DepreciationSuspended` event with asset identifier, legal entity, out-of-use date 2026-05-20, first suspended period 2026-P06 and reason is published once, and no `DepreciationProfileStateChanged` event; given the resumption of criterion 5, then one `DepreciationResumed` event with asset identifier, legal entity, return-to-use date 2026-09-15 and period of resumption 2026-P10 is published once, after the first, in the order the changes happened; a duplicate or a refused notice publishes none.
11. **DEP-BR-114.** Given the notice of criterion 1 has been processed, when it is received a second time, then it has no further effect; given a notice of taking out of use or return to use for an asset without profile, then it is held and listed as a notice exception.
12. **DEP-BR-113.** Given a suspension or a resumption has been applied, when the Profile detail shows the data of the Asset Register next to the copy, then Depreciation has sent no change to the Asset Register.
13. **DEP-BR-118.** Given a notice of taking out of use or return to use, when the audit trail is read, then it holds a record of the notice and of its effect with the state before and after, the dates, the notice as the cause, the function and the time; no user can change the record.
14. **DEP-BR-001, DEP-BR-004, DEP-BR-002.** Given an accountant, a supervisor and an auditor authorised for LE01, when each opens the Profile detail and the run report, then each sees the suspension and the lists; no role has a control that suspends or resumes; a user authorised for LE02 only is refused.
15. **DEP-BR-086, DEP-3.2.** Given suspended profiles, when an accountant filters the Profile list of LE01 by state `SUSPENDED` and opens one, then they see since when (the out-of-use date and first suspended period) and why (the reason), and the Run detail report shows the number and the NBV by category.

## Tasks

### DEP-E05-S05-T1 Suspend and resume on the notices

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetTakenOutOfUse`, `depreciation-service#onAssetReturnedToUse`, `depreciation-service#getProfile`, `depreciation-service#listProfiles`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`, `depreciation-service#listNoticeExceptions`, `depreciation-service#getRunReport`, `depreciation-service#listRunLines`, `depreciation-service#publishDepreciationSuspended`, `depreciation-service#publishDepreciationResumed`

The service takes the notices of taking out of use and return to use once each. It depreciates in
full the period that contains the out-of-use date, sets the profile to `SUSPENDED` from the next
period with the date, the reason and the first suspended period, calculates nothing for it in any
run and keeps its accumulated depreciation and NBV; it sets the profile to `ACTIVE` on the return
notice, with the return date and the period of resumption, and from the period after the return date
starts a new segment on the remaining depreciable amount, spread over the periods left up to the
unchanged planned end period, without catching up the suspended periods. It lists the suspended profiles in each
run with date, reason and first suspended period, reports their number and total NBV by category
and lists the profiles whose state changed in the period. It publishes `DepreciationSuspended` and
`DepreciationResumed` once each, after the change is recorded. A notice for a profile whose state
does not allow it is held as an exception. It audits each notice and its effect, never writes to
the Asset Register and limits reads to the legal entities of the user.

### DEP-E05-S05-T2 Show suspended profiles and the report lists

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfile`, `depreciation-service#listProfiles`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`, `depreciation-service#getRunReport`

The Profile list can be restricted to suspended profiles. The Profile detail shows, for a suspended
profile, since when and why, and for a resumed one the return date and the period of resumption.
The Run detail report shows the suspended profiles with their dates and reason, the number and NBV by
category, and the profiles suspended or resumed in the period, for the supervisor to review before
release. No screen offers a control to suspend or resume.

## Out of this story

- A late notice of taking out of use that reverses posted periods: S06.
- Notices received while a run is calculated or released: S07.
- Suspended profiles in projections: DEP-E07.
- A full disposal in the same period as the taking out of use: DEP-E06.
