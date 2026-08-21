---
type: runbook
tags: [admin, security]
updated: 2026-08-21
---

# Runbook - Provision Admin

**When.** Someone joins, leaves, or forgets their password. The portal has no self-serve
signup or reset — this script is the only path.

**Who.** IT, on a terminal, with a Firebase service-account key.

**Blast radius.** Grants full access to every customer lead. There is only one privilege
level; there is no read-only admin.

## Before

- [ ] Firebase Console → Project settings → Service accounts → **Generate new private key**
- [ ] Save it as `admin/scripts/serviceAccountKey.json` — it is git-ignored and excluded
      from Hosting. Never commit it, never paste it anywhere, delete it when done.
- [ ] `cd admin/scripts && npm install`

## Add an admin, or reset a password

```bash
node provision-admin.mjs someone@mqsteelcorp.com
# prompts for the password (hidden)
```

Same command for both: a new email creates the account **pre-verified** and allowlists it;
an existing email sets a new password. Minimum 12 characters.

The password is prompted, never an argument — so it never lands in shell history or `ps`.
`ADMIN_PW=… node provision-admin.mjs …` works for scripting, but prefer the prompt.

## Remove an admin

Both steps, or the removal is fake:

1. Firebase Console → **Authentication** → delete the user.
2. Firestore → **`admins`** → delete their document.

Deleting only the Auth user leaves an allowlist entry ready for a re-created account;
deleting only the doc leaves a live account that merely fails the `isAdmin()` check.

## Verify

- [ ] The new admin can sign in at `mq-steel-admin.web.app` without a verification prompt.
- [ ] A removed admin gets the "denied" view, not the dashboard.

## Related

[[Security Model]] · [[Roles and Contacts]] · [[Admin Portal]]
