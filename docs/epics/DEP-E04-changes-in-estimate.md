---
id: DEP-E04
title: Changes in estimate
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-003, DEP-BR-004, DEP-BR-016, DEP-BR-017, DEP-BR-056, DEP-BR-067, DEP-BR-068, DEP-BR-069, DEP-BR-070, DEP-BR-071, DEP-BR-072, DEP-BR-073, DEP-BR-074, DEP-BR-100, DEP-BR-109, DEP-BR-111, DEP-BR-112, DEP-BR-115, DEP-BR-118, DEP-EX-09, DEP-EX-10, DEP-UF-06, DEP-UF-07, DEP-UF-11, DEP-11, DEP-18.1.4]
needs: [DEP-E02, DEP-E03]
---

# DEP-E04 Changes in estimate

## Goal

At the end of this epic a fixed asset accountant proposes, with a reason, a change of useful
life, residual value, method or declining-balance rate for one profile or for a selection of
profiles of a legal entity, from an effective period, and simulates its effect by fiscal year
before proposing. An accounting supervisor other than the proposer approves or rejects it. On
approval the change applies prospectively: the profiles are recalculated from the effective
period by a new segment, the following runs post the revised amounts, and nothing already
posted is restated.

## Scope

- What may change, prospective application, the effective period and its refusal once the run
  of that period is posted, recalculation from the effective period with the revised planned
  end period, validation, change of method (DEP-11.1: DEP-BR-067, DEP-BR-068, DEP-BR-069,
  DEP-BR-070, DEP-BR-071, DEP-BR-073), with a new segment and its R, m and M (DEP-BR-016,
  DEP-BR-017).
- Proposal and approval under the four-eyes principle, with the values before and after and
  the effect on depreciation (DEP-BR-072, DEP-BR-003; DEP-UF-06, DEP-UF-07).

  > **Assumption Q4.** The proposer, and only the proposer, may withdraw a proposal not yet decided (command "Withdraw change in estimate" of DEP-18.2, state `WITHDRAWN` of DEP-18.1.4); DEP-3.3 names no user function for it, so it is delivered as part of DEP-UF-06.

- A fully depreciated profile becomes `ACTIVE` again when a change in estimate leaves a
  remaining depreciable amount (DEP-BR-100).

  > **Assumption Q5.** A change in estimate on a profile already past its planned end period passes the validation of DEP-BR-071 only if it extends the useful life so that the revised planned end period is at or after the effective period; a change of the residual value alone on such a profile is refused, since the specification gives no planned end period for it, unlike a cost adjustment (DEP-BR-080).

- Change in estimate by selection, validated per profile, with the refused profiles and their
  reasons, for selections of up to 20,000 profiles (DEP-BR-074, DEP-BR-115).
- Simulation by fiscal year with and without the change, and the difference, stored only as an
  attachment of its proposal (DEP-BR-109; the simulation part of DEP-UF-11).
- An approved change that takes effect in or before the period of a calculated run makes that
  run outdated (DEP-BR-056).
- Screen Changes in estimate (DEP-3.2); the event `DepreciationEstimateChanged` (DEP-BR-111,
  DEP-BR-112); the audit trail of every proposal, decision and application (DEP-BR-118); roles
  and access (DEP-BR-001, DEP-BR-002, DEP-BR-004).

## Acceptance examples

DEP-EX-09 (useful life extended) and DEP-EX-10 (residual value revised in the middle of a
fiscal year).

## Out of this epic

- Cost adjustments, which come from the Asset Register and never from a change in estimate:
  DEP-E05.
- Projections of a legal entity, of which the simulation is a narrower case: DEP-E07.
