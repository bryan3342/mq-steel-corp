---
type: project
tags: [admin]
status: shipped
shipped: 2026-08
updated: 2026-08-21
---

# Document Generator

**Problem.** Invoices and fax cover sheets were made by hand, with hand-typed numbers and
no record of what went out.

**Outcome.** A **Documents** view in the console that fills a Word template and downloads a
`.docx`, with gap-free invoice numbers and an append-only log of every document generated.

## What shipped

- Invoice and fax forms with a live preview, gated on a human pressing **Generate**.
- Auto invoice numbers (`MQ-0001`, …) from the Firestore counter `counters/invoice`;
  leave the field blank for the next one or type your own.
- An editable tax rate (default 0%), applied as `subtotal × rate`, rounded to the cent.
- **Draft with Flux** — expands a short note into a professional description, and writes
  **only** the description. Never prices, never totals.
- A `documents` log row per generation: type, number, label, total in cents, who, when.
  Immutable — no update, no delete.

## Why it works this way

**All math is in code.** `admin/assets/js/invoice-calc.js` works in integer cents and is
unit-tested (`test/invoice-calc.test.mjs`). The model is allowed near the prose and
nowhere near the arithmetic — see [[ADR-0006 Generate documents in the browser]].

Generation is entirely client-side: `pizzip` and `docxtemplater`, vendored, pure JS, no
`eval` and no WASM, so they run under the admin CSP. No customer data leaves the browser.

PDF is deliberately not implemented — open the `.docx` in Word or Docs and *Save as PDF*
for perfect fidelity, rather than shipping a renderer that approximates the letterhead.

## Templates

Starters at `admin/assets/templates/{invoice,fax}.docx`, meant to be replaced with real
letterhead. Tag rules and the full tag list are in [[Runbook - Generate Documents]] —
they're finicky enough that getting them wrong fails the whole generation.

## Touches

[[Firestore Data Model]] · [[Admin Portal]] · [[Flux Assistant]]
