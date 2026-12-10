---
id: DEP-AD-001
status: accepted
covers: [DEP-1.2, DEP-3.2, DEP-18.1, DEP-18.2, DEP-BR-012, DEP-BR-053, DEP-BR-056, DEP-BR-057, DEP-BR-116, DEP-UF-01, DEP-UF-02, DEP-UF-03, DEP-UF-04, DEP-UF-05, DEP-UF-06, DEP-UF-07, DEP-UF-08, DEP-UF-09, DEP-UF-10, DEP-UF-11, DEP-UF-12]
targets: [depreciation-service, depreciation-app]
reuses: [service-template, app-template, design-system]
standards: [TEC-003, TEC-006, TEC-007, TEC-009, INT-002, INT-016, COD-002, FCO-002, FCO-003, FCO-010, FCO-015, FDS-001]
deviates-from: []
---

# DEP-AD-001 One depreciation service and one application

## Context

The Plan delivers the whole Depreciation bounded context in seven epics, DEP-E01 to DEP-E07.
The specification names six things Depreciation owns (DEP-18.1): the depreciation profile, the
category parameters, the category account mapping, the change in estimate, the depreciation run
and the projection result. It also names nine screens for three roles (DEP-3.2, DEP-3.3).

These objects depend closely on each other:

- a profile copies its parameters from the category parameters at creation (DEP-BR-007);
- a run reads every active profile, the account mapping and the approved changes in estimate,
  then changes the profiles when it is posted (DEP-BR-046, DEP-BR-054);
- an event received during a run makes the run outdated (DEP-BR-056), and a released run locks
  its profiles (DEP-BR-057);
- an asset and period are depreciated at most once, whatever happens to the run (DEP-BR-053);
- a projection and a simulation must give the same figures, to the cent, as the runs would
  (DEP-EX-15, DEP-BR-109).

Two Standards rules shape the split. Each microservice owns exactly one schema, and no other
service reads it (TEC-009). Between services, synchronous calls are for queries only, and
commands travel over Kafka (INT-002). The asset master, the fiscal calendar and the general
ledger are already run by Catalog entries (DEP-AD-002).

## Decision

The Run creates two Targets:

- **`depreciation-service`**, a Quarkus microservice created from `service-template` (TEC-003,
  TEC-006). It owns every business object of DEP-18.1 in its one PostgreSQL schema (TEC-007,
  TEC-009):
  - the depreciation profiles, with their period depreciation entries, applied changes and
    received notices;
  - the category parameters and the category account mapping;
  - the changes in estimate;
  - the runs, with their versions, reports and posting batches;
  - the projection results;
  - the audit trail.

  It is the only Target that calculates depreciation. Runs, projections and simulations all
  use the same calculation code by sections DEP-5 and DEP-6. Its Contract is
  `docs/contracts/depreciation-service/`. It calls the reused Catalog entries as DEP-AD-003,
  DEP-AD-004 and DEP-AD-005 describe.
- **`depreciation-app`**, an Angular application created from `app-template` (FCO-002). It
  runs only in the browser (FCO-003) and builds the screens of DEP-3.2 from the components of
  the `design-system` (FDS-001). It calls only `depreciation-service`, through a typed client
  generated from its OpenAPI document (FCO-010). Asset data shown on the profile detail comes
  from the profile's copy, not from the Asset Register.

`depreciation-app` consumes `depreciation-service`. `depreciation-service` consumes no Target of
this Run, so the dependencies have no cycle.

## Considered options

- **A separate settings service for category parameters and account mapping.** The profiles
  and runs would then need these values over the network. That means a synchronous query at
  every creation and every run, or a replicated read model fed by `CategoryParametersApproved`
  and `AccountMappingApproved`. Both put a network boundary inside the four-eyes approval and
  the audit trail (DEP-BR-033, DEP-BR-118), and the shared rules would gain nothing.
  Rejected.
- **Separate profile and run services.** A run changes hundreds of thousands of profiles when it
  is posted (DEP-BR-054), and the outdated rule and the lock (DEP-BR-056, DEP-BR-057) cross
  the two. Across a service boundary these need a distributed protocol to keep the
  "once only" guarantee of DEP-BR-053. Rejected.
- **A separate projection service fed by profile events.** It would keep the projection load
  apart from the run window (DEP-BR-116). But it would need a full copy of every profile and
  segment, and a second copy of the calculation that must agree with the first to the cent.
  DEP-AD-008 isolates the load inside the service instead. Rejected.
- **No application: screens in an existing finance portal.** The Catalog offers no portal, and
  the Standards expect a frontend Target built from `app-template`. Rejected.

## Consequences

- `depreciation-service` is a large service by design, with one bounded context and one
  schema. Its code is split by the package layout of COD-002 and by aggregate, so a later
  split along the aggregates of DEP-18.1 stays possible.
- Every user function of DEP-3.3 is an operation of the Contract of `depreciation-service`, and
  `depreciation-app` holds no business rule. The amounts it shows are the ones the service
  returns (FCO-015).
- The service holds the low-value threshold of DEP-16.1 in its own schema, with a valid-from
  date. The threshold is set by a schema migration reviewed in a pull request (the operating
  team's four-eyes procedure of the epic DEP-E02), and that migration writes the audit record.
- The repository manifest lists the two Targets, with the scaffolders `service-template` and
  `app-template`.
