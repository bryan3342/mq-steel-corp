---
type: reference
tags: []
updated: 2026-08-21
---

# Glossary

Two vocabularies meet in this project — the trade and the stack. Both are here.

## Steel

**Erection** — setting and connecting fabricated steel in the field, as opposed to making
it in the shop. The schedule- and safety-critical half of a job.

**Fabrication** — cutting, drilling, and assembling steel members to drawings before they
reach the site.

**Structural steel** — the load-bearing skeleton: beams, columns, joists.

**Architectural steel** — steel meant to be seen: stairs, railings, canopies, feature
elements. A different sales conversation from structural, which is why the portfolio
filters on it.

**Ironworker** — the trade that erects and connects steel in the field. The owner's
background ([[MQ Steel Corp]]).

**GC (general contractor)** — MQ Steel's typical customer; the party running the whole
project and buying the steel package.

## Stack

**ADR** — Architecture Decision Record. A short note capturing *why*, and what it cost.
See `05-Decisions`.

**App Check** — Firebase's attestation layer (reCAPTCHA v3 here). Proves a request comes
from the real app before rules even run.

**CSP** — Content-Security-Policy. Per-target headers in `firebase.json`. The admin's has
no `'unsafe-inline'` on `script-src`.

**Hosting target** — a named Firebase Hosting site within one project. This repo has two:
`public` and `admin` ([[Hosting and Deploys]]).

**JWKS** — Google's published signing keys. The Worker verifies both tokens against them,
with RS256 pinned explicitly rather than trusting the token's own `alg`.

**KV** — Cloudflare's key-value store. Backs Flux's per-admin rate limiter.

**MOC** — Map of Content. A hub note that links out to a topic's notes; [[Home]] and
[[Projects MOC]] are the two here.

**Security rules** — `firestore.rules`. The actual authorization layer for all data.

**Spark plan** — Firebase's free tier. No Cloud Functions; the constraint behind several
ADRs.

**SRI** — Subresource Integrity. The `integrity` hash pinning the CDN copy of Chart.js.

**Worker** — a Cloudflare edge function. Ours has one route, `/chat`
([[Assistant Worker]]).

## Ours

**Flux** — the assistant in the admin console ([[Flux Assistant]]).

**`companyMemory`** — Flux's memory collection: `fact`, `insight`, `pattern`, `request`.

**Demo mode** — `?demo=1` on localhost only; sample data, no Firebase.
