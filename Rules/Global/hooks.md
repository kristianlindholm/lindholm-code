# Hooks

Hooks are commands Claude Code runs on its own: **PreToolUse** before a tool runs (validation),
**PostToolUse** after it (formatting, checks), **Stop** when a turn ends (final verification). Stack
rules name the hooks for each language.

- Never use the dangerously-skip-permissions flag. Grant trusted tools through the permission
  settings instead.
- Track multi-step work with the task list, so the user can see and correct the steps.
