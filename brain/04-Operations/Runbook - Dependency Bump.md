---
type: runbook
tags: [security, admin]
updated: 2026-08-21
---

# Runbook - Dependency Bump

**When.** A security advisory, or a deliberate upgrade. There is no build step and no lock
file for the sites — every dependency is either a pinned CDN URL or a vendored file.

**Blast radius.** A wrong SRI hash takes the admin console down completely (the browser
refuses the script). Test on a preview channel.

## Chart.js (CDN + SRI)

Loaded in `admin/index.html` from `cdn.jsdelivr.net`, pinned to an exact version with an
`integrity` hash, and allowed in the admin CSP's `script-src`.

1. Update the `<script src>` version.
2. Recompute the hash:
   ```bash
   curl -s <url> | openssl dgst -sha384 -binary | openssl base64 -A
   ```
3. Replace `integrity`, redeploy the admin site, hard-refresh, confirm charts render.

Version and hash must change **together**. A stale hash = no charts, and the console error
is the only clue.

## Vendored libraries

`pizzip` and `docxtemplater` live under `admin/assets/vendor/`. They were chosen for being
**pure JS with no `eval` and no WASM**, which is what lets them run under the admin CSP.
Keep that property when upgrading: replace the file, keep the `.LICENSE.txt`, then
generate one invoice and one fax before deploying.

## Firebase SDK

Imported as ES modules by URL in `assets/js/firebase-config.js` and its admin twin. Bump
both, and check `firebase.json`'s CSP still allows the origins.

## Worker

```bash
cd worker && npm install && node --test ../test/*.test.mjs && npx wrangler deploy
```

## Verify

- [ ] Public site loads and submits.
- [ ] Admin console signs in and renders charts.
- [ ] One invoice generates.
- [ ] Flux answers a question.

## Related

[[Third-Party Dependencies]] · [[Runbook - Deploy]] · [[Security Model]]
