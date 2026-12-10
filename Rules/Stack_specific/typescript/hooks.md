---
paths:
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.jsx"
---
# TypeScript/JavaScript Hooks

> This file extends the global `hooks.md` rule with TypeScript/JavaScript specific content.

## PostToolUse Hooks

Configure in `~/.claude/settings.json`:

- **Prettier**: Auto-format JS/TS files after edit
- **ESLint**: `eslint --fix` on the edited file
- **Stylelint**: `stylelint --fix` on edited stylesheets
- **TypeScript check**: Run `tsc` after editing `.ts`/`.tsx` files
- **console.log warning**: Warn about `console.log` in edited files

Run each through the project's own dependencies (`pnpm exec`, `npm exec --`), never a per-run
download.

### Type-check hook

Run `tsc --noEmit --incremental --tsBuildInfoFile node_modules/.cache/tsc-hook.tsbuildinfo`, wrapped
in a timeout. Without `--incremental` each edit re-checks the whole program, and checks pile up when
edits come faster than they finish. Without a timeout, a hung `tsc` outlives the session.
`--tsBuildInfoFile` is needed because `--noEmit` otherwise skips writing the incremental state.

## Stop Hooks

- **console.log audit**: Check all modified files for `console.log` before session ends
