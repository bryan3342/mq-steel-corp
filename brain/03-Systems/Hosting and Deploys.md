---
type: system
tags: [web, admin]
updated: 2026-08-21
---

# Hosting and Deploys

One repo, one Firebase project (`mq-steel-corp`), **two Hosting targets** — configured in
`firebase.json` and bound in `.firebaserc`.

| Target | Site | Serves | How it deploys |
| --- | --- | --- | --- |
| `public` | `mq-steel-corp` | repo root | **automatic** on merge to `main` (GitHub Actions) |
| `admin` | `mq-steel-admin` | `admin/` | **manual**, `firebase deploy --only hosting:admin` |
| — | Cloudflare Worker | `worker/` | **manual**, `npx wrangler deploy` |

That asymmetry is the single most important operational fact here: **merging to `main`
ships the marketing site and nothing else.** Portal and Worker changes sit in the repo,
live, unshipped, until someone runs the command. See [[Runbook - Deploy]].

## What never ships

The `public` target ignores `admin/**`, `docs/**`, `**/*.md`, `**/.*`, `node_modules`,
`functions/**`, and `**/serviceAccountKey.json`. The `admin` target additionally ignores
`scripts/**` — which is what keeps `provision-admin.mjs` and any service-account key off
the public admin site. `brain/**` is in the `public` ignore list too, and the `admin`
target only serves `admin/`, so this vault reaches neither site.

Keep those ignore lists intact. They are a security control, not tidiness.

## CI

`.github/workflows/firebase-hosting-merge.yml` — deploys `target: public` on merge to
`main`. `.github/workflows/firebase-hosting-pull-request.yml` — preview channel per PR.

## Headers and CSP

Per-target headers, including the Content-Security-Policy, live in `firebase.json`. Two
things that have bitten before:

- the admin CSP has **no `'unsafe-inline'`** on `script-src` — hence `theme-boot.js`
  being a real file;
- `connect-src` must list the assistant Worker's origin, or Flux fails silently in the
  browser console.

Admin assets are served **no-cache with a version stamp** so the console can't serve stale
JS after a deploy.

## Related

[[Runbook - Deploy]] · [[Public Site]] · [[Admin Portal]] · [[Assistant Worker]]
