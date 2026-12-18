---
name: new-project
description: Sequential, user-confirmed gates before any code is written — requirements, architecture, design, milestones, product map, git.
disable-model-invocation: true
---

# New Project

Sequential gates before any code is written. Gate 0 opens the conversation with the user's own
brief; every gate after it produces a concrete output and requires explicit user confirmation
before the next gate opens. Gate 3 (Design Foundation) runs only for projects with a user-facing
UI; it is the only conditional gate, and every other gate runs for every project.

Do not write code. Do not skip or combine gates.

**First action, before any tool call:** ask Gate 0's first question below. Nothing is read,
listed, or inferred until all three of Gate 0's questions have been answered.

Every gate asks the user one decision at a time and waits — follow the global
interaction-design doctrine: present options as a numbered list closing with a single
`Which? (1-N)`, and never batch several questions into one prompt.

## Gate 0 — Opening Brief

The user opens the conversation, not Claude. Three questions, asked one at a time, before anything
is read, listed, or inferred. Asking costs no tool call, so there is never a reason to look first.

**Question 1 — what is being built.** Ask it on its own and wait:

> In your own words: what do you want to build?

Take the answer as given. Do not offer a guess for the user to correct, and do not follow it with
sub-questions — Gate 1's interview is where the detail is drawn out.

**Question 2 — prototype or product.** This answer changes which gates below run, so it comes
before any of them. Only once Question 1 is answered, ask:

> 1. Product — built to last: reviewed, tested where it matters, on GitHub from the first commit
> 2. Prototype — a proof of concept, built fast to find out whether it works, and promoted to a
>    product later if it earns it
>
> Which? (1-2)

**Prototype mode relaxes engineering rigor, not product thinking.** The requirements interview, the
design direction, the milestone plan, and the product map all still run — a prototype exists to
find out whether this is the right product, so cutting the thinking defeats it. What the mode drops
is the ceremony around the code: reviewer agents, test-first work, ADRs, version control, and the
confirmation gate between milestones. Every gate below states what changes, and the mode is
recorded at Gate 6.

Never infer the mode. A modest-sounding brief is not a prototype and a throwaway-looking folder is
not either — this is the user's decision about how the work will be done, and it is the single
answer that changes the most about what follows.

**Question 3 — the starting point.** Only once Question 2 is answered, ask:

> 1. Empty folder — nothing here yet
> 2. Existing code I want to build on
> 3. Notes, documents, or design references I will point you at
> 4. Something else — I will describe it
>
> Which? (1-4)

If the answer to Question 1 already implies one of these, still ask — but name the option it
points to, so the user confirms in one word instead of repeating themselves.

**Never infer the product.** A folder name, a stray README, a package manifest, or whatever files
happen to be present are not a description of what the user wants to build. Guessing from them and
asking the user to correct the guess is more work for them than starting from a blank page, and it
anchors the whole interview on Claude's guess. An empty directory offers nothing to infer from at
all: ask, and say nothing about the directory.

**Then, and only then, look.** Question 3's answer says whether there is anything to read:
- Answer 1, or any fresh start — read nothing. Go straight to Gate 1.
- Answers 2, 3, and 4 — survey only what the user named, and only to inform the Gate 1 interview.
  Report what was found in one line. Draw no conclusions about the product from it.

**Scope for `grill-me`.** Gate 1's interview runs `grill-me`, whose "explore before asking" step
assumes an existing codebase holds the answer. In this skill that step applies only to material the
user named in Question 3. Nothing about a product that does not exist yet can be answered by
exploring a directory — the user is the only source.

Gate 0 produces no file. Its output is the brief, in the user's own words, carried into Gate 1 as
the interview's opening context. It is a starting point and not a substitute: Gate 1 runs in full
however complete the brief was.

## Directory Layout

Every project this skill scaffolds uses one canonical layout. It separates authored
governance, generated code, and user-supplied input so the repository root stays clean:

