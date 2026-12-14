---
id: DEP-E02-S05
title: Amend a profile before its first depreciation
epic: DEP-E02
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-009, DEP-BR-010, DEP-BR-011, DEP-BR-015, DEP-BR-098, DEP-BR-111, DEP-BR-112, DEP-BR-118, DEP-UF-02]
decisions: [DEP-AD-001, DEP-AD-006, DEP-AD-007, DEP-AD-010, DEP-AD-011]
tasks:
  - id: DEP-E02-S05-T1
    target: depreciation-service
    operations: [depreciation-service#amendProfile, depreciation-service#getProfile, depreciation-service#getProfileSchedule, depreciation-service#listProfileAppliedChanges, depreciation-service#publishDepreciationProfileStateChanged]
  - id: DEP-E02-S05-T2
    target: depreciation-app
    operations: [depreciation-service#amendProfile, depreciation-service#getProfile, depreciation-service#getProfileSchedule, depreciation-service#listProfileAppliedChanges]
---

# DEP-E02-S05 Amend a profile before its first depreciation

## Story

As a fixed asset accountant, I want to change the method, useful life, rate or residual value of
a profile, or remove its low-value treatment, until the first run that depreciates it is posted,
so that an asset that needs other values than its category default is depreciated from the start
with them, and every change is recorded.

This realises DEP-UF-02 on the Profile detail screen (DEP-3.2). It changes what the schedules of
S02 to S04 calculate. After the first posted run the values change only by a change in estimate
(DEP-E04).

## Acceptance criteria

1. **DEP-BR-009, DEP-UF-02.** Given FA-00020417 (MACH, `SL`, cost 10,000.00, residual value 500.00, life 7 years, in service 2025-08-20) with no depreciation posted, when an accountant amends the useful life to 5 with a reason, then the profile shows life 5 and planned end period 2030-P06, and its schedule shows a first-year amount of 950.00, 190.00 in each of 2025-P08 to 2025-P12.
2. **DEP-BR-009, DEP-BR-011, DEP-BR-010.** Given the profile of criterion 1, when the accountant sets the residual value to 1,000.00, then the depreciable base is 9,000.00, the profile records that the residual value was set individually, and later versions of the category parameters do not change it; and when they set 10,000.01, which is more than the cost, then it is refused and the profile is unchanged.
3. **DEP-BR-009, DEP-BR-015.** Given a profile with method `SL`, when the accountant amends it to `DB` with rate 40 %, then the profile shows `DB` and the rate and its schedule is calculated as for `DB`; when they amend to `DB` without a rate, or give a rate to an `SL` profile, then it is refused.
4. **DEP-BR-009, DEP-BR-015.** Given the limits of the category parameters (life from 1 to 50 whole years, rate above 0 and up to 100 % with two decimals), when the accountant amends the useful life to 0, 51 or 7.5, or the rate to 0 or 100.01, then each is refused and the profile is unchanged.
5. **DEP-BR-098, DEP-BR-009, DEP-EX-14.** Given FA-00140001 (OFFC, cost 480.00, low-value treatment Yes, no depreciation posted), when the accountant removes the low-value treatment, then the profile is depreciated by the general rules: residual value from the category, planned end period 2031-P06, depreciation 6.00 in each of 2026-P05 to 2026-P12; and the treatment cannot be put back by an amendment.
6. **DEP-BR-009.** Given an amendment without a reason, or without any value to change, when it is submitted, then it is refused.
7. **DEP-BR-009.** Given a profile whose first depreciation has been posted, when an accountant tries to amend it, then it is refused with the reason that the first depreciation is posted, and the values stay as they are.
8. **DEP-BR-009.** Given a profile in state `CLOSED`, or one locked by a released run, when an accountant tries to amend it, then it is refused with the respective reason.
9. **DEP-BR-009.** Given a profile in state `PENDING`, when an accountant amends its useful life, then the amendment is accepted when the method and life fit the limits and the profile remains `PENDING`.
10. **DEP-BR-009, DEP-BR-118.** Given an amendment is accepted, when it has been recorded, then an audit record holds the values before and after, the reason, the user, the function and the time, and the amendment appears in the changes applied to the profile; no user can change the record.
11. **DEP-BR-111, DEP-BR-112.** Given an amendment that does not change the state, when it is recorded, then no event is published; given an amendment that leaves a depreciable base of zero, then one `DepreciationProfileStateChanged` event from `ACTIVE` to `FULLY_DEPRECIATED` is published once.
12. **DEP-BR-001, DEP-BR-004, DEP-UF-02.** Given an accountant and a supervisor of LE01, when each amends a profile, then both may; given a user with the auditor role only, when they try, then it is refused and the screen shows no control to amend.
13. **DEP-BR-002.** Given a user authorised for LE01 only, when they amend a profile of LE02, then it is refused.
14. **DEP-3.2, DEP-UF-02.** Given a profile before its first depreciation, when an accountant opens its detail, then they can amend the method, useful life, rate, residual value and the low-value treatment and give the reason; the refusals are shown in words, and after success the detail shows the new values and the changed schedule.

> **Assumption Q8.** An amendment may not set the method to `NONE`: `NONE` belongs to categories that are not depreciated (DEP-BR-035), and DEP-BR-015 allows a change of method only as DEP-BR-009 describes, whose examples are life and values. An amendment that leaves a depreciable base of zero moves an `ACTIVE` profile to `FULLY_DEPRECIATED` as DEP-BR-101 does at creation.

## Tasks

### DEP-E02-S05-T1 Amend a profile and record it

**Target:** depreciation-service · **Operations:** `depreciation-service#amendProfile`, `depreciation-service#getProfile`, `depreciation-service#getProfileSchedule`, `depreciation-service#listProfileAppliedChanges`, `depreciation-service#publishDepreciationProfileStateChanged`

The service lets an accountant or a supervisor of the legal entity change the method, useful
life, rate and residual value of a profile, or remove its low-value treatment, with a reason,
until the first run that depreciates it is posted. It refuses values outside the limits of the
category parameters, a residual value above the cost, a rate that does not fit the method, a
request with nothing to change, and a profile that is closed, locked by a released run or
already depreciated by a posted run. A residual value given is recorded as set individually; the
planned end period, the depreciable base, and the schedule follow the new values. It records
every amendment in the audit trail with before and after values and lists it among the changes
applied; it publishes the change of state only when the amendment changes the state. It refuses
the auditor and other legal entities.

### DEP-E02-S05-T2 Amend from the Profile detail

**Target:** depreciation-app · **Operations:** `depreciation-service#amendProfile`, `depreciation-service#getProfile`, `depreciation-service#getProfileSchedule`, `depreciation-service#listProfileAppliedChanges`

On the Profile detail the accountant and the supervisor see an amend control while the profile
can still be amended; it lets them change the method, useful life, rate and residual value or
remove the low-value treatment, with a reason required. The refusals of the service are shown in
the words of the rule. After success the new values, the schedule and the amendment in the
changes applied are shown. The control is not shown to the auditor or after the first
depreciation.

## Out of this story

- Changes after the first posted run: changes in estimate in DEP-E04, cost adjustments in DEP-E05.
- Resolving a pending profile: S06.
