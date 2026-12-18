---
name: continue-project
description: Integrity check before any session work begins — establish where the project stands before starting.
disable-model-invocation: true
---

# Continue Project

Establishes where a project stands — session state, language coverage, and git integrity — before any new work begins.

Do not skip this. Do not start coding before it completes.

## Step 1 — Read CLAUDE.md

Orient to project conventions, tech stack, and project-specific rules. These apply to everything done in this session. Note the Project Layout section: product code lives under `product/`, governing documents under `docs/`, user-supplied input under `resources/`. Confirm those three folders exist; if the project predates this layout (docs at the root), surface it rather than assuming the new paths.

`CLAUDE.md` is an index — the rules binding every change, plus a `## Rules` table naming the topic files under `docs/rules/` and `docs/architecture/` that hold the rest. **Read the index, not the files it names.** Which of them a session needs is decided by the work, in `implement-milestone` Step 2 or `implement-task` Step 3; loading them all at session start is the one way to make this arrangement cost more than the single file it replaced.

A project without `docs/rules/` or `docs/architecture/` predates this arrangement, exactly like docs at the root. That is not drift and not a gap: those folders are created when the first rule or subsystem note is agreed. Note it and carry on.

Done: project conventions, stack, and rules are loaded and will govern this session, the expected folder layout is confirmed or its absence noted, and the Rules index is read without its topic files.

## Step 2 — Check for new languages

Run this check once, at session start. Do not re-check mid-session.

List what is currently activated in `.claude/rules/`, `.claude/skills/`, and `.claude/agents/`. Then scan `product/` (where the product code and its manifests live) for these language indicator files:

| Indicator | Language |
|---|---|
| `package.json`, `tsconfig.json`, `*.ts`, `*.tsx` | TypeScript |
| `*.tsx`, `*.jsx` with React imports | React |
| `requirements.txt`, `pyproject.toml`, `*.py` | Python |
| `go.mod` | Go |
| `Cargo.toml` | Rust |
| `*.swift`, `Package.swift` | Swift |
| `build.gradle`, `*.kt` | Kotlin |
| `pom.xml`, `*.java` | Java |
| `composer.json`, `*.php` | PHP |
| `Gemfile`, `*.rb` | Ruby |
| `pubspec.yaml`, `*.dart` | Dart / Flutter |

Also look for tooling: a Dockerfile, Prisma schema, `@nestjs/core`, Postgres or Redis in a manifest or compose file, a migrations folder, a CI deploy workflow. `/new-project` Gate 2 step 1 maps each to its skills.

For each detected language or tooling, check whether its ruleset, skills, and agents are already present under `.claude/`. If everything is present, there is no gap.

If a gap is found, ask once:
> "The project appears to use [language] but [ruleset / skill / agent] is not activated. Activate now? (Y/N)"

On no: proceed — do not ask again this session.

On yes: activate the missing artifacts by performing `/new-project`'s activation procedure (Gate 2, steps 1-4) for each detected-but-missing language or tooling. Map each one to its row in that skill's tech-choice or tooling table, and source the copies from the store root (see below). That procedure is the single source of truth for the copy: which artifacts map to which language, where they land (`.claude/rules/<lang>/<topic>.md` with the `Stack_specific/` marker dropped), deduplication, and skip-on-no-match.

Then give each newly copied rule its line in `CLAUDE.md`'s `## Rules` index. **In a project that
predates the index there is no such heading** — add it, listing the rules already provisioned
under `.claude/rules/` as well as the new ones, and leave the rest of the file alone. Converting
the whole file is migration work, not something to do inside a language-activation step.

Resolve the store root once: read `storeRoot` from `.claude/wrap-it-up.json`. If it is absent, ask the user for the absolute path to the Lindholm Code store (where this configuration repository lives), use it, and write it back into `.claude/wrap-it-up.json` so it is asked only once.

Done: every detected language is either already activated or has been offered activation once, and any accepted activation has been copied in.

## Step 3 — Determine project state

First, check `.claude/sessions/` for `save-session` handoff files:
- Exactly one: read it and prepare to suggest resuming that work.
- More than one: read the most recent, list the others, and ask which to resume.
- None: continue with milestone state below.

Then check `docs/CHECKLIST.md` for parked tasks (created by `save-for-later` and `give-feedback`):
- Present: read it. Note the open `[ ]` items and any `[x]` items that are done and awaiting commit.
- Absent or empty: no parked tasks to surface.

If docs/PROGRESS.md has no RESUME HERE section **and** no milestone row is complete:
- This is the first session after `/new-project`.
- Read the Delivery Milestones table in docs/PROGRESS.md — identify Milestone 1.
- Report: "First session. Milestone 1 is [name]." Recommend `/implement-milestone` to begin it — or, if `.claude/wrap-it-up.json` records `"mode": "prototype"`, recommend `/build-prototype`, which runs the whole plan in one go. Stop here.

Otherwise — a RESUME HERE section is present, or milestones are already complete without one:
- Read that section if it exists.
- Read `.claude/wrap-it-up.json` — note `lastWrappedSha` and `lastWrappedAt`.

Then read `mode` from `.claude/wrap-it-up.json` and the Delivery Milestones table together with the Final gate section. A prototype classifies differently from a product: its Final gate is not due until `promote-prototype` has hardened every milestone, so a prototype is never awaiting-final-gate.

