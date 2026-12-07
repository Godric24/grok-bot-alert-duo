# Example Workflow

**Automated mode (no human confirmation needed):**
1. User asks Monitor Bot to install the CUA driver, then open Outlook, Chrome, and any other required apps.
2. Monitor Bot detects an issue (via URL-based capture, Outlook app, or other methods) and creates a short report.
3. Report is passed to Notifier Bot.
4. Notifier uses CUA to control Outlook / WhatsApp Desktop / Telegram Desktop and send the message on the selected channel, avoiding platform fees.
5. Completion is confirmed.

**Approval mode (optional):**
1. User asks Monitor Bot to install the CUA driver, then open Outlook, Chrome, and any other required apps.
2. Monitor creates report.
3. Notifier drafts the message and waits for human approval.
4. After approval, sends via CUA (Outlook / WhatsApp Desktop / Telegram Desktop).

Supports any language. Human confirmation is configurable and not required.
