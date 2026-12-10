---
id: DEP-E05
title: Cost adjustments, transfers and suspension
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-014, DEP-BR-016, DEP-BR-017, DEP-BR-030, DEP-BR-056, DEP-BR-057, DEP-BR-061, DEP-BR-064, DEP-BR-075, DEP-BR-076, DEP-BR-077, DEP-BR-078, DEP-BR-079, DEP-BR-080, DEP-BR-081, DEP-BR-082, DEP-BR-084, DEP-BR-085, DEP-BR-086, DEP-BR-087, DEP-BR-088, DEP-BR-098, DEP-BR-111, DEP-BR-112, DEP-BR-113, DEP-BR-114, DEP-BR-118, DEP-EX-11, DEP-UF-03, DEP-12, DEP-13, DEP-14, DEP-19.1]
needs: [DEP-E02, DEP-E03, DEP-E04]
---

# DEP-E05 Cost adjustments, transfers and suspension

## Goal

At the end of this epic the depreciation of an asset follows what the Asset Register notifies
during its life. A cost adjustment changes the cost and, where it derives from the percentage,
the residual value, and the following runs depreciate the adjusted base from its effective
period; a transfer within the legal entity moves the depreciation of the period to the new cost
centre; an asset taken out of use stops being depreciated and resumes when returned to use,
with a late notice of suspension reversed in the next run. A fixed asset accountant sees each
change on the profile and in the run report, and resolves the profiles a negative adjustment
holds.

## Scope

- Cost adjustments taken only from the notices of the Asset Register, their effective period,
  the recalculation by a new segment, the first fiscal year by DEP-BR-030, a reduction below
  the accumulated depreciation that holds the profile, an adjustment after the planned end
  period or on a fully depreciated profile, an adjustment on a low-value asset (DEP-12.1:
  DEP-BR-075, DEP-BR-076, DEP-BR-077, DEP-BR-078, DEP-BR-079, DEP-BR-080; DEP-BR-016,
  DEP-BR-017, DEP-BR-030, DEP-BR-098), without changing the asset master data
  (DEP-BR-113); resolution of the hold (DEP-UF-03).

  > **Assumption Q6.** A profile that DEP-BR-080 sets back to `ACTIVE` after its planned end period is in the scope of the run of the period in which the adjustment takes effect, although DEP-BR-043 excludes profiles that reached their planned end period before the period of the run; DEP-BR-080, the specific rule, prevails over the general scope.

- Transfers within a legal entity: the cost centre valid on the last day of the period, no
  reclassification of posted depreciation (DEP-13: DEP-BR-081, DEP-BR-082).
- Suspension and resumption on the notices of the Asset Register, nothing calculated while
  suspended and no catch-up of suspended periods, suspended profiles listed in the run and
  counted with their NBV in its report, late notices of suspension reversed with reversal lines
  (DEP-14.1: DEP-BR-084, DEP-BR-085, DEP-BR-086, DEP-BR-087, DEP-BR-088; DEP-BR-014), with
  the reversal lines summarised and labelled `DEPR REVERSAL` (DEP-BR-061, DEP-BR-064).

  > **Assumption Q7.** The run report gains a list of the profiles whose state changed in the period, suspended or resumed, as the text after DEP-BR-088 asks, in addition to the content DEP-BR-049 lists; the supervisor reviews it before release.

- Notices received during a run make it outdated when they take effect in or before its period,
  and wait for the posting of a released run (DEP-BR-056, DEP-BR-057); each notice processed
  once (DEP-BR-114).
- The events `DepreciationSuspended`, `DepreciationResumed` and the state changes of a hold
  (DEP-BR-111, DEP-BR-112); the audit trail of every notice and its effect (DEP-BR-118); roles
  and access (DEP-BR-001, DEP-BR-002, DEP-BR-004).

## Acceptance examples

DEP-EX-11 (cost adjustment). The specification has no worked example of a transfer or a
suspension.

## Out of this epic

- Disposals, including transfers between legal entities and several events in one period:
  DEP-E06.
- Suspended profiles in projections: DEP-E07.
