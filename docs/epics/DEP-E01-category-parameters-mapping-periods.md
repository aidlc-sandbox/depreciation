---
id: DEP-E01
title: Category parameters, account mapping and periods
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-003, DEP-BR-004, DEP-BR-031, DEP-BR-032, DEP-BR-033, DEP-BR-036, DEP-BR-037, DEP-BR-038, DEP-BR-058, DEP-BR-059, DEP-BR-111, DEP-BR-112, DEP-BR-118, DEP-BR-123, DEP-UF-04, DEP-UF-05, DEP-UF-12, DEP-3.1, DEP-3.2, DEP-7.1, DEP-7.2, DEP-8.3, DEP-10.1, DEP-18.1.2, DEP-18.1.3, DEP-19.3, DEP-19.4]
needs: []
---

# DEP-E01 Category parameters, account mapping and periods

## Goal

At the end of this epic a fixed asset accountant proposes, for a legal entity they are
authorised for, a version of the category parameters or of the category account mapping, and
an accounting supervisor other than the proposer approves or rejects it. Everyone sees the
versions and their validity, and the fiscal periods of each legal entity with their dates and
status as General Accounting sets them. An auditor reads all of it, including the audit trail of
every proposal and decision, and changes nothing. This is the set-up every later epic depends
on: profiles take their parameters from it and runs their accounts and periods.

## Scope

- The three roles, access by legal entity and auditor read-only access, checked on every
  function of this epic (DEP-3.1: DEP-BR-001, DEP-BR-002, DEP-BR-004), with the roles and
  legal entities provided by identity management (DEP-19.4).
- Category parameters per legal entity and category: method, useful life, declining-balance
  rate, residual value percentage, low-value eligibility, validated and versioned with a
  valid-from date; propose, approve or reject under the four-eyes principle (DEP-7.1:
  DEP-BR-031, DEP-BR-032, DEP-BR-033, DEP-BR-003). The parameters of LE01 in DEP-7.2 can be
  held and shown.
- Category account mapping per legal entity and depreciated category: depreciation expense,
  accumulated depreciation and disposal clearing accounts, each confirmed by the general ledger
  as valid and postable at the proposal, versioned with a valid-from period, under the same
  four-eyes approval (DEP-10.1: DEP-BR-058, DEP-BR-059).
- Fiscal periods of each legal entity: twelve periods and an optional period 13, the period
  that contains a date, and the status open, in closing or closed (DEP-8.3: DEP-BR-036,
  DEP-BR-037, DEP-BR-038; DEP-19.3).

  > **Assumption Q1.** The dates and the status of the fiscal periods are received from General Accounting, which opens and closes them (DEP-19.3, command "Record period status" of DEP-18.2); Depreciation offers no screen to create or change periods, unlike the legacy screen `FA40`.

- The events `CategoryParametersApproved` and `AccountMappingApproved`, published once per
  approval, as facts (DEP-BR-111, DEP-BR-112).
- The audit trail of every proposal, approval and rejection, unchangeable, with the Audit trail
  screen and its filters by object, user, function and time (DEP-BR-118); times recorded in
  coordinated universal time and shown in the user's local time (DEP-BR-123).
- Screens Category parameters, Account mapping and Audit trail (DEP-3.2); user functions
  DEP-UF-04, DEP-UF-05 and the audit trail part of DEP-UF-12.
- The versions in force when the target solution starts:

  > **Assumption Q2.** The category parameters and account mappings in force at cut-over, such as the LE01 parameters valid from 2023-01-01 (DEP-7.2), are taken over as approved versions with their original valid-from date, outside the rule of DEP-BR-033 that a new version may not start before the earliest open period; that rule applies to every version proposed afterwards.

## Acceptance examples

None in the specification. The parameters of DEP-7.2 and the accounts of DEP-10.1 are the
values the later examples rely on.

## Out of this epic

- Using the parameters to create profiles, and the low-value eligibility in action: DEP-E02.
- The check before each run that every mapping is still valid, which holds profiles:
  DEP-E03.
- The export of results (the rest of DEP-UF-12): DEP-E07.
