---
type: system
tags: [security, privacy]
updated: 2026-08-21
---

# Security Model

No server means no server to harden. Every control is one of four things: a Firestore
rule, a token check, a CSP, or a rendering habit.

## Identity

- **Firebase Auth**, email + password, browser-session persistence.
- Authorization = **allowlisted in `admins` AND `email_verified`**. The verified
  requirement is what stops someone signing up as an allowlisted address they don't
  control — even by calling the Auth API directly, bypassing the portal entirely.
- Accounts exist only via `admin/scripts/provision-admin.mjs` (Admin SDK, bypasses rules).
  Passwords are prompted for, never passed as an argument, so they never reach shell
  history or `ps`. Minimum 12 characters. See [[Runbook - Provision Admin]].
- Removing an admin takes **two** steps: delete the Auth user *and* the `admins` doc.
  Doing only one leaves a live account or a live allowlist entry.

## Authorization

`firestore.rules` is the enforcement point for everything — not the UI. Clients can never
`list` the `admins` collection, and the catch-all denies every path not explicitly matched.
Field whitelists on `submissions`, `analytics_daily`, `documents`, and `counters` mean a
compromised client still can't store an unexpected shape. See [[Firestore Data Model]].

## App Check

reCAPTCHA v3 on both sites. Every deployed domain must be registered against the site key,
or legitimate traffic starts failing. The Worker requires a valid App Check token in
addition to the ID token.

## The Worker

Both tokens verified against Google's JWKS with **RS256 pinned**; the `admins` check runs
with the *caller's* token, so the Worker stores no credential worth stealing. CORS is an
explicit origin allowlist. Rate limited per admin. See [[Assistant Worker]].

## Untrusted text, in both directions

The contact form is an open write path from the internet, so its text is hostile until
proven otherwise:

- **Into the browser** — always `textContent`, never `innerHTML`. Charts render on
  `<canvas>`. This is what makes storing submissions raw safe.
- **Into the model** — PII is stripped client-side before the request leaves the browser
  ([[ADR-0005 Redact PII before the model]]), and the system prompt frames all context as
  data, not instructions.
- **Out of the model** — Flux's replies are also rendered with `textContent`. Model output
  is treated as untrusted input, which is the right posture even when the model is ours.

## CSP

No `'unsafe-inline'` on the admin `script-src`. Third-party scripts are pinned by exact
version with **SRI hashes** (Chart.js from jsDelivr); the document-generation libraries are
**vendored** and chosen for being pure JS with no `eval` or WASM.

## Things worth watching

- One privilege level. Every admin can delete any request and read every lead.
- `submissions` delete is permanent and cascades — the confirm modal is the only guard.
- The KV rate limiter **fails open** by design ([[Assistant Worker]]).
- Whoever holds the Firebase and Cloudflare credentials is a single point of failure
  ([[Roles and Contacts]]). #needs-owner

## Related

[[Analytics and Privacy]] · [[Runbook - Incident Response]] · [[Hosting and Deploys]]
