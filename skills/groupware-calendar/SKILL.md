---
name: groupware-calendar
description: Shows and changes the company calendar in Workledge Groupware. Use when the user asks about company events, closing days, holidays or deadlines ("when is the summer closure?"), or wants to add, move or cancel one. Read it before changing the calendar, because it says how to avoid duplicates and what to do with events of several days. Not for personal appointments or meetings.
---

# Company calendar

`search` and `fetch` below are the tools of the Groupware connection, not a web search.

The company calendar is seen by everyone in the company. Personal appointments do not go here. If the user asks for one, say so.

## See what is on

1. For the next 14 days, call `groupware_get_my_inbox` and read `events`. It also has the due dates of announcements.
2. For a later date or one particular event, use `search` with words from its name, such as "summer closure". Read the match with `fetch` before you answer.
3. Answer in date order, with the day of the week. If nothing is there, say that nothing is on the company calendar. Do not guess.

## Add an event

1. Settle the date and what it is. Turn "next Monday" into a date and say it back. The type is a closing day, a holiday, an event or a deadline.
2. `search` for the same event first. If it is already there, change that one.
3. An entry has one date. For something that lasts several days, ask whether to add one entry per day or one entry on the first day with the period in the note.
4. Show the date with its day of the week, the name, the type and the note, and wait for a yes. Being asked to do it is not that yes, even when the request had every detail: the user has not seen the parts you filled in, and once sent it is with the approver.
5. Send it with `groupware_save_event`.

## Move or cancel an event

1. Find it with `search` and read it with `fetch`, so that you have the right one. Company events often share a name from year to year.
2. To move it, pass its id and only what changes. To cancel it, pass its id with `delete`, and only when the user asked for that.
3. Show what changes, before and after, or the event you will cancel, and wait for a yes.
4. If people have already been told about it, offer to prepare an announcement of the change.

## After sending

- `applied`: it is on the calendar.
- `pending`: it is not on the calendar yet. Say whose approval it is waiting for and give the url. If the reply says that the user can approve it in this chat, show it with `groupware_show_request`. If it says on the screen, point them to the url.
- Sent back: read the comment, settle the fix with the user, and send it again with the same id (`request:…`).
