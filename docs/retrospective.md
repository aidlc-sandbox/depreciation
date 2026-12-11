---
id: DEP-RETRO
product: 5a77e29c2f8dcfb47d2beed68c0e0b79979f81cc
reference: aidlc-sandbox/reference@v0.6.0
findings:
  - id: DEP-F01
    kind: friction
    evidence:
      - denials:48525287358/transcript-architecture-DEP-1
      - denials:48540656994/transcript-stories-DEP-E01-1
      - denials:48543483288/transcript-design-DEP-E01-1
      - denials:48545844453/transcript-code-DEP-E01-S01-1
      - denials:48546396848/transcript-code-DEP-E01-S01-1
      - denials:48545844453/transcript-amendment-architecture-depreciation-service-1-1
      - denials:48549948460/transcript-code-DEP-E01-S01-1
      - denials:48562679613/transcript-code-DEP-E01-S01-1
      - denials:48595885275/transcript-code-DEP-E01-S02-1
      - denials:48605088599/transcript-code-DEP-E01-S02-1
      - denials:48605928009/transcript-code-DEP-E01-S03-1
      - denials:48616471038/transcript-code-DEP-E01-S04-1
      - denials:48616975241/transcript-code-DEP-E01-S03-1
      - denials:48659521302/transcript-code-DEP-E01-S04-1
    cause: instruction-file
    target: { repository: aidlc-sandbox/aidlc, path: product/AGENTS.md }
    improvement: DEP-I01
  - id: DEP-F02
    kind: friction
    evidence:
      - gap:aidlc-sandbox/depreciation-service#1:architecture:depreciation-service
    cause: agent-definition
    target: { repository: aidlc-sandbox/aidlc, path: product/agents/architecture.md }
    improvement: DEP-I02
  - id: DEP-F03
    kind: missed-by-gate
    breaks: { artifact: docs/contracts/depreciation-service/asyncapi.yaml, rule: INT-016 }
    cause: agent-definition
    target: { repository: aidlc-sandbox/aidlc, path: product/agents/architecture.md }
    improvement: DEP-I02
  - id: DEP-F04
    kind: friction
    evidence:
      - denials:48545844453/transcript-code-DEP-E01-S01-1
      - red-draft:7586459787
      - review:6280122412
      - denials:48549948460/transcript-code-DEP-E01-S01-1
      - red-draft:7586750068
      - review:6281245901
    cause: none
  - id: DEP-F05
    kind: friction
    evidence:
      - red-draft:7586354980
      - red-draft:7586459787
      - review:6280122412
      - review:6280122846
      - red-draft:7586750068
      - review:6281245901
    cause: workflow
    improvement: DEP-I03
  - id: DEP-F06
    kind: friction
    evidence:
      - red-draft:7586354980
      - review:6280122846
    cause: devkit
    target: { repository: aidlc-sandbox/reference, path: devkit/app-template/jest.config.js }
    improvement: DEP-I04
  - id: DEP-F07
    kind: friction
    evidence:
      - red-draft:7586459787
      - review:6280122412
    cause: missing-check
    improvement: DEP-I05
---

# Retrospective of the Run DEP

The Run DEP took the Depreciation Bounded context from Planning to the code of epic DEP-E01. Its
four document Stages and its Amendment each passed their Gate the first time, and three of four
stories passed on each Target the first time. The evidence pack holds 21 events: 14 runs with
refused tool calls (99 refused command lines), one Gap, three red drafts and three "Request
changes" reviews, all on the first story's code. Seven Findings explain them and one defect the
Architecture Gate approved, and five Improvements correct them. The causes land on the Product
instruction file, the Architecture Agent's definition, the Target checks workflow, the Devkit's
application template and a missing self-check. One chain, the service build that could not run
in the Agent's shell, was already corrected during the Run.

## Findings

### DEP-F01 · Agents of every Stage tried shell command lines their definition refuses

