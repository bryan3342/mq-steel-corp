---
type: reference
tags: []
updated: 2026-08-21
---

# External Links

## Ours

- Public site — https://mq-steel-corp.web.app
- Admin portal — https://mq-steel-admin.web.app
- Repo — https://github.com/bryan3342/mq-steel-corp

## Consoles

Access is credential-gated; see [[Roles and Contacts]].

- Firebase Console — https://console.firebase.google.com (project `mq-steel-corp`):
  Hosting, Firestore, **Authentication** (add/remove admin users), App Check.
- Cloudflare dashboard — Workers, Workers AI, and the `RATE` KV namespace.
- EmailJS dashboard — the two services and templates, and the allowed-domains lock.

## Docs worth having open

- Firestore security rules — https://firebase.google.com/docs/firestore/security/get-started
- Firebase Hosting targets — https://firebase.google.com/docs/hosting/multisites
- App Check — https://firebase.google.com/docs/app-check
- Cloudflare Workers AI models — https://developers.cloudflare.com/workers-ai/models/
- Wrangler — https://developers.cloudflare.com/workers/wrangler/
- docxtemplater tag syntax — https://docxtemplater.com/docs/tag-types/
- Obsidian help — https://help.obsidian.md

## In-repo docs

- `admin/README.md` — portal setup and admin management
- `admin/README-assistant.md` — **authoritative** Flux/Worker setup and deploy checklist
- `admin/README-documents.md` — document generator and template authoring
- `worker/README.md` — the `/chat` contract
- `docs/superpowers/plans/`, `docs/superpowers/specs/` — original design docs
