# depreciation

The Delivery repository of the Bounded context `depreciation`, code `DEP`, in Northwind
AI-SDLC. It holds the functional specification and every Artifact of the Run except code: the
Plan, the epics, the architecture decisions, the Contracts, the repository manifest, the
stories and the design proposals. The code lives in one Target repository per microservice
and frontend application, listed in `docs/repositories.yaml` once Architecture is approved.

- `docs/specification.md` is `functional-specs/depreciation.md at aidlc-sandbox/reference@v0.6.0`, frozen for the Run.
  `docs/specification.index.md` is its Specification index; the `checks` workflow fails when
  the two differ.
- Agents propose every change by pull request, and the Roles that own its paths approve it.
  `.github/CODEOWNERS` and the `main` ruleset are derived from the product's Approval matrix
  and are never edited by hand.
- The workflows under `.github/workflows/` are stubs that call `aidlc-sandbox/aidlc` at
  `main`.
