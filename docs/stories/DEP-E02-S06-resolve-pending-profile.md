---
id: DEP-E02-S06
title: Resolve a pending profile
epic: DEP-E02
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-008, DEP-BR-014, DEP-BR-098, DEP-BR-111, DEP-BR-112, DEP-BR-113, DEP-BR-118, DEP-UF-03]
decisions: [DEP-AD-001, DEP-AD-003, DEP-AD-006, DEP-AD-007, DEP-AD-010, DEP-AD-011]
tasks:
  - id: DEP-E02-S06-T1
    target: depreciation-service
    operations: [depreciation-service#resolveProfile, depreciation-service#getProfile, depreciation-service#listProfileAppliedChanges, depreciation-service#listNoticeExceptions, depreciation-service#publishDepreciationProfileStateChanged]
  - id: DEP-E02-S06-T2
    target: depreciation-app
    operations: [depreciation-service#resolveProfile, depreciation-service#getProfile, depreciation-service#listProfiles, depreciation-service#listProfileAppliedChanges]
---

# DEP-E02-S06 Resolve a pending profile

## Story

As a fixed asset accountant, I want to resolve a `PENDING` profile once its category parameters
and account mapping exist, so that it becomes `ACTIVE` and can be depreciated.

This realises DEP-UF-03 for `PENDING` profiles, on the Profile list and Profile detail screens
(DEP-3.2). It uses the pending profiles S01 creates and the parameters and mapping of DEP-E01.
The catch-up of the periods already passed is calculated by the run of DEP-E03 and the `HELD`
state, which the runs and cost adjustments produce, is resolved with the same operation once
DEP-E03 and DEP-E05 deliver it.

> **Assumption Q9.** On resolution the service takes the category parameters version valid at the in-service date, as it is at the moment of resolution, because a pending profile that lacked parameters at creation holds none (Q3). It then derives residual value, depreciable base and planned end period, and decides the low-value treatment, as at creation. Where parameters were copied at creation (the mapping was missing) they are kept as they are.

## Acceptance criteria

1. **DEP-BR-008, DEP-UF-03, DEP-BR-014.** Given FA-00090001 (`FURN`, in service 2025-06-01) is `PENDING` because no parameters were valid, and a version of the `FURN` parameters valid from 2025-01-01 and a mapping for `FURN` have since been approved, when an accountant resolves it with a comment, then it is `ACTIVE` with the method, useful life, rate, residual value, depreciable base and planned end period of that version, and its schedule is calculated from its in-service period.
2. **DEP-BR-008.** Given a `PENDING` profile whose category parameters are still missing, when an accountant resolves it, then it is refused as parameters missing and the profile stays `PENDING`; given the parameters exist and the account mapping valid at the in-service date does not, then it is refused as mapping missing.
3. **DEP-BR-008, DEP-BR-014.** Given a `PENDING` profile of `OFFC` whose parameters were copied at creation and whose mapping has since been approved, when it is resolved, then it is `ACTIVE` with the values it already had.
4. **DEP-BR-098, DEP-BR-008.** Given a profile resolved with parameters eligible for low-value treatment and a cost of 480.00, when it is resolved, then the low-value treatment is decided Yes and recorded, and its schedule shows the whole cost in its period of entry into service.
5. **DEP-BR-014.** Given a profile in state `ACTIVE`, `NOT_DEPRECIATED`, `FULLY_DEPRECIATED`, `SUSPENDED` or `CLOSED`, when an accountant tries to resolve it, then it is refused as not pending or held, and the profile is unchanged.
6. **DEP-BR-008, DEP-UF-03.** Given a resolution without a comment, when it is submitted, then it is refused.
7. **DEP-BR-008.** Given a pending profile, when it has been resolved, then it no longer appears in the profile list restricted to pending profiles, and notices that were held because the profile was pending are applied in order of receipt.
8. **DEP-BR-111, DEP-BR-112.** Given a profile is resolved, when it has been recorded, then one `DepreciationProfileStateChanged` event with asset identifier, legal entity, old state `PENDING`, new state `ACTIVE`, effective period and reason is published once; a refused resolution publishes none.
9. **DEP-BR-118.** Given a resolution, when it has been recorded, then an audit record holds the values before and after, the comment, the user, the function and the time, and the resolution appears in the changes applied to the profile; no user can change the record.
10. **DEP-BR-113.** Given a profile is resolved, when the Profile detail shows the data of the Asset Register next to the copy held by the profile, then Depreciation has sent no change to the Asset Register.
11. **DEP-BR-001, DEP-BR-004, DEP-UF-03.** Given an accountant and a supervisor of LE01, when each resolves a pending profile, then both may; given a user with the auditor role only, when they try, then it is refused and the screen shows no control to resolve.
12. **DEP-BR-002.** Given a user authorised for LE01 only, when they resolve a profile of LE02, then it is refused.
13. **DEP-3.2, DEP-UF-03.** Given pending profiles, when an accountant opens the Profile list restricted to pending profiles and then a profile detail, then they see why it is pending, the current data of the Asset Register next to the profile's copy, and a resolve control with a comment; the refusals of the service are shown in the words of the rule.

## Tasks

### DEP-E02-S06-T1 Resolve a pending profile

**Target:** depreciation-service · **Operations:** `depreciation-service#resolveProfile`, `depreciation-service#getProfile`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#listNoticeExceptions`, `depreciation-service#publishDepreciationProfileStateChanged`

The service lets an accountant or a supervisor of the legal entity move a `PENDING` profile to
`ACTIVE` with a comment, only when the category parameters and the account mapping valid at the
in-service date exist, and refuses otherwise with the reason. It completes the profile with the
parameters when it holds none, derives its amounts and planned end period, decides the low-value
treatment, applies the notices held for the profile in order of receipt, records the resolution
in the audit trail and the changes applied, and publishes the change of state once. It reads the
current data of the asset from the Asset Register to show next to the profile's copy and never
writes to the register. It refuses the auditor and other legal entities.

### DEP-E02-S06-T2 Resolve from the Profile list and detail

**Target:** depreciation-app · **Operations:** `depreciation-service#resolveProfile`, `depreciation-service#getProfile`, `depreciation-service#listProfiles`, `depreciation-service#listProfileAppliedChanges`

The accountant and the supervisor list the pending profiles of a legal entity, open one, see the
reason it is pending and the register's current data next to the profile's copy, and resolve it
with a comment. The refusals of the service are shown in the words of the rule, and after
success the profile shows `ACTIVE` and the resolution in its changes applied. The control is not
shown to the auditor.

## Out of this story

- The catch-up of the periods already passed and the depreciation of the resolved profile in a run: DEP-E03.
- The `HELD` state and its resolution: it is produced by DEP-E03 and DEP-E05.
