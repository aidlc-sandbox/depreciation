---
id: DEP-E05-S04
title: Taking out of use suspends depreciation and return to use resumes it
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-014, DEP-BR-084, DEP-BR-085, DEP-BR-086, DEP-BR-087, DEP-BR-111, DEP-BR-112, DEP-BR-114, DEP-BR-118, DEP-14, DEP-14.1, DEP-19.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-006, DEP-AD-007, DEP-AD-008, DEP-AD-010]
tasks:
  - id: DEP-E05-S04-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetTakenOutOfUse, depreciation-service#onAssetReturnedToUse, depreciation-service#publishDepreciationSuspended, depreciation-service#publishDepreciationResumed, depreciation-service#getRunReport, depreciation-service#listRunLines, depreciation-service#getProfile, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices, depreciation-service#listNoticeExceptions]
  - id: DEP-E05-S04-T2
    target: depreciation-app
    operations: [depreciation-service#getProfile, depreciation-service#listProfileAppliedChanges, depreciation-service#getRunReport]
---

# DEP-E05-S04 Taking out of use suspends depreciation and return to use resumes it

## Story

As a fixed asset accountant, I want an asset taken out of use to stop being depreciated from the
following period and to resume when it is returned to use, with the suspended profiles listed in
every run and counted with their NBV, so that depreciation follows use and the supervisor sees
every change of state before release.

This realises DEP-14.1 and the notices of taking out of use and return to use of DEP-19.1, on the
Profile detail and Run detail of DEP-3.2. It relies on the run and its report of DEP-E03 and on the
profile views of S01. Notices that arrive after later runs were posted are S05.

> **Assumption Q5.** When the out-of-use date and the return-to-use date fall in the same period, each notice is processed and publishes its own event once as a fact (DEP-BR-112), the first suspended period and the period of resumption are both the period after, and no period is suspended or left undepreciated. DEP-BR-087 only says that no period is suspended; the alternative is to publish no event for such a pair.

> **Assumption Q6.** A notice of return to use for a profile that is not suspended, and a notice of taking out of use for a profile that is not `ACTIVE` (already suspended, held, pending, fully depreciated, not depreciated or closed, as the only transition to `SUSPENDED` of DEP-BR-014 is from `ACTIVE`), are recorded, listed as notice exceptions and have no effect, as DEP-BR-114 only treats a notice for an asset without profile.

> **Assumption Q7.** When a return-to-use notice arrives after the run of the period following the return-to-use date was posted, depreciation resumes in the first period of the legal entity whose run is not posted, as DEP-BR-076 does for cost adjustments, and the periods already posted as suspended are not caught up, as DEP-BR-085 says suspended periods are not. The alternative is a catch-up of those periods, since the asset was in use.

> **Assumption Q8.** The profiles with a change of state that DEP-BR-088's closing text puts in the run report are listed in the run of the first suspended period for a suspension and in the run of the period of resumption for a resumption, with the date and reason received, because those are the periods in which the state takes effect.

## Acceptance criteria

1. **DEP-BR-084, DEP-BR-014.** Given asset FA-00110808 of LE01 in state `ACTIVE`, straight-line, period amount 904.76, and the run of 2026-P06 not posted, when the Asset Register notifies it taken out of use on 2026-06-10 with reason "long repair", then 2026-P06 is depreciated in full (904.76) and the profile is `SUSPENDED` from 2026-P07, recording the out-of-use date 2026-06-10, the reason and the first suspended period 2026-P07.
2. **DEP-BR-084, DEP-BR-111.** Given the suspension of criterion 1, when it is recorded, then one `DepreciationSuspended` event is published with the asset, legal entity, out-of-use date, first suspended period and reason, after the change was recorded, and none is published when the notice is received again.
3. **DEP-BR-085.** Given the profile of criterion 1 suspended from 2026-P07 with accumulated depreciation A, when the runs of 2026-P07 and 2026-P08 are calculated, then no depreciation is calculated for it in either, and its accumulated depreciation and NBV remain A and cost less A.
4. **DEP-BR-086, DEP-BR-049.** Given LE01 has suspended profiles FA-1 (MACH, NBV 10,000.00), FA-2 (MACH, NBV 5,000.00) and FA-3 (OFFC, NBV 1,000.00), when the run of 2026-P08 is calculated, then the run lists each of the three without depreciating it, with out-of-use date, reason and first suspended period, and the report shows 3 suspended profiles with NBV 15,000.00 for MACH and 1,000.00 for OFFC.
5. **DEP-BR-087, DEP-BR-014.** Given the suspended profile of criterion 1 and the run of 2026-P10 not posted, when the Asset Register notifies it returned to use on 2026-09-15, then the profile is `ACTIVE`, records the return-to-use date 2026-09-15 and the period of resumption 2026-P10, and 2026-P10 is depreciated.
6. **DEP-BR-087, DEP-BR-111.** Given the resumption of criterion 5, when it is recorded, then one `DepreciationResumed` event is published with the asset, legal entity, return-to-use date and period of resumption, and none when the notice is received again.
7. **DEP-BR-085, DEP-BR-087.** Given the resumption of criterion 5, when the run of 2026-P10 is calculated, then it holds the amount of 2026-P10 only, and the suspended periods 2026-P07 to 2026-P09 are not caught up.
8. **DEP-BR-087.** Given an asset taken out of use on 2026-06-05 and returned to use on 2026-06-20, both notified before the run of 2026-P07, when the notices are processed, then each publishes its event once, no period is suspended, and 2026-P07 is depreciated as usual (Q5).
9. **DEP-BR-114.** Given a taking-out-of-use notice already processed, when it is received again, then it is recognised and has no further effect; and given a notice for an asset without profile, when it is received, then it is held and listed as an exception; and given a return-to-use notice for a profile that is not suspended, when it is received, then it is recorded and listed as an exception without effect (Q6).
10. **DEP-BR-087.** Given a return-to-use notice received after the run of 2026-P10 was posted while the profile was suspended, when the run of 2026-P11 is not posted, then the profile resumes in 2026-P11 and 2026-P10 is not caught up (Q7).
11. **DEP-BR-086, DEP-BR-084, DEP-BR-087, DEP-BR-049.** Given the suspension of criterion 1 and the resumption of criterion 5, when the run reports of 2026-P07 and 2026-P10 are read, then the first lists the profile among the profiles with a change of state, suspended, with out-of-use date and reason, and the second lists it as resumed with the return-to-use date (Q8).
12. **DEP-BR-014, DEP-BR-084.** Given a suspended profile, when the user opens its detail, then it shows the state `SUSPENDED` and since when and why; and given a profile in state `HELD`, when a taking-out-of-use notice is received, then it is recorded as an exception and the state does not change (Q6).
13. **DEP-BR-118.** Given a suspension and a resumption, when the audit trail is read, then each is listed with the notice as cause, the before and after state, the function and the time.
14. **DEP-BR-001, DEP-BR-004.** Given an accountant, a supervisor and an auditor, when each opens the profile and the run report, then each sees the state, its dates and the lists of criteria 4 and 11, and none has a function to suspend or resume a profile.
15. **DEP-BR-002.** Given a user authorised only for LE01, when the user asks for a profile or run report of LE02, then the request is refused.

## Tasks

### DEP-E05-S04-T1 Suspend and resume on the notices

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetTakenOutOfUse`, `depreciation-service#onAssetReturnedToUse`, `depreciation-service#publishDepreciationSuspended`, `depreciation-service#publishDepreciationResumed`, `depreciation-service#getRunReport`, `depreciation-service#listRunLines`, `depreciation-service#getProfile`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`, `depreciation-service#listNoticeExceptions`

The service takes the notices of taking out of use and return to use. On the first it depreciates
in full the period containing the out-of-use date and sets the profile to suspended from the
following period, keeping the out-of-use date, the reason and the first suspended period. On the
second it sets the profile to active, keeps the return-to-use date and the period of resumption,
and depreciates from the period following the return-to-use date. While suspended it calculates
nothing, keeps accumulated depreciation and NBV, and does not catch up suspended periods. A notice
already processed is recognised, one for an asset without profile is held, and one that does not
fit the state of the profile is listed as an exception. Each change publishes its event once, after
it is recorded and in order. The run lists every suspended profile with out-of-use date, reason and
first suspended period, and its report counts them with their NBV by category and lists the profiles
suspended or resumed in the period. Every change is in the applied changes and the audit trail.
It answers the three roles for their legal entities only and offers no way to suspend or resume.

### DEP-E05-S04-T2 Show suspended profiles and changes of state

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfile`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#getRunReport`

On the Profile detail the user reads the state and, if suspended, since when and why, with the
suspension and resumption among the changes applied. On the Run detail the report shows the
suspended profiles with their number and NBV by category and the list of profiles whose state
changed in the period, for the supervisor to review before release. The screens are read only for
the auditor, and offer the user's authorised legal entities only.

## Out of this story

- Late notices of taking out of use and the reversal of posted periods: S05.
- Notices received while a run is calculated or released: S06.
- Suspended profiles in projections: DEP-E07.
- A full disposal in the same period as a taking out of use: DEP-E06.
