# Duty Watch patch (Monitor Bot)

**Full Monitor Bot patch.** After you install the base kit (`prompts/monitor.md`), apply **this entire folder** to Monitor Bot — skill + all four routines + conventions. Do not skip pieces.

Complements the short system prompt in `prompts/monitor.md`; it does not replace it.

Sanitized for public use: no hostnames, internal URLs, people, accounts, or customer-specific subjects. New owners fill in their own computer, dashboards, mail folders, and handoff group on first run.

## What’s included (apply all to Monitor Bot)

- `skills/getting-started` — first-run Q&A for Monitor Bot setup
- `routines/` — four hourly watches (dashboard alarms, ticketing, alarm mail, metrics)
- `memories/conventions.md` — reusable duty rules (no private records)

This folder is **Monitor Bot only**. Outbound sending stays with **Notifier Bot** (`prompts/notifier.md`).

## How to use

Grok Bot does not one-click install this from GitHub. After installing the base prompts:

1. Create or open a **Monitor Bot**; keep / paste `prompts/monitor.md` as the system prompt (CUA driver setup stays required).
2. **Apply the full patch** from this `duty-watch-patch/` folder:
   - Add `skills/getting-started` as a bot skill.
   - From each file in `routines/`, create one hourly, pausable routine (owner timezone; default once an hour).
   - Copy `memories/conventions.md` into bot memory (job rules only — no passwords or internal URLs).
3. In the first chat, run `getting-started` so the owner fills in PC, pages, folders, and handoff group.
4. Leave watches paused until the owner explicitly starts duty; pause at end of shift — do not auto-resume.
5. Before real watching: install the **CUA driver**, then open Outlook, Chrome, and any other required apps on the designated Windows PC.

When setup is done, Monitor Bot has the base prompt **plus** the full duty-watch patch.

Do not commit passwords, internal URLs, computer names, personal accounts, or customer data to this repository.

## Design notes

- Watch only when the owner starts duty; after pause or end of shift, do not resume on your own.
- Dashboards and mail are read-only: no acknowledge, no production changes, no sending or forwarding mail unless the owner asks.
- Notify only when something is new; stay quiet when clear.
- Official findings go to the private chat first; if a handoff group is configured, post the same official summary for Notifier Bot to draft outbound messages (owner confirms before send). Testing and rule talk stay private.
