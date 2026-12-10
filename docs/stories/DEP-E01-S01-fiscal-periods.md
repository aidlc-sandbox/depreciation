---
id: DEP-E01-S01
title: Fiscal periods and access by role and legal entity
epic: DEP-E01
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-036, DEP-BR-037, DEP-BR-038, DEP-BR-123, DEP-3.1, DEP-8.3, DEP-19.3, DEP-19.4]
decisions: [DEP-AD-001, DEP-AD-004, DEP-AD-007, DEP-AD-010]
tasks:
  - id: DEP-E01-S01-T1
    target: depreciation-service
    operations: [depreciation-service#onFiscalPeriodStatusChanged, depreciation-service#listFiscalPeriods]
  - id: DEP-E01-S01-T2
    target: depreciation-app
    operations: [depreciation-service#listFiscalPeriods]
---

# DEP-E01-S01 Fiscal periods and access by role and legal entity

## Story

As a fixed asset accountant, an accounting supervisor or an auditor, I want to see the fiscal
periods of each legal entity I am authorised for, with their dates and status as General
Accounting sets them, so that I know which periods are open before I propose anything or later
run anything.

This is the first story of the epic and of the Run. It realises DEP-8.3 and DEP-19.3 and sets
the access rules (DEP-3.1, DEP-19.4) that every later story of the epic repeats.

> **Assumption Q1.** DEP-BR-037 also says that a date with no fiscal period is reported as an exception and its event held. No function of this epic carries a date from outside, so this story proves the determination only through the dates and status of the periods shown, and the exception is proved in the epics that receive dated events (DEP-E02 onwards).

## Acceptance criteria

1. **DEP-BR-036.** Given General Accounting has announced the periods of fiscal year 2024 for legal entity LE01, when an accountant of LE01 views the periods of 2024, then twelve periods are listed with consecutive start and end dates that do not overlap and cover the whole fiscal year.
2. **DEP-BR-036.** Given the fiscal year of LE01 has an optional period 13, when the periods of that year are viewed, then period 13 is listed with the same end date as period 12 and no start date of its own.
3. **DEP-BR-037, DEP-BR-123.** Given period 3 of 2024 of LE01 runs from 2024-03-01 to 2024-03-31, when the periods are viewed, then 2024-03-15 and 2024-03-31 fall in period 3 only, 2024-04-01 in period 4, and the dates are shown as calendar dates without a time.
4. **DEP-BR-038.** Given General Accounting reports period 5 as open, period 4 as in closing and period 3 as closed, when the periods are viewed, then each period shows that status, and the period in closing is shown as still open for postings while the closed period is shown as accepting none.
5. **DEP-BR-038, DEP-19.3.** Given period 5 of LE01 is open, when General Accounting reports it as closed, then the next view shows it closed, and the change is recorded with the time in coordinated universal time.
6. **DEP-BR-123.** Given a user whose local time differs from coordinated universal time, when the user sees the time of a status change, then it is shown in the user's local time.
7. **DEP-BR-001, DEP-BR-004, DEP-3.1.** Given users holding the accountant, supervisor or auditor role, when each views the periods, then each sees them, and no user, auditor included, has a function in the application or the service to create or change a period.
8. **DEP-BR-002, DEP-19.4.** Given a user authorised only for LE01, when the user asks for the periods of LE02, then the request is refused and no period of LE02 is shown.

## Tasks

### DEP-E01-S01-T1 Hold and serve the fiscal periods

**Target:** depreciation-service · **Operations:** `depreciation-service#onFiscalPeriodStatusChanged`, `depreciation-service#listFiscalPeriods`

The service takes over the dates and status of each period of each legal entity from the
notice of General Accounting, keeps the twelve periods and optional period 13 of a fiscal year,
and answers which periods a legal entity and fiscal year have, with their dates and status.
It resolves the period that contains a date from these records. A notice received again has no
further effect. It answers only to users holding a role of DEP-BR-001 and only for the legal
entities of the user, refusing any other, and it offers no way to create or change a period.
Times are kept in coordinated universal time.

### DEP-E01-S01-T2 Show the fiscal periods

**Target:** depreciation-app · **Operations:** `depreciation-service#listFiscalPeriods`

The application shows, for the legal entity and fiscal year the user chooses among their
authorised legal entities, the periods with their dates and their status open, in closing or
closed, read only, for all three roles. It offers the legal entities of the user only, and
shows times in the user's local time.

## Out of this story

- Using the status of a period to refuse or hold a run (DEP-BR-039, DEP-BR-040, DEP-BR-041): DEP-E03.
- Using the earliest open period to check a valid-from date: S02 and S03.

