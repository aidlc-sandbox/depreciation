---
id: DEP-AD-002
status: accepted
covers: [DEP-1.3, DEP-8.1, DEP-17.2, DEP-19.1, DEP-19.2, DEP-19.3, DEP-BR-032, DEP-BR-037, DEP-BR-038, DEP-BR-054, DEP-BR-059, DEP-BR-066, DEP-BR-110, DEP-BR-119]
targets: [depreciation-service]
reuses: [asset-register, fiscal-calendar, ledger-postings]
standards: [INT-016, TEC-009]
deviates-from: []
consultation:
  - entry: asset-register
    outcome: reused
    cites: [CAP-1, CAP-2, CAP-3, CAP-4, CAP-5, CAP-6, CAP-7, CAP-8]
  - entry: customer-notifications
    outcome: rejected
    cites: ["When not to use: Not for internal staff or system alerts. Notifications to employees, approval reminders and operational alerts go through the workplace messaging and alerting tools."]
  - entry: document-archive
    outcome: rejected
    cites: ["When not to use: Not for structured business data. Store records in your own database. Do not archive JSON exports of your tables as a substitute for a data retention design."]
  - entry: fiscal-calendar
    outcome: reused
    cites: [CAP-1, CAP-2, CAP-4, CAP-5]
  - entry: lease-amortisation
    outcome: rejected
    cites: ["When not to use: Not for owned fixed assets. Lease Amortisation calculates schedules for right-of-use assets and lease liabilities under lease contracts only. It supports no asset categories, no declining-balance method, no first-year convention, no suspension of a schedule and no partial disposal."]
  - entry: ledger-postings
    outcome: reused
    cites: [CAP-1, CAP-2, CAP-3, CAP-4, CAP-5, CAP-6, CAP-7, CAP-8]
---

# DEP-AD-002 Catalog consultation: reuse the Asset Register, the Fiscal Calendar and Ledger Postings

## Context

The specification places Depreciation downstream of three neighbours (DEP-19):

- the Asset Register, which owns the asset master and the list of categories (DEP-19.1);
- General Accounting, which opens and closes the fiscal periods (DEP-19.3, DEP-8.1);
- Ledger Postings, which books the batches in the general ledger (DEP-19.2).

It keeps out of scope what those neighbours own (DEP-1.3). The Catalog holds six entries. Each
one was weighed against the epics DEP-E01 to DEP-E07 below. A microservice may consume
another one only through its published interfaces (INT-016), and never through its database
(TEC-009).

## Decision

`depreciation-service` reuses three Catalog entries and rebuilds none of what they offer.

- **asset-register, reused.** It is the source of every notice that drives a profile:
  - capitalisation (CAP-1);
  - cost adjustment (CAP-2);
  - taking out of use and return to use (CAP-3);
  - full and partial disposal (CAP-4);
  - transfer within the legal entity (CAP-5).

  The service receives these notices from the asset event stream (CAP-8). It looks up single
  assets (CAP-6) and reads the list of categories to validate category parameters
  (CAP-7, DEP-BR-032). How it integrates: DEP-AD-003.
- **fiscal-calendar, reused.** It is the source of the fiscal years and periods of every legal
  entity:
  - the fiscal year with its periods (CAP-1);
  - the period that contains a date (CAP-2, DEP-BR-037);
  - the period status, followed through its events (CAP-4, DEP-BR-038);
  - the functional currency of a legal entity (CAP-5, DEP-BR-066).

  Depreciation keeps no period table of its own to maintain, unlike the legacy `FA-PERIODS`.
  How it integrates: DEP-AD-004.
- **ledger-postings, reused.** It books every posting batch of a run:
  - it accepts a batch as a command (CAP-1) and books it whole or not at all (CAP-2);
  - it books a batch only once by its identifier (CAP-3, DEP-BR-064);
  - it refuses closed periods (CAP-4);
  - it publishes the outcome (CAP-5) and answers status queries (CAP-6);
  - it validates accounts ahead of time (CAP-7, DEP-BR-059);
  - it traces each line back to its source (CAP-8).

  How it integrates: DEP-AD-005.
- **lease-amortisation, rejected.** Its straight-line schedules with last-period absorption
  look like DEP-5.5. But its own capabilities exclude owned fixed assets, asset categories,
  declining balance, the first-year convention, suspension and partial disposal: everything
  DEP-5, DEP-6, DEP-14 and DEP-15 require. Leased assets are also out of scope of the
  specification (DEP-1.3).
- **document-archive, rejected.** Run reports, posting batches and the audit trail must be kept
  for ten years (DEP-BR-119) and exported (DEP-BR-110). They are structured records that
  inquiries query, so they stay in the service's own database (DEP-AD-011). The archive's own
  "When not to use" excludes them.
- **customer-notifications, rejected.** The only notification in the specification tells a
  staff user that a background projection is ready (DEP-17.2). Customer Notifications serves
  the bank's customers only. The application shows the projection's state instead (DEP-AD-009).

## Considered options

- **Keep a local copy of the fiscal periods maintained by the fixed asset team**, as the legacy
  screen `FA40` did. That copy was sometimes out of step with General Accounting, and a run was
  posted into a period already closed (DEP-8.2). The epic DEP-E01 already takes the periods
  from General Accounting. Rejected.
- **Reuse Lease Amortisation as a calculation engine for straight-line profiles only.** The
  half-year convention, segments and catch-up would still have to be built here. Depreciation
  would then depend on a service whose own documentation says not to use it for owned assets.
  Rejected.
- **Archive the printable run report of every posted run in the Document Archive.** This adds
  a second copy of data the service already keeps for the same period, and the archive
  excludes it. The option stays open if Internal Control later asks for tamper-evident copies.
  Not chosen.

## Consequences

- Three Catalog entries are reused, three are rejected and none is not relevant.
- `depreciation-service` depends on the published interfaces of the three reused entries only
  (INT-016). Its tests replace them with mocks built from those interfaces (DEP-AD-003,
  DEP-AD-004, DEP-AD-005).
- Each reused entry must register `depreciation-service` as a consumer:
  - the Asset Register and the Fiscal Calendar must grant its technical account read access;
  - Ledger Postings must register it as the source system `fixed-assets` for the legal entities
    `LE01` to `LE12` (DEP-BR-064).

  These registrations come before the first run of the epic DEP-E03.
