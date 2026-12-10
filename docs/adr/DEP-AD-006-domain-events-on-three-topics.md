---
id: DEP-AD-006
status: accepted
covers: [DEP-18.3, DEP-19.5, DEP-BR-111, DEP-BR-112]
targets: [depreciation-service]
reuses: [event-envelope]
standards: [INT-001, INT-005, INT-007, INT-009, INT-010, INT-011, INT-012, INT-013, INT-014, INT-015, SEC-009, TEC-010]
deviates-from: []
---

# DEP-AD-006 Domain events on three Depreciation topics, through an outbox

## Context

Depreciation publishes the thirteen domain events of DEP-18.3 for any context that needs them,
such as management reporting and budgeting (DEP-19.5). Each event is published:

- once for each change it describes;
- only after the change is recorded, never for a change that was not recorded;
- for one profile or one run, in the order the changes happened (DEP-BR-111).

Events state facts and never request an action (DEP-BR-112).

The integration Standard asks for:

- the envelope of the `event-envelope` library (INT-010);
- past-tense type names (INT-011);
- topics named `<domain>.<name>.v<major>` (INT-012);
- the aggregate identifier as message key (INT-013);
- additive changes only within a major version (INT-015).

## Decision

`depreciation-service` publishes its events on three topics it owns, one per kind of aggregate
key, so that every event of one profile or one run lands on one partition, in order:

| Topic | Key (INT-013) | Events |
| --- | --- | --- |
| `depreciation.profile-events.v1` | asset identifier | `DepreciationProfileCreated`, `DepreciationProfileStateChanged`, `DepreciationEstimateChanged`, `DepreciationSuspended`, `DepreciationResumed`, `AssetFullyDepreciated`, `DisposalDepreciationCompleted` |
| `depreciation.run-events.v1` | run identifier | `DepreciationRunCalculated`, `DepreciationRunReleased`, `DepreciationRunPosted`, `DepreciationRunRejected` |
| `depreciation.category-events.v1` | legal entity and category code, as `LE01.MACH` | `CategoryParametersApproved`, `AccountMappingApproved` |

- Event type names are those of DEP-18.3. They are already facts in the past tense (INT-011).
- Each event is written to an **outbox table** in the same transaction as the change it
  reports. A relay publishes the outbox in order with SmallRye Reactive Messaging (TEC-010)
  and the `event-envelope` library (INT-010). An event therefore exists only for a recorded
  change, and a relay that crashes republishes with the same `eventId`. Consumers are
  idempotent on it (INT-014). The same outbox carries the `PostingBatchRequested` commands of
  DEP-AD-005.
- Every envelope carries the `correlationId` of the operation or notice that caused the change
  (INT-007), and `source` is `depreciation-service`.
- Payload fields are those DEP-18.3 lists, in camelCase. Amounts are decimals with their
  currency (INT-005). Users appear as their identifier only, never by name (SEC-009).
- The topics, keys and payloads are declared in `docs/contracts/depreciation-service/asyncapi.yaml`
  (INT-001), at payload version 1.

## Considered options

- **One topic for every Depreciation event.** It is simpler to declare. But the key would
  sometimes be an asset, sometimes a run and sometimes a category, and consumers interested
  only in runs would read every profile event. Volume matters here: 400,000 profiles, and up
  to 95,000 `AssetFullyDepreciated` and state changes in one posting. Rejected.
- **One topic per event type.** Thirteen topics, and "in the order the changes happened"
  would no longer hold across event types of one profile, for example a state change followed
  by a suspension. Rejected.
- **Publish directly after the commit, without an outbox.** A crash between the commit and the
  publication would lose an event that DEP-BR-111 requires. Publishing before the commit would
  announce changes that may roll back. Rejected.

## Consequences

- Consumers outside the Run subscribe to the topic of the aggregate they follow. A new event
  type or optional field stays in version 1 (INT-015).
- Posting a run of the largest legal entity can produce tens of thousands of profile events.
  The relay publishes them after the posting transaction, and the posting itself never waits
  for Kafka.
- `DepreciationProfileStateChanged` is not published for changes to `SUSPENDED`, to `CLOSED`, or
  from `SUSPENDED`. These have their own events, as DEP-18.3 says.
