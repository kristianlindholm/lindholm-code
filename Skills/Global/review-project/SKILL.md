---
name: review-project
description: Staged, whole-codebase quality review, one area at a time, with a dated report and separately approved fixes.
disable-model-invocation: true
---

# Review Project

Reviews a whole project one area at a time and leaves a dated report in `docs/reviews/` that is
both the running checkpoint and, at the end, the review's record.

Change no file in the product until the user approves a fix. Approval to keep reviewing is not
approval to edit.

Security is not part of this review. At the end, recommend `/security-check`.

## Step 1 — Start or resume

Look in `docs/reviews/` for a report whose status is not `Complete`.

- Found: read it, compare its recorded commit and working-tree state with the current tree, and
  note what changed since. Continue at its next area. Interpret a short reply from the user against
  the last decision recorded there; if that decision is missing or unclear, ask.
- Not found: start a new review at Step 2.

Done: either a report is open and reconciled with the current tree, or a new review is starting.

## Step 2 — Map the project

Read `CLAUDE.md` and its `## Rules` index, `docs/PRD.md`, and the ADRs that exist. Identify:

- the actual users and the critical workflows;
- supported environments, invariants, and the test and build commands;
- the maintained components, entry points, tests, configuration and data boundaries;
- generated and third-party material, which is not reviewed as owned code;
- uncommitted changes, which are part of the review target.

Done: a component map exists that every area's coverage can be checked against.

## Step 3 — Agree the plan

Propose an ordered list of areas. Use the user's list and order when they gave one. Otherwise use
the ten areas below, adapted to the product: say why any area is dropped, and name material gaps,
such as deployment or privacy, as additions. For any area not in "Review areas", draft its checks
here, in the same form, so they can be agreed with the plan.

