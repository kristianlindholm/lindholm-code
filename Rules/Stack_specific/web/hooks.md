---
paths:
  - "**/*.html"
  - "**/*.js"
  - "**/*.css"
  - "**/*.ts"
---
> This file extends the global `hooks.md` rule for browser apps written without a framework.
> TypeScript projects also get `typescript/hooks.md`, which covers formatting and type checking.

# Web Hooks

A hook may only call tools the project already has. Do not install a package to run a hook, and do
not fetch one per run (`npx`, `pnpm dlx`).

## PostToolUse Hooks

### Syntax Check

`node --check` catches a syntax error in an edited JavaScript file before anything runs it. It
needs only Node. The hook reads the edited path from the JSON on its standard input and exits 2 on
an error, which hands the message back to Claude:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c).on('end',()=>{const f=(JSON.parse(d).tool_input||{}).file_path||'';if(!f.endsWith('.js'))return;const r=require('child_process').spawnSync(process.execPath,['--check',f],{stdio:'inherit'});process.exit(r.status?2:0)})\""
          }
        ]
      }
    ]
  }
}
```

Where the project already has a formatter or linter, run it the same way, on the edited file only.
