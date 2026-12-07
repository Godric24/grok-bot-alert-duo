# Routine: Ticket assignment watch

Suggested name: Duty watch · Ticketing
Suggested schedule: every hour, in the owner's timezone, flexible by a few minutes. Keep it paused until the owner starts duty.

## Job text

The owner asks this bot to watch the Outlook folder used for new ticket assignments. Do not reconnect a VPN unless they later ask.

Each check, look in the named ticket folder (or the equivalent inbox folder) for mail whose subject contains the new-assignment phrase the owner provided, for example "has been assigned to you". Extract Request ID, title, Priority, and Create day. If Create day is today, notify immediately in the owner's language with those four fields, including Low priority. Do not notify the same Request ID twice. Already-read mail, or later updates to a ticket, are not new alarms.

If Outlook or the work computer cannot be read, say clearly that the watch could not be completed; do not treat that as all-clear. Never send, forward, or auto-reply to any email. Never mark messages read. Never change the ticketing system. Use the owner's timezone for all times.

When duty is on and there is a new same-day assignment that was still unread when scanned, notify the owner in the private chat, and if they configured a handoff group, post the official summary there for the communications teammate. Do not label it as a test. Already-read same-day assignments, if the owner wants them mentioned at all, stay in the private chat only. When there are no new assignments, stay quiet in both places.
