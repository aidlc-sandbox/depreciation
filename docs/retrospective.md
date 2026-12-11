---
id: DEP-RETRO
product: 08e59f12fe1c3bae4e8a3599d7e87c5d7bef7b29
reference: aidlc-sandbox/reference@v0.6.0
findings:
  - id: DEP-F01
    kind: friction
    evidence:
      - "denials:48525287358/transcript-architecture-DEP-1"
      - "denials:48540656994/transcript-stories-DEP-E01-1"
      - "denials:48543483288/transcript-design-DEP-E01-1"
      - "denials:48545844453/transcript-code-DEP-E01-S01-1"
      - "denials:48546396848/transcript-code-DEP-E01-S01-1"
      - "denials:48545844453/transcript-amendment-architecture-depreciation-service-1-1"
      - "denials:48549948460/transcript-code-DEP-E01-S01-1"
      - "denials:48562679613/transcript-code-DEP-E01-S01-1"
      - "denials:48595885275/transcript-code-DEP-E01-S02-1"
      - "denials:48605088599/transcript-code-DEP-E01-S02-1"
      - "denials:48605928009/transcript-code-DEP-E01-S03-1"
      - "denials:48616471038/transcript-code-DEP-E01-S04-1"
      - "denials:48616975241/transcript-code-DEP-E01-S03-1"
      - "denials:48659521302/transcript-code-DEP-E01-S04-1"
    cause: instruction-file
    target: { repository: aidlc-sandbox/aidlc, path: product/AGENTS.md }
    improvement: DEP-I01
  - id: DEP-F02
    kind: friction
    evidence:
      - "denials:48546396848/transcript-code-DEP-E01-S01-1"
      - "denials:48605088599/transcript-code-DEP-E01-S02-1"
      - "denials:48616975241/transcript-code-DEP-E01-S03-1"
      - "denials:48659521302/transcript-code-DEP-E01-S04-1"
    cause: workflow
    improvement: DEP-I02
  - id: DEP-F03
    kind: friction
    evidence:
      - "denials:48545844453/transcript-code-DEP-E01-S01-1"
      - "red-draft:7586459787"
      - "review:6280122412"
      - "denials:48549948460/transcript-code-DEP-E01-S01-1"
      - "red-draft:7586750068"
      - "review:6281245901"
    cause: none
  - id: DEP-F04
    kind: friction
    evidence:
      - "red-draft:7586459787"
      - "review:6280122412"
    cause: missing-check
    improvement: DEP-I03
  - id: DEP-F05
    kind: friction
    evidence:
      - "red-draft:7586354980"
      - "red-draft:7586459787"
      - "review:6280122412"
      - "red-draft:7586750068"
      - "review:6281245901"
    cause: workflow
    improvement: DEP-I04
  - id: DEP-F06
    kind: friction
    evidence:
      - "red-draft:7586354980"
      - "review:6280122846"
    cause: devkit
    target: { repository: aidlc-sandbox/reference, path: devkit/app-template/jest.config.js }
    improvement: DEP-I05
  - id: DEP-F07
    kind: friction
    evidence:
      - "gap:aidlc-sandbox/depreciation-service#1:architecture:depreciation-service"
    cause: agent-definition
    target: { repository: aidlc-sandbox/aidlc, path: product/agents/architecture.md }
    improvement: DEP-I06
  - id: DEP-F08
    kind: missed-by-gate
    breaks: { artifact: docs/contracts/depreciation-service/asyncapi.yaml, rule: INT-016 }
    cause: agent-definition
    target: { repository: aidlc-sandbox/aidlc, path: product/agents/architecture.md }
    improvement: DEP-I06
---

# Retrospective of the Run DEP

The Run delivered the epic DEP-E01 through 15 Work items. The document Stages (Planning,
Architecture, Stories, Design and the Amendment) all passed their Gates on the first pass, and so
did eight of the ten code Work items, counting the two that followed the changed Contract. The evidence pack holds 21 events: 14 sets of refused tool
calls, 3 red drafts, 3 requests for changes and 1 Gap. Seven Findings explain them, an eighth
reports a defect the Architecture Gate approved, and six Improvements are proposed. Most of the
causes are in how the Agents' shell is set up and explained: the Product instruction file, the
adapter's sandbox and the red-draft comment. The rest are one Devkit default and one missing read
in an Agent definition, which explains both the Gap and the defect. One Finding is already
corrected on `main`. Auditing the approved Artifacts against their Skills' self-checks and the
Standards rules they cite found one defect that a Gate approved. The Contract on `main` still
names nine fields of Catalog messages differently from the integration specifications that
publish them, against INT-016 (DEP-F08).

