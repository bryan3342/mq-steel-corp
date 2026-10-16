# MQ Steel Corp Website and Admin Portal

## Description

A public marketing site and a separate Firebase-hosted admin portal for MQ Steel Corp. The public site collects service inquiries. The admin site manages requests, anonymous traffic metrics, document generation, and a read-only business assistant backed by Cloudflare Workers AI.

## Dependencies

- A modern browser and a static file server for local previews.
- Firebase CLI and access to the `mq-steel-corp` project for deployment.
- Firebase Authentication, Firestore, Hosting, and App Check for live admin features.
- Node.js and npm for admin provisioning, Worker development, and tests.
- A Cloudflare account for the optional assistant Worker.
- Microsoft Word or another DOCX viewer for generated document output.

## Technologies

HTML, CSS, JavaScript, Firebase Hosting, Firestore, Firebase Authentication, App Check, Cloudflare Workers, Workers AI, KV, Chart.js, docxtemplater, and PizZip.

## Setup

```bash
git clone https://github.com/bryan3342/mq-steel-corp.git
cd mq-steel-corp
python3 -m http.server 8000
```

Open `http://localhost:8000` for the public site. Preview the admin with sample data:

```bash
cd admin
python3 -m http.server 8001
```

Open `http://localhost:8001/?demo=1`. Demo mode is limited to localhost and does not write to Firebase.

Live setup requires the repository's Firebase configuration, deployed Firestore rules, enabled email/password authentication, App Check configuration, and an admin account created through `admin/scripts/provision-admin.mjs`. Follow [admin setup](admin/README.md), [assistant setup](admin/README-assistant.md), and [document setup](admin/README-documents.md).

## Features

- Public services, projects, privacy, and contact pages.
- Firestore-backed contact requests.
- Cookieless daily view and session counts with browser opt-out support.
- Admin sign-in, allowlist checks, request filters, statuses, and internal notes.
- Dashboard metrics and charts.
- DOCX invoice and fax generation in the browser.
- Redaction before sending company context to the assistant Worker.
- Read-only assistant responses and saved company-memory facts, patterns, and insights.

The assistant deployment still requires owner configuration: a Cloudflare KV namespace, a deployed Worker URL in the admin frontend, and the matching Firebase and App Check settings.

## Commands to run

| Location | Command | Purpose |
| --- | --- | --- |
| Root | `firebase deploy --only hosting:public` | Deploy the marketing site. |
| Root | `firebase deploy --only hosting:admin` | Deploy the admin site. |
| Root | `firebase deploy --only firestore:rules` | Deploy Firestore access rules. |
| Root | `node --test test/*.test.mjs` | Run the checked-in Node tests. |
| `worker/` | `npm install && npm test` | Install and test the assistant Worker. |
| `worker/` | `npm run dev` | Run the Worker locally. |
| `worker/` | `npm run deploy` | Deploy through Wrangler. |
| `admin/scripts/` | `npm install` | Install the Firebase Admin provisioning dependency. |

Provisioning requires a local, ignored service-account key and prompts for the admin password. Deployment commands change external Firebase or Cloudflare resources.

## Contributors

- [Bryan Mejia (@bryan3342)](https://github.com/bryan3342), credited in Git history.