```
project-root/
  CLAUDE.md          root - the harness auto-loads it; a thin pointer into docs/
  .gitignore         root
  .gitattributes     root - pins line endings so they are a repository decision
  .claude/           config: rules/, skills/, agents/, wrap-it-up.json, sessions/, scratch/
  product/           the actual product code (package.json / pyproject / Cargo.toml / etc. live here)
  docs/              authored governing documents
    PRD.md
    PROGRESS.md
    CHECKLIST.md     granular parked tasks and tactical refinements (save-for-later / give-feedback)
    DESIGN.md        UI projects only
    styleboard.html  UI projects only - generated render, flat beside DESIGN.md
    FEATURES.md      prototypes only - what the prototype does, recorded as it is built
    captures/        prototypes only - a current screenshot of each surface
    rules/           this project's own rules, one file per practice - created on first rule
      testing.md     named for the practice that selects it, matching .claude/rules/<stack>/
    architecture/    how one subsystem is built and why - created on first entry
      scheduler.md   named for the subsystem the scope or diff names
    adr/
      README.md      the ADR index - number, title, Binds
      0001-slug.md
  resources/         user-supplied input material (starting docs, design references, inspiration, spreadsheets)
```

Harness constraint — do not move these: Claude Code discovers `CLAUDE.md` and project
`.claude/` settings by walking up from the working directory, so `CLAUDE.md`,
`.gitignore`, and `.claude/` must stay at the repository root. `CLAUDE.md` stays at root
and points into `docs/`; it is not moved into `docs/`. Everything the gates below produce
lands under `docs/` (governance) or `product/` (code), never loose in the root.

## Gate 1 — Requirements

Before drafting anything, invoke the `grill-me` skill to interview the user. Lead with
understanding the end-user's need, then judge whether this is the right thing to build — do
not infer the product from a one-line prompt. Open from the Gate 0 brief: it is the interview's
starting context, never its conclusion. Grill until these are concrete:

1. Who is it for — the specific users, not a category.
2. What pain points or needs it solves — the real problem the product exists to serve.
3. Is this the right thing to build — does that need justify this product, or would a
   different (or no) product serve the user better? Challenge the premise; do not accept a
   hypothetical problem.
4. What success looks like — how you will know the need has been met.
5. Known constraints — technical, legal, time, budget, or otherwise.
6. **Usage context** — where and how the product is actually operated. Ask it as its own
   question; never infer it from the stack or from silence. It constrains layout, control
   sizing, input handling, and robustness for the whole life of the project, and it is far
   cheaper to state now than to retrofit. Present it as a numbered choice:

   1. One person's own laptop or desktop, nobody else watching
   2. A laptop, and shown on a projector or a client's screen when presenting
   3. Desktop and mobile both, in regular use
   4. Mobile-first
   5. Shared, embedded, or kiosk display
   6. Something else — I will describe it

   Then confirm the two facts that follow from the answer, so they are explicit rather than
   assumed: the **viewport range** to build for, and the **input devices** to assume (mouse
   and keyboard, touch, or both). If the answer includes a projector, a client's screen, or an
   unfamiliar resolution, note that presentation robustness applies — the layout must survive
   browser zoom and a resolution change.

Then produce docs/PRD.md capturing the outcome of that interview:
- Problem / end-user need: the pain points the product exists to serve
- Target users: who specifically will use this
- Why build this: what makes it the right thing to build for that need
- Success criteria: what "done" looks like for the product
- Known constraints: technical, legal, time, budget, or otherwise
- Usage context: where and how it is operated, the viewport range, and the input devices
  assumed. Gate 3 and every UI milestone read this field; `docs/DESIGN.md` restates it, and the
  `design/design-principles.md` rule defers to it for viewport range, control sizing, and which
  interaction decisions apply.

**Prototype:** unchanged. The interview runs in full and the PRD is written in full. A prototype
exists to find out whether this is the right product, so the requirements work is the last thing to
cut — and Gate 3 reads **usage context** out of `docs/PRD.md`, so thinning this gate leaves the
design pass improvising the one thing promotion may not change.

Present the draft. Wait for confirmation.

## Gate 2 — Architecture

