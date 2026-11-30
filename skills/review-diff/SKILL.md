---
name: review-diff
description: Use when a diff has to be reviewed for correctness before it ships — the current branch or working tree against its base, with no pull request needed. The canonical review method (dimensions, self-refutation, severity gate, runtime confirmation of every blocker and major) that review-pr and ticket-to-pr follow. Read-only on the code.
argument-hint: [base]
# Write stays: runtime probes and captures go to the scratchpad.
disallowed-tools:
  - Edit
  - NotebookEdit
---

Chat with the user in their language; this skill file stays in English. Findings are written in the user's language; code, paths and identifiers stay as they are.

This skill reviews a diff and produces findings. It edits no file and writes nothing to GitHub or Jira: the caller decides what happens to the findings — `review-pr` drafts comments for a human reviewer, `ticket-to-pr` fixes them.

## What the caller provides

| Input | Default when invoked directly |
|---|---|
| The diff to review | the working tree against the base: `git diff origin/<base>`, plus every untracked file (`git status --porcelain`) read whole — new files are not in `git diff` |
| The checkout every file is read from | the current directory |
| The stack to observe on | the current worktree's, through `wtm exec <branch> -- …` (see the `wtm` skill); none → say so |
| The expected behaviour | the ticket and the edge cases settled for it, then the PR body |
| The impact table and the sources matrix | the plan's, when it has them (`ticket-to-pr` step 5); none → the *Impact* dimension is still redone, with nothing to compare it to |
| The business source of truth | the one the project notes name (business rules, decisions log), when there is one; none → say so |
| The mergeability verdict | not this skill's job: the caller has it (the CI on a PR, the local gates in `ticket-to-pr`) |
| The review checklist | `~/.config/hy0sh-skills/repos/<owner>/<repo>/review.md` when it exists (`<owner>/<repo>` from `gh repo view --json nameWithOwner`); none → skip it |

The base defaults to `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`, after a `git fetch origin`.

Every claim about file content comes from that checkout, never from the diff text alone or from another branch.

## Method — inline, single agent

Review the diff **yourself, in this single agent**. Do **not** use the Workflow tool and do **not** spawn review subagents: fan-out re-pays the full context for every agent spawned and is the dominant token cost; a single-context review is far cheaper and loses no rigor at the sizes seen here. Being run as a subagent by the caller is fine — the rule is against fanning out from here.

Proceed dimension by dimension, covering only the ones the diff actually touches, from: *Impact* (every diff), *Backend logic & security*, *Frontend*, *Performance*, *Tests & coverage*, *Code quality & i18n*. For each dimension, read the relevant files from the checkout (`git diff <range> -- <path>` for the exact changes) and collect findings with: `severity` (blocker | major | suggestion | positive), `file` (path:line), `snippet`, `explanation`, `suggestion`.

