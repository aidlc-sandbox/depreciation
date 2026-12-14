---
id: DEP-E05-S06
title: Notices received while a run is open make it outdated or wait for its posting
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-056, DEP-BR-057, DEP-BR-114, DEP-BR-118, DEP-19.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-007, DEP-AD-008, DEP-AD-010]
tasks:
  - id: DEP-E05-S06-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetCostAdjusted, depreciation-service#onAssetTransferred, depreciation-service#onAssetTakenOutOfUse, depreciation-service#onAssetReturnedToUse, depreciation-service#getRun, depreciation-service#listNoticeExceptions, depreciation-service#listProfileNotices]
  - id: DEP-E05-S06-T2
    target: depreciation-app
    operations: [depreciation-service#getRun, depreciation-service#listNoticeExceptions, depreciation-service#listProfileNotices]
---

# DEP-E05-S06 Notices received while a run is open make it outdated or wait for its posting

## Story

As a fixed asset accountant, I want a notice that arrives during a run to be recorded at once, to
make the run outdated when it concerns the run, and to wait for the posting of a released run, so
that no posted amount is changed under the supervisor and nothing is lost or applied twice.

This applies DEP-BR-056 and DEP-BR-057 to the notices of this epic: cost adjustments (S01, S02),
transfers (S03) and taking out of use and return to use (S04, S05). The run, its states and its
release belong to DEP-E03.

> **Assumption Q9.** A notice of taking out of use or return to use is compared with the period of the run by its out-of-use or return-to-use date, a transfer and a cost adjustment by their effective date, and it makes the run outdated when that date is in or before the period of the run. DEP-BR-056 speaks of the period in which the event "takes effect"; for a suspension the effect begins in the period after the date, but the run of the period in which the date falls already shows the change of state, so the run is outdated in that case too.

> **Assumption Q10.** When a released run is rejected, the notices that waited for it are applied then, as when it is posted, because DEP-BR-057 locks the profiles "until the run is posted or rejected" but says only that the changes are applied "after the run is posted". The alternative is to keep them waiting until the run is finally posted.

## Acceptance criteria

1. **DEP-BR-056.** Given version 1 of the run of 2026-P07 of LE01 is calculated, when the Asset Register notifies a cost adjustment of asset FA-00110808 with effective date 2026-07-01, then the notice is recorded at once with its time, version 1 is unchanged, and the run is marked outdated.
2. **DEP-BR-056.** Given the outdated run of criterion 1, when the accountant submits it or the supervisor releases it, then both are refused until the accountant recalculates; and given the recalculation, then version 2 includes the adjustment and the run is no longer outdated.
3. **DEP-BR-056.** Given version 1 of the run of 2026-P07 is calculated, when a transfer with effective date 2026-07-20, or a notice of taking out of use with out-of-use date 2026-07-20, or of return to use with date 2026-07-20 (Q9) is notified, then each makes the run outdated; and when a notice with effective date 2026-08-10 is notified, then the run is not outdated and the notice is applied by the run of 2026-P08.
4. **DEP-BR-056.** Given version 1 of the run of 2026-P07 is being calculated, when a notice with effective date in 2026-P07 is received, then it is recorded at once and does not change the version being calculated, and the run is outdated.
5. **DEP-BR-057.** Given the run of 2026-P07 is released and not yet posted, when a cost adjustment with effective date in 2026-P07 is notified, then it is recorded but not applied, the profile is unchanged, and the notice is listed as waiting for the posting of the run.
6. **DEP-BR-057.** Given the notice of criterion 5, when every batch of the run is accepted and the run is posted, then the adjustment is applied from 2026-P08 by DEP-BR-076, once, and it is no longer listed as waiting.
7. **DEP-BR-057.** Given the run of 2026-P07 is released and a notice of taking out of use with out-of-use date 2026-05-12 is notified, when the run is posted, then the profile is suspended from 2026-P06 and the next run reverses the posted periods from 2026-P06 as in S05.
8. **DEP-BR-057.** Given the run of 2026-P07 is released and a transfer with effective date 2026-07-20 is notified, when the run is rejected, then the profile is no longer locked, the transfer is applied by the same rules as when the run is posted (Q10), and the notice is no longer listed as waiting.
9. **DEP-BR-057.** Given the run of 2026-P07 is released, when a notice with effective date 2026-08-10 is notified, then it is not held back and is applied at once.
10. **DEP-BR-114.** Given a notice waiting for the posting, when it is received again, then it is recognised and neither listed twice nor applied twice.
11. **DEP-BR-118.** Given a notice recorded during a run, when the audit trail is read, then it shows the time of reception and, separately, the time at which its effect was applied, with the user or notice as cause.
12. **DEP-BR-001, DEP-BR-004.** Given an accountant, a supervisor and an auditor, when each opens the run and the list of notices, then each sees the outdated indicator and the waiting notices, and none has a function to apply or discard a notice.
13. **DEP-BR-002.** Given a user authorised only for LE01, when the user asks for the notices or the run of LE02, then the request is refused.

## Tasks

### DEP-E05-S06-T1 Outdate runs and hold notices for a released run

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetCostAdjusted`, `depreciation-service#onAssetTransferred`, `depreciation-service#onAssetTakenOutOfUse`, `depreciation-service#onAssetReturnedToUse`, `depreciation-service#getRun`, `depreciation-service#listNoticeExceptions`, `depreciation-service#listProfileNotices`

The service records every notice of the four kinds at once, with the time of reception. A notice
received after the calculation of a run version has started never changes that version. When its date
is in or before the period of a run that is calculated or being calculated, the run is marked
outdated and its submission and release are refused until it is recalculated; a later date does
not make it outdated. From the release of a run until it is posted or rejected, the service applies
to the profiles of the run no notice whose date is in or before its period: the notice stays recorded
and is listed as waiting, and it is applied once, in order of reception, when the run is posted or
rejected, from the period the rules of S01 to S05 give. A notice received again is recognised. The
times of reception and of application are in the audit trail. It answers the three roles for
their legal entities only.

### DEP-E05-S06-T2 Show the outdated run and the waiting notices

**Target:** depreciation-app · **Operations:** `depreciation-service#getRun`, `depreciation-service#listNoticeExceptions`, `depreciation-service#listProfileNotices`

On the Run detail the user sees that the run is outdated and that it has to be recalculated, and on
the notices of a profile and the exceptions of the legal entity the notices waiting for the posting of
a released run. The screens are read only for the auditor and offer the user's authorised legal
entities only.

## Out of this story

- The states of the run, its recalculation, release, posting and rejection: DEP-E03.
- Late disposal notices and several events in one period: DEP-E06.
