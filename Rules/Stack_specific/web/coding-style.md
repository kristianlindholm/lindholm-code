---
paths:
  - "**/*.html"
  - "**/*.js"
  - "**/*.css"
  - "**/*.ts"
---
> This file extends the global `coding-style.md` rule for browser apps written without a framework:
> plain HTML, CSS and JavaScript or TypeScript, where the app's own code builds and updates the page.
> Real HTML elements and colour tokens are covered by `design/design-principles.md`.

# Web Coding Style

## Building the Page

- Put data on the page as text: `textContent`, `setAttribute`, `createElement`. Never build HTML
  from data with `innerHTML` or string concatenation.
- Build each part of the screen completely, then attach it in one step. A half-built part on the
  page shows flicker and can be read mid-update.
- When the screen is redrawn, keep what the user is doing: focus, scroll position, an open editor,
  a value being typed. A redraw that drops them breaks every control on that screen.
- Do post-render work (measuring, focusing) when the element is attached, not on a timer.
- Remove event listeners and timers along with the elements they belong to.

## Code Organisation

- One module per screen or feature, plus shared modules for the model and the drawing helpers.
  Keep logic that computes results free of DOM access, so it runs and tests without a page.
- Make load order explicit. Where scripts load as plain `<script>` tags, a module may only use
  what loaded before it; resolve a later module when it is first needed, not at load time.
- Keep each module's public surface to one named object or a set of named exports. No globals
  beyond that.

## Styles and Motion

- Styles live in stylesheets, not in inline `style` strings built in code, except values computed
  at runtime (a position, a width).
- Animate `transform` and `opacity`. Animating size or position properties forces the page to
  re-lay out on every frame.
