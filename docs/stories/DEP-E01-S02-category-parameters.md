---
id: DEP-E01-S02
title: Propose, approve and reject category parameters
epic: DEP-E01
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-003, DEP-BR-004, DEP-BR-031, DEP-BR-032, DEP-BR-033, DEP-BR-111, DEP-BR-112, DEP-BR-118, DEP-BR-123, DEP-UF-04, DEP-UF-05, DEP-3.1, DEP-3.2, DEP-7.1, DEP-7.2, DEP-18.1.2, DEP-19.4]
decisions: [DEP-AD-001, DEP-AD-002, DEP-AD-004, DEP-AD-006, DEP-AD-007, DEP-AD-010, DEP-AD-012]
tasks:
  - id: DEP-E01-S02-T1
    target: depreciation-service
    operations: [depreciation-service#listCategoryParameterVersions, depreciation-service#getCategoryParameterVersion, depreciation-service#proposeCategoryParameters, depreciation-service#approveCategoryParameters, depreciation-service#rejectCategoryParameters, depreciation-service#importMigratedCategoryParameters, depreciation-service#publishCategoryParametersApproved]
  - id: DEP-E01-S02-T2
    target: depreciation-app
    operations: [depreciation-service#listCategoryParameterVersions, depreciation-service#getCategoryParameterVersion, depreciation-service#proposeCategoryParameters, depreciation-service#approveCategoryParameters, depreciation-service#rejectCategoryParameters]
---

# DEP-E01-S02 Propose, approve and reject category parameters

## Story

As a fixed asset accountant, I want to propose a version of the category parameters of a legal
entity and category, and as an accounting supervisor other than the proposer, I want to approve
or reject it, so that the parameters every new profile takes are checked by two people and
their history is kept.

This realises DEP-UF-04 and DEP-UF-05 for category parameters, on the Category parameters
screen (DEP-3.2). It uses the periods S01 delivers to check the valid-from date.

> **Assumption Q2.** The category parameters in force at cut-over, such as those of LE01 in DEP-7.2 valid from 2023-01-01, are loaded as approved versions with their original valid-from date through the import operation of the Contract, outside the valid-from check of DEP-BR-033, as the epic assumes (its Q2). Only the Target service has the Task: the import is not a user function and has no screen.

## Acceptance criteria

1. **DEP-BR-031, DEP-BR-032, DEP-UF-04.** Given an accountant of LE01, when they propose for category `BLDG` method `SL`, useful life 33, no rate, residual value 10 % and low-value eligibility No, valid from the first day of an open period, then a version in state `PROPOSED` is created with the next version number, their name and the time.
2. **DEP-BR-032.** Given an accountant of LE01, when they propose a version whose method is not `SL`, `DB` or `NONE`, or an `SL` or `DB` useful life of 0, 51 or 7.5 years, then the proposal is refused and nothing is created.
3. **DEP-BR-032, DEP-7.2.** Given an accountant of LE01, when they propose `DB` for `VEHI` with life 5, rate 40 % and residual value 5 %, then it is accepted; when the rate is empty, 0, 100.01 or has three decimals, or when the method is `SL` or `NONE` and a rate is given, then it is refused.
4. **DEP-BR-032.** Given an accountant of LE01, when they propose a residual value of 50 % it is accepted, and of 50.01 %, -1 % or with three decimals it is refused.
5. **DEP-BR-032.** Given a category code that does not exist in the list of categories of the Asset Register, when an accountant proposes parameters for it, then the proposal is refused as an unknown category.
6. **DEP-BR-033.** Given the earliest open period of LE01 starts on 2024-05-01, when an accountant proposes a version valid from 2024-04-30, then it is refused, and when valid from 2024-05-01 it is accepted.
7. **DEP-BR-033, DEP-BR-003, DEP-UF-05.** Given a version proposed by supervisor A who also holds the accountant role, when A tries to approve or reject it, then it is refused whatever roles A holds and the version stays `PROPOSED`; when supervisor B approves it, then it is `APPROVED` with B's name and the time.
8. **DEP-BR-033, DEP-18.1.2.** Given an approved version of `MACH` valid from 2023-01-01 and a second approved version valid from 2024-07-01, when the versions are listed, then the first is valid from 2023-01-01 to 2024-06-30 and the second from 2024-07-01 without end, and no version has been deleted or changed.
9. **DEP-BR-033, DEP-18.1.2.** Given an approved version of `MACH` valid from 2024-07-01, when a supervisor approves another proposed version of `MACH` with the same valid-from date, then the approval is refused as the date is taken.
10. **DEP-BR-033, DEP-UF-05.** Given a proposed version, when supervisor B rejects it with a reason, then it is `REJECTED` with the reason, B's name and the time, and it never becomes valid; rejecting without a reason is refused.
11. **DEP-BR-033.** Given a version that is `APPROVED` or `REJECTED`, when anyone tries to approve or reject it again, then it is refused.
12. **DEP-BR-033, DEP-7.2.** Given the cut-over load of the LE01 parameters of DEP-7.2 valid from 2023-01-01, when the versions are listed after the load, then each of the nine categories has an `APPROVED` version valid from 2023-01-01, even though 2023-01-01 is before the earliest open period, and `LAND` shows method `NONE`, no useful life and no rate.
13. **DEP-BR-111, DEP-BR-112.** Given a version is approved, when the approval is recorded, then one `CategoryParametersApproved` event with legal entity, category, version, valid-from date, method, useful life, rate, residual value percentage and low-value eligibility is published once; a rejection, a refused approval and a proposal publish none.
14. **DEP-BR-118.** Given a proposal, an approval, a rejection or a load, when it has been recorded, then an audit record holds what changed with before and after values, the user, the function and the time, and no user can change it.
15. **DEP-BR-001, DEP-UF-04, DEP-UF-05.** Given a user with the auditor role only, when they try to propose, approve or reject, then each is refused; given an accountant who is not a supervisor, when they try to approve or reject, then it is refused.
16. **DEP-BR-002, DEP-BR-004, DEP-19.4.** Given a user authorised for LE01 only, when they list, view, propose, approve or reject for LE02, then it is refused; and when an auditor of LE01 lists the parameters, they see all versions with state, proposer, decider, times and reasons and have no control to change them.
17. **DEP-BR-123.** Given a version proposed at 23:30 UTC, when a user whose local time is two hours ahead views it, then its proposal time is shown as 01:30 on the next day.
18. **DEP-3.2, DEP-UF-04.** Given a legal entity, when an authorised user opens the Category parameters screen, then every category with its versions, validity and state is listed, filterable by category and state, and an accountant or supervisor can start a proposal and a supervisor can approve or reject a proposed version from it.

## Tasks

### DEP-E01-S02-T1 Hold, validate and decide category parameter versions

**Target:** depreciation-service · **Operations:** `depreciation-service#listCategoryParameterVersions`, `depreciation-service#getCategoryParameterVersion`, `depreciation-service#proposeCategoryParameters`, `depreciation-service#approveCategoryParameters`, `depreciation-service#rejectCategoryParameters`, `depreciation-service#importMigratedCategoryParameters`, `depreciation-service#publishCategoryParametersApproved`

The service keeps, per legal entity and category, the versions of the parameters with their
state, proposer, decider, times and reason, and never deletes or overwrites an approved
version. It accepts a proposal only when the values satisfy DEP-BR-032, the category is in the
list of categories of the Asset Register and the valid-from date is not before the start of
the earliest open period of the legal entity. It lets only a supervisor approve or reject, a
different user from the proposer whatever roles they hold, refuses a second decision and an
approval whose valid-from date another approved version already has, and requires a reason
to reject. It answers the versions with the end of their validity derived from the next
approved version. It publishes `CategoryParametersApproved` once per approval, after it is
recorded, and no other event. It takes over the versions in force at cut-over as approved,
with their original valid-from date, once per record. It records every change in the audit
trail, refuses roles and legal entities that do not fit, and gives the auditor reading only.

### DEP-E01-S02-T2 Category parameters screen

**Target:** depreciation-app · **Operations:** `depreciation-service#listCategoryParameterVersions`, `depreciation-service#getCategoryParameterVersion`, `depreciation-service#proposeCategoryParameters`, `depreciation-service#approveCategoryParameters`, `depreciation-service#rejectCategoryParameters`

On the Category parameters screen the user picks one of their legal entities and sees the
versions per category with validity, state, proposer, decider and reasons. The accountant and
the supervisor can propose a version, with the refusals of the service shown in the words of
the rule; the supervisor sees approve and reject on a proposed version, with a reason required
to reject, and not on a version they proposed. The auditor sees the screen without any control
that changes data. Times are shown in the user's local time.

## Out of this story

- The use of the parameters when a profile is created, and low-value eligibility in action: DEP-E02.
- The effect of a new version on existing profiles (DEP-BR-034): it has none, and changes of existing profiles are DEP-E04.
- Account mapping: S03. The audit trail screen: S04.

