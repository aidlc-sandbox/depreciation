---
id: DEP-AD-004
status: accepted
covers: [DEP-8.3, DEP-19.3, DEP-BR-026, DEP-BR-033, DEP-BR-036, DEP-BR-037, DEP-BR-038, DEP-BR-039, DEP-BR-040, DEP-BR-041, DEP-BR-045, DEP-BR-050, DEP-BR-055, DEP-BR-063, DEP-BR-066, DEP-BR-123]
targets: [depreciation-service]
reuses: [fiscal-calendar, event-envelope]
standards: [INT-002, INT-008, INT-010, INT-014, INT-016, INT-017, INT-018, SEC-002, SEC-004, TEC-009, TEC-010]
deviates-from: []
---

# DEP-AD-004 Fiscal periods read from the Fiscal Calendar

## Context

Every calculation of Depreciation needs to know:

- which fiscal period contains a date: the in-service, effective, out-of-use, return-to-use and
  disposal dates (DEP-BR-037);
- the dates of each period, and its last day as the posting date (DEP-BR-063);
- whether a period is open, in closing or closed (DEP-BR-038).

The run must refuse a closed period, and stop a run whose period closes before posting
(DEP-BR-039, DEP-BR-045, DEP-BR-050, DEP-BR-055). Period 13 carries no depreciation and no
date maps to it (DEP-BR-040). The valid-from date of new category parameters may not precede
the earliest open period (DEP-BR-033). The epic DEP-E01 takes the periods and their status from
General Accounting, with no screen to maintain them in Depreciation (its assumption Q1).

The `fiscal-calendar` entry serves:

- the fiscal year with its periods (CAP-1);
- the period of a date, which never returns period 13 (CAP-2);
- the functional currency of a legal entity (CAP-5);
- the status changes, `OPEN`, `CLOSING` and `CLOSED`, on `calendar.period-events.v1` (CAP-4).

These statuses are the three of DEP-BR-038.

## Decision

`depreciation-service` keeps a **read model** of the fiscal calendar in its own schema
(TEC-009). The Fiscal Calendar stays the source of truth.

1. The read model holds, per legal entity, each fiscal year with its periods 1 to 13, their
   dates and status, and the functional currency of the legal entity. It is loaded with
   CAP-1 and CAP-5 for each legal entity at start-up and whenever a fiscal year is missing.
   It is refreshed once a day for the current and next fiscal year.
2. The service subscribes to `calendar.period-events.v1` and applies each
   `FiscalPeriodStatusChanged` to the read model. It reads with the `event-envelope` library,
   is idempotent on `eventId` (INT-010, INT-014), and sends a failure to the dead-letter topic
   after three attempts (INT-018). This is the command "Record period status" of DEP-18.2.
   A period that closes while a run of that period is calculated, submitted or released
   stops the run before posting, as DEP-BR-039 and DEP-BR-055 say.
3. The period of a date (DEP-BR-037) is answered from the read model, so a run over 95,000
   profiles makes no remote call per date. When the read model has no period for a date, the
   service asks CAP-2 once. If the calendar has no period either, the notice is held
   (DEP-AD-003) and retried at each daily refresh.
4. A run is refused, and a released run is not posted, when the read model shows its period as
   `CLOSED`. Just before the batches of a run are sent, the service confirms the status with
   CAP-1, so a missed event cannot let a run post into a closed period. Ledger Postings refuses
   closed periods too (`ledger-postings` CAP-4).
5. Calls to the calendar are queries (INT-002). They use the REST Client with timeout, retry
   and circuit breaker (INT-008), and a read-only client-credentials token (SEC-002, SEC-004).
6. The functional currency from CAP-5 is the one a profile's currency is compared with
   (DEP-BR-066).

> **Assumption Q4.** A period that the Fiscal Calendar reopens from `CLOSED` to `OPEN` (CAP-3, close-override permission) is treated as open again from that event: a run may then be prepared for it, and the catch-up already planned for later runs stays as calculated. The specification knows only open, in closing and closed (DEP-BR-038) and says nothing of reopening.

## Considered options

- **Ask the Fiscal Calendar for every date and status, with no read model.** A run of the
  largest legal entity resolves several dates for each of 95,000 profiles. Calling CAP-2 for
  each date puts the run window (DEP-BR-116) at the mercy of another service's latency. It
  also makes a run fail when the calendar is briefly down, although the periods rarely change.
  Rejected.
- **Follow the period status by events only, with no confirmation before posting.** A lost or
  late event could let a released run be sent into a closed period. That is the very failure
  of the legacy system (DEP-8.2). Ledger Postings would reject the batches, but the run would
  end `REJECTED` instead of being stopped. Rejected in favour of a confirmation query.

## Consequences

- The Contract of `depreciation-service` declares the consumed `FiscalPeriodStatusChanged` and
  offers `listFiscalPeriods`, so every role sees the periods and their status (DEP-E01).
- The read model is a cache: Depreciation never changes a period, and offers no operation to
  do so.
- Tests replace the Fiscal Calendar with WireMock stubs and in-memory events built from its
  published integration specification (INT-017).
