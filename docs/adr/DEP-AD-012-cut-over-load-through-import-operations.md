---
id: DEP-AD-012
status: accepted
covers: [DEP-16.4, DEP-BR-033, DEP-BR-041, DEP-BR-102, DEP-BR-118, DEP-BR-119]
targets: [depreciation-service]
reuses: []
standards: [TEC-009, INT-016, SEC-003, SEC-004, SEC-007, SEC-013]
deviates-from: []
---

# DEP-AD-012 Cut-over load through import operations of the service

## Context

The assets active in the legacy system at cut-over are migrated with their history
(DEP-16.4). The target solution must accept migrated profiles with the following (DEP-BR-102):

- their legacy parameters, with the residual value recorded as set individually;
- the accumulated depreciation at the last period the legacy system posted;
- the planned end period, the switch indicator and the state;
- the period-by-period history for the retention period.

The epic DEP-E01 also takes over the category parameters and account mappings in force at
cut-over as approved versions with their original valid-from date (its assumption Q2). The
migration itself belongs to the modernisation programme. The schema of `depreciation-service`
is written only by the service (TEC-009).

## Decision

`depreciation-service` offers three import operations, used only for the cut-over of each
legal entity:

- `importMigratedCategoryParameters`;
- `importMigratedAccountMappings`;
- `importMigratedProfiles`.

1. They are allowed only to the technical role `depreciation-migrator` (SEC-003). That role is
   held by the migration's technical account and by no user, and only until the cut-over is
   complete (SEC-004).
2. Each call takes a chunk of up to 1,000 records. Each record is validated at the boundary
   (SEC-007) and against the rules of the specification:
   - the limits of DEP-BR-032 for parameters;
   - an accumulated depreciation no greater than the depreciable base, for profiles.

   The call answers, per record, accepted or refused with the reason. A record already
   imported with the same content is accepted again without effect, so a chunk can be
   resent.
3. Imported category parameters and account mappings become approved versions. They record
   the migration as proposer and approver, and their original valid-from date is exempt from
   the earliest-open-period rule of DEP-BR-033, as the epic DEP-E01 assumes. Imported profiles
   record that they were migrated. Their history entries carry the legacy period and no
   Depreciation run.
4. Every imported record writes an audit record naming the migration and the source
   (SEC-013, DEP-BR-118). Imports publish no domain event, since no change happened in
   Depreciation.
5. The first run of each legal entity after cut-over is exempt from DEP-BR-041. The service
   knows which period that is from the import of its legal entity.

> **Assumption Q12.** Migrated data enters through these three operations of the Contract, restricted to a technical role, and not by loading the service's tables directly; the migration plan of the programme, which the specification refers to but does not contain, is assumed to deliver records in this shape.

## Considered options

- **Load the tables with SQL from the migration tooling.** It is faster, but it bypasses every
  validation and the audit trail, and it gives another tool write access to the service's
  schema (TEC-009). Rejected.
- **Replay legacy history as Asset Register notices.** The register would have to publish
  years of synthetic events, and the legacy amounts would be recalculated by the new rounding
  rules, which DEP-16.4 says may differ by a few cents. Rejected.

## Consequences

- The Contract carries the three import operations with `x-roles-allowed:
  [depreciation-migrator]`.
- The migration team builds its extract against this Contract. The reconciliation of
  projections before cut-over (DEP-16.4) uses `requestProjection` on the imported data.
