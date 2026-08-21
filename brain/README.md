# MQ Steel Corp — Brain

This folder is an **Obsidian vault**: the shared, versioned brain for MQ Steel Corp's
website, admin portal, and assistant. It is plain Markdown — readable on GitHub, in any
editor, and in Obsidian with backlinks and the graph view.

## Open it

1. Install [Obsidian](https://obsidian.md) (free).
2. **Open folder as vault** → pick this `brain/` folder.
3. Start at [[Home]].

Vault settings, hotkeys-free defaults, daily-note and template folders are committed in
`brain/.obsidian/`, so everyone gets the same setup on first open.

## Ground rules

- **Facts live here, code lives in the repo.** Notes link to files by path
  (e.g. `admin/assets/js/app.js`); they never copy code that will drift.
- **No secrets.** No API keys, passwords, service-account JSON, or customer PII —
  ever. See [[Vault Conventions]].
- **Nothing here is deployed.** The `public` Hosting target ignores `brain/**` (and
  `**/*.md`), and the `admin` target only serves `admin/`. Neither site can reach it.

## Layout

| Folder | What goes in it |
| --- | --- |
| `00-Inbox` | Unfiled capture + daily notes. Empty it, don't grow it. |
| `01-Company` | Who MQ Steel Corp is: services, customers, voice. |
| `02-Projects` | Time-boxed efforts, shipped or in flight. |
| `03-Systems` | The things that run in production, and how they fit together. |
| `04-Operations` | Runbooks — step-by-step, safe to follow at 2am. |
| `05-Decisions` | ADRs. Why it is the way it is. |
| `06-People` | Roles, owners, who to ask. |
| `07-Reference` | Glossary, dependencies, external links. |
| `08-Meta` | Conventions, tag taxonomy, note templates. |
