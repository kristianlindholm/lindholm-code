---
paths:
  - "**/*.html"
  - "**/*.js"
  - "**/*.css"
  - "**/*.ts"
---
> This file covers application performance for browser apps written without a framework. There is
> no global counterpart.

# Web Performance Rules

- The budget is the largest input the app will realistically be given, not the first page load.
  Measure against that input.
- Count work (items visited, elements created, redraws), not time. A count gives the same figure on
  any machine; see the global `testing.md`.
- Keep a redraw in proportion to what changed. An edit to one item does not rebuild every screen.
- Any limit on input size names every dimension the input controls (items, nesting, text length),
  and the app says so in words when it refuses an input.