Define:
- Tech stack with rationale for each choice
- Architectural shape: how the system is structured at a high level
- Key integration points: APIs, databases, authentication, external services
- Tooling choices that attach infrastructure skills: database (and whether it has migrations),
  ORM, cache, containers, deployment pipeline. Ask for any the user has not named; "none" is a
  valid answer.

For each significant decision, evaluate all three ADR criteria:
1. Hard to reverse — the cost of changing course later is meaningful
2. Surprising without context — a reader would wonder "why did they do it this way?"
3. A real trade-off — genuine alternatives existed and one was chosen for specific reasons

If all three apply, create `docs/adr/<NNNN>-<slug>.md` with sequential numbering (create the
`docs/adr/` directory if it does not exist). **This is the canonical ADR format for the whole
toolchain** — `give-feedback`, `promote-prototype` and the `architect` agent all write ADRs and
all follow it:

```markdown
# ADR <NNNN> — <title>

- **Status:** proposed | accepted | superseded by ADR <NNNN>
- **Date:** YYYY-MM-DD

## Context
Why this came up, and what constrains the choice.

## Decision
What was decided.

## Consequences
What follows, including what this rules out and which alternatives were rejected.
```

Keep the body as short as the decision allows and as long as it needs. An ADR is where a rule's
reasoning lives (see `coding-style.md`, "Authored governance documents"), so it is the one place
that is *not* bounded by a length target.

**`Binds` is what makes the ADR findable, and it lives in the index, not in the ADR.** It names
the practice (`testing`, `performance`, `security`, …) or the subsystem the decision governs.
Every reader selects on it from `docs/adr/README.md`; nothing reads it from the ADR file. Putting
it in both would restate a surface that already owns it — see `coding-style.md`, "Authored
governance documents" — and give you a second copy to keep true.

**Maintain `docs/adr/README.md`** — the index, created with the first ADR. One line per ADR:

```markdown
# ADRs

| # | Title | Binds | File |
|---|---|---|---|
| 0001 | Single-file vanilla JS, no build step | packaging | `0001-single-file-vanilla-js.md` |
```

**The `File` column is not decoration.** A reader selects by `Binds` and then has to open
something, and the slug is not derivable from the title. Without the filename the only ways to
reach the ADR are listing the directory — which the reading skills forbid — or guessing. Carry
the filename and the index is followable on its own.

Without it, `docs/adr/` is write-only: a project reaches 47 ADRs and nothing can select the three
that bind the work in hand.

**Prototype:** make the stack choice and run the activation procedure below in full — the rules,
skills, and agents provisioned there are what make the build fast, so they are not overhead. Skip
the ADRs: a prototype's implementation is explicitly replaceable, so there is no hard-to-reverse
decision to record yet. `promote-prototype` writes an ADR for any decision that still meets the
three criteria once the code has settled.

Present the architecture summary. Wait for confirmation.

After Gate 2 is confirmed, activate rulesets, skills, and agents for the project.

First, resolve the store root: ask the user for the absolute path to the Lindholm Code
store (where this configuration repository lives). Use it for every copy below — written
as `<storeRoot>` — and record it in `.claude/wrap-it-up.json` at Gate 6 so later sessions
do not have to ask again.

