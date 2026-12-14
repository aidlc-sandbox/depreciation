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

## Clarifications

### DEP-BR-079 · The cost and residual value of a held profile, the held notice and the resolution of the hold

**Answer:** A negative cost adjustment that would make the adjusted depreciable base lower than
the accumulated depreciation is recorded on the profile with its amount, effective date, reason
and the effective period DEP-BR-076 gives it on receipt, but it is not applied: the profile keeps
the acquisition cost, residual value, accumulated depreciation and planned end period it had
before the notice, so that the invariants of DEP-18.1.1 hold, and is set to `HELD` with the
reason. While the profile is held, no depreciation is calculated or reversed for it and the run
lists it with the reason (DEP-BR-043, DEP-BR-049). Further cost adjustment notices for the asset,
among them a correction from the Asset Register, are recorded and wait with the held one. A
change in estimate of the residual value may be proposed and approved for the held profile; it
is validated by DEP-BR-071 on the cost including the held adjustments.

The accountant resolves the hold (DEP-UF-03). The system accepts the resolution only when the
held adjustments, with the corrections received and the approved change of the residual value,
give an adjusted depreciable base not lower than the accumulated depreciation plus the
depreciation due for the held periods before they take effect; otherwise it refuses it and the
profile stays `HELD`. On resolution the profile becomes `ACTIVE`, and the held adjustments, the
corrections and the change of the residual value take effect together, from the latest of their
effective periods, by DEP-BR-077 and DEP-BR-078 with one new segment (DEP-BR-016); the planned
end period does not change. The held periods are caught up in the next run (DEP-BR-047): those
before that period on the values before the adjustments, those from it on the adjusted values.
A held adjustment is never applied in part, and no posted depreciation is reversed.

**Asked in:** [aidlc-sandbox/depreciation#19](https://github.com/aidlc-sandbox/depreciation/pull/19) ·
**Decided by:** the Amendment on `aidlc/amend/planning/DEP-E05-1`

### DEP-BR-087 · The period amount after a resumption

**Answer:** A resumption is a recalculation that takes effect in the period of resumption. The
segment in force ends with the last period depreciated before the suspension, and a new segment
starts at the period of resumption (DEP-BR-016). Its R is the remaining depreciable amount at the
start of that period, which the suspension left unchanged (DEP-BR-085); m and M are counted from
that period (DEP-BR-017); and its year amount and period amount follow DEP-5.3, DEP-5.4 and
DEP-5.5 like any other segment, or DEP-BR-030 when the period of resumption is in the first fiscal year. The
planned end period does not move: the suspended periods are not caught up, and the remaining
depreciable amount is spread over the periods left up to the planned end period. Only a change
in estimate of the useful life moves it (DEP-BR-070). The run report of the period of resumption
lists the profile among the recalculations, with R, m, M and the new period amount (DEP-BR-049).
When no period is suspended (DEP-BR-087, last sentence), the segment in force continues.

For FA-00031001 of DEP-EX-05, taken out of use during 2026-P05 and returned to use on 2026-09-15,
the new segment starts at 2026-P10 with R = 4,900.00, m = 3 and M = 45 up to the planned end
period 2030-P06: a year amount of 326.67 and a period amount of 108.89.

> **Assumption Q1.** When the period of resumption comes after the planned end period, M would be zero or less: the whole remaining depreciable amount is depreciated in the period of resumption, as DEP-BR-080 does for a cost adjustment after the planned end period, and the profile becomes `FULLY_DEPRECIATED` at the posting of that period.

**Asked in:** [aidlc-sandbox/depreciation#19](https://github.com/aidlc-sandbox/depreciation/pull/19) ·
**Decided by:** the Amendment on `aidlc/amend/planning/DEP-E05-1`
