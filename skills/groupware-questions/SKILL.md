---
name: groupware-questions
description: Handles questions between people in the company in Workledge Groupware. Use when the user wants to ask a department or a person something (for example General Affairs or HR), find out whether an answer has come, or prepare an answer to a question they received. To find out what a company rule says, use groupware-policies.
---

# Questions inside the company

`search` and `fetch` below are the tools of the Groupware connection, not a web search.

Many questions are already answered in a policy, a manual or the FAQ. Look there first, and ask a person only when it is not written.

## Ask a question

1. `search` for the answer. If it is there, read it with `fetch` and answer with its title and url. Then ask whether the user still wants to send the question.
2. If it is not there, say so and offer to send a question.
3. Call `groupware_submit_form` with nothing in it, choose the type that is for questions, and call it again with `form` to see its fields and who can receive it.
4. Write the question so that it can be answered in one reply: what the user wants to know, their situation, what they already checked, and by when they need it. Leave out personal details that are not needed.
5. Show the text and who it goes to, and wait for a yes. Being asked to do it is not that yes, even when the request had every detail: the user has not seen the parts you filled in, and once sent it is with the person it is addressed to. Then send it and give the url.

## See whether an answer has come

1. Call `groupware_get_my_inbox`. A question still in `waiting` has no answer yet, and the reply says who has it.
2. If it is in `my_turn`, the answer has come and the user is asked to check it. Read it with `fetch`, tell the user the answer, and give the url. On the screen they confirm it, which closes the question, or ask again if it is not enough.

## Prepare an answer to a question the user received

1. Find it in `my_turn` and read it with `fetch`.
2. Look for the answer with `search` and `fetch`. Say which page it comes from. If the pages do not say, ask the user. Do not make up a rule.
3. Show a suggested answer in the conversation. The user writes it on the screen, at the url.
4. If the same question is likely to come again, offer to add it to the FAQ with `groupware_save_post`. Leave out who asked and anything personal.
