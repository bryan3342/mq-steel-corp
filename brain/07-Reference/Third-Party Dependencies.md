---
type: reference
tags: [security]
updated: 2026-08-21
---

# Third-Party Dependencies

There is no package manager for either site. Everything is a pinned URL, a vendored file,
or a managed service. That's the whole list — keep it that way, and keep this note current
([[Runbook - Dependency Bump]]).

## Loaded in the browser

| What | How | Where | Notes |
| --- | --- | --- | --- |
| **Firebase SDK** | ES module imports by URL | both sites | Auth, Firestore, App Check |
| **Chart.js 4.4.6** | jsDelivr CDN, exact version + **SRI hash** | admin | version and hash change together |
| **reCAPTCHA v3** | Google, via App Check | both sites | every deployed domain must be registered |
| **EmailJS** | browser SDK | public | account locked to the site's domain |
| **pizzip 3.1.7** | **vendored** `admin/assets/vendor/` | admin | pure JS, no eval, no WASM |
| **docxtemplater 3.50.0** | **vendored** `admin/assets/vendor/` | admin | same; keep the LICENSE file |

The "pure JS, no eval, no WASM" property isn't trivia — it's what lets those two run under
the admin CSP. Preserve it when upgrading.

## Services

| Service | Used for | Plan |
| --- | --- | --- |
| **Firebase Hosting** | both sites, two targets | Spark (free) |
| **Cloud Firestore** | all data | Spark |
| **Firebase Auth** | admin sign-in | Spark |
| **Cloudflare Workers** | the `/chat` endpoint | free tier |
| **Cloudflare Workers AI** | Llama 3.3 70B; no API key | free tier |
| **Cloudflare KV** | Flux rate limiting | free tier |
| **EmailJS** | both contact-form emails | check quota |
| **GitHub Actions** | public-site deploy + PR previews | — |

## Node-side

- `admin/scripts/` — `firebase-admin` for `provision-admin.mjs` (never deployed).
- `worker/` — Wrangler and the Worker's own deps.
- Tests use **Node's built-in test runner** — no framework:
  `node --test test/redact.test.mjs test/prompt.test.mjs test/invoice-calc.test.mjs`.

## Related

[[Security Model]] · [[Hosting and Deploys]]
