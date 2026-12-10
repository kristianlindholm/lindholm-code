---
paths:
  - "**/*.ets"
  - "**/*.ts"
  - "**/module.json5"
  - "**/oh-package.json5"
---
# HarmonyOS / ArkTS Hooks

> This file extends the global `hooks.md` rule with HarmonyOS-specific build and validation hooks.

## Build Commands

### HAP Package Build

```bash
# Build HAP package (global hvigor environment)
hvigorw assembleHap -p product=default

# Build with specific module
hvigorw assembleHap -p module=entry -p product=default

# Clean build
hvigorw clean
```

### DevEco Studio CLI

```bash
# Check project structure
hvigorw --version

# Install dependencies
ohpm install

# Update dependencies
ohpm update
```

## Recommended PostToolUse Hooks

### After Editing .ets/.ts Files

Run hvigor build to check for ArkTS compilation errors. Each hook in this file reads the edited
path from `tool_input.file_path` in the JSON on its standard input and returns early for any other
file; the matcher only selects tools by name:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c).on('end',()=>{const f=(JSON.parse(d).tool_input||{}).file_path||'';if(!f.endsWith('.ets')&&!f.endsWith('.ts'))return;require('child_process').spawnSync('hvigorw assembleHap -p product=default 2>&1 | tail -20',{stdio:'inherit',shell:true})})\"",
            "async": true,
            "timeout": 60
          }
        ]
      }
    ]
  }
}
```

### After Editing module.json5

Validate permission and ability declarations. The reminder is returned as `additionalContext`,
which is how a hook's text reaches Claude after an edit:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c).on('end',()=>{const f=(JSON.parse(d).tool_input||{}).file_path||'';if(!f.endsWith('module.json5'))return;console.log(JSON.stringify({hookSpecificOutput:{hookEventName:'PostToolUse',additionalContext:'[HarmonyOS] module.json5 modified - verify permissions and abilities'}}))})\""
          }
        ]
      }
    ]
  }
}
```

### After Editing oh-package.json5

Reinstall dependencies:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c).on('end',()=>{const f=(JSON.parse(d).tool_input||{}).file_path||'';if(!f.endsWith('oh-package.json5'))return;require('child_process').spawnSync('ohpm install 2>&1 | tail -10',{stdio:'inherit',shell:true})})\"",
            "async": true,
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

## PreToolUse Hooks

### V1 Decorator Guard

Warn when code contains V1 state management decorators:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c).on('end',()=>{const f=(JSON.parse(d).tool_input||{}).file_path||'';if(!f.endsWith('.ets'))return;console.log(JSON.stringify({hookSpecificOutput:{hookEventName:'PreToolUse',additionalContext:'[HarmonyOS] Reminder: Use @ComponentV2 / @Local / @Param - V1 decorators (@State, @Prop, @Link) are prohibited'}}))})\""
          }
        ]
      }
    ]
  }
}
```

## Validation Checklist

After each implementation cycle, verify:

- [ ] `hvigorw assembleHap` completes without errors
- [ ] No V1 decorators in new or modified `.ets` files
- [ ] No `@ohos.router` imports in new or modified files
- [ ] All API permissions declared in `module.json5`
- [ ] All dependencies listed in `oh-package.json5`
- [ ] Resource strings added to all i18n directories
- [ ] Dark theme colors provided for new color resources
