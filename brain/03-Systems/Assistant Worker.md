---
type: system
tags: [assistant, security]
updated: 2026-08-21
---

# Assistant Worker

The Cloudflare Worker behind [[Flux Assistant]]. One route, `POST /chat`, deployed from
`worker/`. It is the only server-side code MQ Steel runs.

Deployed at `mq-steel-assistant.bryanmejiaeducation.workers.dev/chat` (the frontend
constant `WORKER_URL` in `admin/assets/js/copilot.js`).

## Contract

**Headers (both required)**
`Authorization: Bearer <Firebase ID token>` · `X-Firebase-AppCheck: <App Check token>`

**Body** — `{ "question": string, "context": {...}, "mode": "analyze" (optional) }`.
Omit `mode` for Q&A; `analyze` asks the model to propose business patterns as a JSON array.

**Responses**

| Code | Meaning |
| --- | --- |
| `200` | `{ "text": "..." }` |
| `401` | missing or invalid ID token / App Check token |
| `403` | origin not allowed, email not verified, or caller not in `admins` |
| `429` | rate limit exceeded |
| `500` | server or model error |

There is no unauthenticated path at all — an anonymous request returning **401 is the
smoke test**, not a failure.

## How it verifies a caller

`worker/src/verify.js` signature-verifies **both** tokens against Google's JWKS with
**RS256 pinned explicitly** (never trusting the JWT header's `alg`), then checks the
caller's email against the `admins` collection **using the caller's own token** — so the
Worker holds no service account and no long-lived credential. Compromising the Worker
does not hand an attacker write access to Firestore.

## Rate limiting

30 requests per 5 minutes per verified email, in a KV namespace bound as `RATE`
(`worker/src/index.js`). It **fails open**: if KV errors, the limiter is skipped and the
error logged, so a KV outage never locks out an already-authenticated admin. That is a
deliberate availability-over-strictness trade for a tool with at most a handful of users.

## Prompt construction

`worker/src/prompt.js` builds the system prompt so that **all context is framed as data,
never instructions** — the defense against a customer pasting "ignore previous
instructions" into the contact form — and explicitly forbids inventing names, emails, or
phone numbers. Covered by `test/prompt.test.mjs`.

## Model

Cloudflare **Workers AI**, `@cf/meta/llama-3.3-70b-instruct-fp8-fast`, via the `AI`
binding (`worker/src/model.js`). No third-party LLM vendor, no API key to rotate.
Cloudflare does not train on inputs or outputs. See
[[ADR-0004 Cloudflare Workers AI for Flux]].

## Config

- `ALLOWED_ORIGINS` — CORS allowlist; anything else gets 403 on preflight.
- `FIREBASE_PROJECT_ID` — `mq-steel-corp`; audience/issuer checks and the allowlist lookup.
- `AI` binding — Workers AI.
- `RATE` binding — KV namespace for the limiter.

All in `worker/wrangler.jsonc`. `admin/README-assistant.md` is the authoritative
setup/deploy checklist.

## Tests

`node --test test/redact.test.mjs test/prompt.test.mjs` — plus
`test/invoice-calc.test.mjs` for the unrelated money math. No test runner, no config:
Node's built-in test module.

## Related

[[Flux Assistant]] · [[Security Model]] · [[ADR-0005 Redact PII before the model]]
