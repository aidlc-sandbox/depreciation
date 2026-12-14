---
id: DEP-E02-S04
title: Low-value assets depreciated in full in the period of entry into service
epic: DEP-E02
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-027, DEP-BR-028, DEP-BR-030, DEP-BR-097, DEP-BR-098, DEP-EX-14, DEP-UF-01, DEP-16.1]
decisions: [DEP-AD-001, DEP-AD-007, DEP-AD-010]
tasks:
  - id: DEP-E02-S04-T1
    target: depreciation-service
    operations: [depreciation-service#getProfileSchedule, depreciation-service#getProfile]
  - id: DEP-E02-S04-T2
    target: depreciation-app
    operations: [depreciation-service#getProfileSchedule, depreciation-service#getProfile]
---

# DEP-E02-S04 Low-value assets depreciated in full in the period of entry into service

## Story

As a fixed asset accountant, I want a low-value asset to show its whole cost as the depreciation
of its period of entry into service, and an asset just above the threshold or in a category not
eligible to follow the general rules, so that I can verify the low-value decision S01 recorded.

This realises DEP-16.1 and DEP-UF-01 on the Profile detail and the Schedule view. The decision is
taken at creation in S01; this story delivers its effect on the schedule. Removing the
treatment is S05.

> **Assumption Q7.** The epic's Q3 holds here: the threshold of 500.00 is a system parameter with a valid-from date, set at cut-over, and this story reads it without a user function to change it. The "cost at entry into service" of DEP-BR-097 is the cost of the capitalisation notice.

## Acceptance criteria

1. **DEP-BR-097, DEP-EX-14.** Given FA-00140001 (OFFC, eligible, cost 480.00, in service 2026-05-12, 5 years, residual value percentage 0 %) with low-value treatment Yes, when its schedule is read, then it shows a single period, 2026-P05, with depreciation 480.00, depreciation in 2026 of 480.00, NBV 0.00 at the end of 2026, planned end period 2026-P05, and residual value 0.00.
2. **DEP-BR-097, DEP-EX-14.** Given FA-00140002 (OFFC, eligible, cost 500.00, the threshold itself), when its schedule is read, then it shows depreciation 500.00 in 2026-P05, NBV 0.00 and planned end period 2026-P05.
3. **DEP-BR-097, DEP-EX-14.** Given FA-00140003 (OFFC, eligible, cost 520.00, above the threshold, low-value treatment No), when its schedule is read, then the first-year amount is 52.00, depreciation 2026-P05 to 2026-P12 is 6.50 each, NBV at the end of 2026 is 468.00, and the planned end period is 2031-P06.
4. **DEP-BR-097, DEP-EX-14.** Given FA-00140004 (TOOL, not eligible, cost 480.00, 4 years, low-value treatment No), when its schedule is read, then depreciation 2026-P05 to 2026-P12 is 7.50 each, 60.00 in 2026, NBV at the end of 2026 is 420.00, and the planned end period is 2030-P06.
5. **DEP-BR-097, DEP-BR-027, DEP-BR-028, DEP-BR-030.** Given a profile with low-value treatment Yes, when its schedule is read, then the half-year convention, the planned end period of useful life and the first-year allocation are not applied: the period amount is the whole cost in the period of entry into service.
6. **DEP-BR-098.** Given FA-00140001 was decided as low-value, when the eligibility of `OFFC` or the threshold is changed afterwards, then its schedule is unchanged.
7. **DEP-BR-098, DEP-BR-097.** Given a profile that was not decided as low-value, when the threshold is raised afterwards above its cost, then it stays on the general rules.
8. **DEP-BR-001, DEP-BR-004, DEP-BR-002, DEP-UF-01.** Given an accountant, a supervisor and an auditor of LE01 and a user of LE02 only, when each opens a low-value profile of LE01, then the first three see its schedule and its low-value treatment, the auditor with no control that changes data, and the user of LE02 is refused.
9. **DEP-3.2, DEP-UF-01.** Given a profile, when an authorised user opens its detail, then it shows whether low-value treatment applies, and its schedule shows the single period.

## Tasks

### DEP-E02-S04-T1 Schedule of a low-value profile

**Target:** depreciation-service · **Operations:** `depreciation-service#getProfileSchedule`, `depreciation-service#getProfile`

The service gives a profile with low-value treatment the whole cost as the depreciation of the
period of entry into service, with residual value zero and the planned end period equal to that
period, without the half-year convention. It applies the general rules to a profile without the
treatment, whatever the threshold or the eligibility has become since creation. It answers the
decision on the profile and keeps the access rules of S02.

### DEP-E02-S04-T2 Low-value treatment on the profile screens

**Target:** depreciation-app · **Operations:** `depreciation-service#getProfileSchedule`, `depreciation-service#getProfile`

The Profile detail shows whether the low-value treatment applies, and the Schedule view shows
the whole cost in the single period of entry into service, with the year subtotal and NBV 0.00.

## Out of this story

- Deciding the treatment at creation: S01. Removing it before the first depreciation: S05.
- The posting of low-value depreciation and the state after the run: DEP-E03. A later cost adjustment of a low-value asset: DEP-E05.
