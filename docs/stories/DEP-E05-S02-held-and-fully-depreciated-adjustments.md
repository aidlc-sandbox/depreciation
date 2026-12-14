---
id: DEP-E05-S02
title: Adjustments that hold, reactivate or fully depreciate a profile, and resolving the hold
epic: DEP-E05
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-014, DEP-BR-016, DEP-BR-017, DEP-BR-079, DEP-BR-080, DEP-BR-098, DEP-BR-111, DEP-BR-112, DEP-BR-113, DEP-BR-118, DEP-UF-03, DEP-12, DEP-19.1]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-006, DEP-AD-007, DEP-AD-010]
tasks:
  - id: DEP-E05-S02-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetCostAdjusted, depreciation-service#publishDepreciationProfileStateChanged, depreciation-service#resolveProfile, depreciation-service#getProfile, depreciation-service#listProfiles, depreciation-service#getRunReport]
  - id: DEP-E05-S02-T2
    target: depreciation-app
    operations: [depreciation-service#listProfiles, depreciation-service#getProfile, depreciation-service#resolveProfile, depreciation-service#getRunReport]
---

# DEP-E05-S02 Adjustments that hold, reactivate or fully depreciate a profile, and resolving the hold

## Story

As a fixed asset accountant, I want a negative adjustment that would take the base below the
accumulated depreciation to hold the profile, an adjustment on a profile past its end to depreciate
the whole remaining amount at once, and a held profile to be resolved by me, so that nothing is
reversed or lost and I decide on what the Asset Register has to correct.

This realises DEP-12.1 (DEP-BR-079, DEP-BR-080, DEP-BR-098) and DEP-UF-03 for held profiles, on the
Profile list and Profile detail of DEP-3.2. It builds on S01, which gives the application of an
adjustment and its new segment. Resolution of a pending profile is DEP-E02.

> **Assumption Q1.** While a profile is held by DEP-BR-079, the cost adjustment is still recorded and applied to the cost, the residual value and the segment as in S01, and only depreciation stays stopped. DEP-BR-079 says nothing depreciates and the accountant "records a change in estimate of the residual value", which presupposes the adjusted cost. The accumulated depreciation compared with the adjusted depreciable base is the one of the posted runs.

> **Assumption Q2.** Resolving a held profile is not refused because the base is still lower than the accumulated depreciation, as the Contract's refusals for the operation only cover missing parameters or mapping and a profile not pending or held. If the inconsistency persists the next run holds the profile again with a reason (DEP-BR-048). A reviewer may prefer a refusal with the reason.

> **Assumption Q3.** A cost adjustment on a low-value profile that has not yet been depreciated joins the cost, and the whole adjusted cost is depreciated in the period of entry into service as DEP-BR-097 requires. DEP-BR-098 names only an asset already depreciated.

## Acceptance criteria

1. **DEP-BR-079, DEP-BR-014.** Given a profile in state `ACTIVE` with cost 10,000.00, residual value 0.00 and accumulated depreciation 6,000.00, when a cost adjustment of -5,000.00 takes effect, then the adjusted depreciable base 5,000.00 is lower than the accumulated depreciation, the profile becomes `HELD` with the reason, no depreciation is reversed, the accumulated depreciation stays 6,000.00, and no depreciation is calculated for it in the next run.
2. **DEP-BR-079.** Given the held profile of criterion 1, when the run report of the next run is read, then the profile is listed among the held profiles with its reason.
3. **DEP-BR-079, DEP-BR-111, DEP-BR-112.** Given the profile of criterion 1, when it is held, then one `DepreciationProfileStateChanged` event is published, from `ACTIVE` to `HELD`, with the effective period and the reason, after the change was recorded, and none is published when the change is refused or when the notice is received again.
4. **DEP-BR-079, DEP-BR-113.** Given the held profile, when the accountant views it, then the asset data of the Asset Register is as received, nothing was changed in it, and the profile shows since when and why it is held.
5. **DEP-UF-03, DEP-BR-014.** Given a `HELD` profile after the Asset Register's correction or an accountant's change in estimate of the residual value that makes the base cover the accumulated depreciation, when the accountant resolves it, then it becomes `ACTIVE`, one `DepreciationProfileStateChanged` event from `HELD` to `ACTIVE` is published, and depreciation resumes in the next run.
6. **DEP-UF-03, DEP-BR-014.** Given a profile in state `ACTIVE`, when an accountant tries to resolve it, then the operation is refused as the profile is not pending or held.
7. **DEP-BR-001, DEP-BR-004, DEP-UF-03.** Given an auditor, when they open a held profile, then they see it and have no function to resolve it; an accountant and a supervisor of the legal entity do.
8. **DEP-BR-002.** Given a user authorised only for LE01, when the user lists or resolves a held profile of LE02, then the request is refused.
9. **DEP-BR-080, DEP-BR-014, DEP-BR-016, DEP-BR-017.** Given a profile in state `FULLY_DEPRECIATED` with cost 10,000.00, residual value 0.00 and accumulated depreciation 10,000.00, and the run of 2027-P03 not posted, when a cost adjustment of +2,000.00 takes effect in 2027-P03, then the profile becomes `ACTIVE` with a new segment from 2027-P03, the whole remaining depreciable amount 2,000.00 is the depreciation of 2027-P03, and the profile becomes `FULLY_DEPRECIATED` again when that run is posted.
10. **DEP-BR-080.** Given an `ACTIVE` profile whose planned end period 2026-P06 has passed, when a cost adjustment takes effect in 2026-P09, then the whole resulting remaining depreciable amount is depreciated in 2026-P09, although the profile was past its planned end, and the planned end period is not moved.
11. **DEP-BR-080, DEP-BR-079.** Given a profile in state `FULLY_DEPRECIATED`, when a negative cost adjustment takes effect, then it is handled as in criterion 1: the profile is held and nothing is reversed.
12. **DEP-BR-098.** Given a low-value asset of cost 400.00 depreciated in full in its period of entry into service, when a cost adjustment of +100.00 takes effect in 2026-P09, then 100.00 is depreciated in 2026-P09 and the profile is `FULLY_DEPRECIATED` once that run is posted; the low-value decision recorded at creation is not revisited.
13. **DEP-BR-098, DEP-BR-079.** Given a low-value asset of cost 400.00 already depreciated, when a cost adjustment of -100.00 takes effect, then it is handled as in criterion 1: the adjusted base 300.00 is lower than the accumulated depreciation 400.00, the profile is held and nothing is reversed.
14. **DEP-BR-118.** Given a hold, a resolution and a reactivation, when the audit trail is read, then each is listed with the notice or the user, the function, the before and after state and the time.

## Tasks

### DEP-E05-S02-T1 Hold, reactivate and resolve

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetCostAdjusted`, `depreciation-service#publishDepreciationProfileStateChanged`, `depreciation-service#resolveProfile`, `depreciation-service#getProfile`, `depreciation-service#listProfiles`, `depreciation-service#getRunReport`

When a negative adjustment would take the adjusted base below the accumulated depreciation of the
posted runs, the service sets the profile to held with the reason, reverses nothing, and lists the
profile with its reason in the run report. When an adjustment takes effect after the planned end
period, on a fully depreciated profile, or on a low-value asset, it sets the profile to active,
starts a new segment at the effective period and depreciates the whole remaining depreciable
amount in that period, so that the profile is fully depreciated again once the run of that period
is posted. A negative adjustment on such a profile is held. It publishes the state change event
once for each change, after the change is recorded and in order. It resolves a held profile to
active for an accountant or a supervisor of the legal entity, refuses to resolve a profile that is
not pending or held and refuses every other role and legal entity. It lets profiles in state held
be listed on their own, and it never changes data of the Asset Register.

### DEP-E05-S02-T2 Show and resolve held profiles

**Target:** depreciation-app · **Operations:** `depreciation-service#listProfiles`, `depreciation-service#getProfile`, `depreciation-service#resolveProfile`, `depreciation-service#getRunReport`

On the Profile list the user lists the held profiles on their own. On the Profile detail the user
reads the state and, if held, since when and why, and the accountant or supervisor resolves the
hold with a confirmation; the auditor sees no resolve control. The run report shows the held
profiles with their reason. Only the legal entities of the user are offered.

## Out of this story

- Resolution of a pending profile, and the exceptions of the calculation: DEP-E02 and DEP-E03.
- The change in estimate of the residual value that the accountant may record: DEP-E04.
- Cost adjustments arriving while a run is open: S06.