On approval, create `docs/reviews/YYYY-MM-DD-project-review.md` (today's date) holding:

- status (`In progress`), start commit, and the working-tree state at the start;
- the component map from Step 2;
- the agreed areas in order, each with its status;
- a findings table: ID, area, location, severity, status;
- the pending decision and the next area.

Update this file after every decision from here on.

Done: the user approved the plan and the report file exists with it.

## Step 4 — Review one area

Snapshot the tree as `agents.md` describes, then dispatch the `code-reviewer` agent **area-scoped**.
The brief names the area, pastes its checks (from "Review areas" below, or as agreed in Step 3), lists the components in
scope, names the project rule files that area touches, and gives `.claude/scratch/review/` for any
fixture or script. Invoking this skill is the request for that agent: dispatch it without asking.

Area 9 is the exception. It drives the running app, which the agent cannot do, so run it yourself.

When the agent returns, compare the tree with the snapshot. Then treat its findings as claims, per
`code-review.md`, "Receiving review feedback": confirm each against the code, and reproduce
suspected defects where that is practical. Give each root cause one ID, `<area>.<n>`, and
cross-reference it wherever it shows up again. Record findings that belong to another area under
that area's ID range; raise an urgent one now.

Done: every component in scope for this area was covered or is named as not covered, and every
confirmed finding has an ID in the report file.

## Step 5 — Report and decide

Deliver the area's report in chat, in this order:

1. Area number and name, and the scope actually covered.
2. Strengths worth keeping.
3. Findings, most severe first, using the flagging convention. Each gives its ID, location,
   evidence (observed, read in code, or untested risk), consequence, and one recommended action.
   Include measurements where they drive the decision.
4. Gaps: what could not be checked, and why.

A clean area is reported as clean. Never invent findings to fill the report.

Close with one numbered decision, recommended option marked: normally fix all, fix a named
subset, or defer and move to the next area. For a clean area, offer to move on. If the user has
already authorised a continuous review, record the report and carry on to the next area.

Approved fixes go to Step 6. Otherwise the next area starts again at Step 4; after the last area,
go to Step 7.

Done: the report is in chat and in the report file, and the user's decision, or the standing
authorisation to continue, is recorded.

## Step 6 — Fix and verify

Before the first edit, run `git stash create` and record the commit id: it is the base the fix
review diffs against. Apply only the approved findings. Leave unrelated work alone. Keep risky refactors apart from
routine fixes. A behaviour change or a material trade-off the user has not approved needs its own
decision.

- A confirmed defect gets a failing test first, through the `tdd` skill.
- Before changing a complex algorithm, capture its current outputs and compare them afterwards.
- Repeat performance measurements under the original conditions.
- Prove each fix with the narrowest check that settles it, then run the full suite once for the
  batch. Keep existing failures, new regressions, and checks that could not run apart.
- Then review the fix, per `code-review.md`, "The fix gets reviewed too": dispatch `code-reviewer`
  diff-scoped over `git diff <that id>`, leaving out `docs/reviews/`.

Then the next area starts again at Step 4, offered or, under a standing authorisation, begun;
after the last area, go to Step 7.

Done: each approved finding is marked fixed and verified, or open with its reason, in the report
file.

## Step 7 — Close

When every agreed area is done, finish the report file: set status to `Complete`, and summarise
the areas covered, verified changes, deferred risks, and scope that was not verified.

If `docs/PROGRESS.md`'s Final gate carries the quality-review box, every milestone is complete, and
no CRITICAL finding is open, tick it, as `security-check` ticks its own.

Recommend `/security-check` for the security audit this review left out. Committing the report and
the fixes is separate work; do it only if asked.

Done: the report file reads as a complete record of the review, and `/security-check` has been
recommended.

## Review areas

1. **Comments.** Apply the project's comment standard (`coding-style.md`, "Comments"). Ask what
   understanding is lost if a comment goes. Keep purpose headers, guards, public contracts,
   required notices and tool directives. Flag stale claims, narration and work history.
2. **Tests.** Apply `testing.md`. For each test, name the behaviour it protects and a regression it
   would catch. Flag tests that mirror the implementation, copy expected results from production
   logic, or pin incidental wording. Before retiring a test, prove its replacement can fail.
3. **Redundancy and simplification.** Before calling code dead, trace callers, dynamic
   registration, public entry points and build variants. Merge similar code only when the cases
   should change together. Preserve behaviour; add no abstraction nothing needs yet.
4. **Performance.** Measure representative operations at normal and demanding sizes: startup,
   editing, rendering, scrolling, throughput or memory, as fits. Record workload, environment,
   repetitions and spread. Compare like for like, and keep measured gains apart from estimates.
   State any cost in fidelity, complexity or function before recommending a trade-off.
5. **Interfaces.** Trace producers and consumers across modules, services and external formats.
   Check units, identifiers, optional values, ownership, errors, compatibility and timing
   assumptions.
6. **Correctness.** Work out expected results from the product rules and independent examples.
   Exercise boundaries, invalid input, ordering, and rules that interact. Name the cases the
   requirements cannot settle.
7. **Data integrity.** Follow data through creation, saving, migration, import, export and
   recovery. Check round trips, interrupted writes, stale versions, conflicts and irreversible
   actions, using disposable data.
8. **State management.** Trace each source of truth and its transitions across edits,
   cancellation, navigation, concurrency, retries and undo. Check stale results, invalidation and
   cleanup. Keep transient state apart from saved records.
9. **Interaction.** Drive the critical workflows in the running app on its supported surfaces:
   - each workflow completes;
   - every action gives feedback: progress while it runs, then success or a clear error;
   - after an error the user can correct and retry without losing their input;
   - destructive or irreversible actions are confirmed or can be undone;
   - focus lands somewhere sensible after dialogs, navigation and errors;
   - text and layout stay readable at the supported window sizes.
   For a command-line tool: prompts, output, exit codes, and whether an interruption leaves state
   consistent. Check accessibility (screen-reader names, contrast, keyboard-only use) only when the
   project's rules or PRD require it. State what driving the app could not establish.
10. **Maintainability and readability.** Trace a likely future change. Look for ambiguous names,
    hidden dependencies, tangled responsibilities, fragile argument lists and misleading error
    handling. Justify a refactor by a concrete failure or change cost; size alone is weak evidence.
