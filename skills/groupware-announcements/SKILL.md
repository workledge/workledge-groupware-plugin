---
name: groupware-announcements
description: Writes, corrects and looks up company announcements in Workledge Groupware. Use when the user wants to tell the whole company something, to correct or take down an announcement, or to find a particular one ("which announcement was about year-end tax?"). For everything new that concerns the user, use groupware-for-me.
---

# Announcements

`search` and `fetch` below are the tools of the Groupware connection, not a web search.

## See what was announced

1. For recent ones, call `groupware_get_my_inbox` and read `notices`. If the user names a period, set `since` to its first day. For an older one, use `search`.
2. Put the ones that ask the user to do something first, with the due date. Then list the rest, one line each.
3. For the details of one, read it with `fetch` and give its url.

## Write one

1. Settle what people need to know: what, who it is for, from when, what they have to do and by when, and who to ask.
2. `search` for an announcement of the same thing. If there is one, correct it. An announcement of the same yearly event is a good starting point for the text, but check every date in it.
3. Write it short: the point and what to do in the first two lines, the details after that. If the rule is written in a policy or a manual, point to it and do not copy it.
4. Show the subject, the text and the due date, and wait for a yes. Being asked to do it is not that yes, even when the request had every detail: the user has not seen the parts you filled in, and once sent it is with the approver. Everyone in the company sees it, so check that nothing personal or not yet public is in it.
5. Post it with `groupware_save_post` (`kind` is `notice`).
6. If it has a date the company should see on the calendar, offer to add it with `groupware_save_event`.

## Correct one or take it down

- To correct it, read it with `fetch`, then pass its id and only the fields that change. A changed body is the full text as it should read afterwards. If people may already have acted on the old text, say in the body what was corrected.
- Take it down only when the user asks for it.

## After sending

- `applied`: it is posted.
- `pending`: nobody sees it yet. Say whose approval it is waiting for and give the url. If the reply says that the user can approve it in this chat, show it with `groupware_show_request`. If it says on the screen, point them to the url. If the date is near, say so.
- Sent back: read the comment, settle the fix with the user, and send it again with the same id (`request:…`).
