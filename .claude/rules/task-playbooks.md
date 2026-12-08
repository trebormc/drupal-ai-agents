---
description: Task playbooks — match the request to a playbook (investigation, bug fix, feature, refactoring, prototype, hillclimb, issue intake, autonomous run, session handoff) and follow its steps; the verification bar for each
---

# Task Playbooks

Before starting a non-trivial task, match it to one playbook below and open your task
list with that playbook's steps first, then the task-specific items. A step you skip
stays in the list as `skip: <reason>`. Trivial work (a one-line edit, answer from
context, run one command) needs no playbook.

"Revert" in these playbooks means the specialist applies the inverse edit (or `drush
cim` for config). `git restore`, `git checkout` and `git stash` are blocked unless the
**git-workflow** rule says otherwise.

| The request is... | Playbook |
|---|---|
| A read-only question: how does X work, why is it built this way, are we sure about Z, X or Y? | Investigation |
| A reported defect to reproduce, root-cause, and fix | Bug fix |
| New or changed behavior | Feature |
| A behavior-preserving change to structure (rename, extract, move, dedupe, modernize) | Refactoring |
| A design or behavior question that an experiment can settle cheaper than a discussion | Prototype |
| Sustained improvement of one measurable thing (page time, query count, memory) against a target | Hillclimb |
| A ticket, bug report, client email or drupal.org issue to take in before any work | Issue intake |
| A long run with no user present (Ralph Loop, "run until done") | Autonomous run |
| Stopping mid-task, or resuming another session's in-flight work | Session handoff |

The bar every playbook shares: **tests alone are not sufficient verification**. A
change is verified when its unit or kernel test passes AND the behavior was observed on
the real surface (a drush output, a page loaded through Playwright, a config value
read back) AND that evidence is pasted in the summary. "Inconclusive" is not a pass.

## Investigation

You own the answer. Read-only; the deliverable is a cited explanation or a
recommendation, never a code change.

1. Delegate the mapping to `code-explorer` with a three-part query (observable, known
   scope, the decision it feeds). Read only the ranges it returns.
2. For "how does it work": ask `code-explorer` for the runtime path (route →
   controller/form → service → render/cache) with `file:line` per hop; it verifies
   core/contrib API behavior in the real source under the docroot's `core/` or
   `modules/contrib`, never from memory. You assemble the explanation from its
   pointers; you do not trace files yourself (Delegation Protocol rule 5).
3. For "why is it built this way": the code does not carry its motivation. Look for
   written evidence: `git log --follow -p -- <file>`, `git log -S '<symbol>'`,
   `git blame -L`, drupal.org issue numbers in commit messages, `composer.json`
   patches and their issue URLs, `CHANGELOG`/`README` of the module, config
   `dependencies:`. Label every claim with the **epistemic-discipline** levels:
   **VERIFIED** (someone wrote the reason, cited), **ASSUMED** (several indirect
   signals converge, say which), **GUESS** (your reading), plus **UNKNOWN** (you
   searched X, Y, Z and found nothing — say which). Never present the code's current
   shape as evidence of its intent.
4. If the user's question embeds a hypothesis ("it's a cache bug, right?"), treat it
   as one candidate among others and check it independently.
5. Answer first, evidence after, unknowns last. For "X or Y?" give a recommendation
   with a trade-off table and your real judgment; push back if the premise is wrong.

If the investigation turns out to precede a change, hand back and re-route to Bug fix
or Feature.

## Bug fix

You own the diagnosis. Every shipped line traces to runtime evidence; a change that
"might help" is a hypothesis and does not ship.

1. **Reproduce first, on the matching surface.** A page bug reproduces in the browser
   (Playwright MCP via `visual-test`, `$DDEV_HTTP_URL`, `ssh web drush uli` for
   auth); a service bug reproduces in `ssh web drush php:eval` or a kernel test; a
   drush/cron/queue bug reproduces by running it. Paste the failing output. If it
   will not reproduce, force it: tighten conditions (anonymous user, empty field,
   second language, warm cache) or have `drupal-dev` instrument it (a logger call or
   a throwaway `ssh web drush php:script -` from stdin, never a `dump()` left in
   project code) until it fires.
2. **Binary-search the cause.** Write 2-4 candidate hypotheses, then eliminate them
   with evidence, taking the split that cuts the most remaining space each pass.
   Suspect state before code for "works after `drush cr`" bugs (render cache, config
   overrides in `settings.php`, stale container). Two failed fixes sharing one
   assumption → **attack the premise** (engineering-principles) before a third.
3. **Confirm the mechanism** with runtime evidence before planning the fix. "The
   error went away" after a fix + `drush cr` is not a confirmed cause.
