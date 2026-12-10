---
id: DEP-E01
epic: DEP-E01
# Every story of the epic with a Task on an `app` Target.
stories: [DEP-E01-S01, DEP-E01-S02, DEP-E01-S03, DEP-E01-S04]
# The `app` Targets of those Tasks.
targets: [depreciation-app]
# The kebab-case name of each screen; each has mocks/<screen>.html.
screens: [fiscal-periods, category-parameters, category-parameter-version, account-mapping, account-mapping-version, audit-trail]
---

# DEP-E01 Design proposal: Category parameters, account mapping and periods

On these screens an accountant, a supervisor or an auditor of a legal entity reads the fiscal periods, the versions of the category parameters and of the category account mapping, and the audit trail of every proposal and decision. An accountant or a supervisor proposes a version in a dialog; a supervisor other than the proposer approves or rejects it on the version's page; an auditor sees every screen without any control that changes data. The screens realise DEP-3.2 (screens Category parameters, Account mapping and Audit trail), DEP-8.3 (fiscal periods), DEP-UF-04, DEP-UF-05 and DEP-UF-12 (audit trail part), under the rules DEP-BR-001, DEP-BR-002, DEP-BR-003, DEP-BR-004 and DEP-BR-123.

## Screens

| Screen | Route | Pattern | Stories |
| --- | --- | --- | --- |
| [Fiscal periods](#fiscal-periods) | `/fiscal-periods` | List with filters (design system 5.1; FDS-007, FDS-008, FDS-012) | DEP-E01-S01 |
| [Category parameters](#category-parameters) | `/category-parameters` | List with filters (5.1; FDS-008) and a form dialog with validation (5.3; FDS-009) | DEP-E01-S02 |
| [Category parameter version](#category-parameter-version) | `/category-parameters/<versionId>` | Detail page (5.2; FDS-008), confirmation (5.4; FDS-011) and a form dialog (5.3; FDS-009) | DEP-E01-S02 |
| [Account mapping](#account-mapping) | `/account-mapping` | List with filters (5.1; FDS-008) and a form dialog with validation (5.3; FDS-009) | DEP-E01-S03 |
| [Account mapping version](#account-mapping-version) | `/account-mapping/<versionId>` | Detail page (5.2; FDS-008), confirmation (5.4; FDS-011) and a form dialog (5.3; FDS-009) | DEP-E01-S03 |
| [Audit trail](#audit-trail) | `/audit-trail` | List with filters (5.1; FDS-008) | DEP-E01-S04 |

## Fiscal periods

**Purpose.** An accountant, a supervisor or an auditor checks which fiscal periods of a legal entity are open before proposing a valid-from date. Read only for every role: no control creates or changes a period (DEP-BR-004, DEP-8.3).

**Data.** The legal entity filter offers the legal entities of the user's token (DEP-BR-002).
> **Assumption Q1.** No operation lists the legal entities of a user, so the legal entity choice of every screen offers the entities of the `legalEntities` claim of the user's token (DEP-AD-007), and the first one is chosen when the screen opens.

Period, start date, end date and status come from `depreciation-service#listFiscalPeriods` for the chosen legal entity and fiscal year. Period 13 has no start date and shares the end date of period 12.
> **Assumption Q2.** The response of `depreciation-service#listFiscalPeriods` carries no time of a status change, so the screen shows dates and status only, and the time of a status change (criteria 5 and 6 of DEP-E01-S01) is read in the audit trail, where times are shown in the user's local time. Dates are shown as calendar dates without a time (DEP-BR-123).

**Component tree**

```
ds-page-layout  pageTitle="Fiscal periods"  breadcrumbs="Depreciation › Fiscal periods"
├─ filters
│  ├─ ds-form-field type=select label="Legal entity" required
│  ├─ ds-form-field type=number label="Fiscal year" required
│  └─ ds-button variant=secondary "Apply filters"    → reloads the periods
├─ message   (result count as status; refusal as alert)
└─ content
   └─ section "Periods of fiscal year 2024"
      └─ ds-table caption="Fiscal periods of LE01, fiscal year 2024"  columns: Period (number) · Start date (date) · End date (date) · Status (ds-status-badge) · Postings
```

**States**

| State | Condition | What the user sees |
| --- | --- | --- |
| `ready` | The periods of the chosen year are returned | Twelve periods and period 13 with their dates and status; "In closing" shows postings accepted, "Closed" shows not accepted; the count is announced |
| `loading` | The request is running | Filters stay; the table shows its loading skeleton |
| `load-error` | The request failed | The table shows the problem title and a Retry action in place of the rows |
| `empty` | No period is announced for the year | The table shows its empty message naming the legal entity and year |
| `refused` | The service refuses a legal entity the user is not authorised for | An alert names LE02 and says the user is not authorised; no period is shown |

![Fiscal periods, ready](screens/fiscal-periods--ready.png)
![Fiscal periods, loading](screens/fiscal-periods--loading.png)
![Fiscal periods, load-error](screens/fiscal-periods--load-error.png)
![Fiscal periods, empty](screens/fiscal-periods--empty.png)
![Fiscal periods, refused](screens/fiscal-periods--refused.png)

**Interactions**

| Action | Operation | Outcome |
| --- | --- | --- |
| Apply filters, or change the legal entity | `depreciation-service#listFiscalPeriods` | `loading`, then `ready`, `empty`, `load-error` or `refused`; the filters are kept in the query parameters of the route |
| Retry | `depreciation-service#listFiscalPeriods` | `loading` again |

## Category parameters

**Purpose.** An accountant or a supervisor sees every version of the category parameters of a legal entity and proposes a new one; an auditor reads them. A supervisor opens a proposed version to decide it.

**Data.** Each row comes from `depreciation-service#listCategoryParameterVersions`: category, version, state, method, useful life, declining-balance rate, residual value percentage, low-value eligibility, valid from, valid to (derived by the service from the next approved version), proposer, proposal time, decider and decision time. The dialog sends `depreciation-service#proposeCategoryParameters`. Times are shown in the user's local time (DEP-BR-123). Paging and sorting are server side above 50 rows.
> **Assumption Q3.** `ds-table` has no per-row action, so approve and reject are not offered in the list: a supervisor opens the proposed version (the row's category is a link, `rowActivated`) and decides it on the version page. A component with row actions would let the list decide directly; see the Open question.

> **Assumption Q4.** No operation lists the categories of the Asset Register or the periods of a legal entity, so the category in the filter and in the proposal dialog is a text field with a hint, and an unknown category is refused by the service (`unknown-category`) and shown on the field.

> **Assumption Q5.** The Contract returns users as identifiers, never names, so proposer and decider are shown by identifier; a version taken over at cut-over (`migrated`) shows "Cut-over load" as its proposer and no times.

> **Assumption Q6.** The proposal needs a reason (the Contract requires `reason`, 1 to 500 characters), although the stories do not name it: the dialog has a required "Reason for the proposal" field.

**Component tree**

```
ds-page-layout  pageTitle="Category parameters"  breadcrumbs="Depreciation › Category parameters"
├─ actions
│  └─ ds-button variant=primary "Propose version"    → opens the proposal dialog (accountant, supervisor only)
├─ filters
│  ├─ ds-form-field type=select label="Legal entity" required
│  ├─ ds-form-field type=text label="Category"
│  ├─ ds-form-field type=select label="State"
│  ├─ ds-button variant=secondary "Apply filters"
│  └─ ds-button variant=secondary "Clear filters"    (shown when no version matches)
├─ message   (proposal result as status; refusal of a legal entity as alert)
└─ content
   └─ section "Versions per category"
      └─ ds-table caption="Category parameter versions of LE01"  columns: Category (link) · Version · State (ds-status-badge) · Method · Life (years) · DB rate (%) · Residual (%) · Low value · Valid from · Valid to · Proposed by · Proposed at · Decided by · Decided at
ds-dialog kind=form title="Propose category parameters" confirmLabel="Propose version"
├─ ds-form-field type=text label="Category" required
├─ ds-form-field type=date label="Valid from" required
├─ ds-form-field type=select label="Method" required   options SL, DB, NONE
├─ ds-form-field type=number label="Useful life (years)" required   min 1, max 50
├─ ds-form-field type=number label="Declining-balance rate (%)"
├─ ds-form-field type=number label="Residual value (%)" required   min 0, max 50
├─ ds-form-field type=select label="Low-value eligibility" required
└─ ds-form-field type=textarea label="Reason for the proposal" required
```

**States**

| State | Condition | What the user sees |
| --- | --- | --- |
| `ready` | An accountant or supervisor; versions returned | Every version with validity and state; the primary action "Propose version"; the count announced |
| `loading` | The request is running | Page frame, filters and action stay; the table shows its skeleton |
| `load-error` | The request failed | The table shows the problem title and a Retry action |
| `empty` | The filters match no version | The table's empty message and a "Clear filters" action; the proposal action stays |
| `read-only` | An auditor | The same list and filters; no "Propose version" and no other control that changes data (DEP-BR-004) |
| `forbidden` | The service refuses a legal entity the user is not authorised for | An alert names LE02; no version is shown |
| `propose-form` | The user activated "Propose version" | A form dialog with the eight fields, focus on the first |
| `propose-invalid` | The user submitted values that break DEP-BR-032 | The dialog stays open; each invalid field shows its message in the words of the rule; the number of errors is announced |
| `propose-period-refused` | The service refuses a valid-from date before the earliest open period (`valid-from-before-open-period`) | The message on the "Valid from" field names the date and the start of the earliest open period |
| `propose-unknown-category` | The service refuses a category that is not in the Asset Register's list (`unknown-category`) | The message on the "Category" field names the code |
| `proposed` | The service created the version | The dialog is closed; a status message names the version and says a supervisor other than the proposer must decide; the new row is listed as Proposed |

![Category parameters, ready](screens/category-parameters--ready.png)
![Category parameters, loading](screens/category-parameters--loading.png)
![Category parameters, load-error](screens/category-parameters--load-error.png)
![Category parameters, empty](screens/category-parameters--empty.png)
![Category parameters, read-only](screens/category-parameters--read-only.png)
![Category parameters, forbidden](screens/category-parameters--forbidden.png)
![Category parameters, propose-form](screens/category-parameters--propose-form.png)
![Category parameters, propose-invalid](screens/category-parameters--propose-invalid.png)
![Category parameters, propose-period-refused](screens/category-parameters--propose-period-refused.png)
![Category parameters, propose-unknown-category](screens/category-parameters--propose-unknown-category.png)
![Category parameters, proposed](screens/category-parameters--proposed.png)

**Interactions**

| Action | Operation | Outcome |
| --- | --- | --- |
| Apply filters, Clear filters, change the legal entity | `depreciation-service#listCategoryParameterVersions` | `loading`, then `ready`, `empty`, `load-error` or `forbidden`; filters kept in the query parameters |
| Propose version | none | `propose-form` |
| Propose version (dialog confirm) | `depreciation-service#proposeCategoryParameters` | The confirm button shows loading; then `proposed`, or the dialog stays with `propose-invalid`, `propose-period-refused` or `propose-unknown-category`; a refusal that names no field shows in the page's message slot with the problem title |
| Cancel, Escape | none | The dialog closes without saving; focus returns to "Propose version" |
| Open a version (category link) | none | The route `/category-parameters/<versionId>` |

## Category parameter version

**Purpose.** A supervisor decides a proposed version; every role reads a version with its proposer, decider, times and reasons.

**Data.** The version comes from `depreciation-service#getCategoryParameterVersion`. Approval sends `depreciation-service#approveCategoryParameters`, rejection sends `depreciation-service#rejectCategoryParameters` with a reason. Approve and reject are shown only to a supervisor, only on a version in state Proposed, and not on a version the user proposed (DEP-BR-003); an accountant and an auditor see none.
> **Assumption Q7.** Approving is confirmed in a `ds-dialog` of kind confirmation, because an approved version can never be changed and its approval is published as an event (FDS-011), but the confirm button is `primary` and not `danger`: approving is the intended path, not a destructive action. Rejecting asks for its reason in a form dialog whose confirm button is `danger`.

**Component tree**

```
ds-page-layout  pageTitle="MACH version 3"  breadcrumbs="Depreciation › Category parameters › MACH version 3"  backLink="/category-parameters"
├─ actions   (supervisor, version Proposed, not their own)
│  ├─ ds-button variant=secondary "Reject version"    → opens the reject dialog
│  └─ ds-button variant=primary "Approve version"     → opens the approval confirmation
├─ message   (decision result as status; refusals as alert)
└─ content
   ├─ section "Summary"   state ds-status-badge, legal entity, category, version, valid from, valid to, method, useful life, declining-balance rate, residual value, low-value eligibility
   └─ section "Proposal and decision"   proposed by and at, reason for the proposal, decided by and at, reason for the rejection
ds-dialog kind=confirmation title="Approve category parameters" confirmLabel="Approve version" confirmVariant=primary
ds-dialog kind=form title="Reject category parameters" confirmLabel="Reject version" confirmVariant=danger
└─ ds-form-field type=textarea label="Reason for the rejection" required
```

**States**

| State | Condition | What the user sees |
| --- | --- | --- |
| `proposed` | A supervisor opens another user's Proposed version | Summary, proposal, "Waiting for a supervisor other than the proposer"; Approve version (primary) and Reject version |
| `proposed-own` | A supervisor opens a version they proposed | The same page without Approve and Reject; a status message says another supervisor must decide |
| `proposed-read-only` | An accountant who is not a supervisor, or an auditor, opens a Proposed version | The same page with no decision control |
| `confirm-approve` | The supervisor activated Approve version | A confirmation naming the version, its legal entity, valid-from date and values, and that it can no longer be changed; "Cancel" has initial focus |
| `approving` | The supervisor confirmed | The dialog shows processing and cannot be closed |
| `reject-form` | The supervisor activated Reject version | A form dialog with the required reason, focus in the field |
| `reject-reason-missing` | The supervisor confirmed with no reason | The dialog stays open; the field shows "Enter the reason for the rejection." |
| `refused-valid-from-taken` | The service refused the approval because an approved version has the same valid-from date (`valid-from-taken`) | An alert names the date; the version stays Proposed with its two actions |
| `refused-not-proposed` | The service refused a decision because the version was decided meanwhile (`not-proposed`) | An alert names who decided and when; the page shows the version as decided, without actions |
| `approved` | The approval succeeded | A status message; the badge is Approved with the approver and time; no actions |
| `rejected` | The rejection succeeded | A status message; the badge is Rejected with the rejecter, time and reason; no actions |
| `loading` | The version is loading | Frame and back link stay; both actions are disabled with the reason |
| `load-error` | The request failed | The page shows the problem title and a Retry action |
| `not-found` | The version does not exist or belongs to another legal entity (404) | An alert says so; no data and no action |

![Category parameter version, proposed](screens/category-parameter-version--proposed.png)
![Category parameter version, proposed-own](screens/category-parameter-version--proposed-own.png)
![Category parameter version, proposed-read-only](screens/category-parameter-version--proposed-read-only.png)
![Category parameter version, confirm-approve](screens/category-parameter-version--confirm-approve.png)
![Category parameter version, approving](screens/category-parameter-version--approving.png)
![Category parameter version, reject-form](screens/category-parameter-version--reject-form.png)
![Category parameter version, reject-reason-missing](screens/category-parameter-version--reject-reason-missing.png)
![Category parameter version, refused-valid-from-taken](screens/category-parameter-version--refused-valid-from-taken.png)
![Category parameter version, refused-not-proposed](screens/category-parameter-version--refused-not-proposed.png)
![Category parameter version, approved](screens/category-parameter-version--approved.png)
![Category parameter version, rejected](screens/category-parameter-version--rejected.png)
![Category parameter version, loading](screens/category-parameter-version--loading.png)
![Category parameter version, load-error](screens/category-parameter-version--load-error.png)
![Category parameter version, not-found](screens/category-parameter-version--not-found.png)

**Interactions**

| Action | Operation | Outcome |
| --- | --- | --- |
| Open the page, Retry | `depreciation-service#getCategoryParameterVersion` | `loading`, then `proposed`, `proposed-own`, `proposed-read-only`, `approved`, `rejected`, `load-error` or `not-found` |
| Approve version | none | `confirm-approve` |
| Approve version (dialog confirm) | `depreciation-service#approveCategoryParameters` | `approving`, then `approved`; a refusal closes the dialog and shows `refused-valid-from-taken` or `refused-not-proposed`; a `four-eyes` refusal shows its problem title in the message slot and hides the actions |
| Reject version | none | `reject-form` |
| Reject version (dialog confirm) | `depreciation-service#rejectCategoryParameters` | `rejected`; an empty reason gives `reject-reason-missing`; a `not-proposed` refusal gives `refused-not-proposed` |
| Cancel, Escape | none | The dialog closes; focus returns to the button that opened it |

## Account mapping

**Purpose.** An accountant or a supervisor sees every version of the account mapping of the depreciated categories of a legal entity and proposes a new one; an auditor reads them. A supervisor opens a proposed version to decide it.

**Data.** Each row comes from `depreciation-service#listAccountMappingVersions`: category, version, state, valid-from period, the three accounts each with the date the general ledger confirmed it, proposer, proposal time, decider and decision time. The dialog sends `depreciation-service#proposeAccountMapping`. The identifiers of users, the cut-over display, the text fields for category and period, the reason, and the decision on the version page follow Q3 to Q6 of the Category parameters screen. A version taken over at cut-over has no confirmation date: its accounts read "cut-over load" instead.

**Component tree**

```
ds-page-layout  pageTitle="Account mapping"  breadcrumbs="Depreciation › Account mapping"
├─ actions
│  └─ ds-button variant=primary "Propose version"    → opens the proposal dialog (accountant, supervisor only)
├─ filters   Legal entity, Category, State, "Apply filters", "Clear filters" (as Category parameters)
├─ message   (proposal result as status; refusal of a legal entity as alert)
└─ content
   └─ section "Versions per depreciated category"
      └─ ds-table caption="Account mapping versions of LE01"  columns: Category (link) · Version · State (ds-status-badge) · Valid from period · Depreciation expense account · Accumulated depreciation account · Disposal clearing account · Proposed by · Proposed at · Decided by · Decided at
ds-dialog kind=form title="Propose account mapping" confirmLabel="Propose version"
├─ ds-form-field type=text label="Category" required
├─ ds-form-field type=text label="Valid from period" required
├─ ds-form-field type=text label="Depreciation expense account" required
├─ ds-form-field type=text label="Accumulated depreciation account" required
├─ ds-form-field type=text label="Disposal clearing account" required
└─ ds-form-field type=textarea label="Reason for the proposal" required
```

**States**

| State | Condition | What the user sees |
| --- | --- | --- |
| `ready` | An accountant or supervisor; versions returned | Every version with period, accounts, confirmation dates and state; the primary action "Propose version" |
| `loading` | The request is running | Page frame, filters and action stay; the table shows its skeleton |
| `load-error` | The request failed | The table shows the problem title and a Retry action |
| `empty` | The filters match no version | The table's empty message and a "Clear filters" action |
| `read-only` | An auditor | The same list; no control that changes data |
| `forbidden` | The service refuses a legal entity the user is not authorised for | An alert names LE02; no version is shown |
| `propose-form` | The user activated "Propose version" | A form dialog with the six fields |
| `propose-account-refused` | The general ledger does not confirm an account as valid and postable (`account-not-postable`) | The message on the field of that account names it |
| `propose-category-refused` | The category is not depreciated (`category-not-depreciated`) | The message on the "Category" field says its method is NONE and it has no mapping |
| `propose-period-refused` | The valid-from period is before the earliest open period (`valid-from-before-open-period`) | The message on the "Valid from period" field names both periods |
| `proposed` | The service created the version | The dialog is closed; a status message names the version and the confirmation date; the new row is listed as Proposed |

![Account mapping, ready](screens/account-mapping--ready.png)
![Account mapping, loading](screens/account-mapping--loading.png)
![Account mapping, load-error](screens/account-mapping--load-error.png)
![Account mapping, empty](screens/account-mapping--empty.png)
![Account mapping, read-only](screens/account-mapping--read-only.png)
![Account mapping, forbidden](screens/account-mapping--forbidden.png)
![Account mapping, propose-form](screens/account-mapping--propose-form.png)
![Account mapping, propose-account-refused](screens/account-mapping--propose-account-refused.png)
![Account mapping, propose-category-refused](screens/account-mapping--propose-category-refused.png)
![Account mapping, propose-period-refused](screens/account-mapping--propose-period-refused.png)
![Account mapping, proposed](screens/account-mapping--proposed.png)

**Interactions**

| Action | Operation | Outcome |
| --- | --- | --- |
| Apply filters, Clear filters, change the legal entity | `depreciation-service#listAccountMappingVersions` | `loading`, then `ready`, `empty`, `load-error` or `forbidden` |
| Propose version | none | `propose-form` |
| Propose version (dialog confirm) | `depreciation-service#proposeAccountMapping` | The confirm button shows loading; then `proposed`, or the dialog stays with `propose-account-refused`, `propose-category-refused` or `propose-period-refused` |
| Cancel, Escape | none | The dialog closes without saving |
| Open a version (category link) | none | The route `/account-mapping/<versionId>` |

## Account mapping version

**Purpose.** A supervisor decides a proposed version of the account mapping; every role reads a version with its accounts, confirmation dates, proposer, decider, times and reasons.

**Data.** The version comes from `depreciation-service#getAccountMappingVersion`. Approval sends `depreciation-service#approveAccountMapping`, rejection sends `depreciation-service#rejectAccountMapping` with a reason. Who sees approve and reject, and how they are confirmed, is as on the Category parameter version screen (Q7).

**Component tree**

```
ds-page-layout  pageTitle="VEHI account mapping version 2"  breadcrumbs="Depreciation › Account mapping › VEHI version 2"  backLink="/account-mapping"
├─ actions   (supervisor, version Proposed, not their own)
│  ├─ ds-button variant=secondary "Reject version"
│  └─ ds-button variant=primary "Approve version"
├─ message
└─ content
   ├─ section "Summary"   state ds-status-badge, legal entity, category, version, valid from period, the three accounts each with its confirmation date
   └─ section "Proposal and decision"
ds-dialog kind=confirmation title="Approve account mapping" confirmLabel="Approve version" confirmVariant=primary
ds-dialog kind=form title="Reject account mapping" confirmLabel="Reject version" confirmVariant=danger
└─ ds-form-field type=textarea label="Reason for the rejection" required
```

**States**

| State | Condition | What the user sees |
| --- | --- | --- |
| `proposed` | A supervisor opens another user's Proposed version | Summary, proposal; Approve version and Reject version |
| `proposed-own` | A supervisor opens a version they proposed | No decision control; a status message says another supervisor must decide |
| `proposed-read-only` | An accountant who is not a supervisor, or an auditor | No decision control |
| `confirm-approve` | The supervisor activated Approve version | A confirmation naming the category, legal entity, period and the three accounts |
| `approving` | The supervisor confirmed | The dialog shows processing |
| `reject-form` | The supervisor activated Reject version | A form dialog with the required reason |
| `reject-reason-missing` | Confirmed with no reason | "Enter the reason for the rejection." on the field |
| `refused-valid-from-taken` | An approved version already starts in the same period (`valid-from-taken`) | An alert names the period; the version stays Proposed |
| `refused-not-proposed` | The version was decided meanwhile (`not-proposed`) | An alert names who decided and when; no actions |
| `approved` | The approval succeeded | A status message; the badge is Approved with the approver and time |
| `rejected` | The rejection succeeded | A status message; the badge is Rejected with the reason |
| `loading` | The version is loading | Both actions disabled with the reason |
| `load-error` | The request failed | The problem title and a Retry action |
| `not-found` | The version does not exist or belongs to another legal entity | An alert says so |

![Account mapping version, proposed](screens/account-mapping-version--proposed.png)
![Account mapping version, proposed-own](screens/account-mapping-version--proposed-own.png)
![Account mapping version, proposed-read-only](screens/account-mapping-version--proposed-read-only.png)
![Account mapping version, confirm-approve](screens/account-mapping-version--confirm-approve.png)
![Account mapping version, approving](screens/account-mapping-version--approving.png)
![Account mapping version, reject-form](screens/account-mapping-version--reject-form.png)
![Account mapping version, reject-reason-missing](screens/account-mapping-version--reject-reason-missing.png)
![Account mapping version, refused-valid-from-taken](screens/account-mapping-version--refused-valid-from-taken.png)
![Account mapping version, refused-not-proposed](screens/account-mapping-version--refused-not-proposed.png)
![Account mapping version, approved](screens/account-mapping-version--approved.png)
![Account mapping version, rejected](screens/account-mapping-version--rejected.png)
![Account mapping version, loading](screens/account-mapping-version--loading.png)
![Account mapping version, load-error](screens/account-mapping-version--load-error.png)
![Account mapping version, not-found](screens/account-mapping-version--not-found.png)

**Interactions**

| Action | Operation | Outcome |
| --- | --- | --- |
| Open the page, Retry | `depreciation-service#getAccountMappingVersion` | `loading`, then `proposed`, `proposed-own`, `proposed-read-only`, `approved`, `rejected`, `load-error` or `not-found` |
| Approve version | none | `confirm-approve` |
| Approve version (dialog confirm) | `depreciation-service#approveAccountMapping` | `approving`, then `approved`; a refusal gives `refused-valid-from-taken` or `refused-not-proposed`; a `four-eyes` refusal shows its problem title in the message slot |
| Reject version | none | `reject-form` |
| Reject version (dialog confirm) | `depreciation-service#rejectAccountMapping` | `rejected`; an empty reason gives `reject-reason-missing`; a `not-proposed` refusal gives `refused-not-proposed` |
| Cancel, Escape | none | The dialog closes; focus returns to the button that opened it |

## Audit trail

**Purpose.** Every role reads who changed what and when for the legal entities it is authorised for. Nothing on this screen changes data, for any role (DEP-BR-004, DEP-BR-118).

**Data.** Records come from `depreciation-service#listAuditRecords`, latest first: time, object type, object, user, function, before and after values. Filters: object type, object, user, function, and a time range. Times are shown in the user's local time (DEP-BR-123).
> **Assumption Q8.** Before and after values are objects; each is shown as one line of text, the state first and then the fields that changed, such as "State REJECTED; reason: ...", and not as a nested table.

> **Assumption Q9.** `ds-form-field` has no date-and-time input, so the time range is two date fields, "From date" from the start of that day and "To date" to the end of that day in the user's local time, sent as the date-times of the Contract. A date-and-time filter would be the alternative; see the Open question.

**Component tree**

```
ds-page-layout  pageTitle="Audit trail"  breadcrumbs="Depreciation › Audit trail"
├─ filters
│  ├─ ds-form-field type=select label="Legal entity" required
│  ├─ ds-form-field type=select label="Object type"
│  ├─ ds-form-field type=text label="Object"
│  ├─ ds-form-field type=text label="User"
│  ├─ ds-form-field type=text label="Function"
│  ├─ ds-form-field type=date label="From date"
│  ├─ ds-form-field type=date label="To date"
│  ├─ ds-button variant=secondary "Apply filters"
│  └─ ds-button variant=secondary "Clear filters"    (shown when filters are set)
├─ message   (result count as status; refusal as alert)
└─ content
   └─ section "Recorded changes"
      └─ ds-table caption="Audit records of LE01, latest first"  columns: Time · Object type · Object · User · Function · Before · After
```

**States**

| State | Condition | What the user sees |
| --- | --- | --- |
| `ready` | Records returned, no filter beyond the legal entity | Records latest first; the count announced |
| `filtered` | Several filters are set | Only the records that match all of them, "Clear filters" shown |
| `loading` | The request is running | Filters stay; the table shows its skeleton |
| `load-error` | The request failed | The table shows the problem title and a Retry action |
| `empty` | No record matches | The table's empty message and "Clear filters" |
| `forbidden` | The service refuses a legal entity the user is not authorised for | An alert names LE02; no record is shown |

![Audit trail, ready](screens/audit-trail--ready.png)
![Audit trail, filtered](screens/audit-trail--filtered.png)
![Audit trail, loading](screens/audit-trail--loading.png)
![Audit trail, load-error](screens/audit-trail--load-error.png)
![Audit trail, empty](screens/audit-trail--empty.png)
![Audit trail, forbidden](screens/audit-trail--forbidden.png)

**Interactions**

| Action | Operation | Outcome |
| --- | --- | --- |
| Apply filters, Clear filters, change the legal entity | `depreciation-service#listAuditRecords` | `loading`, then `ready`, `filtered`, `empty`, `load-error` or `forbidden`; filters kept in the query parameters |
| Retry | `depreciation-service#listAuditRecords` | `loading` again |

## Badge mapping

| Value | Kind | Label |
| --- | --- | --- |
| `OPEN` (period status) | in-progress | Open |
| `CLOSING` (period status) | warning | In closing |
| `CLOSED` (period status) | neutral | Closed |
| `PROPOSED` (version state) | in-progress | Proposed |
| `APPROVED` (version state) | success | Approved |
| `REJECTED` (version state) | error | Rejected |

## Open questions

- Q1: [legal entities from the token](blob:docs/designs/DEP-E01/design.md#L32)
- Q2: [no time of a status change on the periods](blob:docs/designs/DEP-E01/design.md#L35)
- Q3: [no component for row actions](blob:docs/designs/DEP-E01/design.md#L79)
- Q4: [category and period as text fields](blob:docs/designs/DEP-E01/design.md#L81)
- Q5: [users by identifier, cut-over display](blob:docs/designs/DEP-E01/design.md#L83)
- Q6: [reason of a proposal](blob:docs/designs/DEP-E01/design.md#L85)
- Q7: [approval confirmed with a primary button](blob:docs/designs/DEP-E01/design.md#L157)
- Q8: [before and after values as text](blob:docs/designs/DEP-E01/design.md#L356)
- Q9: [no component for a date-and-time filter](blob:docs/designs/DEP-E01/design.md#L358)
