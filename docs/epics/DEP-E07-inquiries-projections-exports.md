---
id: DEP-E07
title: Inquiries, projections and exports
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-086, DEP-BR-105, DEP-BR-107, DEP-BR-108, DEP-BR-110, DEP-BR-115, DEP-BR-117, DEP-BR-118, DEP-BR-119, DEP-BR-121, DEP-EX-15, DEP-UF-01, DEP-UF-11, DEP-UF-12, DEP-17, DEP-18.1.6]
needs: [DEP-E02, DEP-E03, DEP-E04, DEP-E05, DEP-E06]
---

# DEP-E07 Inquiries, projections and exports

## Goal

At the end of this epic fixed asset accounting, General Accounting and the auditors answer
their questions from Depreciation: the full depreciation history of any asset as at the end of
any past period, the balances and movements by category and cost centre reconciled with the
general ledger, and projections of future depreciation of a legal entity by period or fiscal
year for budgets and forecasts. Every inquiry, run report and projection can be exported as a
data file and as a printable document, holding only the legal entities the user is authorised
for.

## Scope

- The asset depreciation inquiry with its history, the run and batch of every amount, every
  change applied, and its values as at the end of any past period (DEP-17.1: DEP-BR-105;
  DEP-UF-01).
- Balances by category and cost centre with the movements of the period, and their
  reconciliation with the movements posted in the general ledger, differences reported to the
  accountant (DEP-BR-107, DEP-BR-121).
- Projections of a legal entity, restricted or not, over one to ten fiscal years by period or by
  year, from the profiles after the last posted run with the approved changes in estimate,
  suspended profiles shown without projected depreciation, pending and held profiles listed
  apart; projections of a whole legal entity calculated in the background and kept with their
  basis for 90 days (DEP-17.2: DEP-BR-108, DEP-BR-086; DEP-UF-11; screen Projection of
  DEP-3.2).

  > **Assumption Q8.** An auditor may request any projection, including one of a whole legal entity calculated in the background; its result is shown to the auditor alone and deleted when the auditor leaves it, never kept for 90 days or shown to others, so that the auditor starts nothing that is stored (DEP-BR-004, DEP-3.3).

- Exports of every inquiry, run report and projection, one row per asset or per asset and
  period, and as a document for printing (DEP-BR-110; the export part of DEP-UF-12).
- Retention of profiles, history, run reports, batches and audit trail for ten years, projection
  results for 90 days, and the controlled, logged deletion past retention, at the volume of 1.5
  million closed profiles (DEP-BR-119, DEP-BR-115).
- Response times of the inquiries and of a ten-year projection of the largest legal entity
  (DEP-BR-117); the audit trail of stored projections and exports (DEP-BR-118); roles and
  access (DEP-BR-001, DEP-BR-002, DEP-BR-004).

## Acceptance examples

DEP-EX-15 (projection by fiscal year).

## Out of this epic

- The profile detail and schedule view of a single profile, already in DEP-E02, and the run and
  posting inquiry, already in DEP-E03.
- The simulation of a change in estimate: DEP-E04.
