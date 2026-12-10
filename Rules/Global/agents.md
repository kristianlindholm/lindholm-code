# Agent Orchestration

Agents live in `~/.claude/agents/`; each one's description says when to use it. For test-driven work
use the `tdd` skill; there is no TDD agent.

## When to dispatch

Inside a skill the user invoked by name, the agents its steps name are requested: dispatch them
without asking (see the Delegation section of the global `CLAUDE.md`). On your own initiative outside
an invoked skill, ask first.

## Choosing a model tier

- Start at the agent's default. Escalate only with a reason.
- Before escalating, give the model a way to check its own work. Raise effort before changing model.
- Keep cheap models on work whose output is cheap to check: search, logs, summaries. Keep judgment
  and edits on the main model.

## Parallel dispatch

Several agent calls in one message run in parallel. Give each a focused scope and say what it returns.
Do not parallelize work that edits the same files, failures that may share a cause, or work that needs
the whole system in view. When parallel agents return, check their changes do not clash, then run the
full suite.

## Working with subagents efficiently

- Hand an agent a file path, not pasted content. Have an agent with a large result write it to a file
  under a gitignored scratch path (such as `.claude/scratch/`) and return a summary and the path.
- Record finished work where it survives compaction: `PROGRESS.md`, the checklist, git. After a
  resume, trust those over recollection and never redo work they show as done.

## Verify the tree after a subagent returns

Before dispatching an agent that holds `Bash`, `Write` or `Edit`: run `git stash create` and record the
commit id; copy untracked files (`??` in `git status --porcelain`) into `.claude/scratch/`; record
`git diff --stat` and `git status --porcelain`. When it returns, re-run both and compare before acting
on any finding. If they differ, stop and tell the user, naming the snapshot id and the scratch copies.
An agent's claim that it restored a file is not evidence that it did.