*Performance* is reviewed whenever the diff adds a loop, a serializer field or a helper called per row: a query inside a loop, a related object read without `select_related`/`prefetch_related` (or the stack's equivalent), a filter left unbounded (no date, no tenant), the same computation repeated per item. Count what a request costs at 1 and at N rows from the code; a count that grows with N is at least a major when the path serves a list or a batch.

*Frontend* covers every effect or subscription the diff adds that sends a request, starts a mutation or writes state: list its dependencies and check each one is stable across renders. A function a custom hook returns without memoisation, or an object built during render, changes on every render and re-fires the effect; when the effect itself causes a render (a mutation, a state write), it loops. Trace one render cycle by hand before calling it safe.

*Tests*: an assertion on a call count inside a polling wait (`waitFor`, `eventually`) passes the first time the count is reached, so it never proves "only once". A test meant to prove a single call has to let time pass before counting.

*Tests*, imposed cases: wherever they exist in the diff, check the author listed the three cases (invalid external input: a URL parameter, a field, a script argument or file; an external call failing for one item and for all; a user action sent twice) and that each present case has a test. A missing case on a path a user reaches is a finding; by check 2 of the severity gate it stays a suggestion unless the trace shows live wrong behaviour.

*Failures*, whenever the diff adds a `catch`, a fallback (`?? ""`, `.catch(() => …)`, a default on a missing value) or a call to an external service: the cause survives in the log (the error object, its code), never only a generic message; a value that must never be missing throws rather than flows on empty; and for a call made once per item (per person, per row), say what the user sees when it fails for one item and when it fails for all. One failing item does not take the whole response down, and "unknown" (the service did not answer) is shown apart from "absent" (the service answered it is gone).

*Destructive steps*, whenever the diff adds a command or a script that deletes, drops, restores or overwrites (a database, a schema, a cache file, an installed dependency folder): every input it relies on (a metadata file, an argument, an option value) is validated before the first destructive write, never after; it says what it is about to overwrite when another checkout or person relies on it; and each way it can stop halfway is traced to the next run, which starts from that half-written state.

*Config and scripts*, whenever the diff touches a CI file, a script registry or a manifest: every name it lists exists in the file it points to; a path filter names every file the guarded job reads; a text match on a name looks for the call, not a substring that a comment or a string satisfies; a dependency range starts at the first fixed release of any advisory it was bumped for. A test fixture reshaped to dodge the defect it should expose is a finding.

Whatever the dimensions, ask of every new path the diff adds **who triggers it today**: a screen and its action, an endpoint and the front component that calls it, a scheduled task, an import, traced in the code of the reviewed branch. A path nothing reachable triggers (a back-end use case no screen calls, a state no user action produces) is reported once, at the top of the output, as `Unreachable today: <path> — <why>`. It is information, not a defect: never a blocker or a major on that ground alone, and the effort the diff spends on it (performance, edge cases) is weighed against it.

*Impact*, every review: redone from the diff alone, by grep, without trusting the plan. For each function, procedure, component, query or shared style the diff modifies, find who calls or reads it; where else the same rule or computation lives (a second copy); every other path that writes the same state; for each new write, the read it shifts (pagination, total, cache, log); in a stack of PRs, what each PR must run alone once merged alone. Then compare with the impact table of the plan when the caller provides one: a gap (a reader, a copy or a writer the table lacks, a shifted read it calls harmless) is a finding.

The search goes **outside the diff**, where reviewers find what the author missed. For every rule, filter, scope, permission or computation the diff adds or changes, find its **twins**: the other places that implement the same thing (the back-end check of a front-end rule and the reverse, the serializer and the export, the screen and the bulk action, the view permission and the condition that shows its button, the route guard and the menu entry, the component and the hook). Grep for them on the reviewed branch and compare: two implementations that disagree on one input are a defect, whichever one the diff touched. Then its **neighbours**: the sibling endpoints of the same list or module, which must apply the same scope and filter as the one the diff changed. A twin or a neighbour left unchanged when it should have followed is reported against the diff.
The cheapest twin to find is a value: for every string key, list of accepted options or boolean condition the diff writes inline, grep that literal (or the fields the condition reads) on the reviewed branch; an exported constant, a shared list or a named predicate that already holds it is imported rather than written again, and two lists of accepted values for one option (a script and the script it calls) become one.

Two kinds of twins are easy to miss. **Other writers**: for every persistent field the diff writes, list the other paths that write the same record, in the diff or not — a `save()` without a field list (`update_fields` or the equivalent), the other actor's form or serializer, an import. A path that rewrites the whole record and overwrites the field the diff adds is a defect reported against the diff. **Mirrored validation**: when the diff adds a server-side validation (required field, maximum length, format), check that the client form's schema repeats it, and the reverse.

**Renamed values**: for every identifier the diff renames or removes (an error code, a translation key, a contract field, a route path), grep the old value on the reviewed branch; a reader still on it is a defect of this diff, even when another pull request is meant to follow.

## Business conformance — every review, never skipped

Every user-visible text, value, limit, count or duration the diff adds or changes (translation files, constants, validation bounds, e-mail templates) is checked twice:

- **Against the business source of truth.** Grep it for the ticket key and for the feature's words, read the rules that apply, and cite them by id. A later update under a rule supersedes its body. A value that contradicts an active rule with no decision recorded against it is a finding: when users see it today, it goes through the severity gate like any wrong behaviour (it is deterministic); when the author announced the gap in the PR, it is a suggestion that asks for the decision, written on the PR, not left in the report. The PR body says what the author built, never what was decided: it is not a source for this check.
- **Against its twin.** For every error code, refusal or status the diff turns into a user-visible text, grep the other clients of the same back end (another app, a mobile and a web front) for the text they show for that same code. Two different texts for one case are a defect unless a recorded decision says why.

- **Against the sources matrix.** When the plan carries a "Sources, word for word" matrix (ticket, business rules, `AGENTS.md` rules of the touched folders), check every line against the code at the reviewed head, not against the plan's summary of it. A line with no realizing file and no follow-up ticket is a finding.
- **Against the ticket's validation rules.** Read the ticket yourself (the tracker the project notes name as the reference), not only the plan: each validation rule and acceptance criterion is realized in the code, or set aside explicitly in the accepted plan with its reason. A rule nobody realized nor set aside, or one the plan marks done that the code does not do, is a finding.

The review states which source it checked against. With no business source and no readable ticket, it says so in its first line.

When a review checklist was found, walk each of its items against the diff and report the ones that apply and fail like any other finding; an item the diff does not touch is skipped silently.

**Written code rules.** Check every added line against the code rules the project notes and the `AGENTS.md` (or equivalent) of the touched folders write down: the constructs they forbid, the form they require, a rule or a constant copied instead of reused. A breach is reported even when the behaviour is right: the rule is the team's, not a matter of taste. When two of these sources disagree, the `AGENTS.md` nearest to the file wins.

Then read the diff's own additions for what they make superfluous: a guard, a branch or a validation an upstream layer already guarantees (check the caller or the serializer on the reviewed branch), a helper or a parameter no caller uses once the diff is applied, a field kept only for the code it replaced. Dead code the diff creates is reported against the diff; dead code that was already there goes under pre-existing defects.

Every sentence the diff adds or changes in documentation (a docs folder, an `AGENTS.md`, a README, a comment that states a behaviour, a message a script prints) is checked against the code at the reviewed head, not against an earlier commit of the branch nor the state after a deploy: a behaviour the code no longer has (a later commit changed it), a status the PR body contradicts ("decided" while the body leaves it open), a date or an environment state that only becomes true once merged and deployed, a step a reader cannot carry out from the text (a setting to turn on with no way given). A false sentence is a suggestion at least; when a teammate would act on it (a runbook, a setup step), it goes through the severity gate like a wrong behaviour.

**Self-verify every blocker and major before reporting it.** For each, re-read the real code and trace the full flow (e.g. frontend → backend) while actively trying to **refute your own finding**: is it already neutralised upstream? a misread of the base branch? an i18n "missing key" that pluralisation resolves? Drop refuted findings, and surface notable ones in a short "dismissed false positives" note so the reader sees what was considered and dismissed. Dedupe findings that recur across dimensions. Suggestions and positives need no verification.

The static trace is the **prerequisite**, not the proof. Every trace rests on at least one implicit assumption about the framework or the runtime ("the component does not remount when the search changes", "this middleware runs before that one"), and a wrong assumption at blocker/major severity hands the author the cost of the verification. So a finding only keeps that severity once it has been **observed at runtime** — see below.

**Do not re-run the project's checks.** A review never runs the test suite, the linters, the formatters, the type-check or the build: the mergeability verdict comes from the caller. Never report "the tests might fail" or "this might not compile" against a green verdict: if a static trace suggests a compile/lint/test failure, the trace is wrong or the gate does not cover that path — say which. Judge the tests by reading them. Driving the app to observe a specific behaviour is a different activity, required for blockers and majors.

Behaviour starts with a **rigorous static trace**: read the actual call site the finding depends on (not an assumed one), the actual handler/middleware/framework code involved (not an assumed default), and cite any existing repo test that already proves part of the chain — an existing green test exercising half the chain is real evidence for that half. For a suggestion the trace is the whole story; for a blocker or a major it is only the half that tells you what to go and observe.

## Runtime confirmation of every blocker and major

Once the static trace holds, drive the real surface until you have observed the defect: the wrong label on screen, the wrong response body, the request the frontend actually sends. Cheapest first — a scoped read-only probe (`manage.py shell` one-liner, `yarn test -- --testPathPattern=<file>`) on an **already-running** stack settles some findings in seconds. When the finding is about what a user sees, that is not enough: drive the screen.

Isolation is the hard limit, not the effort. **Never** touch the shared stack, another worktree's stack, or a shared database. Use the stack the caller provides — reach it with `wtm exec <branch> -- …` and observe on the ports `wtm` printed for it, never on the main stack's ports (they serve other code). Outside a `wtm` project, use whatever disposable equivalent the project offers. Check the container actually serves the checked-out code (`grep` a symbol from the diff inside it) before trusting what you see. Another service of that stack (its database, to count rows) is reached through `wtm run <branch> -- docker compose exec -T <service> …`, never a direct `docker run` or `docker compose`: those miss the stack's project name, and need a manual approval.

**A hand-rolled `docker run` is not that equivalent, and neither is a probe that reconstructs the input by hand.** Both are the standard way this discipline gets quietly dropped: the container is isolated, so it feels compliant, but a probe that imports one module and feeds it a literal you wrote yourself only observes the half of the chain you already believed. It proves "*if* this value arrives here, the output is wrong" — never that the value arrives. That is a static trace with extra steps, and it must be labelled as one. Drive the endpoint, the command, or the screen.

**Grade first, then run — never grade to avoid the run.** The severity a finding enters this step with is what the defect would cost if real, decided on the static trace. Any finding that describes a behaviour wrong today for a user — a wrong figure, a wrong state, a wrong response, a total that can never be reached — is a blocker/major candidate and goes through this step, whatever it costs to start the stack. Only the five checks of the severity gate below can send it to the suggestions, and a suggestion that describes a live wrong behaviour names the check that sent it there. Filing it as a suggestion so that "there was nothing to confirm at runtime" is the standard way this whole section gets skipped.

**State the evidence level of each blocker/major**, in one clause: "confirmed at runtime (screenshot)" vs "confirmed by test X, green in CI" vs "confirmed by a probe". Never present a static trace as if it were observed. **A finding that runtime did not confirm is not a blocker or a major**: when the run refutes it, it goes away. When the run is genuinely out of reach (no stack for this project, an environment you cannot reproduce — tried and blocked, not merely expensive), it goes under its own heading, *Not confirmed — runtime out of reach*, with the severity the trace gives it and what blocked the observation. It counts in neither the blockers and majors nor the suggestions.

Suggestions and positives need no run: they cost the author nothing to dismiss.

## Runtime pass on the acceptance criteria

On top of the confirmation above, the review plays the acceptance criteria in the isolated stack when **both** hold: the diff changes a behaviour a user sees (a screen, a message, an e-mail), **and** criteria are available — the ticket's, or, when the ticket cannot be read, the verifiable criteria of the business rules the source of truth ties to it. A diff with no visible behaviour, or with no criteria from either source, gets no stack beyond the confirmation of a blocker or major.

Use the project's own skill for this when it has one (a ticket-verification skill), else drive the screen as the confirmation step does. Play each testable criterion once; a criterion that fails is a finding with its evidence level "confirmed at runtime". Write in the report which criteria were played, which could not be, and how long the pass took (stack start, then criteria).

No free stack is not "runtime out of reach" and is no reason to wait: deliver the static review at once, its first line saying "criteria not played: no free stack", and let the caller schedule the pass for later.

### Scenarios imposed by the change's type

The ticket's criteria follow the nominal path; what the change writes elsewhere needs its own scenarios. On top of the criteria, play on the stack those the diff's type calls for, all of them when it is of several types; played, never read. When the project notes give their own grid, it replaces this one.

- A script or a dev tool the diff adds or changes: run on a fresh stack and on the stack of another branch.
- Every command the diff writes in a doc, an `AGENTS.md` or an error message: run as written; one that does not work is a finding.
- Seed or demo data: opened on every screen it serves, with a count in the database compared to what the seed prints.
- A screen: also played in error (the API answering 500, the URL edited by hand), with the browser console open; a console error is a finding.
- The three imposed cases the author listed (see *Tests*): each replayed.

A scenario not played is listed with its reason, never left out. The no-free-stack rule above holds.

## Severity gate — reproducibility and probability, not just plausibility

Before keeping a finding at blocker/major, apply all five checks:

1. **Reproducible by a human, through ordinary use.** Can a person trigger the failure through ordinary UI/API actions? A race whose two sides both come from normal use (app startup, a user action, another tab or device, a retry, a re-render) is a major candidate to confirm at runtime, never dismissed as a timing coincidence. Only a race that needs an improbable gesture (two independent actors on the same row within the same millisecond, with nothing widening the window: a long-held lock, a slow external call, a retry loop) stays dismissed to a suggestion, with the reason in one line. This does not cover a write race between two independent actors who edit the same record through different screens (staff and an end customer, say): two *sequential* writes are enough to overwrite the data, so it is reproducible and the severity follows the data lost, not the timing.
2. **Missing test coverage is not itself a blocker/major.** If self-verification traces the change and confirms the resulting behavior is correct — consumers already handle the new state, the logic matches an established pattern elsewhere in the codebase — then the finding is "add a regression test for X," which is a suggestion, even when X is an important code path. Only keep blocker/major severity when the trace itself turns up a live, currently-wrong behavior — not when the code is right but unguarded.
3. **An unannounced behavior change is not automatically a bug.** Before flagging "this changed without being announced" as major, check whether the new behavior matches a convention already established by sibling code in the same area (same file, same component family, same layer). If it does, the finding is "call this out explicitly / confirm intentional," at suggestion level — reserve major for behavior that actually diverges from what surrounding code and users would reasonably expect.
4. **The repro has to exist outside your own fixtures.** Seed and factory data is written straight through the ORM, so it never passes the front-end validation a real user goes through, and half of it is deliberately partial. "This seeded record does not pass the form" therefore proves nothing about production. Before grading, name the path a user actually walks to that state — a draft the real flow persisted, a historical import, a creation from the agent side — and check it. If there is none, drop the finding instead of shipping it with a caveat: a caveat on an unreachable state still costs the author a reading, and the author is the one who knows it is unreachable.
5. **Check whose line it is before calling it a major of this diff.** Driving the UI turns up defects that are vivid, real, and living in files the diff never touches — a new entry point into an old bug is not a new bug. Confirm the defective line is in the diff; when it is not, report it under its own heading as a pre-existing defect, naming the untouched `file:line` and what it breaks, and let the reader choose between "fixed here" and "own ticket". Never let the blocker/major count absorb defects the diff did not introduce: it changes the verdict on the diff.

Checks 4 and 5 both guard the same trap, and it is the one runtime confirmation opens: **an observation feels like a conclusion because it was seen.** Being seen says nothing about who caused it, nor about whether anyone but you can reach it. The runtime step raises confidence that the behaviour is real — never that it belongs to this diff.

When the user pushes back asking to re-check majors/blockers on these grounds, re-run this gate on each one rather than re-asserting severity from the original pass. A withdrawn finding is stated as withdrawn, with the reason, and the verdict recomputed — not quietly softened.

Scale depth to the diff and to user emphasis: "be thorough / audit this" → cover more dimensions and refute each blocker/major harder; a quick check → a lighter pass. **Trivial diff** — ≤ 2 files, a single layer, no security/permission/data-isolation surface: a quick inline pass is enough.

## Output

The findings, grouped by severity — blockers, majors, suggestions, positives — each with its `file:line`, snippet, explanation, suggestion, and for blockers and majors the evidence level. Then the findings not confirmed because runtime was out of reach, then the dismissed false positives, then the pre-existing defects under their own heading. Then one line of accounting: how many blocker/major candidates the trace produced, and how many of them runtime confirmed, refuted, or could not reach. "Nothing to confirm at runtime" is true only when that first count is zero. The caller shapes the final presentation; invoked directly, end on one line: how many blockers and majors, and whether the diff is ready to ship.