1. Map each confirmed tech choice using this table:

   | Tech choice | Ruleset directory | Skills | Agents |
   |---|---|---|---|
   | TypeScript / JavaScript | `Stack_specific/typescript/` | `backend-patterns` | `typescript-reviewer`, `typescript-build-resolver` |
   | React | `Stack_specific/react/` + `Stack_specific/typescript/` + `Stack_specific/design/` | `react-patterns`, `frontend-patterns`, `react-testing` | `react-reviewer`, `react-build-resolver` |
   | Angular | `Stack_specific/angular/` + `Stack_specific/typescript/` + `Stack_specific/design/` | `angular-developer` | `typescript-reviewer`, `typescript-build-resolver` |
   | Vue | `Stack_specific/vue/` + `Stack_specific/typescript/` + `Stack_specific/design/` | `vite-patterns` | `typescript-reviewer`, `typescript-build-resolver` |
   | Nuxt | `Stack_specific/nuxt/` + `Stack_specific/typescript/` + `Stack_specific/design/` | `nuxt4-patterns`, `vite-patterns` | `typescript-reviewer`, `typescript-build-resolver` |
   | Python | `Stack_specific/python/` | `python-patterns`, `python-testing` | `python-reviewer` |
   | FastAPI | `Stack_specific/python/` | `python-patterns`, `fastapi-patterns`, `python-testing` | `python-reviewer`, `fastapi-reviewer` |
   | Django | `Stack_specific/python/` | `python-patterns`, `django-patterns`, `python-testing` | `python-reviewer`, `django-reviewer`, `django-build-resolver` |
   | Go | `Stack_specific/golang/` | `golang-patterns`, `golang-testing` | `go-reviewer`, `go-build-resolver` |
   | Rust | `Stack_specific/rust/` | `rust-patterns`, `rust-testing` | `rust-reviewer`, `rust-build-resolver` |
   | Swift | `Stack_specific/swift/` | `swiftui-patterns`, `swift-protocol-di-testing` | `swift-reviewer`, `swift-build-resolver` |
   | Kotlin | `Stack_specific/kotlin/` | `kotlin-patterns`, `kotlin-testing` | `kotlin-reviewer`, `kotlin-build-resolver` |
   | Java | `Stack_specific/java/` | _(none)_ | `java-reviewer`, `java-build-resolver` |
   | C# | `Stack_specific/csharp/` | `csharp-testing` | `csharp-reviewer` |
   | C++ | `Stack_specific/cpp/` | `cpp-testing` | `cpp-reviewer`, `cpp-build-resolver` |
   | PHP | `Stack_specific/php/` | _(none)_ | `php-reviewer` |
   | Perl | `Stack_specific/perl/` | `perl-patterns`, `perl-testing` | _(none)_ |
   | Ruby | `Stack_specific/ruby/` | _(none)_ | _(none)_ |
   | Dart / Flutter | `Stack_specific/dart/` | `dart-flutter-patterns` | `flutter-reviewer`, `dart-build-resolver` |
   | F# | `Stack_specific/fsharp/` | `fsharp-testing` | `fsharp-reviewer` |
   | HarmonyOS / ArkTS | `Stack_specific/arkts/` | _(none)_ | _(none)_ |
   | Browser app, no framework (HTML, CSS and JavaScript or TypeScript) | `Stack_specific/web/` + `Stack_specific/design/` | — | — |

   "Browser app, no framework" means the app's own code builds and updates the page, with no
   React, Vue, Angular or similar. When its code is TypeScript or it has a `package.json`, match
   the TypeScript / JavaScript row as well.

   Tooling choices add skills the same way, whatever the language: PostgreSQL adds
   `postgres-patterns` and `database-migrations`; any database with migrations adds
   `database-migrations`; Vite adds `vite-patterns`; and Prisma, NestJS, Redis, Docker, a deploy
   pipeline and browser end-to-end tests with Playwright add `prisma-patterns`, `nestjs-patterns`,
   `redis-patterns`, `docker-patterns`, `deployment-patterns` and `e2e-testing`.

2. Copy each matched ruleset directory (the "Ruleset directory" column) from
   `<storeRoot>/Rules/`
   into `.claude/rules/` in the project root, dropping the `Stack_specific/`
   marker so the result is one subfolder per language:
   `.claude/rules/<lang>/<topic>.md`. Keep the rule filenames as-is.
   Do NOT copy `Global/` rules — global rules are already installed system-wide in
   `~/.claude/rules/`. Note which rules you copied: they are what the `## Rules` index lists
   when `CLAUDE.md` is created below. Skip any tech choice with no matching ruleset entry.

3. Copy each matched skill directory from
   `<storeRoot>/Skills/Stack_specific/`
   into `.claude/skills/` in the project root — preserving directory structure.
   Deduplicate: if a skill is matched by multiple tech choices, copy it once.
   Skip any skill with no matching entry in the store.

4. Copy each matched agent file from
   `<storeRoot>/Agents/Stack_specific/`
   into `.claude/agents/` in the project root.
   Deduplicate: if an agent is matched by multiple tech choices, copy it once.
   Skip any agent with no matching file in the store.

