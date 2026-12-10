---
id: DEP-E01-S04
title: Audit trail of proposals and decisions
epic: DEP-E01
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-118, DEP-BR-123, DEP-UF-12, DEP-3.2, DEP-19.4]
decisions: [DEP-AD-001, DEP-AD-007, DEP-AD-010, DEP-AD-011]
tasks:
  - id: DEP-E01-S04-T1
    target: depreciation-service
    operations: [depreciation-service#listAuditRecords]
  - id: DEP-E01-S04-T2
    target: depreciation-app
    operations: [depreciation-service#listAuditRecords]
---

# DEP-E01-S04 Audit trail of proposals and decisions

## Story

As an auditor, I want to read the audit trail of every proposal, approval and rejection of
category parameters and account mapping, filtered by object, user, function and time, so that I
can show who changed what and when without being able to change anything.

This realises the audit trail part of DEP-UF-12 on the Audit trail screen (DEP-3.2). The records
are written by S02 and S03; this story makes them readable by every role for its legal
entities. The export of results, the rest of DEP-UF-12, is DEP-E07.

## Acceptance criteria

1. **DEP-BR-118, DEP-UF-12.** Given a category parameters version proposed by accountant A, approved by supervisor B and an account mapping version proposed by A and rejected by B with a reason, when an auditor of the legal entity opens the Audit trail, then each of the five changes is listed with the object, the before and after values, the user, the function used and the time, latest first.
2. **DEP-BR-118.** Given the audit trail, when the user filters by object (for example one category parameters version), then only the records of that object are listed.
3. **DEP-BR-118.** Given the audit trail, when the user filters by user B, by function "approve category parameters", or by a time range from 2024-05-01T00:00Z to 2024-05-31T23:59Z, then only the records matching it are listed, and filters combined list only the records that match all of them.
4. **DEP-BR-118, DEP-BR-004.** Given any user, auditor included, when they try to change or delete an audit record through the application or the service, then no such function exists and the record stays as it was.
5. **DEP-BR-118.** Given a proposal that was refused by a validation, when the audit trail is read, then it holds no record of a change for it, as nothing was changed.
6. **DEP-BR-001, DEP-UF-12.** Given an accountant, a supervisor and an auditor, when each opens the Audit trail, then each can read it.
7. **DEP-BR-002, DEP-BR-004, DEP-19.4.** Given a user authorised for LE01 only, when they read the audit trail, then they see only records of LE01, and a request naming LE02 is refused.
8. **DEP-BR-123.** Given a record made at 23:30 UTC, when a user whose local time is two hours ahead reads it, then its time is shown as 01:30 the next day, and a filter by time is understood in the user's local time.

## Tasks

### DEP-E01-S04-T1 Serve the audit trail

**Target:** depreciation-service · **Operations:** `depreciation-service#listAuditRecords`

The service answers the audit records of a legal entity, latest first, filtered by object, user,
function and time range, with the before and after values, the user or notice, the function and
the time in coordinated universal time. It answers all three roles, only for the legal entities
of the user, refuses other legal entities, and offers no way to add, change or delete a record.

### DEP-E01-S04-T2 Audit trail screen

**Target:** depreciation-app · **Operations:** `depreciation-service#listAuditRecords`

On the Audit trail screen the user picks one of their legal entities, filters by object, user,
function and time, and reads the records with their times in the user's local time. The screen
has no control that changes data, for any role.

## Out of this story

- Audit records of profiles, changes in estimate and runs: the epics that create them.
- Export of the audit trail and of other results: DEP-E07.

> **Assumption Q4.** The Contract lets accountants and supervisors read the audit trail too (DEP-UF-12 allows all roles), so the criteria let every role read it; the epic text speaks of the auditor only because the auditor is its main reader.

