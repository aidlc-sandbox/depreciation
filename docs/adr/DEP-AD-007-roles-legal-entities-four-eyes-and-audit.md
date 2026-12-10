---
id: DEP-AD-007
status: accepted
covers: [DEP-3.1, DEP-3.3, DEP-19.4, DEP-BR-001, DEP-BR-002, DEP-BR-003, DEP-BR-004, DEP-BR-033, DEP-BR-050, DEP-BR-072, DEP-BR-118, DEP-BR-123, DEP-UF-12]
targets: [depreciation-service, depreciation-app]
reuses: [error-model]
standards: [SEC-001, SEC-002, SEC-003, SEC-004, SEC-005, SEC-006, SEC-009, SEC-011, SEC-013, SEC-014, INT-006, INT-007, FCO-011, OBS-005]
deviates-from: []
---

# DEP-AD-007 Roles, legal entity access, four-eyes and the audit trail

## Context

The specification defines three roles: fixed asset accountant, accounting supervisor and
auditor. It allows each user function only to the roles DEP-3.3 lists (DEP-BR-001). It also
requires:

- access only to the legal entities the user is authorised for, and refusal of a request that
  names another legal entity (DEP-BR-002);
- four eyes on runs, category parameters, account mapping and changes in estimate, enforced
  "whatever roles the user holds" (DEP-BR-003);
- read-only access for the auditor (DEP-BR-004);
- an unchangeable audit trail of every change and notice, with filters, available to the
  auditor (DEP-BR-118).

Identity management provides the roles and the authorised legal entities of each user
(DEP-19.4). The security Standard asks for the following, and allows no exception to SEC-002 or
SEC-005:

- OIDC bearer tokens validated by every service (SEC-001, SEC-002);
- roles from the `groups` claim, declared on each operation (SEC-003);
- least privilege (SEC-004);
- segregation of duties for postings (SEC-005);
- legal entity checks from the `legalEntities` claim (SEC-006);
- audit records kept ten years (SEC-013);
- no disclosure of what a caller may not see (SEC-014).

## Decision

1. **Authentication.** Every operation of `depreciation-service`, except health and metrics,
   requires a bearer token (SEC-001). The service validates it itself: signature, issuer,
   audience `depreciation-service` and expiry (SEC-002). `depreciation-app` obtains the token
   through the authentication service of `app-template`, with the authorisation code flow
   and PKCE, keeps it in memory and attaches it through the template's interceptor (SEC-011,
   FCO-011).
2. **Roles.** The three roles of DEP-3.1 are the `groups` values `depreciation-accountant`,
   `depreciation-supervisor` and `depreciation-auditor` (SEC-003). A fourth technical role,
   `depreciation-migrator`, is held only by the cut-over load (DEP-AD-012). Each operation
   declares its roles, as DEP-3.3 lists them for its user function. The Contract records them
   in `x-roles-allowed`, and an operation without a declaration is denied. The auditor role
   reaches no operation that changes business data (SEC-004, DEP-BR-004). DEP-AD-009 covers
   the auditor's unstored projections.
3. **Legal entities.** Every operation checks the legal entity of each record it reads or
   changes against the `legalEntities` claim (SEC-006, DEP-BR-002). The checks are:
   - a list or report request must name a `legalEntityId` the user holds, or it is refused
     with `403`; legal entity codes are not secret;
   - a single record (profile, run, change in estimate, projection) of a legal entity the user
     does not hold answers `404`, as if it did not exist (SEC-014).
4. **Four eyes.** For each of the four prepare-and-approve pairs, the service records the user
   identifier (token subject) of each step:
   - run: prepare, recalculate and submit, then release (DEP-BR-050);
   - category parameters: propose, then approve (DEP-BR-033);
   - account mapping: propose, then approve (DEP-BR-033);
   - change in estimate: propose, then approve (DEP-BR-072).

   The service refuses the approval or release by any user recorded on the preparing side of
   that version, whatever roles the user holds (SEC-005, DEP-BR-003). The application may
   hide the button, but the check is the backend's.

   > **Assumption Q6.** SEC-005 ("a prepare step and a release step held by different roles") is met although the supervisor role may both prepare (DEP-UF-08) and release (DEP-UF-09), as DEP-3.1 requires ("A supervisor may prepare a run, which another supervisor must then release"): release is held by the supervisor role alone, preparation by the accountant and supervisor roles, and the backend refuses release by the user who prepared, recalculated or submitted. Security confirms this reading.

5. **Audit trail.** Every change to a profile, a category parameters version, a mapping
   version, a change in estimate or a run, every notice processed, and every export (DEP-AD-009)
   writes one append-only audit record in the service's schema. Each record holds:
   - the user identifier from the token, or the `eventId` of the notice;
   - the function used and the object type and identifier;
   - the values before and after;
   - the instant in UTC and the `correlationId` (SEC-013, INT-007, DEP-BR-118, DEP-BR-123).

   No operation changes or deletes an audit record. The database user of the service has no
   update or delete right on the audit table. `listAuditRecords` serves the auditor and every
   other role, filtered by object, user, function and time.
6. **Errors.** Errors are problem details produced by `error-model` (INT-006), with no stack
   trace and no internal identifier. Users appear in responses and events by identifier, never
   by name or e-mail (SEC-009, OBS-005).

## Considered options

- **Check four eyes in the application only.** SEC-005 and DEP-BR-003 both require the check
  in the backend, and a second client could bypass the application. Rejected.
- **A separate "preparer" role distinct from the supervisor role.** It reads SEC-005 most
  strictly. But it would forbid what DEP-3.1 explicitly allows, or force supervisors to hold
  the accountant role as well. The identity check already prevents a user from releasing their
  own work. Not chosen; Q6 asks Security to confirm.
- **Answer `403` for every record of another legal entity.** It tells the caller that the
  profile or run exists, which SEC-014 forbids for single records. Rejected for records, and
  kept for requests that name a legal entity.

## Consequences

- Identity management must issue the four `groups` values and the `legalEntities` claim for
  the audience `depreciation-service` before the first epic is accepted.
- Each operation of the Contract carries `security` and `x-roles-allowed`, which Security
  reviews operation by operation.
- The audit trail grows with every notice and every run line. It is kept for the retention of
  DEP-AD-011.
