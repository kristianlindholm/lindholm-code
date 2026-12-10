# Code Review Standards

## Purpose

Code review ensures quality, security, and maintainability before code is merged. This rule defines when and how to conduct code reviews.

## Code Review Rule

After completing a milestone implementation: always invoke the `code-reviewer` agent without asking — the user's invocation of the milestone skill is the request. Pass the diff and the milestone's done-criteria as context. Reviewing the diff yourself is not a substitute and does not partly satisfy this gate; if the agent cannot be run, the gate is not passed — say so and stop for a decision.

After minor changes (small fixes, config edits, single-function changes): ask the user with a recommendation — "This change is small enough to skip review, but I recommend running one because [reason]. Review now? (Y/N)"

## When to Review

**MANDATORY review triggers:**

- After writing or modifying code
- Before any commit to shared branches
- When security-sensitive code is changed (auth, payments, user data)
- When architectural changes are made
- Before merging pull requests

**Pre-Review Requirements:**

Before requesting review, ensure:

- All automated checks (CI/CD) are passing
- Merge conflicts are resolved
- Branch is up to date with target branch

## Review Checklist

Before marking code complete:

- [ ] Code is readable and well-named
- [ ] Functions are focused (<50 lines)
- [ ] Files are cohesive (<800 lines)
- [ ] No deep nesting (>4 levels)
- [ ] Errors are handled explicitly
- [ ] No hardcoded secrets or credentials
- [ ] No console.log or debug statements
- [ ] Comments meet `coding-style.md` "Comments": purpose or guard only, no history or excuses
- [ ] Tests exist for new functionality
- [ ] Tests sit where `testing.md` "Where tests go" puts them, and check behaviour, not wording or layout
- [ ] No heavyweight resource (browser, database, container, server) started per test

## Security Review Triggers

**STOP and use security-reviewer agent when:**

- Authentication or authorization code
- User input handling
- Database queries
- File system operations
- External API calls
- Cryptographic operations
- Payment or financial code

## Review Severity Levels

| Level | Meaning | Action |
|-------|---------|--------|
| CRITICAL | Security vulnerability or data loss risk | **BLOCK** - Must fix before merge |
| HIGH | Bug or significant quality issue | **WARN** - Should fix before merge |
| MEDIUM | Maintainability concern | **INFO** - Consider fixing |
| LOW | Style or minor suggestion | **NOTE** - Optional |

## Agent Usage

Use these agents for code review:

| Agent | Purpose |
|-------|---------|
| **code-reviewer** | General code quality, patterns, best practices |
| **security-reviewer** | Security vulnerabilities, OWASP Top 10 |
| **typescript-reviewer** | TypeScript/JavaScript specific issues |
| **python-reviewer** | Python specific issues |
| **go-reviewer** | Go specific issues |
| **rust-reviewer** | Rust specific issues |

## Common Issues to Catch

### Security

- Hardcoded credentials (API keys, passwords, tokens)
- SQL injection (string concatenation in queries)
- XSS vulnerabilities (unescaped user input)
- Path traversal (unsanitized file paths)
- CSRF protection missing
- Authentication bypasses

### Code Quality

- Large functions (>50 lines) - split into smaller
- Large files (>800 lines) - extract modules
- Deep nesting (>4 levels) - use early returns
- Missing error handling - handle explicitly
- Mutation patterns - prefer immutable operations
- Missing tests - add test coverage

### Performance

- N+1 queries - use JOINs or batching
- Missing pagination - add LIMIT to queries
- Unbounded queries - add constraints
- Missing caching - cache expensive operations

## Approval Criteria

- **Approve**: No CRITICAL or HIGH issues
- **Warning**: Only HIGH issues (merge with caution)
- **Block**: CRITICAL issues found

## Before Reporting a Finding — the control question

Ask, of every finding, before it is written:

> Is this also true of something the change did not touch?

Measure one file, case, or run the change did not affect. If the property is there too, it is the environment and not the change — drop the finding. A finding can rest on observations that are each individually true and still be false, because the observations describe the environment the change happens to sit in.

Two corollaries, both of which generalise well past code review:

- **A tool flag that "reveals" a problem may be manufacturing it.** Ask what the flag switches off, and what its output would be if nothing were wrong. If the answer is "the same output", the flag proves nothing.
- **An asymmetry across a set of files is evidence about whatever the set actually differs by** — which is not always "the ones I edited". Name the real variable before attributing it to the change.

