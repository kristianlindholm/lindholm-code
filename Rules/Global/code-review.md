# Code Review Standards

## When to review

- After a milestone: invoke the `code-reviewer` agent without asking; the user's invocation of the
  milestone skill is the request. Pass the diff and the milestone's done-criteria. Reviewing the diff
  yourself does not satisfy this gate; if the agent cannot run, say so and stop for a decision.
- After a minor change: recommend a review and ask: "This change is small enough to skip review, but
  I recommend running one because [reason]. Review now? (Y/N)"
- Before merging to a shared branch, and whenever security-sensitive or architectural code changed.

## Review checklist

- [ ] Code is readable and well-named
- [ ] Functions are focused (<50 lines), files cohesive (<800 lines), nesting 4 levels or less
- [ ] Errors are handled explicitly
- [ ] No hardcoded secrets, no debug statements
- [ ] Comments meet `coding-style.md` "Comments"
- [ ] New behaviour has tests, placed per `testing.md` "Where tests go", checking behaviour, not wording or layout
- [ ] No heavyweight resource (browser, database, container, server) started per test

## Security triggers

Use the `security-reviewer` agent when the change touches authentication or authorization, user
input, database queries, the file system, external API calls, cryptography, or payments.

## Severity levels

| Level | Meaning | Action |
|-------|---------|--------|
| CRITICAL | Security vulnerability or data loss risk | Block: fix before merge |
| HIGH | Bug or significant quality issue | Fix before merge |
| MEDIUM | Maintainability concern | Fix when reasonable |
| LOW | Style or minor suggestion | Optional |

## Before reporting a finding

Ask: **is this also true of something the change did not touch?** Check one file or case the change
did not affect. If the property is there too, it is the environment, not the change: drop the finding.
A tool flag that "reveals" a problem may be manufacturing it; ask what its output would be if nothing
were wrong.

## Receiving review feedback

Findings from a user, an agent or a PR reviewer are claims to verify, not orders.

- Verify each finding against the codebase before implementing it. Trust the user's; check an agent's
  or an external reviewer's harder.
- If any finding is unclear, ask about all unclear ones before implementing any.
- Implement the fix or push back with technical reasoning. Push back when a finding breaks existing
  behaviour, is wrong for this stack, adds something nothing uses, or conflicts with a decision the
  user made (raise that one with the user).
- Answer with the fix, not with agreement or thanks.
- Fix CRITICAL and HIGH before proceeding. A confirmed bug gets a failing test first.

## The fix gets reviewed too

Once CRITICAL and HIGH findings are fixed, dispatch the reviewer once more over the fix diff only:
`git diff <snapshot>`, against the `git stash create` commit recorded before the first dispatch. If
that pass returns a new CRITICAL or HIGH, do not fix again: the design is likely wrong. Stop and raise
it with the user.
