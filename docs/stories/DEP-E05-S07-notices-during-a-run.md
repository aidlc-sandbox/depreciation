---
id: DEP-E05-S07
title: Notices received while a run is calculated or released
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-056, DEP-BR-057, DEP-BR-114, DEP-BR-118, DEP-19.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-007, DEP-AD-008, DEP-AD-010]
tasks:
  - id: DEP-E05-S07-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetCostAdjusted, depreciation-service#onAssetTransferred, depreciation-service#onAssetTakenOutOfUse, depreciation-service#onAssetReturnedToUse, depreciation-service#getRun, depreciation-service#listRunVersions, depreciation-service#recalculateRun, depreciation-service#submitRun, depreciation-service#releaseRun, depreciation-service#listNoticeExceptions, depreciation-service#listProfileNotices, depreciation-service#getRunReport, depreciation-service#listRunLines]
  - id: DEP-E05-S07-T2
    target: depreciation-app
    operations: [depreciation-service#getRun, depreciation-service#listRunVersions, depreciation-service#recalculateRun, depreciation-service#submitRun, depreciation-service#releaseRun, depreciation-service#listNoticeExceptions, depreciation-service#listProfileNotices, depreciation-service#getRunReport]
---

# DEP-E05-S07 Notices received while a run is calculated or released

## Story

As a fixed asset accountant, I want a notice of the Asset Register that arrives while a run is
calculated or released to be recorded at once, to make the run outdated when it concerns the
period, and to wait for the posting of a released run, so that no run is submitted, released or
posted with figures that miss a change, and no change alters a run behind my back.

This realises DEP-BR-056 and DEP-BR-057 for the notices of this epic, cost adjustments, transfers,
taking out of use and return to use (DEP-19.1), on the Run detail and Profile detail screens
(DEP-3.2). It uses S01, S04, S05 and S06 and the run states of DEP-E03 and the recalculation of
DEP-E03. The figures are those of FA-00110808 of DEP-EX-11 before its adjustment (cost 80,000.00,
904.76 per period in 2026, accumulated depreciation 21,714.24 at the end of 2026-P06), and of
FA-00031001 and its category `ITHW` of S05.

## Acceptance criteria

1. **DEP-BR-056.** Given the run of 2026-P07 of LE01 has version 1 `CALCULATED` with 904.76 for FA-00110808, when the notice of a cost adjustment of +12,000.00 with effective date 2026-07-01 is received, then the notice is recorded at once, version 1 and its amount of 904.76 are unchanged, and the run is marked outdated.
2. **DEP-BR-056.** Given the run of criterion 1 is outdated, when an accountant submits it or a supervisor releases it, then each is refused as outdated; when the accountant recalculates it, then version 2 is calculated with 1,094.76 for FA-00110808 (R 65,685.76, m 6, M 60), version 1 and its report are kept for inquiry, and the run is no longer outdated and may be submitted.
3. **DEP-BR-056, DEP-BR-076.** Given the runs of 2026-P05 and 2026-P06 are posted and the run of 2026-P07 is `CALCULATED`, when the notice of a cost adjustment with effective date 2026-05-15 is received, then it takes effect from 2026-P07, which is the period of the run, and the run is marked outdated.
4. **DEP-BR-056.** Given the run of 2026-P07 is `CALCULATED`, when the notice of a cost adjustment of +12,000.00 with effective date 2026-08-10 is received, then it takes effect from 2026-P08, after the period of the run, the run is not marked outdated and version 1 with 904.76 may be submitted.
5. **DEP-BR-056, DEP-BR-081.** Given the run of 2026-P07 is `CALCULATED` with FA-00031001 posted on cost centre 4100, when the notice of a transfer to cost centre 4200 with effective date 2026-07-10 is received, then the run is marked outdated, and the recalculated version 2 posts the 100.00 of the asset with cost centre 4200.
6. **DEP-BR-056, DEP-BR-084.** Given the runs up to 2026-P06 are posted and the run of 2026-P07 is `CALCULATED` with 100.00 for FA-00031001, when the notice that it was taken out of use on 2026-06-20 is received, then it is suspended from 2026-P07, which is the period of the run, the run is marked outdated, and the recalculated version 2 lists the profile as suspended with no amount; the 100.00 posted for 2026-P06 stays, because the period that contains the out-of-use date is depreciated in full.
7. **DEP-BR-056, DEP-BR-084, DEP-BR-087.** Given the run of 2026-P07 is `CALCULATED`, when the notice that FA-00031001 was taken out of use on 2026-07-12 is received, then it is suspended from 2026-P08 and the run is not marked outdated, and when the notice that a suspended asset returned to use on 2026-07-15 is received, then depreciation resumes in 2026-P08 and the run is not marked outdated.
8. **DEP-BR-057.** Given the run of 2026-P07 is `RELEASED` and its posting is in progress, when the notice of a cost adjustment of +12,000.00 with effective date 2026-07-01 is received for FA-00110808, then the notice is recorded, the profile and the run are not changed (the cost stays 80,000.00 and the run keeps 904.76), and the notice is listed as waiting for the posting of the run, in the notice exceptions and among the notices of the profile.
9. **DEP-BR-057, DEP-BR-076, DEP-BR-077.** Given the run of criterion 8 is posted (accumulated depreciation 22,619.00), when the waiting notice is applied, then the adjustment takes effect from 2026-P08, the posted 2026-P07 is not restated, and the new segment has R 64,781.00, m 5 and M 59, year amount 5,489.92 and period amount 1,097.98, and the notice is no longer waiting.
   > **Assumption Q6.** DEP-BR-057 applies the waiting change "after the run is posted" without saying how DEP-BR-076 then counts the effective period. Assumed: the effective period is determined when the change is applied, so that the notice of criterion 8, whose effective date is in 2026-P07, takes effect from the first period whose run is not posted, 2026-P08. Alternative: it is determined at receipt and the change is applied as a catch-up of 2026-P07.
10. **DEP-BR-057, DEP-BR-088.** Given the run of 2026-P07 is `RELEASED` with 100.00 for FA-00031001 and the notice that it was taken out of use on 2026-06-20 is received, then the notice waits; when the run is posted, the profile is `SUSPENDED` with first suspended period 2026-P07, and the run of 2026-P08 reverses the 100.00 of 2026-P07 with the line text `DEPR REVERSAL 2026-P07 ITHW`.
11. **DEP-BR-057.** Given the run of 2026-P07 is `RELEASED`, when the notice of a transfer of FA-00031001 to cost centre 4200 with effective date 2026-08-05 or the notice of a cost adjustment with effective date 2026-08-05 is received, then it is applied at once, because it takes effect after the period of the run, and the run is unchanged.
12. **DEP-BR-057.** Given the run of 2026-P07 is `REJECTED` or `POSTED`, when a notice arrives, then the profiles are no longer locked and the notice is applied by the rules of S01, S04, S05 and S06.
13. **DEP-BR-114.** Given a notice waiting for the posting of a released run, when the same notice is received again, then it is recognised and applied once, after the posting.
14. **DEP-BR-118.** Given a notice received during a run, when the audit trail is read, then it holds the record of its receipt with the time it was received, and later the record of its effect with the time it was applied, with the run and its version in both when the run was outdated or the notice waited; no user can change the records.
15. **DEP-BR-001, DEP-BR-004, DEP-BR-002.** Given an accountant, a supervisor and an auditor authorised for LE01, when each opens the Run detail of an outdated run, then each sees that it is outdated; only the accountant has the control to recalculate; the auditor has no control that changes the run; a user authorised for LE02 only is refused.
16. **DEP-3.2, DEP-BR-056.** Given an outdated run, when an accountant opens the Run detail, then they see the outdated indicator, the versions with their reports, and a recalculate control; when a supervisor tries to release it, the refusal is shown in the words of the rule.

## Tasks

### DEP-E05-S07-T1 Mark runs outdated and hold changes for a released run

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetCostAdjusted`, `depreciation-service#onAssetTransferred`, `depreciation-service#onAssetTakenOutOfUse`, `depreciation-service#onAssetReturnedToUse`, `depreciation-service#getRun`, `depreciation-service#listRunVersions`, `depreciation-service#recalculateRun`, `depreciation-service#submitRun`, `depreciation-service#releaseRun`, `depreciation-service#listNoticeExceptions`, `depreciation-service#listProfileNotices`, `depreciation-service#getRunReport`, `depreciation-service#listRunLines`

The service records every notice at once. A notice that arrives after the calculation of a run
version started never changes that version; when it takes effect in or before the period of the
run, the run is marked outdated, and submission and release are refused until a recalculation
creates a new version that includes it. A notice that takes effect after the period does not
outdate the run. From release until the run is posted or rejected, a notice that takes effect in or
before the period of the run is kept waiting, shown in the notice exceptions and the notices of the
profile, and applied after the posting, by the rules of the notice, with reversals or catch-up in
the next run; a notice that takes effect later is applied at once. Each notice is applied once, and
receipt and effect are audited with their times.

### DEP-E05-S07-T2 Show outdated runs and waiting notices

**Target:** depreciation-app · **Operations:** `depreciation-service#getRun`, `depreciation-service#listRunVersions`, `depreciation-service#recalculateRun`, `depreciation-service#submitRun`, `depreciation-service#releaseRun`, `depreciation-service#listNoticeExceptions`, `depreciation-service#listProfileNotices`, `depreciation-service#getRunReport`

The Run detail shows the outdated indicator and the versions with their reports, offers the
accountant to recalculate, and shows the refusal in the words of the rule when a submission or a
release is tried on an outdated run. The notices waiting for a released run are visible in the
Profile detail among the notices received, marked as waiting for the posting.

## Out of this story

- The states, release, return and posting of the run, and the recalculation itself: DEP-E03.
- Late disposal notices during a run: DEP-E06.
- Changes in estimate that arrive during a run: DEP-E04.
