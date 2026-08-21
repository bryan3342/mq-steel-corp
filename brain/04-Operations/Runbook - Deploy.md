---
type: runbook
tags: [web, admin]
updated: 2026-08-21
---

# Runbook - Deploy

**When.** Any time a change needs to reach a live site.

**Who.** Anyone with repo write access can ship the public site. The portal and the Worker
need the Firebase CLI and Cloudflare credentials — today that's IT.

**Blast radius.** The public site is the company's front door and its only lead channel.
The portal is internal. The Worker only affects Flux.

## Know this first

Three deploy paths, and only one is automatic:

| Change under… | Ships when |
| --- | --- |
| repo root (`index.html`, `assets/`, `privacy.html`) | **merge to `main`** — GitHub Actions |
| `admin/` | you run the deploy command |
| `worker/` | you run `wrangler deploy` |
| `firestore.rules` | you run the rules deploy |

A merged PR that only touched `admin/` has changed **nothing** for staff. This is the most
common "why isn't my fix live" in this project.

## Public site

1. Open a PR. CI publishes a **preview channel** — click it and check the real page.
2. Merge to `main`. The merge workflow deploys `target: public`.
3. Verify on `mq-steel-corp.web.app`: hard-refresh, submit a test message, confirm the row
   appears in the portal **and** both emails arrive.

Manual fallback: `firebase deploy --only hosting:public`.

## Admin portal

```bash
firebase deploy --only hosting:admin
```

Then open `mq-steel-admin.web.app`, hard-refresh, and confirm sign-in plus one write
(set a status). Admin assets are served no-cache with a version stamp, so a stale console
after a deploy means the deploy didn't happen, not that the browser is confused.

## Firestore rules

```bash
firebase deploy --only firestore:rules
```

Deploy rules **before** the code that depends on them. A new collection whose rules aren't
live yet fails as a flat permission-denied.

## Worker

```bash
cd worker && npx wrangler deploy
```

If the URL changes, update `WORKER_URL` in `admin/assets/js/copilot.js` **and** the
`connect-src` entry in the admin CSP in `firebase.json`, then redeploy the portal.
Missing the CSP step is the classic silent Flux failure.

## Verify

- [ ] Public: page loads, form submits end-to-end, both emails land.
- [ ] Portal: sign-in works, requests list, a status write succeeds.
- [ ] Flux: one question returns an answer (no console CSP or CORS error).

## Roll back

Firebase Hosting keeps prior releases — roll back from the Hosting console for either
site; it's instant and needs no repo change. For the Worker, redeploy the previous commit.
Rules have no console rollback: revert the file in git and deploy again.

## Related

[[Hosting and Deploys]] · [[Runbook - Incident Response]]
