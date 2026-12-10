---
id: DEP-AD-008
status: accepted
covers: [DEP-9, DEP-20, DEP-BR-042, DEP-BR-044, DEP-BR-045, DEP-BR-046, DEP-BR-047, DEP-BR-048, DEP-BR-049, DEP-BR-052, DEP-BR-053, DEP-BR-056, DEP-BR-057, DEP-BR-115, DEP-BR-116, DEP-BR-117, DEP-BR-120, DEP-BR-122]
targets: [depreciation-service, depreciation-app]
reuses: []
standards: [INT-002, TEC-007, TEC-009, COD-006, COD-007, OBS-002, OBS-009, OBS-010, OBS-011, DEL-011, FDS-013, FAC-009]
deviates-from: []
---

# DEP-AD-008 Runs calculated as restartable background jobs

## Context

A run calculates the depreciation of every active profile of one legal entity for one period:
95,000 profiles for the largest one (DEP-BR-115). It produces a report and, once released,
posting batches. The specification requires:

- all twelve legal entities calculated within two hours, a recalculation within 30 minutes,
  and posting within 15 minutes (DEP-BR-116);
- a failed calculation restartable without loss or duplicates, giving the same result as an
  uninterrupted one (DEP-BR-120);
- each asset and period posted at most once (DEP-BR-053);
- events received during a calculation recorded without changing it (DEP-BR-056);
- 99.9 % availability during the first five working days of a month (DEP-BR-122).

An HTTP request cannot hold a calculation of that size.

## Decision

1. **Asynchronous commands.** Prepare, recalculate and restart (DEP-UF-08) are accepted by
   `depreciation-service` with `202 Accepted`. The run comes back in state `CALCULATING`, and
   the calculation continues in the background. The application follows the run's state and
   announces the result when it arrives, without blocking the screen (FDS-013, FAC-009).
2. **Partitioned, checkpointed calculation.** A run version is calculated in chunks of
   profiles. Each chunk's run lines are committed with a checkpoint in the service's database
   (TEC-007). The chunks can be spread over the service's replicas. A restart after a failure
   (`FAILED`, DEP-BR-044) resumes from the last checkpoint of the same version. The run lines
   are keyed by run, version and asset, so a chunk processed twice overwrites itself and never
   adds (DEP-BR-120).
3. **Snapshot of the inputs.** Each version records, at the start of its calculation, the
   last processed notice, change in estimate and mapping version. Notices recorded after that
   are applied only after the run, and make the run outdated when they take effect in or
   before its period (DEP-BR-056). A released run locks its profiles until the run is posted or
   rejected (DEP-BR-057).
4. **Once only.** A profile's period depreciation entry is created only when the run that
   carries it is posted. A unique constraint on asset and fiscal period, net of reversals,
   makes a second posting of the same asset and period impossible (DEP-BR-053).
5. **Exact amounts.** Amounts are `BigDecimal` at two decimals, rounded half-up where the
   specification produces a rounded amount (COD-006). Intermediate results keep at least ten
   decimals, so the comparison of DEP-BR-020 is made on unrounded amounts (COD-007).
6. **Observability.** Each run publishes the metrics of OBS-009, tagged with the legal entity,
   and runs in spans named `depreciation-service.<step>` carrying the legal entity code
   (OBS-002). A failed run raises an alert (OBS-010).
7. **Capacity.** The service runs with at least two replicas (DEL-011). Readiness depends on
   the database and Kafka (OBS-011). The autoscaler's maximum is sized so that twelve
   concurrent calculations meet the two-hour window.

## Considered options

- **A synchronous prepare that answers when the calculation is done.** It would exceed every
  REST timeout for a large legal entity and lose the calculation on a dropped connection.
  Rejected.
- **A separate batch worker Target.** It would isolate the load, but share the schema with the
  service (forbidden by TEC-009) or need its own copy of every profile. The replicas of one
  service with chunked jobs give the same parallelism. Rejected (see also DEP-AD-001).
- **Recalculate by restoring the previous state**, as the legacy run did from a backup. Versions
  that replace each other entirely make a restore unnecessary (DEP-BR-052). Rejected.

## Consequences

- The run operations of the Contract answer `202` for prepare, recalculate and restart. The
  other run commands answer `200` with the run.
- Run lines are stored per asset and version: about 200,000 rows per version for the largest
  legal entity, kept for the retention of DEP-AD-011. The posting batches and their line to
  asset links are stored with them, for the run and posting inquiry (DEP-BR-106).
- Load tests of the epic DEP-E03 check the run window with the volumes of DEP-BR-115, grown by
  ten per cent a year for five years.
