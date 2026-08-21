---
type: adr
tags: [admin, security]
status: accepted
date: 2026-08
updated: 2026-08-21
---

# ADR-0006 Generate documents in the browser

**Status.** Accepted.

## Context

Staff needed invoices and fax cover sheets on company letterhead. Two temptations to
resist: rendering documents server-side (there is no server — see
[[ADR-0001 Static site on Firebase Hosting]]), and letting the model produce the numbers
(it was right there, in the same console).

## Decision

Fill a **Word template in the browser** with `pizzip` + `docxtemplater`, both vendored
under `admin/assets/vendor/`, and download a `.docx`. All money math runs in code, in
**integer cents** (`admin/assets/js/invoice-calc.js`, unit-tested). Invoice numbers come
from a Firestore counter, so they're sequential and gap-free. Flux may draft the
**description prose only** — never a price, never a total. Every generation writes a
metadata row to the append-only `documents` collection. PDF is left to Word or Google Docs
via *Save as PDF*.

## Consequences

**Good.** No customer data leaves the browser during generation. Arithmetic is testable
and deterministic; a language model cannot round a total wrong. The vendored libraries are
pure JS with no `eval` and no WASM, so they satisfy the strict admin CSP. The immutable
log is a real audit trail. Letterhead fidelity is perfect because Word renders the PDF.

**Bad.** Template authoring is fragile: Word silently splits a `{tag}` across formatting
runs and generation fails with "unclosed tag" — a footgun users hit before they read the
docs. PDF is a manual second step. The counter can advance on an abandoned run, leaving
cosmetic gaps. Vendored libraries don't get security updates unless someone remembers
([[Runbook - Dependency Bump]]).

## Alternatives considered

- **Server-side rendering** — no server, and would put customer data on a wire.
- **A browser PDF library** — approximates the letterhead; Word doesn't.
- **Let the model fill the invoice** — rejected outright. Wrong numbers on a document that
  goes to a customer is the one failure this business can't absorb.

## Related

[[Document Generator]] · [[Runbook - Generate Documents]] · [[Firestore Data Model]]
