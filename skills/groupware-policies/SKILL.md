---
name: groupware-policies
description: Finds, writes and revises company policies, manuals and FAQs in Workledge Groupware. Use when the user asks about a rule or a procedure at their company ("how much can I spend on a hotel?", "how do I claim expenses?"), even if they do not say that it is a policy, or wants to write, revise or remove a policy, a manual or an FAQ. For slides, or a manual that needs a design, use groupware-slides-and-pages.
---

# Policies, manuals and FAQ

`search` and `fetch` below are the tools of the Groupware connection, not a web search.

## Answer a question about a company rule

1. `search` with the words of the question. If nothing fits, try once more with other words the company might use, such as "accommodation" for "hotel".
2. Read the full text with `fetch`. The snippet is not enough, because exceptions are often written further down.
3. Answer with what the text says, then its title and url. If it depends on something, such as the position or the destination, say so and ask.
4. If two pages say different things, show both and say so. Do not choose one.
5. If it is not written, say that you did not find it. Do not fill the gap with general knowledge or the law. Offer to ask the department in charge.

## Write a new one

1. `search` for a page on the same subject. If there is one, revise it.
2. Settle with the user who it is for, what has to be done, from when, and who to ask. Decide whether it is a policy (a rule), a manual (how to do something) or an FAQ (a short question and answer).
3. Write a draft: the conclusion first, then the steps or conditions, then the exceptions. Mark anything not decided yet, and ask about it. Do not invent limits or dates.
4. Show the draft, get a yes, and post it with `groupware_save_post` (`kind` is `manual`).

## Revise one

1. Read the current text with `fetch`. If it was cut (`truncated`), do not revise it from here, because the rest would be lost. Tell the user that it is too long to revise here, and offer to split it into shorter pages from the original text, if they have it.
2. Show the user only what changes: before and after.
3. Look for other pages that mention the old rule and list them. If the rule is about a request, check that type too (`groupware_submit_form` with `form`): when the fields or the approvers have to change with it, tell the user and use groupware-workflow-design.
4. Pass its id and the full text as it should read afterwards, and put why it changes in `reason`.
5. If people need to know, offer to prepare an announcement.

## After sending

- `applied`: it is live.
- `pending`: people still see the old text. Say whose approval it is waiting for and give the url. If the reply says that the user can approve it in this chat, show it with `groupware_show_request`. If it says on the screen, point them to the url.
- Sent back: read the comment, settle the fix with the user, and send it again with the same id (`request:…`).
- Remove a page only when the user asks for that page.
