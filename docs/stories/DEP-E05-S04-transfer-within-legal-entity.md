---
id: DEP-E05-S04
title: Transfer within the legal entity moves the depreciation to the new cost centre
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-081, DEP-BR-082, DEP-BR-113, DEP-BR-114, DEP-BR-118, DEP-13, DEP-19.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-005, DEP-AD-007, DEP-AD-008, DEP-AD-010]
tasks:
  - id: DEP-E05-S04-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetTransferred, depreciation-service#getProfile, depreciation-service#listProfiles, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices, depreciation-service#listRunLines, depreciation-service#getPostingBatch]
  - id: DEP-E05-S04-T2
    target: depreciation-app
    operations: [depreciation-service#getProfile, depreciation-service#listProfiles, depreciation-service#listProfileAppliedChanges, depreciation-service#listProfileNotices]
---

# DEP-E05-S04 Transfer within the legal entity moves the depreciation to the new cost centre

## Story

As a fixed asset accountant, I want the transfer of an asset to another cost centre of its legal
entity to move the depreciation of the period that contains it to the new cost centre, without
reclassifying what is already posted, so that the expense is posted where the asset is used and
the posted history stays as it was.

This realises DEP-13 (DEP-BR-081, DEP-BR-082) on the Profile list, Profile detail and Run detail
screens (DEP-3.2), with the notice "asset transferred" of DEP-19.1. The specification has no worked
example of a transfer; the figures below are those of an asset of DEP-EX-05. It builds on the
posting lines of DEP-E03. A transfer between legal entities is DEP-E06.

## Acceptance criteria

1. **DEP-BR-081.** Given FA-00031001 of LE01 (`ITHW`, cost 6,000.00, residual value 0.00, 5 years, in service 2025-P01, period amount 100.00 in 2026) on cost centre 4100 with the run of 2026-P05 not posted, when the notice of a transfer to cost centre 4200 with effective date 2026-05-20 is received, then the run of 2026-P05 posts for the asset a debit of 100.00 to 683100 and a credit of 100.00 to 128100, both with cost centre 4200, and the amount is 100.00, as before the transfer.
2. **DEP-BR-081.** Given the same asset and the posted runs of 2026-P01 to 2026-P04, when the transfer of criterion 1 has been applied, then those periods stay posted with cost centre 4100 and the accumulated depreciation of 1,000.00 is not moved to cost centre 4200.
3. **DEP-BR-081.** Given the same asset on cost centre 4100 and the run of 2026-P05 not posted, when the notice of a transfer to cost centre 4200 with effective date 2026-06-01 is received, then the run of 2026-P05 posts it with cost centre 4100, the cost centre valid on the last day of the period, and the run of 2026-P06 posts it with cost centre 4200.
4. **DEP-BR-082.** Given the same asset on cost centre 4100 with the runs of 2026-P05 and 2026-P06 posted, when the notice of a transfer to cost centre 4200 with effective date 2026-05-20 is received, then the lines of 2026-P05 and 2026-P06 stay with cost centre 4100 and are not reclassified, the accumulated depreciation of 1,200.00 is not moved, and the run of 2026-P07 posts 100.00 with cost centre 4200.
5. **DEP-BR-081.** Given two assets of category `ITHW` that are on cost centre 4200 on the last day of 2026-P05, with period amounts of 100.00 and 50.00, when the run of 2026-P05 is summarised, then it has one debit line to 683100 and one credit line to 128100 for cost centre 4200 with 150.00 each.
6. **DEP-BR-081, DEP-18.1.1.** Given the transfer of criterion 1 has been applied, when the Profile detail is shown, then the cost centre is 4200 and the history of cost centres shows 4100 until the transfer and 4200 from its effective date 2026-05-20; the Profile list filtered by cost centre 4200 includes the asset and filtered by 4100 does not.
7. **DEP-BR-114.** Given the notice of criterion 1 has been processed, when it is received a second time, then it has no further effect and the history has one entry for the transfer; given a transfer notice for an asset with no profile, then it is held and listed as a notice exception.
8. **DEP-BR-113, DEP-19.1.** Given a transfer has been applied, when the Profile detail shows the Asset Register data next to the copy, then the copy shows cost centre 4200 and Depreciation has sent no change to the Asset Register.
9. **DEP-BR-118.** Given a transfer notice is received and applied, when the audit trail is read, then it holds a record of the notice and of its effect with the cost centre before and after (4100 and 4200), the notice as the cause, the function and the time; no user can change the record.
10. **DEP-BR-001, DEP-BR-004, DEP-BR-002.** Given an accountant, a supervisor and an auditor authorised for LE01, when each opens the Profile detail, then each sees the transfer among the changes applied and the notices received, and no role has a control that changes the cost centre; given a user authorised for LE02 only, when they open the profile of LE01, then it is refused.
11. **DEP-13, DEP-3.2.** Given a transferred asset, when an accountant opens the Profile detail, then they see the changes applied (the transfer with its effective date and the cost centres before and after) and the period entries with the cost centre each was posted with.

## Tasks

### DEP-E05-S04-T1 Record transfers and post them to the cost centre valid on the last day

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetTransferred`, `depreciation-service#getProfile`, `depreciation-service#listProfiles`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`, `depreciation-service#listRunLines`, `depreciation-service#getPostingBatch`

The service records each transfer notice once, with its effective date, and keeps the history of
cost centres of the profile. The depreciation of a period is posted with the cost centre valid on
the last day of the period, and the lines of a run are summarised per account and cost centre.
Posted depreciation is never reclassified and accumulated depreciation is not moved between cost
centres; a transfer notified after the run of its period was posted applies from the next run. The
amounts do not change. A notice for an asset without profile is held. Every notice and its effect
is audited, the register is never written, and reads are limited to the legal entities of the user.

### DEP-E05-S04-T2 Show the transfer on the profile

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfile`, `depreciation-service#listProfiles`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listProfileNotices`

The Profile list can be filtered by cost centre and shows the current one. The Profile detail
shows the history of cost centres with their effective dates, the transfer among the changes
applied and the notices received, and the cost centre of each period entry. No screen offers a way
to change the cost centre.

## Out of this story

- The posting lines and batches themselves: DEP-E03.
- A transfer between legal entities, as a full disposal and a capitalisation: DEP-E06.
- Transfer and another event of the same asset in one period, in order: DEP-E06.
- Notices received while a run is calculated or released: S07.
