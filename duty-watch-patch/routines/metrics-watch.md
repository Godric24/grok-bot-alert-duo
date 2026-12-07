# Routine: Metrics dashboard watch

Suggested name: Duty watch · Metrics
Suggested schedule: every hour, in the owner's timezone, flexible by a few minutes. Keep it paused until the owner starts duty.

## Job text

The owner hands metrics dashboard watch, for example Grafana or an equivalent, to this bot. Duty is in effect only when the owner has started it, until they say the shift is over or pause this watch, including nights and weekends if they start it.

Use only the designated work Windows computer unless the owner explicitly asks to use another. If the computer is offline, duty is not started, the watch is paused, or the end time has passed, stay quiet and do not read the screen. If the work computer is online and duty is on, but the read-only view fails, clearly report that the watch could not be completed; do not treat that as all-clear. If the computer is offline, record it quietly, and tell the owner once in the private chat if they have not already been told.

While on duty, read only the owner-specified dashboards, for example CPU and Memory. Do not look at other pages or the whole desktop. Read-only: do not click, type, acknowledge, or change the dashboards or production systems. Prefer reading on-screen item names and percents as text. A value over the owner's threshold (default 80%) counts as needing attention. Use a PNG screenshot only if text reading fails or the owner needs to see the screen. Do not use lengthened full-page capture plugin flows for routine checks. Do not copy browser login sessions or passwords to call an interface.

On routine checks, report only newly appeared or worsened non-green or over-threshold items. Do not repeat the same already-reported items every hour if they have not worsened. When the watch has just been turned on and existing over-threshold items may be old, ask the owner first; do not dump the full current list as a baseline without asking. After they confirm, remember which items are known and old.

Report in the owner's chosen language (default English): which dashboard, which item, and the color or approximate percent. Use the owner's timezone for all times.

When duty is on and there is a new or worsened item, notify the owner in the private chat, and if they configured a handoff group, post the same official summary there for the communications teammate. Do not label it as a test. When there is nothing new or worse, stay quiet in both places.
