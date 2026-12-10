---
id: DEP-AD-003
status: accepted
covers: [DEP-19.1, DEP-BR-005, DEP-BR-006, DEP-BR-032, DEP-BR-037, DEP-BR-056, DEP-BR-057, DEP-BR-075, DEP-BR-081, DEP-BR-083, DEP-BR-084, DEP-BR-087, DEP-BR-089, DEP-BR-096, DEP-BR-113, DEP-BR-114, DEP-BR-118, DEP-BR-122]
targets: [depreciation-service]
reuses: [asset-register, event-envelope]
standards: [INT-002, INT-007, INT-008, INT-009, INT-010, INT-013, INT-014, INT-016, INT-017, INT-018, SEC-002, SEC-004, SEC-007, TEC-010, OBS-010]
deviates-from: []
---

# DEP-AD-003 Asset Register notices consumed from the asset event stream

## Context

Depreciation follows the asset through notices of the Asset Register: capitalised, cost
adjusted, taken out of use, returned to use, disposed and transferred (DEP-19.1). The
specification requires:

- each notice processed once, and a notice received twice without effect (DEP-BR-114);
- a notice for an asset without a profile held until the profile exists (DEP-BR-114);
- a notice whose date has no fiscal period held until the period exists (DEP-BR-037);
- notices received while the service is unavailable processed when it is back, in the order
  received (DEP-BR-122);
- no change to the asset master data (DEP-BR-113);
- an audit record for every notice processed (DEP-BR-118).

The Asset Register publishes every change on `assets.asset-events.v1`, keyed by `assetId`, in
commit order (`asset-register` CAP-8). It asks consumers to use that stream rather than page
through its REST interface. The integration Standard sets how such events are consumed:
envelope, idempotency on `eventId`, dead-letter topic (INT-010, INT-014, INT-018).

## Decision

`depreciation-service` subscribes to `assets.asset-events.v1` with its own consumer group,
through SmallRye Reactive Messaging (TEC-010). It reads each message with the `event-envelope`
library (INT-010), and acts on the six types below. Each one becomes a command of DEP-18.2:

| Event (`asset-register`) | Command of DEP-18.2 | Rules |
| --- | --- | --- |
| `AssetCapitalised` (CAP-1) | Create profile | DEP-BR-005, DEP-BR-006, DEP-BR-007, DEP-BR-008, DEP-BR-083, DEP-BR-097 |
| `AssetCostAdjusted` (CAP-2) | Apply cost adjustment | DEP-BR-075, DEP-BR-076, DEP-BR-077, DEP-BR-078, DEP-BR-079, DEP-BR-080 |
| `AssetTakenOutOfUse` (CAP-3) | Suspend depreciation | DEP-BR-084, DEP-BR-088 |
| `AssetReturnedToUse` (CAP-3) | Resume depreciation | DEP-BR-087 |
| `AssetDisposed` (CAP-4) | Record disposal | DEP-BR-089, DEP-BR-090, DEP-BR-091, DEP-BR-092, DEP-BR-093, DEP-BR-094, DEP-BR-095, DEP-BR-096 |
| `AssetTransferred` (CAP-5) | Record transfer | DEP-BR-081, DEP-BR-082 |

Other event types on the topic are acknowledged without effect.

1. **Once only.** The `eventId` of every message processed is stored in the same transaction
   as its effect (INT-014). It is kept as long as the audit trail of the profile, not only 30
   days, so that a notice received twice is recognised whenever it comes (DEP-BR-114).
   A second `AssetCapitalised` for an asset that has a profile is a different event with the
   same asset. It creates no profile, and it is recorded as an exception (DEP-BR-005).
2. **Held notices.** A notice that cannot take effect yet is stored as a held notice, with its
   reason, in the service's database. The reasons are:
   - the asset has no profile (DEP-BR-114);
   - its date falls in no fiscal period (DEP-BR-037);
   - it is a disposal of a `PENDING` profile (DEP-BR-096);
   - it arrives during a released run (DEP-BR-057).

   The message itself is acknowledged. Held notices are listed to the accountant
   (`depreciation-service#listNoticeExceptions`). They are applied in order of receipt as
   soon as the cause disappears: the profile is created or resolved, the period exists, or the
   run is posted. A held notice is a business state, not a technical failure, so it never goes
   to the dead-letter topic.
3. **Outdated runs.** A notice that takes effect in or before the period of a calculated or
   submitted run marks that run outdated (DEP-BR-056).
4. **Failures.** Input is validated at the adapter (SEC-007). A message that still fails
   after three attempts goes to `assets.asset-events-dlt.v1` with the error in a header
   (INT-018), and an alert fires (OBS-010). The `correlationId` of the event is carried into
   every log line, audit record and event the notice causes (INT-007).
5. **Order.** The Asset Register keys the stream by `assetId`, so all the notices of one asset
   arrive in commit order. After an outage, the consumer group resumes from its last committed
   offset.

   > **Assumption Q1.** "In the order received" of DEP-BR-122 is met per asset, which is the order the rules depend on (DEP-BR-104), not across assets: the stream guarantees order per `assetId` only, and no rule compares notices of two assets.

6. **Queries.** The service reads the Asset Register's REST interface for queries only
   (INT-002). It calls it with the MicroProfile REST Client: a 2-second timeout, three retries
   and a circuit breaker (INT-008). It uses a client-credentials token of its own technical
   account, which has read access only (SEC-002, SEC-004). The queries are:
   - list the categories (CAP-7), when a category parameters version is proposed
     (DEP-BR-032);
   - get one asset (CAP-6), when the accountant resolves a `PENDING` or `HELD` profile, to
     show the register's current data next to the profile's copy.

   > **Assumption Q2.** The "completeness of profiles" check mentioned in DEP-19.1, which no rule or user function requires, is not built as a sweep of the register: the service never pages through all assets of a legal entity (the register's "Not as a bulk extract source"), and completeness follows from consuming every `AssetCapitalised` exactly once. The search by legal entity, category and status (CAP-6) is not used in this Run.

7. **No writes.** Depreciation sends nothing to the Asset Register (DEP-BR-113). An
   inconsistency holds the profile, and the accountant asks the register's owners to correct
   it.

## Considered options

- **Poll the register's search operation for changes.** Polling misses the order of changes and
  loads the register with bulk reads, which it excludes. A periodic snapshot would also make
  "processed once" depend on comparing copies. Rejected.
- **Send held notices to the dead-letter topic and replay them.** A dead-letter topic is for
  technical failures watched by operations (INT-018, OBS-010). A notice for an asset whose
  profile is still pending is normal business that the accountant must see and that resolves
  itself. Rejected.
- **Keep processed `eventId`s for 30 days only (the INT-014 minimum).** A redelivery after 30
  days, for example after a consumer offset is reset, would then apply a cost adjustment
  twice. Rejected.

## Consequences

- The Contract of `depreciation-service` declares the six consumed event types on
  `assets.asset-events.v1`. Their payload fields follow the `asset-register` capabilities;
  Code verifies them against the register's published integration specification (INT-016).
- The tests use an in-memory connector with payloads from that specification, and WireMock
  stubs for CAP-6 and CAP-7 (INT-017).
- The volumes of DEP-BR-115 come to about 25,000 notices a month, with up to 20,000
  capitalisations in December. That is well within one consumer. Consumer lag is alerted on
  (OBS-010).
