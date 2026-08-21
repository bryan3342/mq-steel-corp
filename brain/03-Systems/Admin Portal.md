---
type: system
tags: [admin]
updated: 2026-08-21
---

# Admin Portal

`mq-steel-admin.web.app` — the staff console. Same repo, same Firebase project, **its own
Hosting site**, so nothing under `admin/` is reachable from the marketing domain. See
[[ADR-0002 Admin portal in the same repo]].

Static, sign-in-only. IT creates accounts on the terminal; there is no self-serve signup,
password reset, or team management in the UI ([[Runbook - Provision Admin]]).

## Sign-in

Firebase Auth **email + password**, scoped to the browser *session* (survives refresh,
clears when the tab closes). Access requires the email to be **allowlisted in `admins`
and verified**; IT provisions accounts pre-verified so admins sign straight in. No
submission query runs until that check passes.

## What staff can do

- **Overview** — percent handled (contacted or closed) with an open count, total requests
  with a status doughnut, a requests-over-time trend on a Daily / Weekly / Monthly toggle,
  and a top-companies ranking. All computed client-side in `computeMetrics()`.
- **Visitor analytics** — site sessions and conversion rate over the same window
  ([[Visitor Analytics]]).
- **Requests** — a table of Requester / Company / Service / Status / Submitted; click a row
  to expand the full message, set status (New / Contacted / Closed), and keep internal
  notes. Search and status filter. Delete is available with a warning modal and cascades.
  A live snapshot arriving mid-edit will not clobber a half-typed note.
- **Documents** — generate invoices and faxes ([[Document Generator]]).
- **Flux** — the assistant drawer ([[Flux Assistant]]).
- **Chrome** — light/dark toggle and a collapsible sidebar, both remembered in
  `localStorage` and both honoring `prefers-reduced-motion`; an English/Spanish toggle.

## Key files

- `admin/index.html` — sign-in / verify / denied views plus the whole console.
- `admin/assets/js/app.js` — auth, live submissions, `computeMetrics()`, Chart.js charts,
  the requests table, status/notes writes, theme and sidebar.
- `admin/assets/js/theme-boot.js` — render-blocking `<head>` script that sets the theme
  before first paint. It **must stay a same-origin file**: the admin CSP has no
  `'unsafe-inline'` on `script-src`, so inlining it breaks the page.
- `admin/assets/js/copilot.js` · `memory.js` · `redact.js` — Flux.
- `admin/assets/js/documents.js` · `invoice-calc.js` — the document generator.
- `admin/assets/js/i18n.js` · `i18n-es.js` — the language toggle.
- `admin/scripts/provision-admin.mjs` — IT's account tool (never deployed; `scripts/**` is
  in the admin target's ignore list).

## Rendering rule

Submission text is stored **raw** and rendered with `textContent` — never `innerHTML`.
That single habit is what prevents stored XSS from a contact form open to the internet.
Chart.js draws to `<canvas>`, so nothing customer-supplied is ever parsed as HTML. Keep it
that way; it is the portal's most load-bearing convention.

## Demo mode

`?demo=1` on `localhost` / `127.0.0.1` populates the dashboard with sample data — no
Firebase, no sign-in. Both conditions are required, so it cannot appear on the deployed
site. Nothing is saved.

## Related

[[Security Model]] · [[Firestore Data Model]] · [[Runbook - Deploy]]
