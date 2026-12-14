---
id: DEP-E05-S03
title: Negative adjustment below accumulated depreciation holds the profile
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-014, DEP-BR-079, DEP-BR-111, DEP-BR-112, DEP-BR-113, DEP-BR-114, DEP-BR-118, DEP-UF-03, DEP-12.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-006, DEP-AD-007, DEP-AD-008, DEP-AD-010]
tasks:
  - id: DEP-E05-S03-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetCostAdjusted, depreciation-service#resolveProfile, depreciation-service#getProfile, depreciation-service#listProfileAppliedChanges, depreciation-service#listNoticeExceptions, depreciation-service#getRunReport, depreciation-service#publishDepreciationProfileStateChanged]
  - id: DEP-E05-S03-T2
    target: depreciation-app
    operations: [depreciation-service#resolveProfile, depreciation-service#getProfile, depreciation-service#listProfiles, depreciation-service#listProfileAppliedChanges, depreciation-service#getRunReport]
---

# DEP-E05-S03 Negative adjustment below accumulated depreciation holds the profile

## Story

As a fixed asset accountant, I want a negative cost adjustment that would take the depreciable base
below the accumulated depreciation to hold the profile instead of reversing depreciation, and to
resolve the hold myself once the cause is corrected, so that no depreciation is lost or
overstated and I decide what happens next.

This realises DEP-BR-079 and the resolution of a `HELD` profile in DEP-UF-03 (DEP-12.1) on the
Profile list, Profile detail and Run detail screens (DEP-3.2). It uses the cost adjustment of S01
and S02 and the resolve operation of DEP-E02, which until now resolved `PENDING` profiles. A
negative adjustment that does not reach the accumulated depreciation is applied as in S01.

## Acceptance criteria

1. **DEP-BR-077, DEP-BR-079.** Given FA-00110808 of LE01 as in DEP-EX-11 (cost 80,000.00, residual value 4,000.00 from 5 %, accumulated depreciation 21,714.24 at the end of 2026-P06, run of 2026-P07 not posted), when the notice of a cost adjustment of −10,000.00 with effective date 2026-07-01 is received, then it is applied from 2026-P07: cost 70,000.00, residual value 3,500.00, depreciable base 66,500.00, R 44,785.76, m 6, M 60, year amount 4,478.58 and period amount 746.43; the profile stays `ACTIVE`.
2. **DEP-BR-079, DEP-BR-014.** Given the same profile, when the notice of a cost adjustment of −60,000.00 with effective date 2026-07-01 is received (adjusted cost 20,000.00, residual value 1,000.00, adjusted depreciable base 19,000.00, lower than the accumulated depreciation of 21,714.24), then no depreciation is reversed, the accumulated depreciation stays 21,714.24, and the profile is set to `HELD` with the reason that the adjusted depreciable base is lower than the accumulated depreciation.
   > **Assumption Q1.** The specification does not say whether the cost and the residual value of the held profile already carry the negative adjustment. Assumed: they do not, so the profile keeps cost 80,000.00 and residual value 4,000.00 (the invariant of DEP-18.1.1 forbids accumulated depreciation above the depreciable base), the notice is recorded with the hold reason, and it is not applied while the profile is held. A later notice of the Asset Register that corrects the adjustment, or an approved change in estimate of the residual value (DEP-E04), is applied by its own rules.
3. **DEP-BR-079, DEP-BR-014.** Given an asset of LE01 with cost 6,000.00, residual value 300.00 (5 %), accumulated depreciation 5,700.00 and state `FULLY_DEPRECIATED`, when the notice of a cost adjustment of −300.00 with effective date 2026-03-10 is received (adjusted cost 5,700.00, residual value 285.00, depreciable base 5,415.00, lower than 5,700.00), then the profile is set to `HELD` with the reason, the accumulated depreciation stays 5,700.00 and nothing is reversed.
   > **Assumption Q2.** DEP-BR-080 sends a negative adjustment on a fully depreciated profile to DEP-BR-079, which sets `HELD`, but the transitions of DEP-BR-014 allow `HELD` only from `ACTIVE`. Assumed: the profile goes directly from `FULLY_DEPRECIATED` to `HELD` (DEP-BR-079 and DEP-BR-080 being the specific rules), and the state history records that transition.
4. **DEP-BR-079, DEP-BR-043.** Given the profile of criterion 2 is `HELD` and the run of 2026-P07 is prepared, when its report is shown, then the profile is listed among the profiles `HELD` with the reason, it has no period amount, and it is not in the posting lines.
5. **DEP-BR-111, DEP-BR-112.** Given the profile of criterion 2 is set to `HELD`, when the change has been recorded, then one `DepreciationProfileStateChanged` event with asset identifier, legal entity, old state `ACTIVE`, new state `HELD`, effective period 2026-P07 and the reason is published once; the event of criterion 3 has old state `FULLY_DEPRECIATED`; a duplicate notice publishes none.
6. **DEP-BR-114.** Given the notice of criterion 2 was processed, when it is received a second time, then it has no further effect and the profile stays `HELD` with one hold record.
7. **DEP-BR-014, DEP-UF-03.** Given the profile of criterion 2 is `HELD`, when an accountant or a supervisor of LE01 resolves it with a comment, then it is `ACTIVE`, its state history shows `HELD` to `ACTIVE` with the comment, the user and the time, and its periods without depreciation are caught up by the next run (DEP-E03).
8. **DEP-BR-014.** Given a profile in state `ACTIVE`, `PENDING`, `SUSPENDED`, `FULLY_DEPRECIATED`, `NOT_DEPRECIATED` or `CLOSED`, when an accountant tries to resolve it as a held profile, then it is refused as not pending or held (a `PENDING` profile is resolved as DEP-E02 delivers).
9. **DEP-UF-03.** Given a resolution without a comment, when it is submitted, then it is refused and the profile stays `HELD`.
10. **DEP-BR-111, DEP-BR-112.** Given the resolution of criterion 7 is recorded, when it has been recorded, then one `DepreciationProfileStateChanged` event with old state `HELD`, new state `ACTIVE`, effective period and reason is published once; a refused resolution publishes none.
11. **DEP-BR-113.** Given a held profile, when the accountant resolves it, then the data of the Asset Register is unchanged: Depreciation sends no correction to the register, and the accountant obtains it from the owners of the register.
12. **DEP-BR-118.** Given a hold and its resolution, when the audit trail is read, then it holds one record of the notice with the hold, and one of the resolution with the comment, the user, the function and the time, with the states before and after; no user can change them.
13. **DEP-BR-001, DEP-BR-004, DEP-BR-002.** Given an accountant and a supervisor of LE01, when each resolves a held profile, then both may; given a user with the auditor role only, when they try, then it is refused and the screen shows no control to resolve; given a user authorised for LE02 only, when they resolve a profile of LE01, then it is refused.
14. **DEP-3.2, DEP-UF-03.** Given held profiles, when an accountant lists the profiles of LE01 restricted to `HELD` and opens one, then they see the hold reason and since when, the changes applied and notices received, the current data of the Asset Register next to the copy of the profile, and a resolve control with a comment; the refusals of the service are shown in the words of the rule.

## Tasks

### DEP-E05-S03-T1 Hold the profile and resolve the hold

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetCostAdjusted`, `depreciation-service#resolveProfile`, `depreciation-service#getProfile`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listNoticeExceptions`, `depreciation-service#getRunReport`, `depreciation-service#publishDepreciationProfileStateChanged`

When a negative cost adjustment would make the adjusted depreciable base lower than the
accumulated depreciation, the service reverses nothing, sets the profile to `HELD` with the
reason, keeps the notice recorded, lists the profile among those held in the run report and keeps
it out of the calculation and the posting lines. It publishes the change of state once. It lets an
accountant or a supervisor of the legal entity resolve a `HELD` profile to `ACTIVE` with a comment,
refuses any other state, a missing comment, the auditor and other legal entities, publishes the
change of state once and records both in the audit trail. A negative adjustment that does not
reach the accumulated depreciation is applied as a cost adjustment. It never writes to the Asset
Register.

### DEP-E05-S03-T2 List, view and resolve held profiles

**Target:** depreciation-app · **Operations:** `depreciation-service#resolveProfile`, `depreciation-service#getProfile`, `depreciation-service#listProfiles`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#getRunReport`

The accountant and the supervisor list the held profiles of a legal entity, open one, see the
reason and since when, the changes applied and the register's current data next to the profile's
copy, and resolve it with a comment. The Run detail report shows the held profile with its reason.
The control is not shown to the auditor, and the refusals of the service are shown in the words of
the rule.

## Out of this story

- A positive adjustment, or a negative one that leaves the base at or above the accumulated depreciation: S01.
- The record of a change in estimate of the residual value that may resolve the hold: DEP-E04.
- The catch-up of the periods that a held profile missed: DEP-E03.
