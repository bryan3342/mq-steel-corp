---
type: project
tags: [assistant, admin, security]
status: shipped
shipped: 2026-08
updated: 2026-08-21
---

# Flux Assistant

**Problem.** The dashboard answers the questions someone thought to build a chart for.
Staff had no way to ask "which companies went quiet this month?"

**Outcome.** **Flux** — a read-only assistant in the admin console that answers questions
about requests, drafts reply text, and proposes business patterns. It never writes to
Firestore submissions, never touches customer records, and never sees raw PII.

## How it works

The frontend (`admin/assets/js/copilot.js`) takes the admin's already-loaded submissions
plus the shared `companyMemory` docs, **redacts every submission client-side**
(`redact.js` strips name, email, phone; company, service text, and status survive),
precomputes aggregates a small model can't reliably eyeball — status counts, per-company
counts, unattended requests, trailing-7-day windows — and POSTs
`{ question, context }` to the [[Assistant Worker]] with the admin's Firebase ID token and
App Check token.

Replies render with `textContent` only. Model output is untrusted input.

`mode: "analyze"` asks for candidate patterns as a JSON array instead of prose; an admin
who confirms one promotes it to a stored `insight`.

## Memory

The `companyMemory` collection: `fact` (an admin wrote it), `insight` (an admin confirmed
it), `pattern` (Flux proposed it), `request` (derived per submission). A plain collection —
**not** a vector store, no embeddings, no retrieval ranking. Everything loads and goes in
the prompt.

## The UI, after several tries

It started as a floating widget, became a launcher plus an animated drawer, and settled as
a **plain slide-out right sidebar** opened from its own sidebar item. Quick-prompt chips
disappear after first use. The iteration history is in the repo log and worth reading
before redesigning it again.

## Decisions it produced

[[ADR-0004 Cloudflare Workers AI for Flux]] · [[ADR-0005 Redact PII before the model]]

## Design docs

- `docs/superpowers/plans/2026-07-17-admin-assistant.md`
- `docs/superpowers/specs/2026-07-17-admin-assistant-design.md`
- `admin/README-assistant.md` — the authoritative setup/deploy guide.

## Known limits

No embeddings, so recall degrades as submissions grow past what fits in a prompt. Context
is whatever the admin's browser already loaded. 30 requests / 5 minutes per admin.

## Touches

[[Assistant Worker]] · [[Admin Portal]] · [[Security Model]]
