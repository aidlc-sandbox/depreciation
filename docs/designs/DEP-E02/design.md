---
id: DEP-E02
epic: DEP-E02
stories: [DEP-E02-S01, DEP-E02-S02, DEP-E02-S03, DEP-E02-S04, DEP-E02-S05, DEP-E02-S06]
targets: [depreciation-app]
screens: [profile-list, profile-detail, profile-schedule]
---

# DEP-E02 Design proposal: Profiles and their schedules

On these screens a fixed asset accountant, an accounting supervisor or an auditor of a legal entity finds the depreciation profiles of an asset register, opens one to read its asset data, depreciation data, current values, changes applied and notices received, and reads in the schedule view the depreciation it will receive period by period, by straight-line or declining balance, or in full for a low-value asset. An accountant or a supervisor amends a profile before its first depreciation and resolves a pending profile; an auditor sees every screen without any control that changes data. The screens realise DEP-3.2 (Profile list, Profile detail and Schedule view), DEP-UF-01, DEP-UF-02 and DEP-UF-03, DEP-4, DEP-16.1 and DEP-19.1, under the rules DEP-BR-001, DEP-BR-002, DEP-BR-004, DEP-BR-008, DEP-BR-009, DEP-BR-014, DEP-BR-020, DEP-BR-097, DEP-BR-098 and DEP-BR-123.

## Screens

