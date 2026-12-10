---
id: DEP-AD-010
status: accepted
covers: [DEP-3.3, DEP-18.2, DEP-BR-123]
targets: [depreciation-service, depreciation-app]
reuses: [error-model]
standards: [INT-001, INT-003, INT-004, INT-005, INT-006, INT-007, SEC-001, SEC-003, SEC-007, SEC-014, FCO-010, FCO-015, FDS-008]
deviates-from: []
---

# DEP-AD-010 Conventions of the depreciation-service REST Contract

## Context

The REST Contract of `depreciation-service` serves every user function of DEP-3.3 and the
user commands of DEP-18.2. `depreciation-app` builds against it before the service exists
(FCO-010). The integration Standard fixes:

- plural kebab-case resources, with actions as `POST` sub-resources (INT-003);
- a `/v1` prefix (INT-004);
- JSON with ISO dates and decimal amounts next to a `currency` (INT-005);
- problem details for errors (INT-006).

It leaves open how fiscal periods, rates and pages are written, and which errors each command
returns. The specification writes fiscal periods as `YYYY-Pnn` and holds every amount with two
decimals in the functional currency of the legal entity.

## Decision

- **Paths.** Every path starts with `/v1` (INT-004). Collections are plural nouns in
  kebab-case named after the business objects of DEP-18.1:
  - `/v1/profiles`, `/v1/category-parameter-versions`, `/v1/account-mapping-versions`;
  - `/v1/changes-in-estimate`, `/v1/runs`, `/v1/projections`;
  - `/v1/fiscal-periods`, `/v1/balances`, `/v1/reconciliations`, `/v1/audit-records`.

  The commands of DEP-18.2 that act on an existing object are `POST` sub-resources named by
  the action, such as `/v1/runs/{runId}/release` (INT-003). `operationId`s are named for what
  the user does (`releaseRun`) and are stable once approved.
- **Fields.** Fields are camelCase English renderings of the specification's terms:
  `acquisitionCost`, `residualValue`, `residualValueSetIndividually`,
  `remainingDepreciableAmount`, `plannedEndPeriod`, `switchedToStraightLine`. Enumerations are
  UPPER_SNAKE_CASE (INT-005) and keep the specification's values, such as `PENDING`,
  `FULLY_DEPRECIATED`, `SL`, `DB` and `NONE`.
- **Periods.** A fiscal period is written as in the specification, `2026-P05`. A date is an
  ISO 8601 date, and an instant is ISO 8601 UTC with `Z` (INT-005, DEP-BR-123).
- **Amounts.** Every amount is a decimal string with exactly two decimals, in an object that
  carries the ISO 4217 `currency` of the legal entity (INT-005). Rates and percentages are
  decimal strings with up to two decimals. The marked line of the `Amount` schema in the
  Contract says why strings.
- **Pages.** Lists take `page` (from 0) and `size` (at most 500, default 50). They answer
  `items` with `page`, `size` and `totalItems`. Every list takes a mandatory `legalEntityId`,
  except a sub-resource of one record.
- **Errors.** Errors are `application/problem+json` produced by `error-model` (INT-006):
  - `400` for invalid input, listing the failing fields (SEC-007);
  - `401` for a missing or invalid token (SEC-001);
  - `403` for a role or legal entity not held;
  - `404` for a record that does not exist or that the caller may not see (SEC-014);
  - `409` for a business rule that refuses the command in the object's current state, such
    as a closed period, a run not posted or the four-eyes principle.

  The `type` of each `409` names the rule kind (for example
  `/problems/depreciation/period-closed`), and the operation's description lists the rules.
- **Roles.** Each operation declares its roles in `x-roles-allowed`, as DEP-AD-007 maps them
  from DEP-3.3 (SEC-003).
- **Correlation.** Each operation accepts `X-Correlation-Id` (INT-007).

## Considered options

- **Amounts as JSON numbers.** This is the most direct reading of INT-005. But a browser
  parses JSON numbers as binary floating point and drops trailing zeros. The Contract would
  then not show that an amount always has two decimals, and that is what the specification
  verifies to the cent. Not chosen; Q10 asks the Architect.
- **Fiscal year and period as two integers.** Unambiguous, but every rule, example and line
  text of the specification writes `2026-P05`, and the line texts of DEP-BR-064 carry it as
  is. Rejected; a run, which belongs to one period, also carries `fiscalYear` and `period`
  separately for filtering.
- **Page tokens instead of page numbers.** Page numbers match the paged tables of the design
  system (FDS-008), and the lists are stable during a session. Not chosen.

## Consequences

- `depreciation-app` generates its typed client from the OpenAPI document (FCO-010). It shows
  amounts with the currency pipe and never recalculates them (FCO-015).
- The OpenAPI document is copied into the service's `src/main/contracts/` by the first story
  of the epic DEP-E01 and exposed at `/q/openapi` (INT-001).