## Findings

### DEP-F01 · Agents use the shell to read, edit and filter, and 99 such command lines were refused

**Kind:** friction · **Cause:** Instruction file · **Target:** `product/AGENTS.md` ·
**Improvement:** [DEP-I01](#dep-i01--name-the-shell-forms-that-are-refused-and-what-to-use-instead)

**Evidence:** every Agent that ran, in 14 executions:
[architecture](https://github.com/aidlc-sandbox/depreciation/actions/runs/48525287358) (1 refused call),
[stories](https://github.com/aidlc-sandbox/depreciation/actions/runs/48540656994) (4),
[design](https://github.com/aidlc-sandbox/depreciation/actions/runs/48543483288) (4),
[the Amendment](https://github.com/aidlc-sandbox/depreciation/actions/runs/48545844453) (2),
code-service on
[DEP-E01-S01](https://github.com/aidlc-sandbox/depreciation/actions/runs/48545844453) (18), its
[first](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48549948460) (4) and
[second](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48562679613) (2) Revisions,
[DEP-E01-S02](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48595885275) (11),
[DEP-E01-S03](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48605928009) (11) and
[DEP-E01-S04](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48616471038) (10);
code-app on
[DEP-E01-S01](https://github.com/aidlc-sandbox/depreciation/actions/runs/48546396848) (11),
[DEP-E01-S02](https://github.com/aidlc-sandbox/depreciation-app/actions/runs/48605088599) (9),
[DEP-E01-S03](https://github.com/aidlc-sandbox/depreciation-app/actions/runs/48616975241) (5) and
[DEP-E01-S04](https://github.com/aidlc-sandbox/depreciation-app/actions/runs/48659521302) (7).

**Chain of causes:** All 99 refused calls are command lines that no Skill writes. Every Skill
gives one whole `node`, `./mvnw` or `npm` command, and every Agent definition's `commands` lists
those. The transcripts show four kinds of refused call:

- reading and searching through the shell, chained or looped: `cd … ; cat … | sed -n …`,
  `for f in …; do cat "$f"; done`, `ls ~/.m2/… | grep …`;
- changing files through the shell: `mkdir -p`, `cat > … <<'EOF'`, `sed -i`, `python3 - <<…`,
  `mv`;
- filtering or saving a build's output: `./mvnw … verify 2>&1 | grep -E "…"`,
  `npm run lint > $TMPDIR/lint.txt`, `until grep -q BUILD …; do sleep 3; done`;
- commands no definition allows: `java -version`, `npx prettier`, `npx tsc`, `pkill -f jest`,
  and `gh pr view` in the Amendment.

Each was refused by the CLI ("contains multiple operations", "A variable in this command can't be
checked", "changes directory before running a version-control command", "needs approval"). Each
time, the Agent then did the same thing with Read, Grep, Edit or one allowed command. No Work
item failed because of a refusal, but every one cost a turn. The largest executions ran 214 and
207 turns, and the Product has since raised the code Agents' limit from 200 to 300.

The Agents did this because of how `product/AGENTS.md` states the rule, under "Your tools". It
says to use the file tools and to run "one whole command line per call … with nothing before it
or chained after it". It names neither the forms the Agents actually reach for nor what to use
instead: for example, that Write creates missing folders, so no `mkdir` is needed, or that a long
output can be searched with Grep rather than piped. The CLI also lets some of these forms through:
read-only pipelines such as `find … | sort` or `npm test … | tail -60` ran. So an Agent finds that
the shell works for reading, and keeps reaching for it until a line is refused. `product/AGENTS.md`
has not changed since the Run began (it is not in the Product diff).

> **Assumption Q1.** The cause is the instruction file, which states the rule but not its
> concrete forms and their replacements. The alternative is the adapter
> (`product/scripts/core/claude-code-flags.ts`): if it could turn off the CLI's own
> auto-approval of read-only shell commands, every shell read would be refused consistently, and
> Agents would stop learning that some of them work.

### DEP-F02 · `npm run lint` cannot pass in a code-app Agent's run: prettier cannot read files the CLI's sandbox plants

**Kind:** friction · **Cause:** Workflow ·
**Improvement:** [DEP-I02](#dep-i02--let-the-apps-format-check-pass-in-the-agents-shell)

**Evidence:** code-app on
[DEP-E01-S01](https://github.com/aidlc-sandbox/depreciation/actions/runs/48546396848) (`npm run lint > $TMPDIR/lint.txt`,
`npx prettier --check src`),
[DEP-E01-S02](https://github.com/aidlc-sandbox/depreciation-app/actions/runs/48605088599) (`npx prettier --write src/app/features …`),
[DEP-E01-S03](https://github.com/aidlc-sandbox/depreciation-app/actions/runs/48616975241) (`npm run lint 2>&1 | grep -v 'EACCES\|Unable to read'`) and
[DEP-E01-S04](https://github.com/aidlc-sandbox/depreciation-app/actions/runs/48659521302) (the same, and `npm run format:check | grep …`):
each refused while the Agent tried to get past a lint that always failed.

**Chain of causes:** The `code-app` Skill (step 8 and its self-check) asks for `npm run lint` to
pass in the Agent's run, and step 8 says to run `npm run format` when only the format check fails.
In the Devkit's app template, `lint` ends with `prettier --check .`, and `format` is
`prettier --write .`. In the Agent's shell, the CLI's sandbox plants files at the root of the
working tree that the Agent's user cannot read (`.bash_profile`, `.bashrc`, `.gitconfig`,
`.profile`, `.zshrc`, …; `git status` lists them as untracked in the transcripts). Prettier stops
on each of them with `EACCES`, so `npm run lint` and `npm run format` exit 2 whatever the code
is. The Agent therefore never sees a real result for the format check. In every app execution it
tried to filter the `EACCES` lines out, or to run prettier on its own folders through `npx`, and
the CLI refused each attempt (DEP-F01 explains why such lines are refused). The adapter already
works around the same sandbox for a service: `claude-code-flags.ts` sets `GIT_COMMON_DIR`
because the CLI plants `.git/commondir`. Nothing does the same for the files planted in the
working tree. The CI overlay has no planted files, so the app's checks passed there. This is not
corrected on `main` (none of these files is in the Product diff).

> **Assumption Q2.** The cause is the adapter (a workflow defect): the sandbox it chose plants the
> files, and it gives the app's build no way past them. The alternative is the Devkit: list those
> file names in `devkit/app-template/.prettierignore`. That would fix it for apps provisioned from
> now on, but it would write the adapter's sandbox into every application.

### DEP-F03 · The service's formatter and container tests could not run in the Agent's shell (corrected since)

**Kind:** friction · **Cause:** none (corrected on `main` after the events)

**Evidence:**
[the DEP-E01-S01 proposal](https://github.com/aidlc-sandbox/depreciation/actions/runs/48545844453):
`./mvnw -B -ntp spotless:apply` failed, and `docker ps`, `java -version` and a copy of the
project to `$TMPDIR/fmt` were refused;
[red-draft:7586459787](https://github.com/aidlc-sandbox/depreciation-service/pull/1#issuecomment-7586459787):
`checks / devkit` found the tests unformatted;
[review:6280122412](https://github.com/aidlc-sandbox/depreciation-service/pull/1#pullrequestreview-6280122412):
the Tech Lead asked for `mvn spotless:apply`;
[Revision 1](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48549948460):
`spotless:apply` failed again, and the Agent's copies to a scratch folder were refused, so it
wrapped lines by hand;
[red-draft:7586750068](https://github.com/aidlc-sandbox/depreciation-service/pull/1#issuecomment-7586750068):
five files were still unformatted;
[review:6281245901](https://github.com/aidlc-sandbox/depreciation-service/pull/1#pullrequestreview-6281245901):
the Tech Lead asked again for `spotless:apply`, "do not wrap lines by hand".

**Chain of causes:** The `code-service` Skill (step 7) asks the Agent to run `./mvnw -B -ntp verify`,
and to run `spotless:apply` when the formatter check fails. Under the Product commits `d1b2f04`
and `4d1bf6e`, the CLI's sandbox planted `.git/commondir` holding `.`. Spotless read that as an
empty file and failed with `Empty 'commondir' file` before formatting anything. The same scrub
also hid the runner's Docker socket, so the Dev Services tests could not start ("Cannot connect to
the Docker daemon"). The Agent could not format, and it could not run the integration tests. It
said so in its body, as the Skill asks. It then probed the environment and tried to run the
formatter on a copy of the project, and the CLI refused both. The result was two red drafts, two
requests for changes and a Revision spent wrapping lines by hand. Both causes were corrected
before the second Revision. In the Product diff, `product/scripts/core/claude-code-flags.ts` now
sets `GIT_COMMON_DIR`, and `.github/workflows/agent.yml` starts a rootless Podman engine for a
service's build. Under `7b042e5`, the
[second Revision](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48562679613)
ran `spotless:apply` and `verify` to the end (49 tests). No change is left to propose.

### DEP-F04 · An edit dropped a line break in `deploy/base/kustomization.yaml`, and nothing in the Agent's run builds the overlays

**Kind:** friction · **Cause:** Missing check ·
**Improvement:** [DEP-I03](#dep-i03--build-the-deployment-overlays-in-a-services-self-check)

**Evidence:** [red-draft:7586459787](https://github.com/aidlc-sandbox/depreciation-service/pull/1#issuecomment-7586459787):
`checks / deployment` failed;
[review:6280122412](https://github.com/aidlc-sandbox/depreciation-service/pull/1#pullrequestreview-6280122412):
the Tech Lead's line comment says `options:` was glued to `FISCAL_CALENDAR_URL=http://fiscal-calendar`,
so `kustomize build deploy/overlays/dev` failed.

**Chain of causes:** On DEP-E01-S01, the Agent first added three settings to the
`configMapGenerator` literals with Edit, then removed two of them with a second Edit. That second
Edit had an `old_string` beginning with a line break and an empty `new_string`. According to the
transcript's patch, the Edit tool also removed the line break that followed, which joined the
kept literal and `    options:` on one line. The Agent did not read the file back. Its
self-check had nothing to catch the error either: the `code-service` self-check runs
`./mvnw -B -ntp verify` and `target-checks.ts self-check`, and neither looks at `deploy/`.
`kustomize` is not among the Agent's `commands`. The only check that builds the overlays is
`checks / deployment` in the CI overlay, after the draft is published. The first Revision put the
line break back.

> **Assumption Q3.** The cause is a missing deterministic check: the Agent's own self-check
> should build the overlays, as `checks / deployment` does. The alternative is the `code-service`
> Skill: ask the Agent to read back, after each Edit, every file it changed under `deploy/`. That
> is cheaper, but it relies on the Agent noticing a join inside a long line.

### DEP-F05 · The red-draft comment reports a check that was skipped as failed, with "No output was kept"

**Kind:** friction · **Cause:** Workflow ·
**Improvement:** [DEP-I04](#dep-i04--say-skipped-not-failed-for-a-check-whose-prerequisite-failed)

**Evidence:** [red-draft:7586354980](https://github.com/aidlc-sandbox/depreciation-app/pull/1#issuecomment-7586354980),
[red-draft:7586459787](https://github.com/aidlc-sandbox/depreciation-service/pull/1#issuecomment-7586459787) and
[red-draft:7586750068](https://github.com/aidlc-sandbox/depreciation-service/pull/1#issuecomment-7586750068)
each list `checks / operations` as failed;
[review:6280122412](https://github.com/aidlc-sandbox/depreciation-service/pull/1#pullrequestreview-6280122412):
"`checks / operations` is reported failed as well: … make sure every check of the CI overlay passes";
[review:6281245901](https://github.com/aidlc-sandbox/depreciation-service/pull/1#pullrequestreview-6281245901):
"`checks / operations` was skipped only because `devkit` failed".

**Chain of causes:** In `.github/workflows/target-checks.yml`, `operations` needs `devkit`, so
when `devkit` fails, `operations` is skipped. `failedChecks` in
`product/scripts/core/code-work.ts` counts any result other than `success` as failed, "a
cancelled or skipped check included, since it is required". That is right for the verdict. But
`redDraftComment` then lists the skipped check as one more failure, with "No output was kept:
read the job in the run". In all three red drafts, `operations` was only skipped: both Targets
failed in `devkit` first, and for an app, `operations` has nothing to check at all. The comment
misled its readers. The Tech Lead's first review asked the service's Agent to make `operations`
pass as well. Both Agents' first Revisions spent effort looking for a cause and then answered
that they could not confirm it: the service's reply found "no cause beyond the two above", and
the app's reply said it "could not read why it failed". Only the second review explained the
skip. This is not corrected on `main` (neither file is in the Product diff).

### DEP-F06 · The app's first page test exceeded Jest's 5-second default timeout in CI

**Kind:** friction · **Cause:** Devkit · **Target:** `devkit/app-template/jest.config.js` ·
**Improvement:** [DEP-I05](#dep-i05--give-the-app-templates-tests-a-timeout-that-a-page-spec-can-meet)

**Evidence:** [red-draft:7586354980](https://github.com/aidlc-sandbox/depreciation-app/pull/1#issuecomment-7586354980):
`checks / devkit` failed;
[review:6280122846](https://github.com/aidlc-sandbox/depreciation-app/pull/1#pullrequestreview-6280122846):
"the first test of the suite exceeds Jest's 5000 ms timeout in CI … since it pays for compiling
the component".

**Chain of causes:** The first test of `fiscal-periods.page.spec.ts` compiles the page and its
`ds-` components. In the Agent's own run, that test already failed twice with "Exceeded timeout of
5000 ms for a test" (9.9 s and 11.7 s). The Agent reshaped the spec until the test passed on its
runner, but with almost no margin: on the CI runner it timed out again. The Devkit's
`devkit/app-template/jest.config.js` sets no `testTimeout`, so every page spec runs under Jest's
5000 ms default. The `code-app` Skill forbids the Agent to change the test configuration, so the
Revision could only put `jest.setTimeout(60000)` in the spec itself. The same cost came back on
DEP-E01-S02, whose page spec took 121 s in the Agent's run. The Reference pin is still `v0.6.0`,
so nothing has corrected this.

> **Assumption Q4.** The cause is the Devkit's default, which every page spec of every app
> meets. The alternative is the `test-first` or `code-app` Skill: ask that a page spec compile its
> page once, in a `beforeAll` with `compileComponents()`. That would shorten the first test, but
> it leaves the limit at 5 s on a shared runner.

### DEP-F07 · The Contract's consumed `FiscalPeriodStatusChanged` named its fields differently from the Fiscal Calendar

**Kind:** friction · **Cause:** Agent definition · **Target:** `product/agents/architecture.md` ·
**Improvement:** [DEP-I06](#dep-i06--let-the-architecture-agent-read-the-catalogs-integration-specifications)

**Evidence:** [the Gap on Contract depreciation-service](https://github.com/aidlc-sandbox/depreciation-service/pull/1):
the Contract's payload said `period`, `status` and `previousStatus`, while the Fiscal Calendar
publishes `periodNumber`, `oldStatus`, `newStatus` and `changedAt`. The Amendment,
[aidlc-sandbox/depreciation#6](https://github.com/aidlc-sandbox/depreciation/pull/6), corrected
it, and a changed-Contract Work item followed on each Target.

**Chain of causes:** The `contract` Skill (step 3) asks the Architecture Agent to give every
consumed event a payload schema. The architecture Agent definition reads only
`catalog.capabilities`. The `capabilities.md` of `fiscal-calendar` names the event and its topic,
but not its fields; those are in the entry's `integration.md` (its section on
`calendar.period-events.v1`), which `catalog.integration` would have put in the view. The Agent
therefore invented the field names. It said so in its Open question Q3, "Are the message fields
of the three Catalog services right?", and proposed the alternative "Give the Architecture Stage
the three integration specifications". The Architect approved with that assumption. The service's
Agent, which reads the approved entries' `integration.md`, found the mismatch on its first story.
The Amendment corrected only the message the Gap named. The same assumption still stands on
`main` for the messages of `asset-register` and `ledger-postings`, and nine of their fields are
wrong: DEP-F08 lists them.

> **Assumption Q5.** The cause is the Agent definition's `reads`: without the integration
> specifications, no Skill wording could have produced the right fields. The alternative is the
> Gate: tell the Architect not to approve a Contract whose consumed payloads rest on an Open
> question about a Catalog entry's fields. That would still have left the Agent unable to answer
> the question.

### DEP-F08 · The Contract on `main` still names nine fields of Asset Register and Ledger Postings messages differently from their integration specifications

**Kind:** missed by the Gate · **Breaks:** the Contract `depreciation-service`
(`docs/contracts/depreciation-service/asyncapi.yaml`) against INT-016, "A microservice shall
consume another microservice only through the operations, events and commands of that service's
published integration specification" · **Cause:** Agent definition · **Target:**
`product/agents/architecture.md` ·
**Improvement:** [DEP-I06](#dep-i06--let-the-architecture-agent-read-the-catalogs-integration-specifications)

**The audit:** every consumed and sent Catalog message of the Contract on `main`, checked field by
field against section 4 or 5 of its entry's `integration.md` at `v0.6.0`:

| Message | The Contract says | The integration specification publishes | Contract line |
| --- | --- | --- | --- |
| `AssetCostAdjusted`, consumed | `adjustmentAmount`, required | `deltaAmount` (`asset-register`, section 4) | [892](blob:docs/contracts/depreciation-service/asyncapi.yaml#L892) |
| `AssetTakenOutOfUse`, consumed | `outOfUseDate`, required | `date`, the first day out of use | [920](blob:docs/contracts/depreciation-service/asyncapi.yaml#L920) |
| `AssetReturnedToUse`, consumed | `returnToUseDate`, required | `date`, the first day back in use | [944](blob:docs/contracts/depreciation-service/asyncapi.yaml#L944) |
| `AssetTransferred`, consumed | `costCentre`, the new cost centre | `newCostCentre`, next to `previousCostCentre` | [997](blob:docs/contracts/depreciation-service/asyncapi.yaml#L997) |
| `AssetTransferred`, consumed | `location`, the new location | `newLocation`, next to `previousLocation` | [1000](blob:docs/contracts/depreciation-service/asyncapi.yaml#L1000) |
| `PostingBatchRequested`, sent | `period` | `periodNumber` (`ledger-postings`, section 4) | [795](blob:docs/contracts/depreciation-service/asyncapi.yaml#L795) |
| `PostingBatchRequested`, sent | `currency` on the batch, required, and none on a line | `lines[].currency` on each line, and none on the batch | [806](blob:docs/contracts/depreciation-service/asyncapi.yaml#L806) |
| `PostingBatchRequested`, sent | `lines[].account`, required | `lines[].accountCode` | [818](blob:docs/contracts/depreciation-service/asyncapi.yaml#L818) |
| `PostingBatchRejected`, consumed | `lineReasons[].reasonCodes`, required | `lineReasons[].reasons` (`ledger-postings`, section 5) | [1097](blob:docs/contracts/depreciation-service/asyncapi.yaml#L1097) |

`PostingBatchRejected` also lacks `batchReasons`, where Ledger Postings puts the reasons that
concern the whole batch (`PERIOD_CLOSED`, `BATCH_UNBALANCED`, `BATCH_ID_REUSED`, ...). As the
Contract stands, a batch rejected for a closed period reaches Depreciation with no reason it
reads. The other messages match: `AssetCapitalised`, `AssetDisposed`, `PostingBatchAccepted`,
and `FiscalPeriodStatusChanged` as the Amendment corrected it. The Asset Register's `revision`,
which every asset event carries, is declared on none of them, which INT-015 allows a consumer.

**Chain of causes:** The Contract cites INT-016 in its own descriptions, and the decisions
DEP-AD-003, DEP-AD-004 and DEP-AD-005, which motivate these messages, list it in `standards`.
Yet it relies on field names that the published specifications do not state. The cause is the
same as for DEP-F07. The architecture Agent definition reads only `catalog.capabilities`, and
the `capabilities.md` of `asset-register` and `ledger-postings` name the messages but give their
fields only in words ("legal entity, fiscal period, posting date, source system, lines"). So the
Agent took the names from the specification's notices (DEP-19.1) and from its own wording. It
marked this as the Architecture pull request's own Q3, in a comment on
[line 784](blob:docs/contracts/depreciation-service/asyncapi.yaml#L784), and left the check of
every field name to Code. The Architecture Gate approved with that Q3, and so accepted the
assumption.
The Gap on `FiscalPeriodStatusChanged` started an Amendment that corrected only the message it
named, and the comment on line 784 still stands on `main`. No event of the pack records these
nine fields, because the stories of DEP-E01 consume only the Fiscal Calendar's notice and send
no posting batch. On `main` of `depreciation-service`, only the copy of the Contract names these
messages: no code consumes the asset events or sends a batch. The epics DEP-E03 and DEP-E05
build against them next. With the names as they are, every real notice missing a required field
would be dead-lettered (INT-018). A posting batch would carry neither `periodNumber` nor
`accountCode` nor a currency on its lines, so it would not match the command Ledger Postings
validates. With `catalog.integration` in the architecture Agent's `reads` (DEP-I06), the Agent
would have taken every name from section 4 or 5 of the entry, as the service's Agent did when it
reported the Gap.

## Improvements

### DEP-I01 · Name the shell forms that are refused, and what to use instead

**Supported by:** DEP-F01 (a single Finding). **Cause:** Instruction file. **Changes:**
`aidlc-sandbox/aidlc`, `product/AGENTS.md`.

````diff
--- a/product/AGENTS.md
+++ b/product/AGENTS.md
@@ -20,9 +20,16 @@
 ## Your tools

-- Read, search and write files with your file tools, by absolute path when a file is in the
-  view.
+- Read, search and write files with your file tools, by absolute path when a file is in the
+  view: Read, with its offset and limit, for any part of a file; Grep and Glob to search and
+  list; Edit and Write to change a file, Write creating the folders it needs. Never use the
+  shell for these: `cat`, `head`, `sed`, `grep`, `ls`, `find`, `mkdir`, `mv`, `sed -i`,
+  `python3` and heredocs are refused, or pass once and are refused the next time.
 - Your shell runs only the commands your Agent definition allows, one whole command line per
   call: the command exactly as your Skill writes it, from the working tree, with nothing before
   it or chained after it. A refused command line is refused alone; the next allowed one runs.
+  So no `cd`, `;`, `&&`, `|`, redirection, loop or `$VARIABLE` in it. Its output comes back to
+  you, a long one as a preview and the file that holds the rest: search that file with Grep
+  rather than filter the output. A command your definition does not list, such as `npx`,
+  `java`, `docker`, `pkill` or `gh`, is refused: what it would tell you is in your inputs.

 ## What you change
````

Commit message:

```text
Name the shell forms Agents must not use, and their replacements

In the Run DEP, 99 command lines were refused across 14 executions,
each one a turn lost to reading, editing or filtering through the
shell (DEP-F01). The rule was stated, but not its concrete forms.

Improvement: aidlc-sandbox/depreciation#DEP-I01
```

### DEP-I02 · Let the app's format check pass in the Agent's shell

**Supported by:** DEP-F02 (a single Finding). **Cause:** Workflow. No diff. The defect is in the
adapter: under `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`, the CLI's sandbox plants files at the root of
the working tree that the Agent's user cannot read. `prettier --check .` and `prettier --write .`
(the Devkit app template's `format:check` and `format`) then fail with `EACCES`, so `npm run lint`
can never pass in a code-app Agent's run.
`product/scripts/core/claude-code-flags.ts` already corrects the same sandbox for Spotless with
`GIT_COMMON_DIR`. It should correct this case too, so that `npm run lint` and `npm run format`
see only the repository's own files in the Agent's shell. One way is to pass prettier an ignore
path, through the environment of the invocation, that adds the planted names to the
repository's `.prettierignore`. The canary run should prove it by running `npm run lint` on an
unchanged app template and expecting exit 0.

Commit message:

```text
Let an app's lint pass in the Agent's sandboxed shell

The CLI's sandbox plants unreadable files in the working tree, so
prettier failed with EACCES and npm run lint never passed in a
code-app Agent's run of the Run DEP (DEP-F02).

Improvement: aidlc-sandbox/depreciation#DEP-I02
```

### DEP-I03 · Build the deployment overlays in a service's self-check

**Supported by:** DEP-F04 (a single Finding). **Cause:** Missing check. No diff. Rule:
`node <product_scripts>/target-checks.ts self-check <work.json>` on a `service` Target should run
the check that `checks / deployment` runs in the CI overlay. Every overlay under
`deploy/overlays/` should build with `kustomize build` and validate. Any overlay that fails should
be named with the first line of its error. The agent job of a service then needs `kustomize` (and
the validator the CI uses) installed before the Agent runs. The Skill's existing self-check line
would then catch a broken manifest before the draft is published.

Commit message:

```text
Build every deployment overlay in a service's self-check

A broken kustomization.yaml reached the CI overlay on DEP-E01-S01,
because nothing in the Agent's run builds deploy/ (DEP-F04).

Improvement: aidlc-sandbox/depreciation#DEP-I03
```

### DEP-I04 · Say "skipped", not "failed", for a check whose prerequisite failed

**Supported by:** DEP-F05 (a single Finding). **Cause:** Workflow. No diff. The defect:
`failedChecks` in `product/scripts/core/code-work.ts` returns a skipped check together with the
failed ones. `redDraftComment` then presents it as failed, with "No output was kept", and its
readers look for a cause that does not exist. The verdict should keep counting a skipped required
check as red. The comment should list it apart, as "skipped because `devkit` failed: it runs
once `devkit` passes", from the `needs` result `skipped` and the job's `needs` in
`target-checks.yml`. It should not say "No output was kept" for it. The Revision that receives the
comment then works on the failed check alone.

Commit message:

```text
Name a skipped check as skipped in the red-draft comment

All three red drafts of the Run DEP listed checks / operations as
failed with no output, though it was only skipped after devkit
failed; reviewers and Agents chased it (DEP-F05).

Improvement: aidlc-sandbox/depreciation#DEP-I04
```

### DEP-I05 · Give the app template's tests a timeout that a page spec can meet

**Supported by:** DEP-F06 (a single Finding). **Cause:** Devkit. **Changes:**
`aidlc-sandbox/reference`, `devkit/app-template/jest.config.js`. Applications provisioned from
now on get it. `depreciation-app` keeps its own copy, and its spec already sets its own timeout.

````diff
--- a/devkit/app-template/jest.config.js
+++ b/devkit/app-template/jest.config.js
@@ -6,6 +6,10 @@
   setupFilesAfterEnv: ['<rootDir>/setup-jest.ts'],
   testEnvironment: 'jsdom',
   roots: ['<rootDir>/src'],
+  // The first test of a page spec compiles the page and its ds- components: about 10 s on a
+  // shared CI runner, past Jest's default of 5 s. Every test gets 30 s, so that a spec passes
+  // or fails on what it asserts, not on the speed of the runner.
+  testTimeout: 30000,
   collectCoverageFrom: [
     'src/app/**/*.ts',
     '!src/app/**/*.spec.ts',
````

Commit message:

```text
Give the app template's Jest tests a 30-second timeout

A page spec's first test compiles the page and timed out at Jest's
5 s default, in the Agent's run and again in CI (DEP-F06).

Improvement: aidlc-sandbox/depreciation#DEP-I05
```

### DEP-I06 · Let the Architecture Agent read the Catalog's integration specifications

**Supported by:** DEP-F07 and DEP-F08. **Cause:** Agent definition. **Changes:**
`aidlc-sandbox/aidlc`, `product/agents/architecture.md`.

````diff
--- a/product/agents/architecture.md
+++ b/product/agents/architecture.md
@@ -6,7 +6,7 @@
 skills: [architecture-decision, contract]
 tools: [read, search, edit, execute]
 commands: [node]
-reads: [standards, catalog.capabilities, devkit.index]
+reads: [standards, catalog.capabilities, catalog.integration, devkit.index]
 writes:
   - docs/adr/<code>-AD-*.md
   - docs/contracts/**
````

Commit message:

```text
Let the Architecture Agent read the Catalog's integration.md

The Contract of the Run DEP invented the fields of Catalog messages,
because their payloads are only in integration.md, which the Agent
could not read. A Gap and an Amendment followed for the Fiscal
Calendar's event (DEP-F07), and nine fields of Asset Register and
Ledger Postings messages are still wrong on main (DEP-F08).

Improvement: aidlc-sandbox/depreciation#DEP-I06
```
