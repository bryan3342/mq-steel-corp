---
type: adr
tags: [assistant, cost, security]
status: accepted
date: 2026-07
updated: 2026-08-21
---

# ADR-0004 Cloudflare Workers AI for Flux

**Status.** Accepted.

## Context

[[Flux Assistant|Flux]] needs a model. A model needs an API key. An API key cannot ship in
a static site — and [[ADR-0001 Static site on Firebase Hosting|the whole architecture]] is
static files on the Spark plan, so there was no server to hold one. Cloud Functions would
have meant upgrading to Blaze.

## Decision

Run a **Cloudflare Worker** with a single `POST /chat` route, and call **Cloudflare Workers
AI** (`@cf/meta/llama-3.3-70b-instruct-fp8-fast`) through the `AI` binding — no API key at
all. Verify the caller's Firebase ID token and App Check token against Google's JWKS with
RS256 pinned, check the `admins` allowlist **using the caller's own token**, and rate-limit
per admin in KV.

## Consequences

**Good.** Free tier, no key to rotate or leak, and Cloudflare doesn't train on inputs or
outputs. Because the allowlist check uses the caller's token, the Worker stores **no
credential worth stealing** — compromising it doesn't yield Firestore write access. Data
only ever goes to Cloudflare's Worker and Cloudflare's AI, both on the same infrastructure.

**Bad.** A second vendor and a second deploy path in a project that had exactly one
([[Hosting and Deploys]]). The Worker URL is now hardcoded in `copilot.js` **and** in the
admin CSP's `connect-src` — change it in one place and Flux fails silently. A 70B model is
weaker at arithmetic than a frontier model, which is why aggregates are precomputed in the
browser before they're ever shown to it. The KV limiter fails open on a KV outage.

## Alternatives considered

- **OpenAI / Anthropic direct from the browser** — impossible without exposing a key.
- **Cloud Functions proxy** — requires Blaze; a paid tier for one internal tool.
- **No assistant** — considered seriously. The dashboard already answers the charted
  questions; Flux exists for the uncharted ones.

## Related

[[Assistant Worker]] · [[Flux Assistant]] · [[ADR-0005 Redact PII before the model]]
