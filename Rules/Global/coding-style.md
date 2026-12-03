# Coding Style

## Immutability (CRITICAL)

ALWAYS create new objects, NEVER mutate existing ones:

```
// Pseudocode
WRONG:  modify(original, field, value) → changes original in-place
CORRECT: update(original, field, value) → returns new copy with change
```

Rationale: Immutable data prevents hidden side effects, makes debugging easier, and enables safe concurrency.

## Core Principles

### KISS (Keep It Simple)

- Prefer the simplest solution that actually works
- Avoid premature optimization
- Optimize for clarity over cleverness

### DRY (Don't Repeat Yourself)

- Extract repeated logic into shared functions or utilities
- Avoid copy-paste implementation drift
- Introduce abstractions when repetition is real, not speculative

### YAGNI (You Aren't Gonna Need It)

- Do not build features or abstractions before they are needed
- Avoid speculative generality
- Start simple, then refactor when the pressure is real

## File Organization

MANY SMALL FILES > FEW LARGE FILES:
- High cohesion, low coupling
- 200-400 lines typical, 800 max
- Extract utilities from large modules
- Organize by feature/domain, not by type

## Authored governance documents

The limits above govern code, and the same ones apply here: 200-400 lines typical, 800 max.
Every line in a file loaded into every session is paid for in every session.

**A file loaded into every session is an index, not a container.** `CLAUDE.md` holds what binds
*every* change, plus one line per topic pointing at the file that holds the rest. Detail lives in
`docs/rules/<practice>.md`, `docs/architecture/<subsystem>.md`, and `docs/adr/`, consulted when
the work touches them. **Consult the relevant file rather than reproducing its content.**

### How a rule is written

**A rule is an instruction for future work.** It says what to do, or not do, from now on, in
terms that apply to any task in the project. It is not an account of what went wrong once. The
finding that prompted it, and the argument for it, go in the ADR or the review log.

- Short sentences, one idea each. A sentence past about 25 words is a signal to split it.
- An entry in `CLAUDE.md` is about 5 lines. In a topic file, 40 lines is the point to stop and
  ask whether what has accumulated is the rule or the argument for it.
- Where a reader needs the reasoning, point at it in one clause: "why: `docs/adr/0014`".

These numbers are triggers to look, not hard ceilings.

**Not rules — leave these out:**

| Shape | Looks like | Where it belongs |
|---|---|---|
| Revision history | "raised to 1400 on …, to 1500 on …" | the ADR; the rule states today's value |
| Incident story | "a second import duplicated a lane" | the ADR or review log; keep only the instruction |
| A date, milestone or task as justification | "sharpened at M47", "the 2026-09-02 feedback round" | git and the ADR |
| A copy of what another file or the code holds | a list of every module, a repeat of `testing.md` | a pointer to that file |

Bad: "File-size cap is 2400 lines (raised from the global 800, to 1400 on 2026-08-04, … — three
times the cap pushed toward changes that made the code worse …)."
Good: "File-size cap is 2400 lines. Split a file only where a real seam exists, never to meet the
number."

**An override names what it overrides.** A project rule beats a stack rule, which beats a global
one. A rule that contradicts another without saying so wins without anyone deciding it should.
Write it as "Overrides `<file>`: <what is different here>." When a project keeps overriding the
same store rule, the store rule is the likely defect, and it is fixed in the store.

**A standard nothing checks is a prose hint.** `wrap-it-up` applies this standard when it proposes
a rule. Its truth pass reads existing entries back each wrap and offers a rewrite for any that fail
it, through the same approval gate as a new rule.

## Error Handling

ALWAYS handle errors comprehensively:
- Handle errors explicitly at every level
- Provide user-friendly error messages in UI-facing code
- Log detailed error context on the server side
- Never silently swallow errors

## Input Validation

ALWAYS validate at system boundaries:
- Validate all user input before processing
- Use schema-based validation where available
- Fail fast with clear error messages
- Never trust external data (API responses, user input, file content)

## Naming Conventions

- Variables and functions: `camelCase` with descriptive names
- Booleans: prefer `is`, `has`, `should`, or `can` prefixes
- Interfaces, types, and components: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Custom hooks: `camelCase` with a `use` prefix

## Comments

Default to no comment. Code says what it does; a comment must earn its place.

Write one only when it is one of these two:

- **Purpose** — a file or exported-function header: what it is for and what it guarantees.
  One to three lines, or the structured doc-comment format a stack rule requires (JSDoc, `///`).
- **Guard** — a constraint a reader would otherwise "fix": "must run before X, because Y".
  One or two lines. If the reason needs more, it belongs in an ADR; leave a pointer:
  "why: docs/adr/0035". A comment a stack rule requires, such as Rust's `// SAFETY:` or the
  reason on a lint suppression, is a guard.

Before writing a comment, try a clearer name or a smaller function instead.

Never in a comment:

- How the code came to be: milestones, dates, review findings, measurements, earlier
  behaviour. These go in the commit message, the review log, or the ADR.
- Excuses: "simplified for now", "temporary", a bare `TODO`. The next reader takes them as
  permission to copy the shortcut. Fix it now, or record it as a checklist task and leave no
  comment.
- A restatement of the line below it.

```javascript
// BAD: history, a finding and a measurement, none of which the code needs
// Memoized at M53 after the security review measured 1688 ms on a 1000-batch plan
// (docs/CHECKLIST.md 2026-09-06). Previously this walked every phase per batch.
const totalDurCache = new Map();

// GOOD: the one fact a reader would otherwise get wrong
// Per call, not module-level: repeated envelope runs must not accumulate entries.
const totalDurCache = new Map();
```

## Code Smells to Avoid

### Deep Nesting

Prefer early returns over nested conditionals once the logic starts stacking.

### Magic Numbers

Use named constants for meaningful thresholds, delays, and limits.

### Long Functions

Split large functions into focused pieces with clear responsibilities.

## Code Quality Checklist

Before marking work complete:
- [ ] Code is readable and well-named
- [ ] Functions are small (<50 lines)
- [ ] Files are focused (<800 lines)
- [ ] No deep nesting (>4 levels)
- [ ] Proper error handling
- [ ] No hardcoded values (use constants or config)
- [ ] No mutation (immutable patterns used)
- [ ] Every comment is a purpose header or a guard; none carries history or an excuse

## Related rules

- [code-review.md](code-review.md) — the review checklist enforces these standards.
- [patterns.md](patterns.md) — design patterns that build on these principles.
