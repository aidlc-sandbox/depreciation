---
id: DEP-AD-011
status: accepted
covers: [DEP-BR-049, DEP-BR-102, DEP-BR-105, DEP-BR-115, DEP-BR-118, DEP-BR-119]
targets: [depreciation-service]
reuses: []
standards: [TEC-007, TEC-008, TEC-009, SEC-013, DEL-014, OBS-006]
deviates-from: []
---

# DEP-AD-011 Retention in the service's own database, with a logged deletion job

## Context

The following must be kept for ten years after the end of the fiscal year in which the
profile was closed or the run posted, whichever is later for the record (DEP-BR-119):

- profiles and their depreciation history;
- the run reports of every version, the posting batches;
- the audit trail.

Projection results are kept for 90 days. Data past retention is deleted by a controlled,
logged procedure. About 1.5 million closed profiles are kept for inquiry (DEP-BR-115), and an
inquiry must show a profile as it was at the end of any past period (DEP-BR-105). The security
Standard keeps audit records at least ten years in the service's own database (SEC-013).
DEP-AD-002 rejected the Document Archive for these structured records.

## Decision

1. Everything DEP-BR-119 lists stays in the PostgreSQL schema of `depreciation-service`
   (TEC-007, TEC-009). Inquiries read it directly.
2. Every retained record carries the date from which its retention runs: the end of the fiscal
   year of closure or posting. The date is set when the profile is closed or the run posted.
   A run version that was never posted (recalculated or discarded) takes the date of the
   posted version of its run. A run discarded with no posted version takes its own discard
   date.
3. A **deletion job** in the service runs once a month. It selects the records whose
   retention has ended, writes one audit record per object deleted (type, identifier,
   retention date, job run), deletes them, and logs the counts at `INFO` (OBS-006). The audit
   records of deleted objects follow the same rule one cycle later, so the trail of a deletion
   outlives the deleted data by ten years.

   > **Assumption Q11.** The "controlled, logged procedure" of DEP-BR-119 is this monthly job of the service, configured and started by operations, with every deletion written to the audit trail; no user function approves deletions, since DEP-3.3 lists none. A reviewer may prefer a deletion that a supervisor confirms, which would add a user function the specification does not have.

4. Projection results expire 90 days after they are ready (DEP-AD-009). The same job deletes
   their amounts and keeps the projection's request and basis for the audit trail.
5. Tables that grow with time are partitioned by fiscal year: run lines, period depreciation
   entries, posting lines and audit records. Deletion then drops whole partitions where it
   can. Partitions are created by Flyway migrations (TEC-008) that stay backward compatible
   (DEL-014).

## Considered options

- **Move closed profiles and old runs to the Document Archive.** It is excluded for
  structured data (DEP-AD-002), and the inquiry "as at the end of any past period" would then
  have to read archived files. Rejected.
- **Delete by hand with SQL scripts.** Not controlled, not logged in the audit trail, and it
  bypasses the rules of SEC-013 on the audit records. Rejected.

## Consequences

- At the volumes of DEP-BR-115, the database holds about ten years of monthly run lines and
  entries for 400,000 active profiles, plus 1.5 million closed ones. The platform's managed
  PostgreSQL is sized for it, with partitions by fiscal year.
- Migrated history (DEP-BR-102) gets the same retention dates as history Depreciation
  created itself.