## Gate 3 — Design Foundation (UI projects only)

Establish the project's visual language once, with the user, and persist it. This gate is the
antidote to UI that gets "designed without being designed" — every later UI milestone derives
from its output instead of re-improvising.

**Conditional.** Run this gate only if Gate 2's stack includes a user-facing frontend. For
CLI, library, or API-only projects, skip it with a one-line note ("no user-facing UI — Design
Foundation gate skipped") and move to Gate 4.

**Deferrable.** Even for a UI project, the user may defer this gate — "start with the backend,
design when the first screen arrives" — rather than completing it at setup. Offer this
explicitly. Deferring is safe: `implement-milestone` creates the design foundation on the
first UI milestone if it is absent. Do not force a full UI design foundation ahead of backend
milestones (skeleton, auth, domain logic) that gain nothing from it. If deferred, record
"Design Foundation: deferred to first UI milestone" and move to Gate 4.

When run, the gate produces a signed-off design. Its rule dependencies (`design/design-quality.md`
and `design/design-principles.md`) are already provisioned by Gate 2 for every frontend stack.

1. **Interview.** Invoke the `grill-me` skill to draw out the user's design opinions,
   references, brand, tone, and hard constraints. Do not infer a visual direction from
   silence — the user has strong opinions; surface them.
2. **Design.** Invoke the `frontend-design` skill to produce a visual direction grounded in
   the PRD and the interview, meeting `design-quality.md` (aesthetics) and `design-principles.md`
   (craft floor).
3. **Render for review.** Produce a self-contained `docs/styleboard.html` — palette
   swatches, real type specimens in the chosen faces, buttons and inputs in their
   hover/focus/active states, the signature element, and one sample composition. The user
   opens it in a browser (the terminal cannot show UI).
4. **Sign-off review loop.** Present the styleboard with a one-paragraph rationale (the choices
   and the one risk taken). The user reacts; revise and re-present. Repeat until the user
   explicitly approves. This is a hard gate — do not proceed on assumption.
5. **Persist.** On approval, write `docs/DESIGN.md` from the scaffold in this
   skill's own folder, filling every placeholder from the approved direction. Carry the **usage
   context** across from `docs/PRD.md` verbatim — the scaffold's Usage context section drives the
   viewport range, control sizing, and which interaction decisions apply. Fill the **interaction
   decisions** for the surfaces that already exist; leave the rest for `implement-milestone`
   Step 5, which resolves them per surface. `docs/DESIGN.md` is the canonical text source of
   truth; `docs/styleboard.html` is its committed rendered companion. No application code is
   written here — code-level tokens are seeded by the first UI milestone, which lifts the `:root`
   block from `docs/DESIGN.md` into the real token layer.

**Prototype:** one pass, no loop. Run steps 1 through 3 and 5 as written, but replace the step 4
sign-off loop with a single presentation: commit to a direction, show the styleboard once, and take
one round of redirection if the user offers it. Do not iterate to approval. The direction is still
made deliberately — it is simply not negotiated.

Still write `docs/DESIGN.md` in full. Every prototype milestone derives its screens from it, and
promotion is not allowed to change what it produced, so an improvised visual language here becomes
permanent by default. This is the gate where a prototype's shortcuts cost the most.

Present the design foundation summary. Wait for confirmation.

## Gate 4 — Milestones

Produce an ordered list of milestones, each with:
- Name
- Scope: what is included
- Done-criteria: how to confirm completion

Create docs/PROGRESS.md with this structure:

```markdown
# PROGRESS — [Project Name]

> Last updated: [date]

## Delivery Milestones

| Milestone | Scope | Done-criteria | Status |
|---|---|---|---|
| [name] | [scope] | [criteria] | pending |

## Final gate

- [ ] Full codebase quality review — run `/review-project` once every milestone above is complete.
- [ ] Full codebase security audit — run `/security-check` once the review above is ticked.
```

One row per milestone. wrap-it-up fills in all other docs/PROGRESS.md sections on the first wrap,
and shrinks each finished row to its name, status and date, moving the rest to the archive.

The Final gate is deliberately not a milestone. It produces no code, `/implement-milestone`
never runs it, and `wrap-it-up` never triggers it. Each milestone already gets diff-scoped
reviews at its own review step; these are the single codebase-wide review and audit, run once at
the end so the assembled whole is checked and not only each part in isolation. The review runs
first because its fixes change code the audit must see. `continue-project` surfaces each box in
order once every milestone is complete, and each skill ticks its own box when it passes. A box
stays ticked only while every milestone is complete: adding a milestone unticks both. They stay
checkboxes so there is never any ambiguity about whether they were done.

**Prototype:** unchanged, at full granularity. Do not coarsen the plan to save time. These rows are
what `build-prototype` runs through back to back, and what `promote-prototype` later hardens one at
a time — and since a prototype is committed as a single commit, the rows are the *only* thing that
divides the codebase into reviewable pieces. A coarse plan makes promotion worse, not faster.

Present the milestone plan. Wait for confirmation.

## Gate 5 — Product Map

The plan is complete and the user has no further input on it. Before anything is scaffolded,
draw the product back to the user and check that Claude's picture of it matches theirs. A plan
reads as agreed even when the two sides are imagining a different product — the same sentence
hides who performs a step, what is automatic, what is carried by hand, and what the product
deliberately never touches. A diagram forces the mismatch into the open while it is still free
to fix.

**Transient, not a deliverable.** Render the map in the conversation; do not save it. No file is
written, nothing commits it, no later session or skill reads it, and it is never kept current.
What survives this gate is not the picture but the corrections it provokes, which are written
back into the documents that already carry the plan forward.

Render it as a diagram, using the best diagram capability available.

Draw these views:

1. **Usage map** (always) — every actor and the path each takes through the product end to end:
   what starts the use, the steps in order, what they get out, and what falls outside the
   product's boundary. This is the view that catches a misunderstanding; give it the most care.
   State the **usage context** from Gate 1 on this view — the device and screen each actor works
   from, and who else is watching. A tool driven at one person's laptop and one shown on a
   projector otherwise draw the identical picture, which is exactly the mismatch this gate exists
   to catch.
2. **System map** (always) — the pieces confirmed at Gate 2 and how data moves between them.
   Label every boundary: inside the product, external service, user-supplied, or explicitly
   never touched.
3. **Domain map** (only when the product has a non-trivial domain model) — the entities the
   product works with and what each one holds. Skip it for a product with no real model of its
   own.

Every node and every edge traces to `docs/PRD.md`, the architecture, or a milestone — or it is
listed as inferred below. Never draw something the user did not say and leave it unmarked.

Drawing conventions — these are about legibility, and hold whatever the diagram is drawn with:
- Group into containers, nested where the real thing nests, each named for the boundary it
  represents.
- Two-part node labels: the thing, then a short qualifier saying what it is or what it holds.
- Distinguish automatic flow from anything manual or out-of-band, and label both directions.
- Two or three accent colours at most, each carrying meaning — the product's own pieces against
  what sits outside it. Never decoration, and never the only carrier of meaning.
- One legend line per diagram, explaining any distinction the reader would otherwise guess.

Then, alongside the diagram, an **Inferred assumptions** list: numbered, one plain-language line
each, covering everything in the map that Claude decided and the user never stated — how a step
is triggered, who performs it, what happens automatically, what the product deliberately does
not do. This list is where discrepancies actually surface; a diagram on its own invites a nod.

Present the diagram and the assumptions, then ask:

1. The map matches what I have in mind
2. Something in the map is wrong — I will say what
3. Something is missing from the map
4. An inferred assumption is wrong — I will say which

Which? (1-4)

**Prototype:** unchanged, all three views. This gate matters more in prototype mode, not less: a
prototype removes every confirmation between milestones, so this is the last checkpoint before the
entire build runs unattended. It is also the cheapest possible place to discover that the product
in your head and the product in Claude's are different.

On anything but 1, fix the source and not only the picture: amend `docs/PRD.md`, the relevant
ADR, or the milestone row in `docs/PROGRESS.md`, then redraw and present again. Repeat until the
user picks 1. This is a hard gate — an unconfirmed map means the plan is not agreed. Redrawing
the diagram without amending the document it contradicts is the one failure that makes this gate
worthless.

## Gate 6 — Version Control

One decision, no third option: **will this project live on GitHub?** Every project is
either GitHub-backed — git plus a remote, with every milestone pushed and verified — or
it has no version control at all. There are no local-only git repositories.

**Prototype: do not ask this question.** A prototype has no version control — not GitHub, and not a
local repository either. Do not run `git init`, and do not write `.gitignore` or `.gitattributes`;
`promote-prototype` creates all three when the prototype becomes a product, and its blocking
pre-commit gate is what stands between prototype code and a remote. Record, and skip the rest of
this gate:

```json
{
  "gitBackend": "none",
  "mode": "prototype",
  "storeRoot": "<absolute path to the Lindholm Code store, from Gate 2>"
}
```

For a product project, ask: "Will this project live on GitHub? (Y/N)"

- **Yes → GitHub-backed.** Confirm the setup parameters (recommend the defaults; ask only
  about what the user wants to change):
  1. Repository name — default the project folder name.
  2. Visibility — default **private**.
  3. Workflow — default `merge-to-main` (feature branches, `--no-ff` merges into main).

  The owner is the authenticated `gh` account. Check `gh auth status` first; if it is not
  authenticated, STOP and tell the user to run `gh auth login`, then re-run this gate —
  never fall back to a local-only repo. The repository itself is created in the
  "Initialize and publish to GitHub" step below, after the scaffold files exist. Record:

  ```json
  {
    "gitBackend": "github",
    "mode": "product",
    "gitWorkflow": "merge-to-main",
    "mainBranch": "main",
    "remote": "origin",
    "storeRoot": "<absolute path to the Lindholm Code store, from Gate 2>"
  }
  ```

- **No → no version control.** Do not run `git init`; do not create `.gitignore` or
  `.gitattributes` (nothing to ignore, and no checkout to govern, without git). Record:

  ```json
  {
    "gitBackend": "none",
    "mode": "product",
    "storeRoot": "<absolute path to the Lindholm Code store, from Gate 2>"
  }
  ```

Carry `storeRoot` over from the path resolved in Gate 2. Wait for confirmation.

## Files Created

After all gates are confirmed, create:

**Directory skeleton** — create the three canonical folders (see Directory Layout):
- `product/` — starts empty; seed `product/.gitkeep` so the folder is tracked until the
  first milestone writes code (remove it naturally once code lands).
- `docs/` — already populated by the gates (PRD, PROGRESS, DESIGN, adr/).
- `resources/` — create it with a `resources/README.md` containing one paragraph:
  "User-supplied input material — starting documents, design references, inspiration,
  spreadsheets, and reference files you add by hand. Not generated by Claude.
  docs/DESIGN.md is the authored design foundation (output of the Design Foundation gate);
  raw inspiration and reference material the user brings in belongs here."

**.gitignore** (root, GitHub-backed projects only — skipped when `gitBackend` is `none`) — write exactly these entries:
```
# Environment — matches anywhere in the repo (root, product/, subdirectories)
.env*

# Claude harness
.claude/
*.agent-bak

# User-supplied input (not committed)
resources/

# Graphify
.graphify_*
graphify-out/

# macOS
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.Trashes

# Windows
Thumbs.db
ehthumbs.db
desktop.ini
```
The `docs/adr/` folder is committed to git, not ignored.

**.gitattributes** (root, GitHub-backed projects only — skipped when `gitBackend` is `none`) —
write exactly these entries:
```
# Line endings are a repository decision, not a per-machine accident.
# Without this file every clone's working tree is whatever that machine's git
# install defaulted to, and the same commit yields different bytes on disk.
* text=auto eol=lf

# Binary assets - never converted
*.png binary
*.jpg binary
*.jpeg binary
*.gif binary
*.ico binary
*.pdf binary
*.zip binary
*.woff binary
*.woff2 binary
*.xlsx binary
```

LF is chosen because the Write and Edit tools and bash heredocs all produce LF, so it matches
the tooling that does nearly all the writing, and it makes a CRLF file a single unambiguous
signal on every platform rather than one that depends on which machine is asking.

This governs only what git itself writes, at checkout and checkin. It has no effect on files
written by any other tool — see `~/.claude/rules/development-workflow.md`, "Changing files",
for the paths that produce which endings.

**docs/DESIGN.md** (UI projects only) — written at Gate 3 from the `DESIGN.md` scaffold in this
skill's own folder, alongside its rendered companion `docs/styleboard.html`. If Gate 3 was
deferred, both are created by the first UI milestone instead. Omitted entirely for non-UI
projects.

**CLAUDE.md** (root — stays at the repository root so the harness auto-loads it) — create it
from the `project-CLAUDE.md` scaffold in this skill's own folder. Fill every placeholder from
the confirmed gate decisions (Purpose from Gate 1; Tech Stack and Architecture from Gate 2;
visual language from Gate 3 if run; Git Conventions from Gate 6), fill the Project Layout
section from the Directory Layout above, and delete the scaffold's guidance comments. Keep it
project-specific: do not restate global preferences or the general ruleset.

**This file is an index, not a container** (`coding-style.md`, "Authored governance documents").
It holds what binds *every* change, plus one `## Rules` line per topic. Its index covers both
trees — the stack rules provisioned in Gate 2 step 2 (including `design/` for frontend stacks)
and this project's own `docs/rules/`, which starts empty and gains a file the first time a rule
is agreed. A reader does not care which tree a rule came from, so there is one index, not two.

## Initialize and publish to GitHub

Run this only when `gitBackend` is `github` (skip entirely for `none`). The scaffold
files must already exist (previous section) so they land in the first commit.

1. `git init -b main` — skip if the directory is already a git repository.
2. **Check any pre-existing files before staging them.** This skill does not require an
   empty directory, and material that was already sitting there arrives with whatever line
   endings its source gave it. Stage-everything then commits it as-is: git normalises the
   endings into the blob and never rewrites the working copies, so from that moment the
   working tree and the repository disagree and no git command will ever say so. This is the
   one moment the divergence can be caught, because it is the only moment those files pass
   through a step at all.

   For every text file that is not ignored — read the bytes, count `\r\n` against lone `\n`:
   - **Both present in one file** — repair it by normalising that file to LF. This is the
     genuinely broken state: no single ending is there for a later search to match, and git
     can never report it (mixed, all-CRLF and all-LF normalise to the same blob).
   - **Uniformly CRLF** — report it and leave it alone. It is not damage; an edit that
     matches the file's own endings works, and `.gitattributes` normalises it into the blob.
   - **`resources/` is gitignored and holds the user's own material** — never scan it, never
     rewrite it. Same for anything else `.gitignore` excludes, and for binary files.

   Report what was found in one line before staging. If nothing pre-existed, say nothing.
3. Stage everything and make the initial commit: `chore: initialize project scaffold`.
4. Create and wire the remote in one step:
   `gh repo create <name> --private --source=. --remote=origin --push` (use `--public`
   if the user chose public at Gate 6). If the name already exists on the account, STOP
   and ask whether to use the existing repo or choose a new name — do not overwrite or
   guess.
5. **Verify with evidence** before reporting success — the same discipline `wrap-it-up`
   applies to every push: `git remote get-url origin` must resolve, and
   `git rev-parse origin/main` must equal local `HEAD`. Only then report the repo as
   published. On any failure (auth lost, network, name collision), report the actual
   state, record no success, and leave the step re-runnable — never claim a publish that
   did not land.

## Closing

After files are created — and, for a GitHub-backed project, the repo published — print a
concise summary of all decisions made across the gates, including the GitHub URL (or
"no version control" for a `none` project). Then recommend the first step once the project is set
up: `/implement-milestone` to begin Milestone 1 for a product project, or `/build-prototype` to
run the whole plan in one go for a prototype.
