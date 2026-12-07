# Grok Bot Alert Duo

**Pinned links**
- GitHub: https://github.com/Godric24/grok-bot-alert-duo
- Cursor: https://cursor.com/codebase/godric-dev/grok-bot-alert-duo

**`grok-bot-alert-duo`** — a two-bot prompt kit for **Grok Bot**: monitor alerts with CUA (Outlook / Chrome), then notify via Outlook email, WhatsApp Desktop, and Telegram Desktop—without paid messaging APIs.

## Overview
- **Monitor Bot**: Watches for issues / alerts (via URL-based capture, Outlook app, etc.) and reports them internally.  
  Requires the user to ask the bot to install the **CUA driver** first, then open Outlook, Chrome, and other needed apps before monitoring can run.
- **Notifier Bot**: Receives confirmed or auto-forwarded items from the Monitor and can send external notifications.  
  Supports both human-approval mode and fully automated reporting.  
  Uses **CUA** to control Outlook (email), WhatsApp Desktop, and Telegram Desktop to send messages, avoiding platform messaging fees.

## Architecture
Monitor (CUA → Outlook / Chrome / etc.) → Notifier (CUA → Outlook / WhatsApp / Telegram Desktop) → External channels  
(Human confirmation optional)

## Features
- Clear role separation
- CUA driver setup required before Monitor can run
- Optional human-in-the-loop (can be fully automated)
- CUA-controlled sending via Outlook, WhatsApp Desktop, and Telegram Desktop
- Avoids messaging fees by driving desktop apps instead of paid APIs
- Language-agnostic (supports any language)
- Built with Grok Bot

## How to Use
1. Create two Grok Bots
2. Copy the system prompts from `/prompts`
3. **After Monitor is installed:** apply the **full** `duty-watch-patch/` to Monitor Bot (skill + all routines + conventions — see that folder’s README)
4. For Monitor: ask the bot to install the CUA driver, then open Outlook, Chrome, etc.
5. Adjust channels and rules as needed (set auto-send or require approval)

## Files
- `prompts/monitor.md` — Monitor Bot system prompt
- `prompts/notifier.md` — Notifier Bot system prompt
- `duty-watch-patch/` — **full Monitor Bot patch** (getting-started skill, four hourly routines, conventions). Apply the whole folder to Monitor after base install.
- `example-workflow.md` — automated and approval workflows


## Where this lives
- **GitHub (public):** https://github.com/Godric24/grok-bot-alert-duo
- **Cursor Origin:** https://cursor.com/codebase/godric-dev/grok-bot-alert-duo

## GitHub topics (suggested)
`grok-bot`, `grok-build`, `grok-for-builders`, `prompts`, `monitoring`, `notifications`, `cua`

## Made with
Grok Bot · Grok for Builders