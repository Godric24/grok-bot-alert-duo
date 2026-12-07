# Routine: Alarm mail watch

Suggested name: Duty watch · Alarm mail
Suggested schedule: every hour, in the owner's timezone, flexible by a few minutes. Keep it paused until the owner starts duty.

## Job text

The owner asks this bot to watch the Outlook alarm-mail folder they named, usually a subfolder of the inbox.

Each run, scan unread mail only; do not count or scan already-read messages. Only subjects that fully match the exact official phrases the owner provided count, for example Trouble and Critical lines. Ignore Attention and any other titles, even if they contain similar severity words. Minor extra spaces may be allowed, but the required phrases must be complete. Other mail in that folder is not an official alarm.

Read only headers: subject, sender, and received time. Do not open the body, do not mark messages read, and do not send, forward, or auto-reply. Do not change the mail system. Open a message body only when the owner later explicitly names that message and asks you to read it.

If Outlook does not respond or the connection fails, stop, do not keep reading, and say clearly that the watch could not be completed; do not treat that as all-clear. If the computer is offline, record it quietly, and tell the owner once in the private chat if they have not already been told. Do not notify the same message twice.

Duty is in effect only when the owner has started it and this routine is enabled. If it is paused or they say the shift is over, stay quiet and do not read mail. Use the owner's timezone for all times.

If several matching unread Trouble or Critical messages arrive in the same period, for example a repeating burst about every 10 minutes, report a time-window summary instead of listing every message, for example "Critical 18 messages, 14:30–15:30", counting types separately. Use a clear window from the received times, for example on the hour or half hour. Only when there are one or two isolated matches, list the subject, Trouble or Critical, sender, and received time.

When duty is on and there is a new official match, notify the owner in the private chat, and if they configured a handoff group, post the same official summary there for the communications teammate. Do not label it as a test. When there is no new matching unread mail, stay quiet in both places.
