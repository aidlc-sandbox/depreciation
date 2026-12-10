---
id: DEP-AD-009
status: accepted
covers: [DEP-17, DEP-17.2, DEP-18.1.6, DEP-BR-004, DEP-BR-086, DEP-BR-105, DEP-BR-107, DEP-BR-108, DEP-BR-109, DEP-BR-110, DEP-BR-117, DEP-BR-119, DEP-UF-11, DEP-UF-12, DEP-EX-15]
targets: [depreciation-service, depreciation-app]
reuses: []
standards: [SEC-004, SEC-006, SEC-013, INT-003, OBS-009, FCO-015, FDS-013, FAC-009]
deviates-from: []
---

# DEP-AD-009 Projections, simulations and exports

## Context

A projection estimates the future depreciation of a legal entity over one to ten fiscal
years, by period or by year (DEP-BR-108). A projection of the whole legal entity is calculated
in the background, the user is informed when it is ready, and the result is kept with its
basis for 90 days (DEP-17.2). The largest legal entity by period over ten years must complete
within 15 minutes (DEP-BR-117).

A simulation compares a change in estimate with no change, by fiscal year. It is stored only
as an attachment of its proposal (DEP-BR-109).

The auditor views every projection. The auditor may request one whose result is shown and not
stored, and starts nothing that is stored (DEP-3.3, DEP-BR-004). The epic DEP-E07 lets the
auditor request a background projection, shown to the auditor alone and deleted when the
auditor leaves it (its assumption Q8). Every inquiry, run report and projection must be
exportable as a data file, one row per asset or per asset and period, and as a printable
document, with only authorised legal entities (DEP-BR-110).

## Decision

1. **Projections.** `requestProjection` records a projection result (DEP-18.1.6) in state
   `REQUESTED` and answers `202`. The background job uses the same calculation code as the
   runs (DEP-AD-001) and the profiles as after the last posted run, with the approved
   changes in estimate that take effect later. Suspended profiles are shown with no projected
   amount; pending and held profiles are listed apart (DEP-BR-086, DEP-BR-108). A ready
   result is kept 90 days, then set `EXPIRED` and its amounts deleted.
2. **The auditor's projections.** A projection requested by a user holding only the auditor
   role is flagged `stored: false`:
   - only its requester can see it;
   - it is never listed to others;
   - it is deleted when the requester closes it (`discardProjection`), or at the latest
     24 hours after it is ready;
   - no audit record or event treats it as business data.

   > **Assumption Q7.** Requesting a projection that is not stored is a query, not a change of state, under SEC-004 ("read-only roles shall not reach any operation that changes state"): it changes no profile, parameter or run, and its transient result exists only so the background calculation of a whole legal entity can be fetched. Security may instead read it as a change of state, which would limit the auditor to projections small enough to answer in the request itself.

3. **Simulations.** `simulateChangeInEstimate` calculates and answers in the request, without
   storing anything. A proposal of a change in estimate stores the simulation calculated at
   proposal time as its attachment (DEP-BR-109). For a selection of up to 20,000 profiles,
   the simulation is by fiscal year and per profile.
4. **Ready notice.** The application lists the user's projections with their state and
   announces a projection that becomes `READY` through a polite live region (FAC-009). The
   page does not block while it waits (FDS-013).

   > **Assumption Q8.** "The user is informed when the result is ready" (DEP-17.2) is met inside the application, on the Projection screen and by a live announcement when the user is there; no e-mail or workplace message is sent, since Customer Notifications serves customers only and the workplace tools are not in the Catalog.

5. **Exports.** Every inquiry the specification makes exportable is a `GET` operation that
   also answers `text/csv`, one row per asset or per asset and period, and
   `application/pdf`, a printable document. The caller chooses with the `Accept` header. These
   operations are profiles, schedule, run report and run lines, projection results, balances,
   reconciliation and audit trail. An export is the same query, with the same legal entity
   check (SEC-006). It is streamed and not stored, and it writes an audit record naming the
   user, the query and its filters (SEC-013).

   > **Assumption Q9.** The printable document is a PDF produced by `depreciation-service` from the same rows as the data file, so that totals in print are the service's (FCO-015); the alternative, the browser printing the page, would not hold the rows of a whole legal entity, which a screen pages.

## Considered options

- **Calculate every projection in the request.** A ten-year projection by period of the
  largest legal entity has more than ten million rows and up to 15 minutes. Rejected for whole
  legal entities. A projection restricted to a few assets is still answered quickly, through
  the same background path.
- **Export by creating a stored export file to download later.** It would add a stored object
  per export, which the auditor (who may export, DEP-UF-12) could not create under
  DEP-BR-004. It would also add a retention rule the specification does not have. Rejected in
  favour of streamed responses.
- **A separate export operation per inquiry.** It doubles the operations of the Contract for
  the same query and filters. Rejected in favour of content negotiation on the inquiry itself.

## Consequences

- The Contract declares `text/csv` and `application/pdf` responses on the exportable `GET`
  operations, and the projection operations `requestProjection`, `listProjections`,
  `getProjection`, `listProjectionResults` and `discardProjection`.
- Background projections run in the same job mechanism as runs (DEP-AD-008), at a lower
  priority. During the first five working days of a month, run calculations go first.
