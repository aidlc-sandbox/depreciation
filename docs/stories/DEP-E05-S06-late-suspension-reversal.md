---
id: DEP-E05-S06
title: Reverse the depreciation of a late notice of suspension
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-061, DEP-BR-064, DEP-BR-088, DEP-BR-111, DEP-BR-114, DEP-BR-118, DEP-14.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-005, DEP-AD-006, DEP-AD-007, DEP-AD-008, DEP-AD-010]
tasks:
  - id: DEP-E05-S06-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetTakenOutOfUse, depreciation-service#getProfile, depreciation-service#listProfileDepreciationEntries, depreciation-service#getRunReport, depreciation-service#listRunLines, depreciation-service#listPostingBatches, depreciation-service#getPostingBatch, depreciation-service#listPostingLineAssets, depreciation-service#publishDepreciationSuspended]
  - id: DEP-E05-S06-T2
    target: depreciation-app
    operations: [depreciation-service#getProfile, depreciation-service#listProfileDepreciationEntries, depreciation-service#getRunReport, depreciation-service#listRunLines, depreciation-service#getPostingBatch, depreciation-service#listPostingLineAssets]
---

# DEP-E05-S06 Reverse the depreciation of a late notice of suspension

## Story

As a fixed asset accountant, I want the depreciation already posted for periods after the
out-of-use date to be reversed in the next run when the notice of suspension arrives late, with
reversal lines that name the original period, so that the asset is not depreciated while it was out
of use and the posted history stays traceable.

This realises DEP-BR-088 with the summarisation and the texts of DEP-BR-061 and DEP-BR-064
(DEP-14.1, DEP-10.2) on the Run detail screen (DEP-3.2). It uses the suspension of S05 and the
posting batches of DEP-E03. The assets are those of S05: FA-00031001 (100.00 per period in 2026) and
FA-00031003 (50.00 per period in 2026), both `ITHW` on cost centre 4100 of LE01; the accounts of
`ITHW` are 683100 for the expense and 128100 for the accumulated depreciation.

## Acceptance criteria

1. **DEP-BR-088.** Given the runs of 2026-P06 and 2026-P07 are posted with 100.00 for FA-00031001 in each (accumulated depreciation 1,300.00), when the notice that it was taken out of use on 2026-05-20 is received, then the profile is `SUSPENDED` with first suspended period 2026-P06, and the run of 2026-P08 reverses 100.00 for 2026-P06 and 100.00 for 2026-P07, 200.00 in all.
2. **DEP-BR-088.** Given the run of 2026-P08 of criterion 1 is posted, when the profile is shown, then accumulated depreciation is 1,100.00 and NBV 4,900.00, nothing is depreciated for 2026-P08, and its period entries show the depreciation of 2026-P06 and 2026-P07 and the reversal entries of the same periods, which net to zero.
3. **DEP-BR-088, DEP-BR-061.** Given FA-00031003 with 50.00 posted for each of 2026-P06 and 2026-P07 is taken out of use on 2026-05-20 by a late notice at the same time as FA-00031001, when the run of 2026-P08 is calculated, then its summarised reversal lines are, for the original period 2026-P06, a debit of 150.00 to 128100 and a credit of 150.00 to 683100 with cost centre 4100, and the same two lines for the original period 2026-P07; the reversal lines are not netted with each other and 300.00 is the total of each side.
4. **DEP-BR-064.** Given the reversal lines of criterion 3, when the batch is shown, then the line texts are `DEPR REVERSAL 2026-P06 ITHW` and `DEPR REVERSAL 2026-P07 ITHW`, the lines are of the line type reversal, the batch is balanced (300.00 debit and 300.00 credit for the reversal lines) and carries the source system `fixed-assets`.
5. **DEP-BR-061.** Given the reversal lines of criterion 3, when an accountant opens the detail of one summarised line, then it lists the assets that make it up, FA-00031001 for 100.00 and FA-00031003 for 50.00, so that the detail by asset is the subledger of the summarised line.
6. **DEP-BR-088, DEP-BR-014.** Given the late notice of criterion 1 is received after the run of 2026-P06 only is posted, when the run of 2026-P07 is calculated, then it reverses 100.00 for 2026-P06 only, it depreciates nothing for 2026-P07, and the profile is listed as suspended.
7. **DEP-BR-084, DEP-BR-088.** Given the notice that FA-00031001 was taken out of use on 2026-05-20 is received after the run of 2026-P05 is posted and before the run of 2026-P06 is calculated, when the run of 2026-P06 is calculated, then nothing is reversed: no run was posted for a period after 2026-P05.
8. **DEP-BR-111, DEP-BR-112.** Given the late notice of criterion 1 is recorded, when the change has been recorded, then one `DepreciationSuspended` event with out-of-use date 2026-05-20, first suspended period 2026-P06 and the reason is published once, when the notice is recorded and not when the reversal is posted; a duplicate publishes none.
9. **DEP-BR-114.** Given the late notice of criterion 1 has been processed, when it is received a second time, then no further reversal is calculated and the reversals of 2026-P06 and 2026-P07 are 100.00 each, once.
10. **DEP-BR-118.** Given a late notice and its reversal, when the audit trail is read, then it holds the record of the notice, the record of the effect on the profile and the record of the run that calculated the reversal, with the amounts before and after, the cause, the function and the time; no user can change them.
11. **DEP-BR-001, DEP-BR-004, DEP-BR-002.** Given an accountant, a supervisor and an auditor authorised for LE01, when each opens the Run detail of 2026-P08, then each sees the reversal lines with their original periods; no role has a control to change them; a user authorised for LE02 only is refused.
12. **DEP-BR-088, DEP-3.2.** Given the run of 2026-P08 of criterion 3, when an accountant opens the run report and the run lines, then the reversal amounts per asset and original period are shown with the line type reversal, and the posting batch with its lines.

## Tasks

### DEP-E05-S06-T1 Calculate and post the reversal of a late suspension

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetTakenOutOfUse`, `depreciation-service#getProfile`, `depreciation-service#listProfileDepreciationEntries`, `depreciation-service#getRunReport`, `depreciation-service#listRunLines`, `depreciation-service#listPostingBatches`, `depreciation-service#getPostingBatch`, `depreciation-service#listPostingLineAssets`, `depreciation-service#publishDepreciationSuspended`

When the notice of taking out of use arrives after runs of later periods than the period of the
out-of-use date were posted, the service suspends the profile as in S05 and, in the next run,
reverses the depreciation posted for each of those periods as reversal amounts per original
period. The reversal lines debit the accumulated depreciation account and credit the depreciation
expense account of the category, are summarised per account, cost centre and original period and
carry the text `DEPR REVERSAL <original period> <category>`, in the posting batch of the run, which
stays balanced. The detail by asset is kept and can be opened. The reversal entries of the profile
net the original ones and accumulated depreciation falls at the posting of the run. It publishes the
suspension once, audits the notice and its effect, processes the notice once and limits reads to the
legal entities of the user.

### DEP-E05-S06-T2 Show reversal lines in the run

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfile`, `depreciation-service#listProfileDepreciationEntries`, `depreciation-service#getRunReport`, `depreciation-service#listRunLines`, `depreciation-service#getPostingBatch`, `depreciation-service#listPostingLineAssets`

The Run detail shows the reversal amounts per asset and original period, the summarised reversal
lines with their texts in the posting batch, and the assets behind each line. The Profile detail
shows the reversal entries next to the entries they reverse.

## Out of this story

- The suspension itself and the resumption: S05.
- A notice received while a run is calculated or released: S07.
- Late disposal notices and their reversals: DEP-E06.
