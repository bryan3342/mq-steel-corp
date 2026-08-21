---
type: system
tags: [data, security]
updated: 2026-08-21
---

# Firestore Data Model

One Firestore database in the `mq-steel-corp` project, six collections, and a
default-deny catch-all (`match /{document=**} { allow read, write: if false; }`).
The rules are the schema — `firestore.rules` whitelists fields on every write, so a
document shape that isn't listed cannot exist.

`isAdmin()` = signed in **and** `email_verified` **and** a doc exists at
`admins/{email}`.

## `submissions`

Contact-form leads. **The only PII store in the system.**

| Field | Notes |
| --- | --- |
| `name` | 1–200 chars, required |
| `email` | 5–254 chars, regex-checked, required |
| `company` | optional, ≤200 chars |
| `service` | 1–5000 chars, free text, required |
| `submittedAt` | must equal `request.time` (server clock) |
| `status` | `new` on create — clients cannot set anything else |
| `adminNotes` | admin-only, ≤5000 chars |
| `updatedAt` | admin-only, must equal `request.time` |

- **create**: anyone (the public form), fields whitelisted exactly.
- **read**: admins.
- **update**: admins, and only `status` / `adminNotes` / `updatedAt` — the submitter's own
  words are tamper-proof, and `status` is constrained to `new | contacted | closed`.
- **delete**: admins (the portal gates it behind a confirm modal).

## `admins`

The allowlist, keyed by email. A signed-in user may `get` **only their own doc** — even
before verifying — so the app can route them to the "verify email" screen. `list`,
`create`, `update`, `delete` are `false` for every client, forever: the Admin SDK in
`provision-admin.mjs` bypasses rules and is the only writer.

## `analytics_daily/{YYYY-MM-DD}`

`{ views, sessions }`. Admin-read-only; each public write must be a **+1 increment of
those two integers and nothing else**, and the doc id must be a valid day. No other field
can ever be stored. See [[Analytics and Privacy]].

## `companyMemory`

Flux's memory. Four `type`s written by `admin/assets/js/memory.js`:

| type | Written by | Shape |
| --- | --- | --- |
| `fact` | an admin, deliberately | `text`, `createdBy`, `createdAt` |
| `insight` | an admin confirming a suggestion | `text`, `confirmedBy`, `createdAt` |
| `pattern` | Flux's `analyze` mode | `text`, `generatedAt` |
| `request` | derived per submission | `refId`, `company`, `serviceSummary` |

Admin read/create/update/delete. This is a **plain collection, not a vector store** — no
embeddings, no similarity search. Everything is loaded and passed as context.

## `documents`

An append-only log of generated invoices/faxes: `docType` (`invoice`/`fax`),
`invoiceNumber`, `label`, `totalCents` (int), `generatedBy`, `generatedAt`.
**Metadata only — no customer body or PII.** `update` and `delete` are `false`, which
makes it a real audit trail rather than a list someone can tidy up.

## `counters`

`counters/invoice = { next: N }`, a single positive int, admin-only. Backs gap-free
invoice numbers (`MQ-0001`, …). See [[Document Generator]].

## Related

[[Security Model]] · [[Admin Portal]] · [[Assistant Worker]]
