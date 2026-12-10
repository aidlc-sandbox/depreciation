---
id: DEP-E03
title: Periodic run and posting
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-003, DEP-BR-004, DEP-BR-012, DEP-BR-014, DEP-BR-039, DEP-BR-040, DEP-BR-041, DEP-BR-042, DEP-BR-043, DEP-BR-044, DEP-BR-045, DEP-BR-046, DEP-BR-047, DEP-BR-048, DEP-BR-049, DEP-BR-050, DEP-BR-051, DEP-BR-052, DEP-BR-053, DEP-BR-054, DEP-BR-055, DEP-BR-056, DEP-BR-057, DEP-BR-059, DEP-BR-060, DEP-BR-061, DEP-BR-062, DEP-BR-063, DEP-BR-064, DEP-BR-065, DEP-BR-066, DEP-BR-099, DEP-BR-100, DEP-BR-101, DEP-BR-102, DEP-BR-103, DEP-BR-106, DEP-BR-111, DEP-BR-112, DEP-BR-115, DEP-BR-116, DEP-BR-117, DEP-BR-118, DEP-BR-119, DEP-BR-120, DEP-BR-122, DEP-EX-07, DEP-EX-08, DEP-EX-14, DEP-UF-03, DEP-UF-08, DEP-UF-09, DEP-UF-10, DEP-9, DEP-10.2, DEP-10.3, DEP-16.2, DEP-16.4, DEP-18.1.5, DEP-19.2]
needs: [DEP-E01, DEP-E02]
---

# DEP-E03 Periodic run and posting

## Goal

At the end of this epic a fixed asset accountant prepares the depreciation run of a legal
entity for an open period, reviews its report, resolves its exceptions, recalculates, discards
or submits it; an accounting supervisor other than the one who prepared it releases or returns
it; the released run is posted to the general ledger in balanced, summarised batches, and the
accumulated depreciation of every profile moves on. Late capitalisations and resolved profiles
are caught up, rejected batches are corrected, and every role can look up the runs, their
versions, reports and posting results. From here the organisation can close its periods with
the target solution, starting with the first period after cut-over for migrated profiles.

## Scope

- Preparation by legal entity and period, refused for a closed period, for period 13, before the
  previous run is posted, or when a run of the period exists (DEP-9.1, DEP-9.3: DEP-BR-039,
  DEP-BR-040, DEP-BR-041, DEP-BR-042, DEP-BR-045); the scope of the run, including the
  profiles in the future of DEP-BR-103 (DEP-BR-043).
- The states of the run and their transitions, restart after a technical failure without loss
  or duplicates (DEP-9.2: DEP-BR-044, DEP-BR-120).
- Calculation per asset with the method applied and R, m and M, catch-up of the periods not
  yet depreciated as separately identified lines, and exceptions that hold a profile without
  stopping the run, including a mapping no longer valid and a currency other than the
  functional currency (DEP-BR-046, DEP-BR-047, DEP-BR-048, DEP-BR-059, DEP-BR-066,
  DEP-BR-014); resolution of a `HELD` profile (DEP-UF-03).
- The run report of every version, with the low-value, fully depreciated and newly created
  zero-base profiles it lists (DEP-9.4: DEP-BR-049, DEP-BR-099, DEP-BR-100, DEP-BR-101), kept
  for the retention period (DEP-BR-119).
- Release by a supervisor other than the preparer, recalculator or submitter, return and
  discard, recalculation into a new version, each asset and period depreciated once, events
  received during a run making it outdated, profiles locked by a released run (DEP-9.5:
  DEP-BR-050, DEP-BR-051, DEP-BR-052, DEP-BR-053, DEP-BR-056, DEP-BR-057, DEP-BR-003).
- Posting: lines per asset, summarisation, batches of at most 5,000 lines, posting date and
  period, batch identifiers and line texts, balanced batches; the results of the general
  ledger, `POSTED` with the accumulated depreciation updated and profiles set to
  `FULLY_DEPRECIATED`, or `REJECTED` with corrected batches for the rejected lines only
  (DEP-10.2: DEP-BR-060, DEP-BR-061, DEP-BR-062, DEP-BR-063, DEP-BR-064, DEP-BR-065;
  DEP-BR-054, DEP-BR-055, DEP-BR-012, DEP-BR-100; DEP-19.2).
- Migrated profiles accepted with their history, parameters, switch indicator and state, and
  depreciated from the first period after cut-over, whose run is not subject to DEP-BR-041
  (DEP-16.4: DEP-BR-102).
- Screens Run list and Run detail (DEP-3.2); user functions DEP-UF-08, DEP-UF-09 and DEP-UF-10
  with the run and posting inquiry (DEP-BR-106).
- The events `DepreciationRunCalculated`, `DepreciationRunReleased`, `DepreciationRunPosted`,
  `DepreciationRunRejected`, `AssetFullyDepreciated` and the state changes of profiles
  (DEP-BR-111, DEP-BR-112); the audit trail of every run action (DEP-BR-118); roles and access
  (DEP-BR-001, DEP-BR-002, DEP-BR-004).
- The volumes, run window, response times of the run inquiry and availability during the first
  five working days (DEP-BR-115, DEP-BR-116, DEP-BR-117, DEP-BR-122).

## Acceptance examples

DEP-EX-07 (catch-up after a late capitalisation), DEP-EX-08 (posting batch of a run) and the
profile states after the 2026-P05 run in DEP-EX-14. The posted period amounts of DEP-EX-01,
DEP-EX-02, DEP-EX-03 and DEP-EX-04 follow from DEP-E02's schedules.

## Out of this epic

- Recalculations that take effect in the period (changes in estimate, cost adjustments,
  partial disposals) and the reversal and disposal lines: DEP-E04, DEP-E05 and DEP-E06.
- Suspended profiles in the run and its report: DEP-E05.
- Exports of run reports and the balances by category and cost centre: DEP-E07.
