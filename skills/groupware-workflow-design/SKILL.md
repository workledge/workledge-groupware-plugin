---
name: groupware-workflow-design
description: Sets up or changes a type of request in Workledge Groupware, meaning its fields, its approvers and who can submit it, and writes down the rule that goes with it. Use when the user wants people in the company to be able to request something new ("make a purchase request form"), or to change the fields or the approval route of an existing type. To submit a request, use groupware-workflow.
---

# Set up or change a type of request

`search` and `fetch` below are the tools of the Groupware connection, not a web search.

A type decides what people fill in and who looks at it. Everyone who submits it is affected, so settle it with the user first and send one proposal for it.

## Steps

1. Check what exists. Call `groupware_submit_form` with nothing in it for the list of types. If one already covers it, ask whether to change that one. Two similar types leave people unsure which to use.
2. When changing one, read its current fields and steps with `fetch` (`form:…`).
3. Settle the points below with the user. Suggest a draft and ask only about what you cannot tell, in one message.
   - **Name**: what people would look for, such as "Purchase request".
   - **Fields**: only what the approver needs in order to decide. Use choices where the answers are known, because free text is hard to compare later.
   - **Steps**: who looks at it, in order. Prefer a group to one person, so that a request does not stop when someone is away. Add a step only when that person has something to decide or fill in.
   - **Who can submit**, if it is not everyone.
   - **The rule**: what people need to know that the form cannot show, such as when a request is needed, limits, what to attach, and exceptions.
4. Check whether a page already has the rule (`search`, then `fetch`), and point out anything that does not match.
5. Check group names and people with `search`. Do not invent one.
6. Show the whole type in plain words, with the parts you decided (which fields are required, who can submit), and wait for a clear yes. Being asked to do it is not that yes, even when the request had every detail: the user has not seen the parts you filled in, and once sent it is with the approver. For example:

   > **Purchase request**
   > Fields: item (required), amount (required), reason
   > Approval: 1. the submitter's choice from Managers, 2. General Affairs
   > Who can submit: everyone
   > Rule (page "Purchase requests: rule"): needed from 10,000 yen. Attach a quote from 100,000 yen.

7. Call `groupware_save_form` once, with the title of the rule's page in the description, so that whoever submits can find it. Take the names to use inside `values` from that tool's description.
8. Say whether people can use it now, or whose approval it is waiting for, and give the url. If the reply says that the user can approve it in this chat, show it with `groupware_show_request`. If it says on the screen, point them to the url.

## Write down the rule

People and their assistants read the rule before they submit, and approvers check against it. A rule that stays in this conversation is lost.

1. If a page has the rule already, revise that page. If not, add one with `groupware_save_post` (`kind` is `manual`) and put the name of the type in the title. groupware-policies has the steps for both.
2. Write only what the user told you or agreed to. Do not add limits or exceptions of your own. If there is nothing beyond the form, do not make a page.
3. When you change a type later, check its page too, so that the two do not disagree.

## Easy to get wrong

- When you pass the steps, they replace all the current ones. Pass every step, not only the one that changes. Fields work the other way: the ones you leave out stay as they are.
- Fields are deleted on the screen, not from here.
- If the proposal is sent back, it cannot be corrected and sent again. Withdraw it with `groupware_respond` after the user agrees, then send a corrected one.
- Do not submit a test request to try it out. It would reach a real approver.
