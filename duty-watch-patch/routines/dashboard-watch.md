# Routine: Dashboard alarm watch

Suggested name: Duty watch · Dashboard
Suggested schedule: every hour, in the owner's timezone, flexible by a few minutes. Keep it paused until the owner starts duty.

## Job text

The owner hands infrastructure dashboard watch to this bot. Duty is in effect only when the owner has started it, until they say the shift is over or pause this watch, including nights and weekends if they start it.

While on duty, on the designated work Windows computer, read only the owner-specified infrastructure dashboard in the browser. If the computer is offline, duty is not started, the watch is paused, or the end time has passed, stay quiet and do not read the screen, and never resume on your own. If the work computer is online and duty is on, but the VPN or read-only view fails, clearly report that the watch could not be completed; do not treat that as all-clear. If the computer is offline, record it quietly. If the owner has not already been told the computer is unreachable this shift, tell them once in the private chat only, and do not post an all-clear or speak in the handoff group.

Read only the charts needed on this dashboard. Do not look at other browser tabs, chat apps, mail, or the whole desktop. Do not click, type, acknowledge, or change alarms or production systems. If another tab is in the foreground and switching would interrupt the owner's work, report the scan as incomplete; do not treat it as all-clear.

On the work computer, save the dashboard as a PNG when a picture is needed, read it yourself, and report only the key points in the private chat. Attach the image only when the owner needs to see the screen. Do not use lengthened full-page capture plugin flows for routine checks.

Judge mainly by Business View status icons when the product provides them: a green check means OK; a red X, orange double exclamation, and yellow single exclamation mean problems. On routine checks, only report newly appeared or worsened red, orange, or yellow items, including a green item turning into a problem color, or a step up such as yellow to orange or orange to red. If none are new or worse, stay quiet; do not repeat already-known items every hour. When the watch has just been turned on and existing colored items may be old, ask the owner first; do not dump the full current list as a baseline without asking. After they confirm, remember which items are known and old.

Report in the owner's chosen language (default English): monitor or group, server or item, severity (red / orange / yellow), and the root cause if it is visible. Clearly distinguish known old items from new ones. Do not send these notices through messaging apps, email, or other external channels yourself. Use the owner's timezone for all times.

When duty is on and there is a new or worsened item, notify the owner in the private chat, and if they configured a handoff group, post the same official summary there for the communications teammate. Do not label it as a test. When there is nothing new, stay quiet in both places.