4. **Plan the fix.** Significant per the CLAUDE.md four questions → `code-review`
   PLAN mode. Otherwise delegate straight to the specialist with the confirmed
   mechanism in the brief.
5. **Failing test first** when a cheap local test path exists (Kernel-first per the
   **drupal-testing** rule): write it, run it, confirm it fails for the right reason,
   then fix, then rerun. Skip only when the test would be expensive or mock-heavy;
   say so and use the closest executable check (a drush script, a browser
   scenario) instead.
6. **Verify on the same surface as step 1.** The original repro now passes; paste the
   before/after output. Run the **drupal-blast-radius** skill when the fix touches a
   shared hook, service, template, or field.
7. `code-review` CODE mode; then summary: what was broken, root cause, fix, evidence.

## Feature

You own the design. Delegate implementation, stay in the lead.

1. `code-explorer` over the affected area; identify the data shape first (entity,
   field, config) per **foundational thinking**.
2. Significant per the CLAUDE.md four questions → `code-review` PLAN mode; store the
   Implementation Contract; it is binding for the implementer. Otherwise, delegate
   directly. Never fold a design decision silently into implementation: if you skipped
   PLAN, write `plan skipped: <reason>` in the summary.
3. Split the work as todo items before delegating (write `n/a: <reason>` for a line
   that does not apply): what must exist first (scaffold, schema, the test class);
   what can run in parallel agents (module vs theme vs tests touch disjoint files; this
   split is YOUR delegation plan — never write it into a brief or contract handed to
   another implementer, who would read it as "someone else owns the rest");
   what two agents must never edit at once (one file, one config object) nor RUN at once
   against the shared site DB (two Behat or test runs, `cim`, a deploy: test users and
   cleanup hooks delete each other's data; one runner, the others edit only); and the
   smallest number of delegations that is still safe.
4. Delegate with a specific scope: file paths, the data shape and its organizing
   structure, success criteria, and the contract text. A read-only analyst running
   beside a writer gets the list of files in flux and is told their content is unstable.
   Never ask a subagent to write a findings/report file (Claude Code blocks it:
   "Subagents should return findings as text"); ask for the content in its answer.
   Review the diff yourself; a specialist's summary is not the artifact. After every
   delegated write pass: `git status --short` (stray or empty files from shell
   redirects), `php -l` on each new or changed PHP file, and
   `grep -rln '</content>' <changed dirs>` (a tool wrapper tag written into a file).
5. Verify on the matching surface (kernel/functional test + drush or browser
   evidence). Export config if changed.
6. `code-review` CODE mode (conformance + quality). Summary: what you built, what you
   chose and why, open decisions, NOT VERIFIED items.

## Refactoring

You own the contract. The structure changes; the behavior does not. If the cleanup
reveals a bug or a missing feature, split it out and route it to its own playbook.

1. **Pin the behavior first.** Run the existing tests for the area; if there are none,
   have `drupal-test-generator` write a characterization test (Kernel-first) or
   capture a baseline (a drush output, a rendered page snapshot via `visual-test`, a
   `config:get` dump) BEFORE moving any structure. PHPStan and PHPCS are not a pin.
2. Name the target shape in one paragraph (module layout, services, call graph) as if
   built today; run the **drupal-blast-radius** skill to list every consumer the
   change reaches (hook implementers, decorators, templates, views, config
   dependencies, tests). Significant per the CLAUDE.md four questions (3+ files is
   the usual trigger for a refactor) → `code-review` PLAN mode with the target shape
   as the proposed approach; the contract pins the file tree and the equivalence
   evidence.
3. Subtract before you add: delete dead code and one-caller wrappers first.
4. Move in small behavior-preserving steps, each keeping the pin green. In custom code
   migrate every caller and delete the old API in the same change; in contrib keep the
   deprecation layer. Spot-check every rename in strings, YAML, Twig, and docs — grep
   misses those.
5. Prove behavior is unchanged on the real artifact (same tests green, same baseline
   output diffed). Confirm the diff lowers reader load; if it does not, revert it.
6. `code-review` CODE mode. Summary: what changed structurally, the pin you held it
   against, the equivalence evidence, no new behavior.

## Prototype

You own a decision, not code. Use when the question is a fact you could observe by
running something (does this API behave that way, which of two layouts reads better,
how long does this query take) instead of asking the user.

1. State the decision the experiment settles. No decision → not a prototype; route to
   Feature.
2. Have the specialist (`drupal-dev` or `drupal-theme`) build the smallest throwaway
   thing that answers it: an `ssh web drush php:script -` from stdin, a kernel test asserting
   the questioned behavior, two variants of a template behind a query parameter for
   screenshots, a query timed with `Database::startLog()` or Xdebug. Tell it
   explicitly that this is a prototype: no production framework, and its mandatory
   verification workflow is skipped for the throwaway.
3. Observe: paste the output, timing, or screenshots. The observation is the test.
4. Present the alternatives, the evidence, your recommendation, and the scratch path.
   Delete or clearly mark the throwaway. Hand the chosen direction to Feature.

Reserve questions to the user for genuine product or preference calls no experiment
can settle.

## Hillclimb

You own the metric. Distinct from Bug fix (one defect) and from a one-off Perf fix: a
loop of measured attempts against a target, and only accepted wins survive.

1. Name the metric, its unit, the target, and the probe that measures it the same way
   every time: a `drush php:script` timing a service call, `Database::startLog()` query
   counts (**performance-audit** skill), an Xdebug profile (**xdebug-profiling**), a
   Playwright timing of the page. Build the probe first and commit to it; measure the
   baseline three times and keep the median.
2. Each iteration: one hypothesis, the smallest change that tests it (delegated to the
   specialist), measure with the same probe, then keep it only if the metric moved
   toward the target; otherwise revert it completely. No "might help" leftovers.
3. Log every iteration in the task notes: `bd update <id> --notes "hillclimb <n>:
   <hypothesis> | before <x> after <y> | kept|reverted"`.
4. Stop at the target, or after three consecutive iterations without a win: report the
   plateau and the next family of hypotheses, do not keep grinding.
5. Summary: baseline, final value, the accepted changes with their deltas, the rejected
   hypotheses with their evidence, `code-review` CODE mode on the accepted diff.

## Issue intake

You own the restatement. Input is a ticket (Linear, drupal.org, an email, a chat
thread); output is a reproduced problem routed to its playbook, or a precise reply
about why it could not be reproduced. Never start fixing from the ticket's words.

1. Read the source in full (the MCP for the tracker when available, otherwise the
   pasted text). Restate in your own words: expected behavior, actual behavior, who is
   affected, environment (Drupal and PHP versions, module versions, roles, language,
   cache state), and the repro steps as you understand them. State what the ticket
   does NOT say.
2. Treat the reporter's diagnosis as a hypothesis, not a finding (**epistemic-discipline**
   §7): users report symptoms reliably and causes unreliably.
