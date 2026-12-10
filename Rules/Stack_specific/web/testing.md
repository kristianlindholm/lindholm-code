---
paths:
  - "**/*.html"
  - "**/*.js"
  - "**/*.css"
  - "**/*.ts"
---
> This file extends the global `testing.md` rule for browser apps written without a framework.

# Web Testing Rules

## Where Each Kind of Test Runs

- **Unit and integration:** logic that computes results runs as plain functions under Node, with
  no page. This is where most tests belong.
- **What is drawn:** a property that exists only once rendered (geometry, colour, what is shown or
  hidden) is tested by rendering it. Generated SVG or markup can often be checked under Node; real
  layout needs a browser.
- **End-to-end:** the main flows run in a headless browser that loads the real page and drives it
  with real events: clicks, keys, focus.

## What to Cover End to End

- The app starts, under its own content security policy, with no page errors.
- Each main flow completes: open or import, edit, save, export.
- The keyboard paths and focus behaviour recorded in `docs/DESIGN.md` under Interaction decisions.
  Where none is recorded for a surface, there is nothing to test there.

## Driving the Page

- Drive the page the way its user does. A scripted value or a synthetic click can skip the event
  the app listens for; check that the action actually reached the app before trusting a result.
- Wait for a state, never for a fixed time.
- A browser test shares the machine; run it alone, per the global `testing.md`.

## Browsers and Screen Sizes

Test the browsers and screen sizes the project records its users actually use, in `docs/DESIGN.md`.
Do not test a fixed list.
