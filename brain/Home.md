---
type: moc
tags: [moc]
updated: 2026-08-21
---

# Home

The map of the MQ Steel Corp brain. Everything is reachable from here in two hops.

## Start here

- [[MQ Steel Corp]] — what the company does and who it serves
- [[Architecture Overview]] — every moving piece, in one diagram
- [[Vault Conventions]] — how to add a note without making a mess

## Company

- [[MQ Steel Corp]] · [[Services]] · [[Customers and Partners]] · [[Brand and Voice]]
- [[Roles and Contacts]]

## Systems

| System | Lives at | Note |
| --- | --- | --- |
| Marketing site | `mq-steel-corp.web.app` | [[Public Site]] |
| Admin portal | `mq-steel-admin.web.app` | [[Admin Portal]] |
| Flux assistant backend | Cloudflare Worker | [[Assistant Worker]] |
| Data | Firestore | [[Firestore Data Model]] |

Also: [[Hosting and Deploys]] · [[Security Model]]

## Operations

- [[Runbook - Deploy]]
- [[Runbook - Provision Admin]]
- [[Runbook - Generate Documents]]
- [[Runbook - Dependency Bump]]
- [[Runbook - Incident Response]]
- [[Analytics and Privacy]]

## Projects

[[Projects MOC]] — [[Landing Page Redesign]] · [[Admin Portal Buildout]] ·
[[Visitor Analytics]] · [[Flux Assistant]] · [[Document Generator]]

## Decisions

- [[ADR-0001 Static site on Firebase Hosting]]
- [[ADR-0002 Admin portal in the same repo]]
- [[ADR-0003 Cookieless first-party analytics]]
- [[ADR-0004 Cloudflare Workers AI for Flux]]
- [[ADR-0005 Redact PII before the model]]
- [[ADR-0006 Generate documents in the browser]]

## Reference

- [[Glossary]] · [[Third-Party Dependencies]] · [[External Links]] · [[Tag Taxonomy]]

## Open questions

Things this brain does **not** know yet — fill them in and delete the line:

- Owner's name, business phone, and mailing address (the public site names none of them).
- Service area / states MQ Steel is licensed to work in.
- Insurance, bonding, and certification details.
- The nature of the **IronWorks** partnership (referenced on the landing page).