This applies to every reviewer, agent or human. The `code-reviewer` agent carries it as the fifth Pre-Report Gate question, along with a list of specific false positives that fail it.

## Receiving Review Feedback

Review feedback — whether from the user, from a review agent (`code-reviewer`, `security-reviewer`, a language reviewer), or from an external reviewer on a pull request — is a set of findings to evaluate technically, not orders to implement on sight. Verify before implementing, and acknowledge with the fix rather than with performative agreement. This is the sparring-partner stance applied to review: technical correctness over social comfort.

### Response pattern

For each finding:

1. Read the whole finding before reacting.
2. Restate the requirement in your own words to confirm you understood it.
3. Verify it against the codebase — is it correct for this code, this stack, this version?
4. Evaluate whether it holds technically here, or whether there is a reason (legacy, compatibility, a prior architectural decision) the current code is the way it is.
5. Respond: implement the fix, or push back with technical reasoning. Not both, not neither.
6. Implement one finding at a time and re-run the covering tests for each.

### No performative agreement

State the fix or the disagreement; do not perform enthusiasm or gratitude. The change in the code shows the feedback was heard.

| Avoid | Use instead |
|-------|-------------|
| "You're absolutely right!" | "Confirmed — [the specific issue]. Fixed in [location]." |
| "Great point!" / "Thanks for catching that!" | State what changed, or just make the change. |
| "Let me implement that now" (before verifying) | Verify against the codebase first, then implement. |

### Clarify before implementing

If any finding is unclear, stop and ask about all unclear items before implementing any of them. Findings are often related, and partial understanding produces a wrong fix. Do not implement the items you understood and defer the rest.

### Verify external feedback harder

- **From the user:** trusted — implement after you understand it; still ask if the scope is unclear.
- **From a review agent or external reviewer:** be skeptical and check carefully. Before implementing, confirm the suggestion is correct for this codebase, does not break existing behavior, and that the reviewer had full context. If it conflicts with a decision the user has already made, stop and raise it rather than silently overriding it.

### YAGNI-check suggested features

When a reviewer suggests "implementing this properly" — adding configuration, endpoints, export formats, or generality — check whether anything actually uses it. If nothing does, propose removing it rather than building it out: "Nothing calls this — remove it (YAGNI), or is there usage I am missing?"

### When to push back

Push back, with technical reasoning and reference to working code or tests, when a suggestion:

- breaks existing functionality,
- is technically incorrect for this stack or version,
- requires a feature nothing uses (YAGNI),
- exists for a legacy or compatibility reason, or
- conflicts with an architectural decision the user has made (raise it with the user).

If you pushed back and were wrong, state the correction factually and move on — no long apology, no defense of why you pushed back.

### Acting on findings

Resolve findings by severity (see Review Severity Levels): fix CRITICAL and HIGH before proceeding, fix MEDIUM when reasonable, note LOW. A confirmed bug finding gets a failing test first (the `tdd` skill) so the fix is proven and cannot regress.

### The fix gets reviewed too

A fix for a CRITICAL or HIGH finding is itself unreviewed code, and nothing looks at it. Once the
blocking findings are resolved, dispatch the reviewer **once more, over the fix diff only**.

**Where that diff comes from.** At the review gate the work is uncommitted, so plain `git diff`
shows the original change and the fixes together. The fix diff is `git diff <snapshot>`, against the
`git stash create` commit the review step records before its first dispatch — it exists for
working-tree safety and serves here too. Without naming it this rule would be unfollowable, which is
the defect it is written to avoid.

Not scoped by severity. One dispatch reads one diff, so it covers every fix in it whichever findings
produced them — and severity of the original finding is a poor proxy for risk of the fix. A one-line
null guard closing a CRITICAL is safer than a HIGH "split this 200-line function" that restructures
three files.

**One re-dispatch, not three.** If it returns a new CRITICAL or HIGH, that is not a cue for another
fix — it is the signal `systematic-debugging` names: each fix revealing a problem in a different
place means the design is wrong, not the hypothesis. Stop and raise the structural question with the
user.

## Integration with Other Rules

This rule works with:

- [testing.md](testing.md) - Test coverage requirements
- [security.md](security.md) - Security checklist
- [git-workflow.md](git-workflow.md) - Commit standards
- [agents.md](agents.md) - Agent delegation