**Kind:** friction · **Cause:** instruction file · **Target:** `product/AGENTS.md` ·
**Improvement:** [DEP-I01](#dep-i01--name-the-tool-that-replaces-each-refused-command)

**Evidence:** 99 refused command lines in 14 Agent runs, from every Stage:
[Architecture](https://github.com/aidlc-sandbox/depreciation/actions/runs/48525287358) (1, a
`for` loop over the Skill's templates);
[Stories](https://github.com/aidlc-sandbox/depreciation/actions/runs/48540656994) (4: `cat`,
`sed -n` and `grep` on the Plan and the Contracts);
[Design](https://github.com/aidlc-sandbox/depreciation/actions/runs/48543483288) (4: `ls`, and a
`mkdir -p` for the mocks' folder);
[the Amendment](https://github.com/aidlc-sandbox/depreciation/actions/runs/48545844453) (2:
`gh pr view` and `git diff | grep`);
code-service on [S01](https://github.com/aidlc-sandbox/depreciation/actions/runs/48545844453)
(18), its [first](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48549948460)
(4) and [second](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48562679613)
(2) Revisions, [S02](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48595885275)
(11), [S03](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48605928009) (11)
and [S04](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48616471038) (10);
code-app on [S01](https://github.com/aidlc-sandbox/depreciation/actions/runs/48546396848) (11),
[S02](https://github.com/aidlc-sandbox/depreciation-app/actions/runs/48605088599) (9),
[S03](https://github.com/aidlc-sandbox/depreciation-app/actions/runs/48616975241) (5) and
[S04](https://github.com/aidlc-sandbox/depreciation-app/actions/runs/48659521302) (7).

**Chain of causes:** Each refused line cost a turn and gained nothing. The lines fall into four
habits, the same in every Stage and in both models:
- reading, listing and searching with the shell (`cat`, `sed -n`, `head`, `ls`, `grep`, `git log`,
  `git ls-files`), mostly after a `cd`;
- creating folders and changing files with the shell (`mkdir -p`, a heredoc into `cat >`,
  `sed -i`, `python3`, `mv`);
- running an allowed command with something around it: `./mvnw -B -ntp verify 2>&1 | grep`,
  `./mvnw ... > $TMPDIR/verify.log; echo exit=$?`, `npm run lint 2>&1 | grep -v ...`;
- running a tool's own binary next to the script the Skill names: `npx prettier`,
  `npx tsc --noEmit`, `pkill -f jest`, `docker ps`, `java -version`, `gh pr view`.

Every Agent definition allows its Skill's commands only (`commands: [node]`, `[./mvnw, node]` or
`[npm, node]`), and the adapter turns each into one `Bash(<prefix> *)` rule
(`product/scripts/core/claude-code-flags.ts`). The Product instruction file says so under "Your
tools", in two sentences: read, search and write with the file tools, and run "the command exactly
as your Skill writes it ... with nothing before it or chained after it". It names neither the
habits it rules out nor the tool that does each one's work: that the write tool creates the
folders, that a build's failures are in report files the search tool reads, that `npx` and
`git` are refused like any other command. So the Agents learned each refusal one call at a time,
in every run again. "Your tools" is the same now as when the Run began: `product/AGENTS.md` is not
in `retrospective.product_diff`. The lines that probed for a container engine or copied the
service to a temporary folder to run the formatter have a second cause of their own, DEP-F04.

> **Assumption Q1.** The cause is the instruction file, which states the rule without the
> replacement of each habit. The Product steward may prefer to widen the definitions' `commands`
> with read-only commands, as the `gh-aw` form already does (`product/runtime-mapping.md`,
> "Abstract tools"), or to accept the refusals as the cost of a narrow shell (`none`).

> **Assumption Q2.** The three code-app runs that piped `npm run lint` through
> `grep -v "EACCES\|Unable to read"` suggest that lint prints unreadable-file lines in the
> Agent's shell. The pack does not show that output, and the replies say lint passed, so this
> Finding treats it as one more habit, not as a separate defect of the Devkit or the sandbox.

### DEP-F02 · The Contract gave the Fiscal Calendar's period notice field names its producer does not use

**Kind:** friction · **Cause:** Agent definition · **Target:** `product/agents/architecture.md` ·
**Improvement:** [DEP-I02](#dep-i02--give-the-architecture-agent-the-catalogs-integration-specifications)

**Evidence:**
[gap:aidlc-sandbox/depreciation-service#1:architecture:depreciation-service](https://github.com/aidlc-sandbox/depreciation-service/pull/1):
the code-service Agent of DEP-E01-S01 found that the consumed `FiscalPeriodStatusChanged` carried
`period`, `status` and `previousStatus` where the Fiscal Calendar publishes `periodNumber`,
`newStatus`, `oldStatus` and `changedAt`. It had to write the handler to read both sets of names
until the Amendment ([#6](https://github.com/aidlc-sandbox/depreciation/pull/6)) corrected the
Contract and a Code Work item brought both Targets in line.

**Chain of causes:** The Gap came from a payload the Architecture Agent invented. It wrote the
Contract's consumed messages from the Catalog entries' `capabilities.md`, which names
`FiscalPeriodStatusChanged` and its topic but none of its fields. The entry's `integration.md`
has them, and INT-016 requires that a service consume another only through that published
specification. The Agent could not read it: the definition's `reads` is
`[standards, catalog.capabilities, devkit.index]`, and `catalog.integration` resolves to those
files for no Agent before Code. The Contract Skill's step 3 asks for "a payload schema" of each
consumed event and does not say where its fields come from. The Agent recorded the guess on
[line 784 of the Contract](contracts/depreciation-service/asyncapi.yaml#L784): "their
published integration specifications are not in the Reference material this Run may read, so
Code checks every field name against them (INT-016)". It also asked in the Architecture pull
request (Q3, "Are the message fields of the three Catalog services right?"). The Architect
approved with Q3 still open, which accepted the guess. Code, which reads `integration.md` and may
not change a Contract copy, could only report a Gap. Architecture is only a link here: the
Amendment corrected it for this one message. The place a correction keeps this from happening
again is what the Agent may read. `product/agents/architecture.md` changed since the Run began only
in `max_turns`.

> **Assumption Q3.** The cause is the Agent definition, since without `integration.md` in its
> view no Skill text could make the Agent take the producer's fields. The Product steward may
> place it in the Contract Skill instead (step 3: a message of a Catalog entry takes its payload
> from the entry's integration specification), or at the Gate (the Architect is told to check
> consumed payloads against the Catalog). DEP-F03 shares this cause.

### DEP-F03 · The approved Contract still names six Catalog messages differently from their producers

**Kind:** missed by the Gate · **Breaks:** `docs/contracts/depreciation-service/asyncapi.yaml`
against INT-016 ("A microservice shall consume another microservice only through the operations,
events and commands of that service's published integration specification"), which the Contract
cites on line 784 and DEP-AD-003 and DEP-AD-005 list in `standards` · **Cause:** Agent definition ·
**Target:** `product/agents/architecture.md` ·
**Improvement:** [DEP-I02](#dep-i02--give-the-architecture-agent-the-catalogs-integration-specifications)

**Chain of causes:** The Amendment that answered DEP-F02's Gap corrected the one message the Gap
named. The other messages the Agent wrote from the same guess are on `main`, approved, and
differ from the published integration specifications at the pinned Reference:
- [`AssetCostAdjusted`](contracts/depreciation-service/asyncapi.yaml#L873):
  `adjustmentAmount` where the Asset Register publishes `deltaAmount`, and no
  `newAcquisitionCost`;
- [`AssetTakenOutOfUse`](contracts/depreciation-service/asyncapi.yaml#L901):
  `outOfUseDate` where it publishes `date`;
- [`AssetReturnedToUse`](contracts/depreciation-service/asyncapi.yaml#L925):
  `returnToUseDate` where it publishes `date`;
- [`AssetTransferred`](contracts/depreciation-service/asyncapi.yaml#L978): `costCentre`
  and `location` where it publishes `previousCostCentre`, `newCostCentre`, `previousLocation` and
  `newLocation`;
- every asset message lacks `revision`, which the Asset Register's specification gives each
  payload for discarding duplicates and finding gaps (its section 7);
- [`PostingBatchRequested`](contracts/depreciation-service/asyncapi.yaml#L772), the
  command Ledger Postings accepts: `period` where it reads `periodNumber`, `lines[].account` where
  it reads `lines[].accountCode`, and one `currency` for the batch where it reads
  `lines[].currency`;
- [`PostingBatchRejected`](contracts/depreciation-service/asyncapi.yaml#L1070):
  `lineReasons[].reasonCodes` where Ledger Postings publishes `lineReasons[].reasons`, and no
  `batchReasons`.

The decisions defer the check to Code: "Code verifies them against the register's published
integration specification (INT-016)" ([DEP-AD-003, line 110](adr/DEP-AD-003-asset-register-notices.md#L110))
and the same in DEP-AD-005, line 107. The Architect approved them with Q3 open. No event explains
these, because no code of DEP-E01 consumes them yet. The code of DEP-E02 to DEP-E05 will meet each
one as a Gap and an Amendment, as DEP-E01-S01 did. The Gate passed them for the reason of DEP-F02:
the Agent never saw the producers' fields, and its pull request asked the Architect to accept
that. The correction is the same, so this Finding shares DEP-I02 (see Q3).

### DEP-F04 · The service's build could not run in the Agent's shell, so the first story's code went red twice on formatting

**Kind:** friction · **Cause:** none (already corrected during the Run) · No Improvement.

**Evidence:**
[the S01 run's refused lines](https://github.com/aidlc-sandbox/depreciation/actions/runs/48545844453)
that looked for a container engine (`which docker podman`, `docker ps`, `java -version`, the local
Maven repository) and copied the service to a temporary folder to run the formatter;
[red-draft:7586459787](https://github.com/aidlc-sandbox/depreciation-service/pull/1#issuecomment-7586459787)
(`checks / devkit`: tests not formatted);
[review:6280122412](https://github.com/aidlc-sandbox/depreciation-service/pull/1#pullrequestreview-6280122412)
("Run `mvn spotless:apply`");
[the first Revision's refused lines](https://github.com/aidlc-sandbox/depreciation-service/actions/runs/48549948460)
that tried the copy again; its reply ("`spotless:apply` cannot run here (`Empty 'commondir'
file`) ... I wrapped by hand");
[red-draft:7586750068](https://github.com/aidlc-sandbox/depreciation-service/pull/1#issuecomment-7586750068)
(`checks / devkit`: five files not formatted);
[review:6281245901](https://github.com/aidlc-sandbox/depreciation-service/pull/1#pullrequestreview-6281245901)
("do not wrap lines by hand ... the formatter check and the tests on Dev Services start there
now (aidlc#71)").

**Chain of causes:** The draft was red because the Agent could not run `./mvnw -B -ntp verify` or
`spotless:apply` in its own shell, as its Skill's step 7 asks. The CLI's sandbox, which the
adapter's environment scrub turns on, planted a `.git/commondir` that Spotless reads as an empty
file, and it hid the runner's Docker socket, so the tests on Dev Services could not start. The
Agent probed for an engine, tried the formatter on a copy outside the repository (both refused),
then wrapped lines by hand, which the formatter disagreed with. Both causes were corrected after
the first Revision and before the second, by the change the review cites as aidlc#71. It is in
`retrospective.product_diff`: `GIT_COMMON_DIR` in `product/scripts/core/claude-code-flags.ts`,
and the step "Start the container engine of the Agent's build" (rootless Podman) in
`.github/workflows/agent.yml`. The first Revision ran on Product `4d1bf6e`, before the change. The
second ran on `7b042e5` and replied that `./mvnw -B -ntp verify` passed with 49 tests and the
formatter check. The four code-service runs after it went green the first time. Nothing is left
to correct.

### DEP-F05 · A check skipped because `devkit` failed was reported as failed, with no output

**Kind:** friction · **Cause:** workflow · **Improvement:** [DEP-I03](#dep-i03--report-a-check-skipped-after-devkit-failed-as-skipped-with-its-reason)

**Evidence:**
[red-draft:7586354980](https://github.com/aidlc-sandbox/depreciation-app/pull/1#issuecomment-7586354980),
[red-draft:7586459787](https://github.com/aidlc-sandbox/depreciation-service/pull/1#issuecomment-7586459787)
and [red-draft:7586750068](https://github.com/aidlc-sandbox/depreciation-service/pull/1#issuecomment-7586750068)
each name `checks / operations` as failed next to `checks / devkit`, on an app as well as on the
service. [review:6280122412](https://github.com/aidlc-sandbox/depreciation-service/pull/1#pullrequestreview-6280122412)
and [review:6280122846](https://github.com/aidlc-sandbox/depreciation-app/pull/1#pullrequestreview-6280122846)
passed that on ("`checks / operations` is reported failed as well"). Both Agents answered that
"No output was kept for it, and I found no cause" and "I cannot confirm it will pass".
[review:6281245901](https://github.com/aidlc-sandbox/depreciation-service/pull/1#pullrequestreview-6281245901)
then explained: "`checks / operations` was skipped only because `devkit` failed".

**Chain of causes:** The Agents and the Tech Lead spent a review round on a check that never ran.
In `.github/workflows/target-checks.yml`, `operations` needs `devkit`, for the OpenAPI document the
build stores, so a failed `devkit` skips it. `failedChecks` in
`product/scripts/core/code-work.ts` counts any result other than `success` as failed, skipped
included, on purpose since the check is required. `redDraftComment` then writes, for a check with
no output, "No output was kept: read the job in the run". It does not say the check was skipped,
or which failed check it waits for. On an app, `operations` has nothing to check and would pass,
but it still needs `devkit` and is skipped with it. The Agent receives the comment as
`checks.md` and the reviewer reads it, and neither can tell a skipped check from a failed one.
Neither file is in `retrospective.product_diff`: the defect is still there.

### DEP-F06 · The app's first page spec timed out in CI under Jest's default five seconds

**Kind:** friction · **Cause:** Devkit · **Target:** `devkit/app-template/jest.config.js` ·
**Improvement:** [DEP-I04](#dep-i04--give-the-app-templates-jest-a-timeout-for-page-specs)

**Evidence:**
[red-draft:7586354980](https://github.com/aidlc-sandbox/depreciation-app/pull/1#issuecomment-7586354980)
(`checks / devkit` failed);
[review:6280122846](https://github.com/aidlc-sandbox/depreciation-app/pull/1#pullrequestreview-6280122846)
("37 of 38 tests pass; the one that fails is a timing problem in CI ... this first test of the
suite exceeds Jest's 5000 ms timeout in CI (the suite takes 20 s there), since it pays for
compiling the component").

**Chain of causes:** The test was right and slow. The first test of a page spec compiles the page
and its design-system components and runs `axe` on each state, and on the CI runner it took more
than five seconds. The Devkit's `jest.config.js` sets no `testTimeout`, so Jest's default of
5000 ms applies. The Devkit's own example specs are small enough to stay under it, so the template
never met the limit. The code-app Skill forbids changing the test configuration, so the Agent
could only set `jest.setTimeout(60000)` in the spec. Every page spec written since repeats it, six
in `depreciation-app` (for example
[`fiscal-periods.page.spec.ts`](https://github.com/aidlc-sandbox/depreciation-app/blob/3a067a7094552b0b0be4f69e9307cedd3d4c022c/src/app/features/fiscal-periods/pages/fiscal-periods.page.spec.ts#L104)).
The limit belongs once in the template that every application starts from.
`retrospective.reference_diff` is empty: the Reference material is at `v0.6.0`, as during the Run.

> **Assumption Q4.** The cause is the Devkit's Jest configuration. The Product steward may prefer
> the Tech Lead's first suggestion, compiling a page once per suite, written into the code-app
> Skill or the frontend Standards on tests (`skill` or `standards`).

### DEP-F07 · An edit broke the service's deployment descriptor, which the Agent had no way to build

**Kind:** friction · **Cause:** missing check · **Improvement:** [DEP-I05](#dep-i05--check-the-deployment-descriptors-in-the-service-self-check)

**Evidence:**
[red-draft:7586459787](https://github.com/aidlc-sandbox/depreciation-service/pull/1#issuecomment-7586459787)
(`checks / deployment` failed);
[review:6280122412](https://github.com/aidlc-sandbox/depreciation-service/pull/1#pullrequestreview-6280122412),
line comment on `deploy/base/kustomization.yaml`: "The newline after
`FISCAL_CALENDAR_URL=http://fiscal-calendar` is missing, so `options:` is glued to the literal and
`kustomize build deploy/overlays/dev` fails".

**Chain of causes:** The descriptor broke when the Agent added the Fiscal Calendar's address to the
`configMapGenerator` literals, and its run gave it no way to see that. Its Skill allows changes
to `deploy/` when a story changes the service's configuration. Its self-check runs
`target-checks.ts self-check`, which checks the Contract copies and the rule tests but not
`deploy/`. The Agent's commands are `./mvnw` and `node`, and the Maven build does not read
`deploy/`, so neither it nor the self-check sees the descriptor. CI's `deployment` check runs
`kustomize build` and `kubeconform` on every overlay, and the first time anything read the file
was on the draft. The Revision's reply says so: "`kustomize build` cannot run in this run". A
deterministic check in the self-check would have caught it in the Agent's own run.

> **Assumption Q5.** The cause is the missing check. The Product steward may read it as a one-off
> slip of an edit (`none`), since the later code pull requests that added the Asset Register's and
> Ledger Postings' addresses to the same literals had no red draft.

## Improvements

### DEP-I01 · Name the tool that replaces each refused command

**Supported by:** DEP-F01 (a single Finding). **Cause:** instruction file. **Changes:**
`aidlc-sandbox/aidlc`, `product/AGENTS.md`.

```diff
--- a/product/AGENTS.md
+++ b/product/AGENTS.md
@@ -24,6 +24,15 @@
 - Your shell runs only the commands your Agent definition allows, one whole command line per
   call: the command exactly as your Skill writes it, from the working tree, with nothing before
   it or chained after it. A refused command line is refused alone; the next allowed one runs.
+- Any other command line is refused, however harmless. Use the tool that does its work:
+  - to read, list or search (`cat`, `sed -n`, `head`, `ls`, `find`, `grep`, `git log`): your
+    read and search tools, by absolute path, with an offset and a limit; never `cd` first;
+  - to create a file in a new folder (`mkdir`, a heredoc): your write tool, which creates the
+    folders; to change a file (`sed -i`, `python3`, `mv`): your edit tool;
+  - to see why a build or a test failed: the command bare, never piped into `grep` or
+    redirected to a file, then the reports it writes, read with your read and search tools;
+  - `git`, `gh`, `npx`, `docker`, `java`, `pkill` and the like: none. Run what your Skill
+    names, and where it cannot run here, say so in the body.
 
 ## What you change
 
```

Commit message:

```text
Name the tool that replaces each command the shell refuses

In the Run DEP, every Stage's Agent tried shell command lines its
definition refuses (99 lines in 14 runs): reading with cat and sed,
mkdir and sed -i, builds piped into grep, npx and git. Name each habit
and the file tool or Skill command that does its work.

Improvement: aidlc-sandbox/depreciation#DEP-I01
```

### DEP-I02 · Give the Architecture Agent the Catalog's integration specifications

**Supported by:** DEP-F02 and DEP-F03. **Cause:** Agent definition. **Changes:**
`aidlc-sandbox/aidlc`, `product/agents/architecture.md`.

```diff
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
@@ -29,6 +29,10 @@
 - In the Reference material of your view (`folders.reference` of `work.json`):
   - `catalog/index.yaml` and each entry's `capabilities.md`: the services the company already
     runs, what each offers, when to use it and when not;
+  - each entry's `integration.md`: its published integration specification, with the fields of
+    every operation, event and command. A Contract that consumes an entry's event, or sends it a
+    command, gives that message the payload this specification gives it, under the same field
+    names (INT-016);
   - `standards/index.yaml` and the Standards files: the rules your decisions apply or deviate
     from, each with its identifier;
   - `devkit/index.yaml`: the Devkit's list, where the manifest chooses each Target's
```

Commit message:

```text
Let the Architecture Agent read the Catalog's integration specifications

In the Run DEP the Contract guessed the payloads of the Catalog
messages it consumes and sends from capabilities.md alone: one Gap and
an Amendment for FiscalPeriodStatusChanged, and six approved messages
that still differ from their producers' specifications (INT-016).

Improvement: aidlc-sandbox/depreciation#DEP-I02
```

### DEP-I03 · Report a check skipped after devkit failed as skipped, with its reason

**Supported by:** DEP-F05 (a single Finding). **Cause:** workflow. No diff. The defect is in
`product/scripts/core/code-work.ts`, with `.github/workflows/target-checks.yml`. A check that
`needs: [context, devkit]` (today `operations`) is skipped whenever `devkit` fails.
`failedChecks` counts it among the failed checks, and `redDraftComment` writes "No output was
kept: read the job in the run" for it. The draft should stay red, but the comment should tell a
skipped check from a failed one: list it under its own line, "`checks / operations` did not run:
it waits for `checks / devkit`, and runs once that passes", and give no "read the job" advice. On
an app, `operations` has nothing to check: it could run without waiting for `devkit` and pass,
as `rule-tests` and `catalog-reuse` do, so that an app's red draft names only what failed.

Commit message:

```text
Tell a skipped check from a failed one in the red-draft comment

In the Run DEP three red drafts named checks / operations as failed
with "No output was kept", though it was skipped because checks /
devkit failed. Two Agents and the Tech Lead spent a review round on
it. Name the check it waits for, and let an app's operations run alone.

Improvement: aidlc-sandbox/depreciation#DEP-I03
```

### DEP-I04 · Give the app template's Jest a timeout for page specs

**Supported by:** DEP-F06 (a single Finding). **Cause:** Devkit. **Changes:**
`aidlc-sandbox/reference`, `devkit/app-template/jest.config.js`.

```diff
--- a/devkit/app-template/jest.config.js
+++ b/devkit/app-template/jest.config.js
@@ -16,5 +16,8 @@
   coverageReporters: ['text-summary', 'lcov', 'json-summary'],
   coverageThreshold: {
     global: { lines: 80 },
   },
+  // A page spec compiles its page on its first test and checks every state with axe: on a CI
+  // runner that test takes longer than Jest's default of 5 s, and a suite about 20 s (FCO-012).
+  testTimeout: 30000,
 };
```

Commit message:

```text
Give the app template's Jest a timeout that page specs meet in CI

In the Run DEP the first test of a page spec passed locally and timed
out in CI under Jest's default 5 s, and every page spec since sets
jest.setTimeout(60000) itself, since an app may not change its Jest
configuration. Set the limit once in the template.

Improvement: aidlc-sandbox/depreciation#DEP-I04
```

### DEP-I05 · Check the deployment descriptors in the service self-check

**Supported by:** DEP-F07 (a single Finding). **Cause:** missing check. No diff. The rule a
script should check: `target-checks.ts self-check`, which the code-service Skill runs in the
Agent's own run, should check `deploy/` of a service the way CI's `deployment` check would fail
on it, with no `kustomize` binary. Each `kustomization.yaml` under `deploy/` parses as YAML, holds
only keys kustomize knows, and names resources and bases that exist. Every entry of a
`configMapGenerator`'s or `secretGenerator`'s `literals` is a string of the form `KEY=VALUE`, so
an `options:` glued to a literal fails. Each overlay's `resources` reaches `deploy/base`. It
prints a line starting with `ok` when they hold, like the self-check's other lines, and names the
file and line otherwise.

Commit message:

```text
Check a service's deploy/ in the Code Agent's self-check

In the Run DEP an edit glued options: to a configMapGenerator literal,
and only CI's deployment check saw it, since the Agent cannot run
kustomize. Check what that check fails on that needs no kustomize, in
target-checks.ts self-check.

Improvement: aidlc-sandbox/depreciation#DEP-I05
```