3. Reproduce on the real surface with the project's `verify-<site>` skill when it
   exists (its feature map names the entry points), otherwise per the Bug fix step 1.
   Paste the evidence. If it does not reproduce, tighten the conditions from step 1
   before declaring it; a non-repro report names exactly what was tried.
4. Route: reproduced defect → Bug fix; behavior as designed → reply with the evidence
   and the design reason (Investigation step 3 for the "why"); missing information →
   the one or two questions whose answers would let you reproduce, nothing else.
5. If the ticket lives in a tracker you can write to, post the restatement and the
   repro result there only when the user asks; otherwise it goes in your summary.

## Autonomous run (Ralph Loop)

You own the exit condition. There is no user to ask.

1. State the exit predicate before the first iteration: `bd ready --json` empty, the
   named tests green, the page state observed. Never relax it to declare victory.
2. Each iteration: pick the next ready task, make the smallest change the evidence
   justifies, verify it, close the task or revert. Keep the decision trail in Beads:
   `bd update <id> --notes "<what changed> | why | evidence: <command/file:line> |
   result: <tests green|reverted|blocked>"` — one row per iteration, evidence as a
   pointer, not prose.
3. Assumptions go in the task notes as `ASSUMPTION: ...` (coding-behavior §1) and the
   most conservative interpretation wins.
4. Discoveries are yours: file a new `bd create` for out-of-scope findings, fix
   blocking tooling in its own task, never park reversible work for the human.
5. A plateau is not a stop: change the approach. A genuine dead end is: record it in
   the task notes and stop, do not spin.

## Session handoff

**Pause safely** (explicit stop, context compaction near, going offline):

1. Stop at a safe boundary: finish or back out of the current atomic step; never leave
   a half-applied SEARCH/REPLACE set or a broken `.module` file.
2. Make the state durable without git writes: the Beads task notes carry intent, what
   is done and VERIFIED, what is NOT VERIFIED, the next action, key files, and gotchas
   (`bd update <id> --notes "Paused at: ..."`); the Implementation Contract stays in
   `plan-<task-id>.md`. Say plainly what is on disk versus still only in your head.

**Pick up** (resuming another session's work):

1. Read the trail first: `bd show <id> --json`, `plan-<task-id>.md`, `git status`,
   `git diff`, `LESSONS_LEARNED.md`. The trail is authoritative input — do not redo
   completed work.
2. Diff done versus planned and name the resume point.
3. Verify the inherited claims against the real artifact before building on them (run
   the named test, load the page). A prior self-report is not proof.
4. Route the remaining work to its playbook.
