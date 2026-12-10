---
id: DEP-E01-S03
title: Propose, approve and reject the category account mapping
epic: DEP-E01
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-003, DEP-BR-004, DEP-BR-058, DEP-BR-059, DEP-BR-111, DEP-BR-112, DEP-BR-118, DEP-BR-123, DEP-UF-04, DEP-UF-05, DEP-3.2, DEP-10.1, DEP-18.1.3]
decisions: [DEP-AD-001, DEP-AD-004, DEP-AD-005, DEP-AD-006, DEP-AD-007, DEP-AD-010, DEP-AD-012]
tasks:
  - id: DEP-E01-S03-T1
    target: depreciation-service
    operations: [depreciation-service#listAccountMappingVersions, depreciation-service#getAccountMappingVersion, depreciation-service#proposeAccountMapping, depreciation-service#approveAccountMapping, depreciation-service#rejectAccountMapping, depreciation-service#importMigratedAccountMappings, depreciation-service#publishAccountMappingApproved]
  - id: DEP-E01-S03-T2
    target: depreciation-app
    operations: [depreciation-service#listAccountMappingVersions, depreciation-service#getAccountMappingVersion, depreciation-service#proposeAccountMapping, depreciation-service#approveAccountMapping, depreciation-service#rejectAccountMapping]
---

# DEP-E01-S03 Propose, approve and reject the category account mapping

## Story

As a fixed asset accountant, I want to propose a version of the three general ledger accounts
of a depreciated category, and as an accounting supervisor other than the proposer, I want to
approve or reject it, so that depreciation is later posted to accounts the general ledger has
confirmed and two people have agreed.

This realises DEP-UF-04 and DEP-UF-05 for the account mapping, on the Account mapping screen
(DEP-3.2). It follows S02, whose approval and versioning rules it shares (DEP-BR-058), and
uses the periods S01 delivers.

> **Assumption Q3.** As for the parameters (Q2 of DEP-E01-S02 and Q2 of the epic), the account mappings in force at cut-over are loaded as approved versions with their original valid-from period through the import operation, without the account confirmation of DEP-BR-059, which holds for every version proposed afterwards.

## Acceptance criteria

1. **DEP-BR-058, DEP-10.1, DEP-UF-04.** Given an accountant of LE01 and the depreciated category `MACH`, when they propose expense account 681200, accumulated depreciation account 122200 and disposal clearing account 129900 valid from an open period, and the general ledger confirms the three accounts as valid and postable for LE01, then a version in state `PROPOSED` is created holding the three accounts and the date each was confirmed.
2. **DEP-BR-059.** Given the general ledger does not confirm one of the three accounts as valid and postable for LE01 on the day of the proposal, when an accountant proposes the mapping, then it is refused naming the account, and nothing is created.
3. **DEP-BR-058.** Given the category `LAND` has method `NONE`, when an accountant proposes a mapping for it, then it is refused as the category is not depreciated.
4. **DEP-BR-058, DEP-BR-033.** Given the earliest open period of LE01 is period 5 of 2024, when an accountant proposes a mapping valid from period 4 of 2024, then it is refused, and valid from period 5 it is accepted.
5. **DEP-BR-058, DEP-BR-003, DEP-UF-05.** Given a mapping version proposed by supervisor A, when A tries to approve or reject it, then it is refused whatever roles A holds; when supervisor B approves it, then it is `APPROVED` with B's name and the time.
6. **DEP-BR-058, DEP-UF-05.** Given a proposed version, when supervisor B rejects it with a reason, then it is `REJECTED` with the reason and never becomes valid; a second decision on any decided version is refused.
7. **DEP-BR-058, DEP-18.1.3.** Given two approved versions of `VEHI`, when the versions are listed, then each shows its valid-from period, its three accounts and the date of each confirmation, none has been deleted or changed, and no two approved versions share a valid-from period.
8. **DEP-BR-058, DEP-10.1.** Given the accounts of LE01 in DEP-10.1, when the mapping of `MACH`, `VEHI`, `ITHW`, `FURN` and `OFFC` is proposed and approved with these values, then each category lists its expense, accumulated depreciation and clearing accounts as in the table, 129900 being the clearing account of all five.
9. **DEP-BR-058.** Given the cut-over load of the mappings in force, when the versions are listed after it, then each loaded mapping is `APPROVED` with its original valid-from period, even if that period is before the earliest open period; sending the same record again has no further effect.
10. **DEP-BR-111, DEP-BR-112.** Given a mapping version is approved, when the approval is recorded, then one `AccountMappingApproved` event with legal entity, category, version, valid-from period and the three accounts is published once; a proposal, a rejection and a refused approval publish none.
11. **DEP-BR-118.** Given a proposal, an approval, a rejection or a load of a mapping, when it has been recorded, then an audit record holds before and after values, the user, the function and the time, and no user can change it.
12. **DEP-BR-001, DEP-BR-004, DEP-UF-04, DEP-UF-05.** Given a user with the auditor role only, when they try to propose, approve or reject a mapping, then each is refused; given an accountant who is not a supervisor, when they try to approve or reject, then it is refused.
13. **DEP-BR-002, DEP-19.4.** Given a user authorised for LE01 only, when they list, view, propose, approve or reject a mapping of LE02, then it is refused.
14. **DEP-BR-123.** Given a mapping version proposed at 23:30 UTC, when a user whose local time is two hours ahead views it, then the time is shown as 01:30 the next day.
15. **DEP-3.2, DEP-UF-04.** Given a legal entity, when an authorised user opens the Account mapping screen, then the mapping per depreciated category with its versions is listed and an accountant can propose and a supervisor approve or reject from it; an auditor sees it without any control that changes data.

## Tasks

### DEP-E01-S03-T1 Hold, validate and decide account mapping versions

**Target:** depreciation-service · **Operations:** `depreciation-service#listAccountMappingVersions`, `depreciation-service#getAccountMappingVersion`, `depreciation-service#proposeAccountMapping`, `depreciation-service#approveAccountMapping`, `depreciation-service#rejectAccountMapping`, `depreciation-service#importMigratedAccountMappings`, `depreciation-service#publishAccountMappingApproved`

The service keeps, per legal entity and depreciated category, the versions of the three
accounts with valid-from period, state, proposer, decider, times and, for each account, the date
the general ledger confirmed it. It accepts a proposal only for a category that is depreciated,
from a period not before the earliest open period, and only when the general ledger confirms
each account as valid and postable for the legal entity on the day of the proposal. Approval
and rejection follow the rules of the category parameters: supervisor only, a different user
from the proposer, a reason to reject, one decision, never a change to an approved version, and
one approved version per valid-from period. It publishes `AccountMappingApproved` once per
approval. It takes over the mappings in force at cut-over as approved, once per record. It
records every change in the audit trail and refuses roles and legal entities that do not fit.

### DEP-E01-S03-T2 Account mapping screen

**Target:** depreciation-app · **Operations:** `depreciation-service#listAccountMappingVersions`, `depreciation-service#getAccountMappingVersion`, `depreciation-service#proposeAccountMapping`, `depreciation-service#approveAccountMapping`, `depreciation-service#rejectAccountMapping`

On the Account mapping screen the user picks one of their legal entities and sees, per
depreciated category, the versions with valid-from period, the three accounts, confirmation
dates, state, proposer, decider and reasons. The accountant and the supervisor can propose a
version and see the reason when an account is refused; the supervisor can approve or reject a
proposed version of another user, with a reason required to reject. The auditor has no control
that changes data. Times are shown in the user's local time.

## Out of this story

- The check before each run that every mapping is still valid, which holds profiles: DEP-E03.
- Mapping for categories whose method is `NONE`, which is not required (DEP-BR-035): DEP-E02.

