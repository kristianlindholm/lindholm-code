---
paths:
  - "**/*.html"
  - "**/*.js"
  - "**/*.css"
  - "**/*.ts"
---
> This file extends the global `security.md` rule for browser apps written without a framework.
> Server-side concerns (headers, form protection, uploads) belong to the server's own stack rules.

# Web Security Rules

## Content Security Policy

- Every page carries a content security policy. Without a server, set it in the page itself with
  `<meta http-equiv="Content-Security-Policy">`.
- Start from `default-src 'none'` and allow only what the page uses. An app that needs no network
  sets `connect-src 'none'`.
- No inline event handlers (`onclick="..."`) and no `eval` or `new Function`, so the policy can
  forbid them.
- Test that the page starts under its own policy.

## Scripts

- Load no scripts from other sites. Ship every dependency with the app.
- Where a remote script is unavoidable, pin it with Subresource Integrity (`integrity=`).

## Data From Outside

- A file the user opens or imports is untrusted input. Validate its shape and size before using
  it, and refuse it with a clear message when it does not fit.
- Data written into the page's own source (an embedded project, a template) is escaped for where
  it lands. In a `<script>` block, a `</script>` inside the data ends the script; escape it.
- Text from data reaches the page through `textContent` or attributes, never as HTML.

## Browser Storage

- Anything in `localStorage` or IndexedDB is readable by any script on the page and stays on the
  machine. Store no secrets there.
- Stored data is input too: an older or damaged record is validated or migrated on load, never
  trusted because the app wrote it.
