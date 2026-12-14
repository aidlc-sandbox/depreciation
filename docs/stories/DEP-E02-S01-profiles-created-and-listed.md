---
id: DEP-E02-S01
title: Profiles created on capitalisation, listed and opened
epic: DEP-E02
covers: [DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-005, DEP-BR-006, DEP-BR-007, DEP-BR-008, DEP-BR-010, DEP-BR-011, DEP-BR-012, DEP-BR-013, DEP-BR-014, DEP-BR-026, DEP-BR-028, DEP-BR-034, DEP-BR-035, DEP-BR-037, DEP-BR-097, DEP-BR-098, DEP-BR-101, DEP-BR-103, DEP-BR-111, DEP-BR-112, DEP-BR-113, DEP-BR-114, DEP-BR-115, DEP-BR-118, DEP-BR-122, DEP-BR-123, DEP-EX-06, DEP-EX-14, DEP-UF-01, DEP-4, DEP-7.3, DEP-16.1, DEP-16.3, DEP-16.5, DEP-18.1.1, DEP-19.1]
decisions: [DEP-AD-001, DEP-AD-002, DEP-AD-003, DEP-AD-004, DEP-AD-006, DEP-AD-007, DEP-AD-010, DEP-AD-011]
tasks:
  - id: DEP-E02-S01-T1
    target: depreciation-service
    operations: [depreciation-service#onAssetCapitalised, depreciation-service#listProfiles, depreciation-service#getProfile, depreciation-service#listProfileNotices, depreciation-service#listNoticeExceptions, depreciation-service#publishDepreciationProfileCreated]
  - id: DEP-E02-S01-T2
    target: depreciation-app
    operations: [depreciation-service#listProfiles, depreciation-service#getProfile, depreciation-service#listProfileNotices, depreciation-service#listNoticeExceptions]
---

# DEP-E02-S01 Profiles created on capitalisation, listed and opened

## Story

As a fixed asset accountant, I want every asset the Asset Register capitalises to get exactly one
depreciation profile, with the parameters of its category, its residual value, depreciable base
and planned end period, and to find it in the profile list and open its detail, so that I can
review new profiles and see what is wrong with those that cannot be depreciated yet.

This realises the creation side of DEP-4 and DEP-19.1, and DEP-UF-01 on the Profile list and
Profile detail screens (DEP-3.2). It builds on the category parameters, the account mapping and
the fiscal periods of DEP-E01. The schedule of future periods is S02 to S04; amendment is S05
and resolution of a pending profile is S06.

## Acceptance criteria

1. **DEP-BR-006, DEP-BR-007, DEP-BR-026, DEP-BR-028.** Given an approved version of the `ITHW` parameters of LE01 (method `SL`, useful life 5, residual value 0 %, valid from 2023-01-01) and an account mapping for `ITHW`, when the Asset Register notifies the capitalisation of FA-00010231 with cost 12,000.00, in-service date 2025-03-10 and a cost centre and quantity, then a profile exists with the legal entity, category, cost centre, cost, quantity and in-service date of the notice, method `SL`, useful life 5, residual value 0.00, in-service period 2025-P03, planned end period 2030-P06 and state `ACTIVE`.
2. **DEP-BR-007, DEP-BR-034.** Given the profile of criterion 1, when a later version of the `ITHW` parameters with useful life 4 is approved, then the profile still shows useful life 5 and planned end period 2030-P06; and a notice for another `ITHW` asset in service after the new version's valid-from date takes useful life 4.
3. **DEP-BR-007.** Given two approved versions of `MACH` of LE01, valid from 2023-01-01 and from 2025-09-01, when assets with in-service dates 2025-08-20 and 2025-09-02 are capitalised, then the first takes the values of the first version and the second those of the second.
4. **DEP-BR-005, DEP-BR-114.** Given FA-00010231 already has a profile, when a second capitalisation notice, with a different event identifier, arrives for it, then no second profile is created, the profile is unchanged, and the notice appears in the notice exceptions with the reason second capitalisation and in the notices of the profile.
5. **DEP-BR-114.** Given a capitalisation notice that has been processed, when the very same notice (same event identifier) is delivered again, then it has no further effect, no event is published a second time, and the notices of the profile show it as already processed.
6. **DEP-BR-113.** Given any capitalisation notice, when it has been processed, then no request that changes data is sent to the Asset Register.
7. **DEP-BR-011, DEP-BR-010, DEP-EX-06.** Given LE01 parameters with residual value percentages BLDG 10 %, MACH 5 %, VEHI 5 %, ITHW 0 % and FURN 0 %, when the assets FA-00040011 (BLDG, 1,250,000.00), FA-00040012 (MACH, 84,333.30), FA-00040013 (VEHI, 31,990.00), FA-00040014 (ITHW, 7,420.55) and FA-00040015 (FURN, 18,205.90) are capitalised, then their residual values are 125,000.00, 4,216.67, 1,599.50, 0.00 and 0.00 and their depreciable bases 1,125,000.00, 80,116.63, 30,390.50, 7,420.55 and 18,205.90, none flagged as set individually.
8. **DEP-BR-012, DEP-BR-013.** Given a profile just created, when it is opened, then its accumulated depreciation is 0.00, its NBV equals the cost, its remaining depreciable amount equals the depreciable base, and no depreciation of an unposted run is shown.
9. **DEP-BR-008, DEP-BR-014.** Given no approved version of the `FURN` parameters of LE01 is valid at 2025-06-01, when FA-00090001 of category `FURN` in service on 2025-06-01 is capitalised, then its profile is created in state `PENDING`, with no method, no useful life and no planned end period, and it is listed when the profile list is restricted to pending profiles.
10. **DEP-BR-008, DEP-BR-014.** Given approved parameters of `OFFC` but no account mapping valid at the in-service date, when an `OFFC` asset is capitalised, then its profile is created in state `PENDING` with the parameters of the version valid at the in-service date, and it is listed as pending.
11. **DEP-BR-035, DEP-BR-014.** Given the parameters of `LAND` have method `NONE`, when a `LAND` asset is capitalised, then its profile is created in state `NOT_DEPRECIATED`, with no useful life, no rate and no planned end period.
12. **DEP-BR-101, DEP-BR-014, DEP-16.3.** Given an asset capitalised with cost 0.00, when its profile is created, then the depreciable base is 0.00 and the state is `FULLY_DEPRECIATED`.
13. **DEP-BR-103, DEP-16.5.** Given the earliest open period of LE01 is 2026-P05, when an asset with in-service date 2026-09-15 is capitalised, then its profile is created in state `ACTIVE` with in-service period 2026-P09.
14. **DEP-BR-097, DEP-BR-098, DEP-EX-14, DEP-16.1.** Given the threshold of 500.00, `OFFC` eligible for low-value treatment and `TOOL` not eligible in the versions valid on 2026-05-12, when FA-00140001 (OFFC, 480.00), FA-00140002 (OFFC, 500.00), FA-00140003 (OFFC, 520.00) and FA-00140004 (TOOL, 480.00) are capitalised with that in-service date, then the first two have low-value treatment Yes, residual value 0.00 and planned end period 2026-P05, and the last two have low-value treatment No and planned end periods 2031-P06 and 2030-P06.
15. **DEP-BR-098.** Given a profile created with low-value treatment Yes, when the eligibility or the threshold changes afterwards, then the profile keeps its decision.
16. **DEP-BR-037, DEP-BR-123.** Given LE01 has fiscal periods up to 2026-P12 only, when an asset with in-service date 2027-01-03 is capitalised, then no profile is created, the notice is held with the reason period missing and listed in the notice exceptions; and when the periods of 2027 exist, then the held notice is processed and the profile is created with in-service period 2027-P01.
17. **DEP-BR-122.** Given the service was unavailable while the notices of FA-00150001 (capitalisation) and then FA-00150002 (capitalisation) were sent, when it is available again, then both profiles are created, and notices of one asset are processed in the order they were received.
18. **DEP-BR-115.** Given 20,000 capitalisation notices arrive in one month, when they are processed, then 20,000 profiles exist, each once, and the Profile list of the largest legal entity (about 95,000 profiles) still answers a page within two seconds for 95 % of requests.
19. **DEP-BR-111, DEP-BR-112, DEP-18.1.1.** Given a profile is created, when it has been recorded, then one `DepreciationProfileCreated` event with asset identifier, legal entity, category, method, useful life, rate, residual value, whether it was set individually, depreciable base, in-service period, planned end period, low-value treatment, state and currency is published once; a second capitalisation, a repeated notice and a held notice publish none.
20. **DEP-BR-118.** Given a profile is created, a second capitalisation is recorded or a notice is held, when it has been recorded, then an audit record holds the notice that caused it, the function, the time and the values after, and no user can change it.
21. **DEP-BR-001, DEP-BR-004, DEP-UF-01.** Given an accountant, a supervisor and an auditor of LE01, when each opens the Profile list and a profile detail, then all three see them; the auditor sees no control that changes data.
22. **DEP-BR-002.** Given a user authorised for LE01 only, when they list or open a profile of LE02, or ask for the notice exceptions of LE02, then each request is refused.
23. **DEP-3.2, DEP-UF-01.** Given profiles of LE01, when an authorised user opens the Profile list, then it shows per profile the asset identifier, description, category, cost centre, method, useful life, in-service and planned end period, cost, accumulated depreciation, NBV and state; it can be filtered by category, cost centre, state, method and in-service period and searched by the leading part of an asset identifier.
24. **DEP-3.2, DEP-UF-01, DEP-BR-123.** Given a profile that was created from a notice received at 23:30 UTC, when a user whose local time is two hours ahead opens its detail, then it shows the asset data from the Asset Register, the depreciation data of DEP-18.1.1, the current values and the state, and the notices received with their outcome and the time of receipt as 01:30 on the next day.

> **Assumption Q1.** DEP-3.2 lists no screen for the notices reported as exceptions (DEP-BR-005, DEP-BR-114, DEP-BR-037). I show them in a panel of the Profile list screen, and per asset in the notices of the Profile detail, with no screen of their own.

> **Assumption Q2.** An account mapping is valid at the in-service date (DEP-BR-008) when an approved version of the mapping of the category has a valid-from period not after the period that contains that date, the way a parameters version is valid when its valid-from date is not after it.

> **Assumption Q3.** When no parameters are valid at the in-service date the profile is `PENDING` with no method, life, residual value or planned end period, and low-value treatment is decided only at resolution (S06), because DEP-BR-098 decides at creation but eligibility is unknown without parameters. When the parameters exist but the mapping does not (criterion 10), they are copied and the decision is made at creation.

> **Assumption Q4.** Creating a profile publishes `DepreciationProfileCreated` only; no `DepreciationProfileStateChanged` is published for the initial state, because DEP-18.3 gives that event for a change of state and DEP-BR-014 lists creation as a transition from "(none)" only.

> **Assumption Q5.** An asset with cost 0.00 in a category eligible for low-value treatment is created `FULLY_DEPRECIATED` (DEP-BR-101) with low-value treatment No, since nothing is left to depreciate in full.

## Tasks

### DEP-E02-S01-T1 Create, keep and answer profiles from capitalisation notices

**Target:** depreciation-service · **Operations:** `depreciation-service#onAssetCapitalised`, `depreciation-service#listProfiles`, `depreciation-service#getProfile`, `depreciation-service#listProfileNotices`, `depreciation-service#listNoticeExceptions`, `depreciation-service#publishDepreciationProfileCreated`

The service takes each capitalisation notice of the Asset Register once, keeps the identifier of
every notice it has processed for as long as the audit trail, and recognises a repeated notice
without effect. It creates one profile per asset with the data of the notice; copies method,
useful life, rate and residual percentage from the category version valid at the in-service date
and never refreshes them from later versions; derives the residual value (rounded half-up to two
decimals), the depreciable base, the in-service period and the planned end period; and decides
the low-value treatment once, against the threshold and the eligibility of that version. It
creates the profile `PENDING` when parameters or mapping are missing, `NOT_DEPRECIATED` for
method `NONE`, `FULLY_DEPRECIATED` for a zero base and `ACTIVE` otherwise, including an
in-service period in the future. A second capitalisation of an asset, a notice whose date has no
fiscal period and a notice for which there is no profile yet are kept as held notices with their
reason and applied in order of receipt when the cause is gone. It publishes
`DepreciationProfileCreated` once per creation, after it is recorded. It writes nothing to the
Asset Register, records every creation and every notice in the audit trail, processes a month
of notices at the volumes of the specification, and processes notices received during an
outage in order when it is back. It lists and opens profiles per legal entity with the filters
of the Profile list, answers the notices of a profile and the notice exceptions of a legal entity,
refuses any other legal entity than the user's, and gives the auditor reading only.

### DEP-E02-S01-T2 Profile list and Profile detail screens

**Target:** depreciation-app · **Operations:** `depreciation-service#listProfiles`, `depreciation-service#getProfile`, `depreciation-service#listProfileNotices`, `depreciation-service#listNoticeExceptions`

On the Profile list screen the user picks one of their legal entities and sees its profiles with
the columns of the specification, filters them and searches by asset identifier, and can show
pending profiles on their own. A panel lists the notice exceptions of the legal entity with
their reason. On the Profile detail screen the user sees the asset data, the depreciation data,
the current values, the state and the notices received with their outcome. No control that
changes data is shown to the auditor. Times are shown in the user's local time.

## Out of this story

- The schedule of future periods: S02 to S04. The low-value schedule: S04.
- Amending a profile: S05. Resolving a pending profile: S06.
- The period-by-period history with the run of each amount and the changes applied: they stay empty until the runs of DEP-E03 and the changes of DEP-E04 and DEP-E05; the amendments of S05 and the resolution of S06 appear in the changes applied.
- Cost adjustments, suspensions, disposals and transfers from the Asset Register: DEP-E05 and DEP-E06.
