---
id: DEP-E05-S03
title: Transfer within the legal entity moves the depreciation to the new cost centre
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-081, DEP-BR-082, DEP-BR-114, DEP-BR-118, DEP-13, DEP-19.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-007, DEP-AD-010]
tasks:
  - id: DEP-E05-S03-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetTransferred, depreciation-service#listRunLines, depreciation-service#getProfile, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices, depreciation-service#listNoticeExceptions]
  - id: DEP-E05-S03-T2
    target: depreciation-app
    operations: [depreciation-service#getProfile, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices]
---

# DEP-E05-S03 Transfer within the legal entity moves the depreciation to the new cost centre

## Story

As a fixed asset accountant, I want the depreciation of a period to be posted with the cost centre
the asset has on the last day of the period, and posted depreciation never reclassified, so that
the expense follows the asset without restating the books.

This realises DEP-13 and the transfer notice of DEP-19.1. It needs the run lines of DEP-E03 to show
the cost centre posted, and uses the profile views of S01. Transfers between legal entities are
DEP-E06.

> **Assumption Q4.** A transfer notice that carries only a new location and no cost centre changes the location on the profile and has no effect on depreciation, as the Contract makes the cost centre optional and DEP-BR-081 speaks only of the cost centre.

## Acceptance criteria

1. **DEP-BR-081.** Given asset FA-00110808 of LE01 on cost centre CC100 and the run of 2026-P05 not posted, when the Asset Register notifies a transfer to cost centre CC200 with effective date 2026-05-20, then the whole depreciation of 2026-P05 is calculated with cost centre CC200 in the run lines.
2. **DEP-BR-081.** Given the transfer of criterion 1 with effective date 2026-05-31, the last day of 2026-P05, when the run of 2026-P05 is calculated, then CC200 applies to the whole period; with effective date 2026-06-01, 2026-P05 is calculated with CC100 and 2026-P06 with CC200.
3. **DEP-BR-082.** Given the run of 2026-P05 is posted with CC100, when the transfer to CC200 with effective date 2026-05-20 is notified afterwards, then the depreciation posted for 2026-P05 and earlier stays with CC100, the accumulated depreciation is not moved between cost centres, and CC200 applies from the run of 2026-P06.
4. **DEP-BR-081, DEP-BR-082.** Given a transfer applied, when the profile is viewed, then its cost centre is the new one, the applied changes show the transfer with its effective date and the old and new cost centre, and the depreciation amounts of the profile are the same as without the transfer.
5. **DEP-BR-081.** Given a transfer notice with a new location and no cost centre, when it is processed, then the location of the profile changes, the cost centre stays and the run lines are unchanged.
6. **DEP-BR-114.** Given a transfer notice already processed, when it is received again, then it is recognised and has no further effect; and given a transfer notice for an asset without profile, when it is received, then it is held and listed as an exception until the profile exists.
7. **DEP-BR-118.** Given a transfer applied, when the audit trail is read, then it lists the notice as cause, the before and after cost centre and location, the function and the time.
8. **DEP-BR-001, DEP-BR-004.** Given an accountant, a supervisor and an auditor, when each opens the profile, then each sees the transfer, and none has a function to enter or change a transfer.
9. **DEP-BR-002.** Given a user authorised only for LE01, when the user asks for the run lines or the profile of an asset of LE02, then the request is refused.

## Tasks

### DEP-E05-S03-T1 Record transfers and post by cost centre

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetTransferred`, `depreciation-service#listRunLines`, `depreciation-service#getProfile`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`, `depreciation-service#listNoticeExceptions`

The service takes the transfer notice of the Asset Register within the legal entity, recognises one
it already processed and holds one for an asset without profile. It keeps for the profile the cost
centre history with effective dates, so that the calculation of a period uses the cost centre valid
on the last day of that period and puts it on the run lines. A notice received after the run of the
period of its effective date was posted never reclassifies posted depreciation nor accumulated
depreciation; the new cost centre applies from the next run. The amounts of depreciation are not
changed. It records the transfer in the applied changes and the audit trail, shows it on the
profile, and answers the three roles for their legal entities only. It offers no way to enter a
transfer.

### DEP-E05-S03-T2 Show the transfer on the profile

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfile`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`

On the Profile detail the user reads the current cost centre, the transfers among the changes
applied and the notice among the notices received, read only for every role, for the user's
authorised legal entities only.

## Out of this story

- Transfers between legal entities, treated as a disposal and a capitalisation: DEP-E06.
- Several events for one asset in one period, including the order of a transfer after the calculation: DEP-E06.
- Transfers arriving while a run is open: S06.