| Screen | Route | Pattern | Stories |
| --- | --- | --- | --- |
| [Profile list](#profile-list) | `/profiles` | List with filters (design system 5.1; FDS-007, FDS-008, FDS-012) | DEP-E02-S01, DEP-E02-S06 |
| [Profile detail](#profile-detail) | `/profiles/<assetId>` | Detail page (5.2; FDS-008), form dialogs with validation (5.3; FDS-009) and confirmation (5.4; FDS-011) | DEP-E02-S01, DEP-E02-S03, DEP-E02-S04, DEP-E02-S05, DEP-E02-S06 |
| [Schedule view](#schedule-view) | `/profiles/<assetId>/schedule` | Detail page (5.2; FDS-008) with numbers in tables (5.7) | DEP-E02-S02, DEP-E02-S03, DEP-E02-S04 |

## Profile list

**Purpose.** An accountant, a supervisor or an auditor finds the profiles of a legal entity, filters them, searches by the leading part of an asset identifier, lists the pending ones on their own, and sees the notices of the Asset Register that were held or reported as exceptions. Read only for every role: creation comes from the Asset Register's notices, and no control on this screen changes data (DEP-BR-004, DEP-BR-005, DEP-BR-113).

**Data.** The legal entity filter offers the legal entities of the user's token (DEP-BR-002).
> **Assumption Q1.** No operation lists the legal entities of a user, so the legal entity choice offers the entities of the `legalEntities` claim of the user's token (DEP-AD-007), and the first one is chosen when the screen opens, as on the screens of DEP-E01.

Each row comes from `depreciation-service#listProfiles`: asset identifier, description, category, cost centre, method, useful life, in-service period, planned end period, cost, accumulated depreciation, NBV and state, with amounts in the currency of the legal entity. The filters send `categoryCode`, `costCentre`, `state`, `method`, `inServicePeriod` and `assetId`. Paging and sorting are server side above 50 rows (DEP-BR-115). The panel of notice exceptions comes from `depreciation-service#listNoticeExceptions` for the chosen legal entity: asset, notice type, reason, time of receipt in the user's local time (DEP-BR-123) and status.
> **Assumption Q2.** No operation lists the categories of the Asset Register or the fiscal periods of a legal entity, so the category and in-service period filters are text fields with a hint, as on the screens of DEP-E01; a value that matches nothing shows the empty message.

> **Assumption Q3.** DEP-3.2 lists no screen for notice exceptions (assumption Q1 of DEP-E02-S01), so the exceptions are a second section of this screen, loaded separately: when only that request fails, the profiles stay usable and the section shows its own error (`exceptions-error`).

**Component tree**

```
ds-page-layout  pageTitle="Depreciation profiles"  breadcrumbs="Depreciation › Profiles"
├─ filters
│  ├─ ds-form-field type=select label="Legal entity" required
│  ├─ ds-form-field type=text label="Asset identifier"
│  ├─ ds-form-field type=text label="Category"
│  ├─ ds-form-field type=text label="Cost centre"
│  ├─ ds-form-field type=select label="State"        (Pending shows the pending profiles on their own)
│  ├─ ds-form-field type=select label="Method"
│  ├─ ds-form-field type=text label="In-service period"
│  ├─ ds-button variant=secondary "Apply filters"    → reloads the list
│  └─ ds-button variant=secondary "Clear filters"    (shown when no profile matches)
├─ message   (result count as status; refusal of a legal entity as alert)
└─ content
   ├─ section "Profiles of LE01"
   │  └─ ds-table caption="Depreciation profiles of LE01"  columns: Asset (link) · Description · Category · Cost centre · Method · Life (years) · In service · Planned end · Cost (amount) · Accumulated depreciation (amount) · NBV (amount) · State (ds-status-badge)
   └─ section "Notice exceptions of LE01"
      └─ ds-table caption="Notice exceptions of LE01"  columns: Asset (link) · Notice · Reason · Received at · Status (ds-status-badge)
```

**States**

| State | Condition | What the user sees |
| --- | --- | --- |
| `ready` | An accountant or supervisor; profiles and exceptions returned | The first page of profiles with the columns of DEP-3.2 and the exceptions section; the count is announced |
| `loading` | The requests are running | Filters stay; both tables show their loading skeleton |
| `load-error` | The profile request failed | The profile table shows the problem title and a Retry action in place of its rows; the exceptions section stays |
| `empty` | The filters match no profile | The table's empty message names the asset identifier prefix and offers "Clear filters"; the exceptions section stays |
| `pending-only` | The state filter is Pending | Only `PENDING` profiles, with the count and a hint to open one to resolve it (DEP-E02-S06 criterion 13) |
| `read-only` | An auditor | The same list, filters and exceptions; there is no control that changes data on this screen for any role |
| `exceptions-error` | Only the exceptions request failed | The profile table is shown; the exceptions section shows the problem title and a Retry action |
| `forbidden` | The service refuses a legal entity the user is not authorised for | An alert names LE02; no profile and no exception is shown |

![Profile list, ready](screens/profile-list--ready.png)
![Profile list, loading](screens/profile-list--loading.png)
![Profile list, load-error](screens/profile-list--load-error.png)
![Profile list, empty](screens/profile-list--empty.png)
![Profile list, pending-only](screens/profile-list--pending-only.png)
![Profile list, read-only](screens/profile-list--read-only.png)
![Profile list, exceptions-error](screens/profile-list--exceptions-error.png)
![Profile list, forbidden](screens/profile-list--forbidden.png)

**Interactions**

| Action | Operation | Outcome |
| --- | --- | --- |
| Open the screen, Apply filters, Clear filters, change the legal entity | `depreciation-service#listProfiles` | `loading`, then `ready`, `pending-only`, `empty`, `load-error` or `forbidden`; the filters are kept in the query parameters of the route so a filtered list can be bookmarked |
| Open the screen, change the legal entity | `depreciation-service#listNoticeExceptions` | The exceptions section loads with the profiles; `exceptions-error` when only it fails |
| Retry | `depreciation-service#listProfiles` or `depreciation-service#listNoticeExceptions` | `loading` again for the table that failed |
| Open an asset (link in either table) | none | The route `/profiles/<assetId>` |

## Profile detail

**Purpose.** An accountant, a supervisor or an auditor reads everything the profile holds. An accountant or a supervisor amends it until its first depreciation is posted (DEP-UF-02) and resolves it while it is pending (DEP-UF-03); an auditor sees no control that changes data (DEP-BR-004).

**Data.** The summary, asset data, depreciation data and current values come from `depreciation-service#getProfile`: state and its reason, legal entity, description, category, cost centre, location, quantity, cost, in-service date, method, useful life, rate, whether it switched to straight-line, residual value and whether it was set individually, depreciable base, low-value treatment, in-service and planned end period, accumulated depreciation, NBV, remaining depreciable amount, remaining periods and unposted depreciation, and `firstDepreciationPosted`, which hides the amend control. The changes applied come from `depreciation-service#listProfileAppliedChanges` and the notices from `depreciation-service#listProfileNotices`, with times in the user's local time (DEP-BR-123). The dialogs send `depreciation-service#amendProfile` and `depreciation-service#resolveProfile`. Amounts are in the currency of the legal entity.
> **Assumption Q4.** The user's roles come from the `groups` claim of their token (DEP-AD-007): the amend and resolve controls are shown to the accountant and the supervisor and not to the auditor, and the legal entity is read from the profile.

> **Assumption Q5.** DEP-E02-S06 asks for the current data of the Asset Register next to the profile's copy, but no operation of the Contract returns it: `getProfile` carries only the profile's copy. The pending state draws a table "Asset Register now and the profile's copy" as if the profile carried the register's current values; the owners of the Contract decide how they arrive (Gap upstream, Contract `depreciation-service`).

> **Assumption Q6.** The Contract returns before and after values of an applied change as free objects, so the changes-applied table shows them as text ("Useful life 7; planned end period 2032-P06"), as the audit trail of DEP-E01 does.

> **Assumption Q7.** The profile does not say whether a released run locks it (`profile-locked-by-run`), nor whether it is closed beyond its state, so the amend control is shown to an accountant or supervisor until the first depreciation is posted and a lock is refused on submission, in words, in the message slot (`amend-refused-locked`, `amend-refused-closed`). After the first depreciation the control is hidden, as DEP-E02-S05 asks (`first-posted`), and a status message explains why.

> **Assumption Q8.** The amend dialog opens with the current values and sends only the values the user changed, because the Contract needs the reason and at least one value. A submission that changes nothing is refused on the first field ("Change at least one value to amend the profile"), the nearest field. The method choice offers SL and DB only, as DEP-E02-S05 assumes (its Q8).

> **Assumption Q9.** Removing the low-value treatment cannot be undone by an amendment (DEP-BR-098), so it is confirmed in a second dialog that states the effect (FDS-011), with the amend dialog offering a "Low-value treatment" choice of Keep or Remove. The confirm button uses `danger` and "Cancel" has initial focus.

**Component tree**

```
ds-page-layout  pageTitle="<asset identifier>"  breadcrumbs="Depreciation › Profiles › <asset identifier>"  backLink="/profiles"
├─ actions
│  ├─ ds-button variant=secondary "View schedule"     → route /profiles/<assetId>/schedule
│  ├─ ds-button variant=secondary "Amend profile"     (pending profile; accountant, supervisor only)
│  ├─ ds-button variant=primary "Amend profile"       → opens the amend dialog (accountant, supervisor; hidden when the first depreciation is posted)
│  └─ ds-button variant=primary "Resolve profile"     → opens the resolve dialog (pending profile; accountant, supervisor only)
├─ message   (amendment and resolution results as status; refusals as alert; read access and first depreciation as status)
└─ content
   ├─ section "Summary"                                ds-status-badge, legal entity, why the profile is pending
   ├─ section "Asset data from the Asset Register"     label and value pairs
   ├─ section "Asset Register now and the profile's copy"   (pending profile)
   │  └─ ds-table caption="Asset data in the Asset Register and in the profile of <asset>"  columns: Field · Asset Register now · Profile copy
   ├─ section "Depreciation data"                      label and value pairs
   ├─ section "Current values"                         label and value pairs
   ├─ section "Changes applied"
   │  └─ ds-table caption="Changes applied to <asset>"  columns: Effective period · Change · Reason · Before · After · Recorded at
   └─ section "Notices received"
      └─ ds-table caption="Notices received for <asset>"  columns: Notice · Type · Effective date (date) · Received at · Outcome (ds-status-badge) · Reason
ds-dialog kind=form title="Amend profile <asset>" confirmLabel="Amend profile"
├─ ds-form-field type=select label="Method"   options SL, DB
├─ ds-form-field type=number label="Useful life (years)"   min 1, max 50
├─ ds-form-field type=number label="Declining-balance rate (%)"   min 0, max 100
├─ ds-form-field type=amount label="Residual value"   currency EUR
├─ ds-form-field type=select label="Low-value treatment"   options Keep, Remove   (low-value profile only)
└─ ds-form-field type=textarea label="Reason for the amendment" required
ds-dialog kind=confirmation title="Remove low-value treatment" confirmLabel="Remove low-value treatment" confirmVariant=danger
ds-dialog kind=form title="Resolve profile <asset>" confirmLabel="Resolve profile"
└─ ds-form-field type=textarea label="Comment" required
```

**States**

| State | Condition | What the user sees |
| --- | --- | --- |
| `ready` | An accountant or supervisor opens an active profile before its first depreciation (FA-00020417) | Every section; "View schedule" and the primary "Amend profile"; no change applied yet |
| `loading` | The requests are running | Page frame and actions stay; the profile shows its loading skeleton |
| `load-error` | The profile request failed | The problem title and a Retry action in place of the content |
| `not-found` | The service answers 404 | An alert names the asset identifier; no section is shown |
| `forbidden` | The service refuses a profile of a legal entity the user is not authorised for | An alert names the asset and LE02; no data is shown |
| `read-only` | An auditor | The same sections; "View schedule" only, no amend and no resolve control, and a status message says why |
| `first-posted` | The first depreciation is posted | Posted accumulated depreciation and NBV; no amend control; a status message says values can no longer be amended |
| `switched` | A declining-balance profile that switched to straight-line (FA-00050302) | "Switched to straight-line: Yes, in fiscal year 2029" among the depreciation data |
| `low-value` | A profile with low-value treatment (FA-00140001) | "Low-value treatment: Yes", the whole cost in the period of entry into service, planned end period 2026-P05 |
| `amend-form` | The user activated "Amend profile" | A form dialog with the current values, the reason, and the focus on the first changeable field |
| `amend-invalid` | The user submitted a life or a rate outside DEP-BR-032 | The dialog stays open; each invalid field shows its message in the words of the rule; the number of errors is announced |
| `amend-residual-refused` | The residual value is above the cost (DEP-BR-010) | The message on "Residual value" names both amounts |
| `amend-incomplete` | The user submitted without a reason or without a changed value | "Change at least one value" on the first field and "Enter the reason" on the reason |
| `amend-refused-posted` | The service answers `first-depreciation-posted` | The dialog closes; an alert in the message slot names the first posted depreciation and the change in estimate |
| `amend-refused-closed` | The service answers `profile-closed` | An alert says the closed profile accepts no change |
| `amend-refused-locked` | The service answers `profile-locked-by-run` | An alert says a released run locks the profile until it is posted |
| `amended` | The service amended the profile | The dialog is closed; a status message names the new life and planned end period; the depreciation data, current values and changes applied show the amendment |
| `amend-low-value` | The user activated "Amend profile" on a low-value profile | The amend dialog with the "Low-value treatment" choice set to Remove |
| `confirm-remove-low-value` | The user confirmed the amend dialog with Remove | A confirmation states the effect on the schedule and that it cannot be put back; "Cancel" has focus |
| `low-value-removed` | The service removed the treatment | A status message; low-value treatment No, planned end period 2031-P06, the amendment in the changes applied |
| `pending` | An accountant or supervisor opens a pending profile (FA-00090001) | Why it is pending, the register's current data beside the profile's copy, no method, life or end period, held notices; "Resolve profile" is primary, "Amend profile" secondary |
| `resolve-form` | The user activated "Resolve profile" | A form dialog stating the effect, with the required comment |
| `resolve-comment-missing` | The user submitted without a comment | The message on "Comment" in the words of the rule |
| `resolve-parameters-missing` | The service answers `parameters-missing` | An alert names the category and date; the profile stays pending |
| `resolve-mapping-missing` | The service answers `mapping-missing` | An alert names the category and period; the profile stays pending |
| `resolve-not-pending` | The service answers `profile-not-pending-or-held` | An alert says the profile is not pending; the page shows its current state |
| `resolved` | The service resolved the profile | A status message; the badge reads Active; method, life, residual value, base and planned end period are shown; the resolution is in the changes applied and the held notice shows Applied |

![Profile detail, ready](screens/profile-detail--ready.png)
![Profile detail, amend-form](screens/profile-detail--amend-form.png)
![Profile detail, amend-invalid](screens/profile-detail--amend-invalid.png)
![Profile detail, amend-residual-refused](screens/profile-detail--amend-residual-refused.png)
![Profile detail, amend-incomplete](screens/profile-detail--amend-incomplete.png)
![Profile detail, amend-refused-posted](screens/profile-detail--amend-refused-posted.png)
![Profile detail, amend-refused-closed](screens/profile-detail--amend-refused-closed.png)
![Profile detail, amend-refused-locked](screens/profile-detail--amend-refused-locked.png)
![Profile detail, amended](screens/profile-detail--amended.png)
![Profile detail, first-posted](screens/profile-detail--first-posted.png)
![Profile detail, read-only](screens/profile-detail--read-only.png)
![Profile detail, loading](screens/profile-detail--loading.png)
![Profile detail, load-error](screens/profile-detail--load-error.png)
![Profile detail, pending](screens/profile-detail--pending.png)
![Profile detail, resolve-form](screens/profile-detail--resolve-form.png)
![Profile detail, resolve-comment-missing](screens/profile-detail--resolve-comment-missing.png)
![Profile detail, resolve-parameters-missing](screens/profile-detail--resolve-parameters-missing.png)
![Profile detail, resolve-mapping-missing](screens/profile-detail--resolve-mapping-missing.png)
![Profile detail, resolved](screens/profile-detail--resolved.png)
![Profile detail, resolve-not-pending](screens/profile-detail--resolve-not-pending.png)
![Profile detail, low-value](screens/profile-detail--low-value.png)
![Profile detail, amend-low-value](screens/profile-detail--amend-low-value.png)
![Profile detail, confirm-remove-low-value](screens/profile-detail--confirm-remove-low-value.png)
![Profile detail, low-value-removed](screens/profile-detail--low-value-removed.png)
![Profile detail, switched](screens/profile-detail--switched.png)
![Profile detail, not-found](screens/profile-detail--not-found.png)
![Profile detail, forbidden](screens/profile-detail--forbidden.png)

**Interactions**

| Action | Operation | Outcome |
| --- | --- | --- |
| Open the screen, Retry | `depreciation-service#getProfile` | `loading`, then the profile in its state (`ready`, `pending`, `low-value`, `switched`, `first-posted`, `read-only`), `load-error`, `not-found` or `forbidden` |
| Open the screen | `depreciation-service#listProfileAppliedChanges` | The changes-applied table; its empty message when nothing was applied |
| Open the screen | `depreciation-service#listProfileNotices` | The notices table with the outcome of each notice |
| View schedule | none | The route `/profiles/<assetId>/schedule` |
| Amend profile | none | `amend-form`, or `amend-low-value` on a low-value profile |
| Amend profile (dialog confirm) | `depreciation-service#amendProfile` | The confirm button shows loading; then `amended`, or the dialog stays with `amend-invalid`, `amend-residual-refused` or `amend-incomplete`, or the dialog closes with `amend-refused-posted`, `amend-refused-closed` or `amend-refused-locked`; after success the profile, its applied changes and its schedule are read again |
| Amend profile (dialog confirm) with Remove chosen | none | `confirm-remove-low-value` |
| Remove low-value treatment (confirm) | `depreciation-service#amendProfile` | The confirm button shows processing; then `low-value-removed` or one of the refusals above |
| Resolve profile | none | `resolve-form` |
| Resolve profile (dialog confirm) | `depreciation-service#resolveProfile` | The confirm button shows loading; then `resolved`, `resolve-comment-missing`, `resolve-parameters-missing`, `resolve-mapping-missing` or `resolve-not-pending`; after success the profile and its applied changes are read again |
| Cancel, Escape | none | The dialog closes without sending anything; focus returns to the button that opened it |

## Schedule view

**Purpose.** An accountant, a supervisor or an auditor checks, before the first run, the depreciation the profile will receive period by period up to its planned end period, to the cent. The screen has no control that changes data for any role.

**Data.** The profile's identification (state, asset, method, residual value, depreciable base, in-service period) comes from `depreciation-service#getProfile`. The years come from `depreciation-service#getProfileSchedule`: planned end period, and per fiscal year the segment (first and last period, R, m, M, year amount, period amount), the method applied (`STRAIGHT_LINE`, `DECLINING_BALANCE`, `STRAIGHT_LINE_AFTER_SWITCH` or `LOW_VALUE`), for a `DB` profile the declining-balance and straight-line amounts compared and whether the profile switched in that segment, the depreciation in the year, the accumulated depreciation and the NBV at year end. The periods of a year come from the same response: amount, accumulated depreciation, NBV and status. Amounts are in the currency of the profile.
> **Assumption Q10.** `ds-table` has no expandable row, so the periods of a year are not folded into the year row: activating a fiscal year (the year is a link, `rowActivated`) shows the periods of that year in a second table below the years, from the response already loaded. A component with expandable rows would put the periods under the year; see the Open question.

> **Assumption Q11.** A profile has several segments in a fiscal year only after a change in estimate (DEP-E04), so in this epic every year has one segment and the years table has one row per year; the columns R, m and M are those of that segment.

> **Assumption Q12.** The period statuses of the Contract (`POSTED`, `CALCULATED`, `PROJECTED`, `SUSPENDED`) show as the badges of the mapping below; every period is Projected until the runs of DEP-E03 exist.

**Component tree**

```
ds-page-layout  pageTitle="Schedule of <asset identifier>"  breadcrumbs="Depreciation › Profiles › <asset identifier> › Schedule"  backLink="/profiles/<assetId>"
├─ message   (summary of the schedule as status; refusals as alert)
└─ content
   ├─ section "Profile"                     ds-status-badge, asset, method and useful life, residual value and base, in-service and planned end period
   ├─ section "Fiscal years"
   │  └─ ds-table caption="Schedule of <asset> by fiscal year"  columns: Fiscal year (link) · Periods · Method applied · [Switch (ds-status-badge) · DB amount · SL amount for a DB profile] · R at start · m · M · Year amount · Period amount · Depreciation in the year · Accumulated · NBV at year end
   └─ section "Periods of fiscal year <year>"   (after a year is selected)
      └─ ds-table caption="Periods of fiscal year <year> of <asset>"  columns: Period · Amount · Accumulated · NBV · Status (ds-status-badge)
```

**States**

| State | Condition | What the user sees |
| --- | --- | --- |
| `ready` | A straight-line profile (FA-00020417, DEP-EX-02) | The identification and one row per fiscal year, 2025 to 2032, with the segment and the amounts; every period projected |
| `year-expanded` | The user selected the fiscal year 2025 | The years table and below it the five periods 2025-P08 to 2025-P12, 135.71 each, each Projected |
| `loading` | The requests are running | Page frame and identification stay; the years table shows its loading skeleton |
| `load-error` | The schedule request failed | The table shows the problem title and a Retry action in place of the rows |
| `db-switched` | A declining-balance profile (FA-00050302, DEP-EX-03) | Per year the method applied, the DB and SL amounts compared, and a "Year of switch" badge on 2029; the identification says it switched |
| `low-value` | A profile with low-value treatment (FA-00140001, DEP-EX-14) | A single year with the single period 2026-P05, 480.00, NBV 0.00, and a sentence that the half-year convention does not apply |
| `no-periods` | A pending or not-depreciated profile (FA-00090001) | The table's empty message says the profile has no periods and where to resolve it |
| `not-found` | The service answers 404 | An alert names the asset identifier |
| `forbidden` | The service refuses a profile of another legal entity | An alert names the asset and LE02 |

![Schedule view, ready](screens/profile-schedule--ready.png)
![Schedule view, year-expanded](screens/profile-schedule--year-expanded.png)
![Schedule view, loading](screens/profile-schedule--loading.png)
![Schedule view, load-error](screens/profile-schedule--load-error.png)
![Schedule view, db-switched](screens/profile-schedule--db-switched.png)
![Schedule view, low-value](screens/profile-schedule--low-value.png)
![Schedule view, no-periods](screens/profile-schedule--no-periods.png)
![Schedule view, not-found](screens/profile-schedule--not-found.png)
![Schedule view, forbidden](screens/profile-schedule--forbidden.png)

**Interactions**

| Action | Operation | Outcome |
| --- | --- | --- |
| Open the screen, Retry | `depreciation-service#getProfileSchedule` | `loading`, then `ready`, `db-switched`, `low-value`, `no-periods`, `load-error`, `not-found` or `forbidden` |
| Open the screen | `depreciation-service#getProfile` | The identification section |
| Select a fiscal year | none | `year-expanded`: the periods of that year from the response already loaded; selecting another year replaces them |
| Back (back link) | none | The route `/profiles/<assetId>` |

## Badge mapping

| Value | Kind | Label |
| --- | --- | --- |
| `PENDING` (profile state) | warning | Pending |
| `ACTIVE` (profile state) | success | Active |
| `SUSPENDED` (profile state) | warning | Suspended |
| `HELD` (profile state) | warning | Held |
| `FULLY_DEPRECIATED` (profile state) | neutral | Fully depreciated |
| `NOT_DEPRECIATED` (profile state) | neutral | Not depreciated |
| `CLOSED` (profile state) | neutral | Closed |
| `HELD` (notice exception status) | warning | Held |
| `REPORTED` (notice exception status) | warning | Reported |
| `APPLIED` (notice exception status) | success | Applied |
| `APPLIED` (notice outcome) | success | Applied |
| `HELD` (notice outcome) | warning | Held |
| `ALREADY_PROCESSED` (notice outcome) | neutral | Already processed |
| `EXCEPTION` (notice outcome) | warning | Exception |
| `POSTED` (period status) | success | Posted |
| `CALCULATED` (period status) | in-progress | Calculated |
| `PROJECTED` (period status) | neutral | Projected |
| `SUSPENDED` (period status) | warning | Suspended |
| `switchedInSegment` true (segment) | in-progress | Year of switch |

## Open questions

- Gap upstream: [Asset Register data beside the profile's copy has no operation](blob:docs/designs/DEP-E02/design.md#L93), marked as Q5
- Q1: [legal entities from the token](blob:docs/designs/DEP-E02/design.md#L26)
- Q2: [category and period as text fields](blob:docs/designs/DEP-E02/design.md#L29)
- Q3: [notice exceptions as a section of the list](blob:docs/designs/DEP-E02/design.md#L31)
- Q4: [roles from the token](blob:docs/designs/DEP-E02/design.md#L91)
- Q5: [current Asset Register data, see the Gap](blob:docs/designs/DEP-E02/design.md#L93)
- Q6: [before and after values as text](blob:docs/designs/DEP-E02/design.md#L95)
- Q7: [lock by a run refused on submission](blob:docs/designs/DEP-E02/design.md#L97)
- Q8: [amend dialog sends only changed values](blob:docs/designs/DEP-E02/design.md#L99)
- Q9: [removal of low-value treatment confirmed](blob:docs/designs/DEP-E02/design.md#L101)
- Q10: [no component for expandable rows](blob:docs/designs/DEP-E02/design.md#L217)
- Q11: [one segment per year in this epic](blob:docs/designs/DEP-E02/design.md#L219)
- Q12: [period statuses as badges](blob:docs/designs/DEP-E02/design.md#L221)
