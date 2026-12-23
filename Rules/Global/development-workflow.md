# Development Workflow

The pipeline before git: research, plan, test first, review, then commit per
[git-workflow.md](git-workflow.md).

## Feature Implementation Workflow

0. **Research & Reuse** _(mandatory before new implementation)_: search GitHub (`gh search repos`,
   `gh search code`), the library's own docs, and the package registries before writing anything
   new. Prefer a proven library or approach over net-new code when it meets the requirement.
1. **Plan first**: for complex work use the **planner** agent. Identify dependencies and risks.
2. **Test first, where a test belongs**: decide by `testing.md` "Where tests go" whether the change
   needs a test. Where it does, write it first with the `tdd` skill. When a test fails unexpectedly,
   a build breaks, or behaviour is wrong, use the `systematic-debugging` skill before any fix.
3. **Review**: use the **code-reviewer** agent after writing code, per [code-review.md](code-review.md).
4. **Commit**: conventional commits, per [git-workflow.md](git-workflow.md).

## Verification Before Completion

Never claim work is done, a test passes, a build is green, or a bug is fixed until you have run the
command that proves it, in the current state, and read its output. A partial check proves only the
part it ran; an earlier run does not count once the code has changed; an agent's success report is
not evidence. Words like "should", "probably" or "seems to" mean the check has not been run.

## Changing files

Change files with the Write and Edit tools. They match the file's line endings and fail loudly when a
search string does not match. A scripted edit (`sed`, PowerShell `-replace`, Python) that matches
nothing exits successfully and changes nothing.

When a scripted edit is the right tool, such as a bulk change across many files:

- Match the file's existing line endings (LF or CRLF) in both the search and the replacement. Never
  write a lone LF into a CRLF file: mixed endings in one file break later edits, and git cannot show it.
- Afterwards, check the byte delta and the number of sites changed. A zero delta where something
  should have changed is a silent no-match.
- Do not diagnose line endings with git. Count the bytes.