- **Prototype (`"mode": "prototype"`) with every milestone complete:** classify as awaiting-promotion. Do not surface the Final gate — it belongs to the end of promotion's hardening stage, not to the prototype.
- **Prototype with milestones still pending:** the build is unfinished. Neither the Final gate nor promotion is due.
- Every milestone complete and a Final gate box unticked (`- [ ]`): the delivery plan is finished and what remains is the codebase-wide review, then the security audit. Classify the project as awaiting-final-gate.
- Every milestone complete and no Final gate section present (a project predating it): classify it the same way, and offer to add the section to docs/PROGRESS.md.
- Milestones still pending: the Final gate is not yet due. Do not surface it.

`docs/PROGRESS-ARCHIVE.md` (if present) is the project's **cold history** — completed-milestone
narratives, per-milestone review logs, and the merge log that `wrap-it-up` rolls out of the warm
doc. It is deliberately **not** part of the resume path: do not read it at session start. Consult
it **on demand** later, when a specific question needs a past decision or review finding — it is a
reachable resource, not a forbidden one.

Done: the project is classified as first-session, resumable-from-session-file, resumable-from-milestone, awaiting-promotion, or awaiting-final-gate, with the relevant file read; and any parked checklist tasks are noted.

## Step 4 — Check git integrity

**Version-control integrity first** — read `gitBackend` from `.claude/wrap-it-up.json`:
- **`github`:** confirm `origin` resolves (`git remote get-url origin`). If it does not,
  this is drift — a GitHub-backed project has lost its remote. Make it a stopping
  condition; do not begin work until it is fixed (re-add the remote, or republish via
  `gh repo create --source=. --remote=origin --push`).
  Then run `git fetch origin` and compare local `main` with `origin/main`
  (`git rev-list --left-right --count main...origin/main`). Behind means work was merged on
  GitHub and never pulled; ahead means commits not yet pushed; both means they have diverged.
  Also note when the checked-out branch is one GitHub has already merged. Each is drift, reported
  in Step 5. Offer a fast-forward pull only when local `main` is purely behind.
- **`none`:** no version control — skip the git checks below entirely.
- **No `gitBackend` (legacy config):** if `origin` resolves, record `gitBackend: github`;
  if the config has `remote: null` or no remote, flag the legacy local-only project as a
  stopping condition (GitHub-or-nothing no longer allows it) and offer to publish to GitHub
  or record `gitBackend: none`.

Then the baseline drift check — run this only when the project uses git and `lastWrappedSha` is set:
- No git repository: note it, skip drift detection, and proceed — there is no baseline to compare against (the same stance `wrap-it-up` takes).
- `lastWrappedSha` not set (no wrap has happened yet): skip the diff; `git status` alone is enough.

When the baseline exists:

Run: `git status`
Run: `git diff <lastWrappedSha>`

Evaluate:
- Are there uncommitted changes?
- Has the working tree drifted from the last wrapped state?
- Do uncommitted changes match the current milestone scope, or are they unexpected?

Done: the working tree is classified as clean or drifted, with drifting files named — or the git checks are explicitly skipped with the reason stated.

## Step 5 — Report and wait

When this step offers the user a choice, follow the global interaction-design doctrine: one
decision per message, options as a numbered list closing with a single `Which? (1-N)`.

Clean state: print the current milestone and what is next. Recommend `/implement-milestone` to execute the next milestone to best practice. Wait for direction.

Clean state, prototype: print how much of the plan is built and what remains. Recommend `/build-prototype`, which runs the remaining milestones back to back. Note once that the project has no version control, so the working tree is its only copy.

Awaiting-final-gate: report that every milestone is complete and name the first unticked Final gate box. Recommend `/review-project` while the review box is unticked, otherwise `/security-check`. Do not recommend `/implement-milestone` — no milestone remains to run, and neither gate is one.

Awaiting-promotion: report that the prototype is complete and ask whether to promote it. Promotion publishes it to GitHub behind a blocking pre-commit gate, then hardens it milestone by milestone; until it runs, the project has no version control and nothing has been reviewed. Recommend `/promote-prototype`. Do not recommend `/security-check` — the codebase-wide audit is the last step of promotion, not a step that precedes it.

If `docs/CHECKLIST.md` holds open `[ ]` tasks: list them, numbered by open-item ordinal (count only `[ ]` items, skipping any `[x]` entries — this is how `/implement-task` resolves `<n>`), as a pickable option alongside the milestone path, and offer `/implement-task <n>` to execute one. The milestone path stays primary; the checklist is an alternative, not a replacement. These are granular parked side-tracks, distinct from docs/PROGRESS.md's milestone-scale "Deferred / future tasks". If any `[x]` done-awaiting-commit tasks exist, note them once: "done, awaiting commit — run `/wrap-it-up`".

If a saved session was found in Step 3: lead the report with it — summarize its Exact Next Step and recommend resuming that work before anything else.

Drift detected: describe the mismatch specifically — what changed, where, and how it differs from the documented state. Propose how to reconcile. Do not begin new work until the state is resolved or the drift is explicitly acknowledged by the user.

Done: the current state and recommended next action are reported, and no new work has begun.

## What counts as drift

- Uncommitted changes not related to the current milestone
- Files modified after `lastWrappedSha` that are not part of ongoing work
- Documented milestone status that does not match the actual codebase state
- Local `main` behind, ahead of, or diverged from `origin/main`, or a checked-out branch GitHub has already merged

Uncommitted work-in-progress on the current milestone is not drift — surface it but do not block on it.
