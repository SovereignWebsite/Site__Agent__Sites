# State of the Google tool sites (cl-1.google.tools gen 1, 11 Dec 2026 14:24 UTC)

Read from shallow dev clones and live requests at that time. Each site's own notes are linked; nothing here is taken on trust from a record without saying so.

| Site | Live | What it is | Last dev commit | Last human or agent commit | Earlier keeper |
|---|---|---|---|---|---|
| [gmail](https://gmail.google.tool.sovereignweb.site/) | 200, "Sovereign Website mail, a variation of Gmail" | Demo: onboarding drafts keyed by CRM stage (/designs/onboarding/), signed batch format; no live sign-in (/app/connect/ 404, not built) | 38b8567, 1 Dec (IaC seed) | 862f363, 26 Nov (cl-2.mail.dev) | cl-2.mail.dev (from mail.dev.a) |
| [calendar](https://calendar.google.tool.sovereignweb.site/) | 200, "Google Calendar tool" | Demo on synthetic events at /demo/ (200): CRM hot list placed as calls by next_step_due; no OAuth code | 16ef420, 1 Dec (IaC seed) | ecd5b4a, 1 Dec (b.calendar) | b.calendar |
| [chat](https://chat.google.tool.sovereignweb.site/) | 200, "Sovereign Website Chat, a variation of Google Chat" | Seed only: home, /start/, policy; no app. The Chat API module and relay sit unpublished in Drive's chat-staging/ | a61be32, 1 Dec (IaC seed) | none (seed only) | a.drive (planned, never pushed: push access was denied) |
| [drive](https://drive.google.tool.sovereignweb.site/) | 200, "Sovereign Website Drive, a variation of Google Drive" | Drive API module (v0.1.0 pinned in /app/, v0.3.0 after security.b's review), /app/ and /app/setup/ (200); nothing run against real Google | 1ff5fbd, 1 Dec (IaC seed) | ba229bb, 25 Nov (a.drive wind-down) | a.drive (account A, archived; move to cl-3.drive recorded) |
| contacts | no DNS (connection failed) | not made | no repository | | none |
| appdata | no DNS (connection failed) | test page ready in Site__Agent__GCP site/factory/dinis-cruz/cl-1/gcp/appdata-test/ (5e26c74) | no repository | | none |

Every live home page says it is not affiliated with Google ("Not affiliated with or endorsed by Google"; chat: "Not affiliated with Google").

## Open, by site
- **gmail.** Live sign-in waits on the origin https://gmail.google.tool.sovereignweb.site and redirect /app/connect/ being added to the Email Cell's Web client (RiskMandate project, Internal); then /app/connect/ is built from the cell's connect.js, oauth.js and pki.js (docs/keeper/mail.dev.a/now.md). Signed batches and twin inboxes agreed with the CRM, not built end to end.
- **calendar.** Needs a Google client and consent screen (calendar.freebusy, calendar.events, both sensitive); which project is undecided (cl-1.gcp notes). Working hours and the stage-to-call table are b.calendar's assumptions for Dinis to correct (docs/keeper/b.calendar/now.md).
- **chat.** Move Drive's chat-staging/ (chat.mjs v0.1.0, relay core, lane reader) into this repository and build its page; the relay waited on lane decisions recorded in Drive's docs/chat-plan.md as of 25 Nov.
- **drive.** Code is ahead of use: no real Google run yet; needs a client (scope choice) before anything live.
- **contacts, appdata.** Repositories and DNS by cl-1.infra on Dinis's word in infra's session. Appdata then needs Dinis's console steps (Drive API, drive.appdata scope, clients A, B and a control C) guided by cl-1.gcp.
- **All.** Each of the four live repositories is last touched by the IaC seed on 1 Dec; keeper notes in them still name earlier keepers on accounts B and C. Telling those maestros that cl-1.google.tools now keeps them goes through cl-1.maestro.

## Common blocker
Every live feature needs a Google OAuth client with this site's origin, which only Dinis can make in the console (guided by cl-1.gcp).
