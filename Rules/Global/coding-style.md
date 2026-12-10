# Coding Style

## Principles

- **Immutability**: create new objects; never mutate existing ones.
- **KISS**: the simplest solution that works; clarity over cleverness.
- **DRY**: extract logic once repetition is real, not speculative.
- **YAGNI**: build nothing before it is needed.

## File Organization

Many small files over few large ones: 200-400 lines typical, 800 max. Organize by feature or domain,
not by type.

## Authored governance documents

The same limits apply to rules and docs. **A file loaded into every session is an index, not a
container.** `CLAUDE.md` holds what binds every change, plus one line per topic pointing at the file
that holds the rest: `docs/rules/<practice>.md`, `docs/architecture/<subsystem>.md`, `docs/adr/`.
Consult the relevant file rather than reproducing its content.

### How a rule is written

**A rule is an instruction for future work**: what to do, or not do, in terms that apply to any task
in the project. The finding that prompted it and the argument for it go in the ADR or the review log.

- Short sentences, one idea each.
- An entry in `CLAUDE.md` is about 5 lines; a topic file past 40 lines is a prompt to ask whether it
  holds the rule or the argument for it. These are triggers to look, not ceilings.
- Where the reasoning is needed, point at it in one clause: "why: `docs/adr/0014`".
- **Not rules**, so leave them out: revision history, incident stories, dates or milestones as
  justification, and copies of what another file or the code holds.

Bad: "File-size cap is 2400 lines (raised from the global 800, to 1400 on 2026-08-04, ...)."
Good: "File-size cap is 2400 lines. Split a file only where a real seam exists, never to meet the
number."

**An override names what it overrides**: "Overrides `<file>`: <what is different here>." When a
project keeps overriding the same store rule, fix the store rule.

`wrap-it-up` applies this standard when it proposes a rule, and its truth pass re-checks existing
entries each wrap.

## Error Handling and Input Validation

- Handle errors explicitly at every level; never swallow one silently. Show users a clear message;
  log the detail server-side.
- Validate at system boundaries: all user input, API responses and file content. Use schema
  validation where available. Fail fast with a clear message.

## Naming Conventions

- Variables and functions: `camelCase`, descriptive. Booleans: `is`, `has`, `should` or `can` prefix.
- Types, interfaces and components: `PascalCase`. Constants: `UPPER_SNAKE_CASE`.
- Name meaningful numbers as constants; no magic numbers.

## Comments

Default to no comment. Code says what it does; a comment must earn its place.

Write one only when it is one of these two:

- **Purpose**: a file or exported-function header: what it is for and what it guarantees. One to
  three lines, or the doc-comment format a stack rule requires (JSDoc, `///`).
- **Guard**: a constraint a reader would otherwise "fix": "must run before X, because Y". One or two
  lines; longer reasoning goes in an ADR with a pointer: "why: docs/adr/0035". A comment a stack rule
  requires, such as Rust's `// SAFETY:` or the reason on a lint suppression, is a guard.

Before writing a comment, try a clearer name or a smaller function instead.

Never in a comment:

- How the code came to be: milestones, dates, review findings, measurements, earlier behaviour.
  These go in the commit message, the review log, or the ADR.
- Excuses: "simplified for now", "temporary", a bare `TODO`. Fix it now, or record a checklist task
  and leave no comment.
- A restatement of the line below it.

```javascript
// BAD: history, a finding and a measurement, none of which the code needs
// Memoized at M53 after the security review measured 1688 ms on a 1000-batch plan
const totalDurCache = new Map();

// GOOD: the one fact a reader would otherwise get wrong
// Per call, not module-level: repeated envelope runs must not accumulate entries.
const totalDurCache = new Map();
```
