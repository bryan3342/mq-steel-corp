---
type: system
tags: [web, admin, data]
updated: 2026-08-21
---

# Architecture Overview

Everything MQ Steel runs is **static files plus Google/Cloudflare managed services**.
There is no application server, no container, no database to patch. That constraint is
deliberate — see [[ADR-0001 Static site on Firebase Hosting]] — and it explains most of
the design choices in this vault.

## The shape of it

```mermaid
flowchart TD
  V([Visitor]) --> PUB["Public site<br/>mq-steel-corp.web.app"]
  PUB -->|"contact form"| FS[("Firestore")]
  PUB -->|"EmailJS x2"| MAIL["Inquiries inbox<br/>+ auto-reply"]
  PUB -->|"+1 per day/session"| AN[("analytics_daily")]

  A([Admin]) --> ADM["Admin portal<br/>mq-steel-admin.web.app"]
  ADM -->|"Firebase Auth<br/>email + password"| FS
  ADM --> AN
  ADM -->|"redacted context"| W["Cloudflare Worker<br/>/chat"]
  W -->|"verify ID + App Check<br/>vs Google JWKS"| FS
  W --> AI["Workers AI<br/>Llama 3.3 70B"]
  ADM -->|"docxtemplater in-browser"| DOC["invoice / fax .docx"]
```

## The pieces

| Piece | What it is | Note |
| --- | --- | --- |
| Marketing site | Static HTML/CSS/JS at the repo root | [[Public Site]] |
| Admin portal | Static SPA-ish page in `admin/` | [[Admin Portal]] |
| Flux | Chat UI in the portal + a Cloudflare Worker | [[Flux Assistant]], [[Assistant Worker]] |
| Data | Firestore, six collections | [[Firestore Data Model]] |
| Auth | Firebase Auth, email + password, allowlist | [[Security Model]] |
| Delivery | Firebase Hosting, two targets, one repo | [[Hosting and Deploys]] |

## Two properties worth internalizing

**The browser is the application.** Every rule that matters is enforced in
`firestore.rules` and in the Worker's token verification — never by hiding a page or
disabling a button. Client code is a convenience layer over an already-safe backend. If
you ever find yourself thinking "the UI won't let them," check the rules instead.

**The public site can write, but only one shape of thing.** An anonymous visitor can
create a `submissions` doc and increment two integers in `analytics_daily`. That's the
entire write surface exposed to the internet, and both are field-whitelisted in the rules.

## Related

[[Security Model]] · [[Hosting and Deploys]] · [[Runbook - Deploy]]
