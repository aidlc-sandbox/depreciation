---
id: DEP-E05-S05
title: Late notice of suspension reversed in the next run
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-061, DEP-BR-064, DEP-BR-085, DEP-BR-088, DEP-BR-114, DEP-BR-118, DEP-14.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-005, DEP-AD-007, DEP-AD-010]
tasks:
  - id: DEP-E05-S05-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetTakenOutOfUse, depreciation-service#requestPostingBatch, depreciation-service#listRunLines, depreciation-service#getRunReport, depreciation-service#listPostingBatches, depreciation-service#listProfileDepreciationEntries]
  - id: DEP-E05-S05-T2
    target: depreciation-app
    operations: [depreciation-service#getRunReport, depreciation-service#listRunLines, depreciation-service#listPostingBatches, depreciation-service#listProfileDepreciationEntries]
---

# DEP-E05-S05 Late notice of suspension reversed in the next run

## Story

As a fixed asset accountant, I want the depreciation posted for periods in which an asset was
already out of use to be reversed in the next run with identified reversal lines, so that the
books agree with the suspension without restating posted periods.

This realises the late notice of DEP-14.1 (DEP-BR-088) and the lines of DEP-10.2 that carry it
(DEP-BR-061, DEP-BR-064), on the Run detail of DEP-3.2. It builds on S04, which gives the
suspension itself, and on the run, its lines and its posting batches of DEP-E03.

## Acceptance criteria

1. **DEP-BR-088, DEP-BR-085.** Given asset FA-00110808 (category MACH, cost centre CC100, period amount 904.76) whose runs of 2026-P07 and 2026-P08 are posted, and the run of 2026-P09 is not, when the Asset Register notifies it taken out of use on 2026-06-10, then the profile is `SUSPENDED` from 2026-P07, and the run of 2026-P09 reverses 904.76 for 2026-P07 and 904.76 for 2026-P08 and calculates no depreciation for 2026-P09.
2. **DEP-BR-088.** Given the reversal of criterion 1, when the lines of the run are viewed, then each reversal is identified as reversal with its original period, and its posting debits the accumulated depreciation account and credits the depreciation expense account of the category.
3. **DEP-BR-088.** Given the run of 2026-P07 is posted and the run of 2026-P08 is not, when the same notice is received, then the profile is suspended from 2026-P07, the run of 2026-P08 reverses 2026-P07 only, and 2026-P08 is not depreciated.
4. **DEP-BR-088.** Given the out-of-use date is in the period of the last posted run, when the notice is received, then nothing is reversed, as no posted period follows the period of the out-of-use date.
5. **DEP-BR-064.** Given the reversal of 2026-P07 for category MACH, when the posting lines are produced, then the line text is `DEPR REVERSAL 2026-P07 MACH` and the line carries the run identifier and version as external reference; the reversal of 2026-P08 is `DEPR REVERSAL 2026-P08 MACH`.
6. **DEP-BR-061.** Given two profiles of category MACH and cost centre CC100 reversed for original period 2026-P07 with 904.76 and 500.00, when the lines are sent, then one debit line of the accumulated depreciation account and one credit line of the depreciation expense account of 1,404.76 are sent for 2026-P07, separate from those of 2026-P08 and from those of other cost centres, and the detail by asset stays in the service, readable per line.
7. **DEP-BR-061.** Given reversals that sum to zero for an account, cost centre, direction and type, when the lines are sent, then no line of amount zero is sent.
8. **DEP-BR-088, DEP-BR-085.** Given the run of 2026-P09 posted with the reversals, when the profile is viewed, then its accumulated depreciation is 1,809.52 lower and its NBV 1,809.52 higher than before, the history shows the two reversal entries with their original periods and the run that posted them, and the later periods of suspension are not caught up when the profile resumes.
9. **DEP-BR-114.** Given the late notice already processed, when it is received again, then no further reversal is produced.
10. **DEP-BR-118.** Given the late notice, when the audit trail is read, then it shows the notice as cause with the before and after state, and the reversal with its run, version and original periods.
11. **DEP-BR-001, DEP-BR-004.** Given an accountant, a supervisor and an auditor, when each opens the run lines, the run report and the posting batches, then each sees the reversal lines, and none has a function to create or edit a reversal.
12. **DEP-BR-002.** Given a user authorised only for LE01, when the user asks for the run lines or batches of LE02, then the request is refused.

## Tasks

### DEP-E05-S05-T1 Reverse posted periods of a late suspension

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetTakenOutOfUse`, `depreciation-service#requestPostingBatch`, `depreciation-service#listRunLines`, `depreciation-service#getRunReport`, `depreciation-service#listPostingBatches`, `depreciation-service#listProfileDepreciationEntries`

When the notice of taking out of use arrives after runs were posted for periods after the period of
its out-of-use date, the service suspends the profile from the period after that date and, in the
next run calculated, includes for each such posted period a reversal of the depreciation posted, with
the original period. The reversal lines debit the accumulated depreciation account and credit the
depreciation expense account of the category, are summarised by account, cost centre, direction and
line type per original period, with no line of amount zero, and carry the text and external
reference the posting requires, so that the posting batch requested contains them. The run report
and the asset lines show the reversals, and once the run is posted the accumulated depreciation of
the profile falls by the reversed amounts, with the entries in its history. A notice already
processed produces no second reversal, and the reversal is neither caught up nor repeated by a
recalculation of the run. It answers the three roles for their legal entities only.

### DEP-E05-S05-T2 Show the reversal lines

**Target:** depreciation-app · **Operations:** `depreciation-service#getRunReport`, `depreciation-service#listRunLines`, `depreciation-service#listPostingBatches`, `depreciation-service#listProfileDepreciationEntries`

On the Run detail the user reads the reversal amounts of each asset with their original periods, the
summarised reversal lines of the posting batches with their texts, and in the history of the profile
the reversal entries with the run that posted them. The screens are read only for the auditor, and
offer the user's authorised legal entities only.

## Out of this story

- The suspension and resumption themselves: S04.
- Late disposal notices and their reversal: DEP-E06.
- The preparation, release and posting of the run: DEP-E03.
