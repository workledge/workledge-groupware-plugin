# Workledge Groupware plugin

Connects an AI assistant to Workledge Groupware (announcements, the company calendar, policies and manuals, requests, questions and the people directory) and adds seven skills: one that looks across everything for you, and one for each part of the work.

- `groupware-for-me`: pick out what concerns you from everything in Groupware
- `groupware-calendar`: see, add, move or cancel company events
- `groupware-workflow`: submit and follow requests, prepare approvals
- `groupware-workflow-design`: set up or change a type of request
- `groupware-questions`: ask someone in the company, or prepare an answer
- `groupware-policies`: find out what a company rule says, or write and revise one
- `groupware-announcements`: catch up on announcements, or write one

Everything runs with your own permissions in Workledge Groupware. The assistant can prepare and submit; approving, sending back and answering are done by people, on the screen or, for an approval, with the button on the card in the chat.

You need a Workledge Groupware account: https://groupware.workledge.ai

How to connect and what to ask: https://groupware.workledge.ai/guide/groupware/en

## Try it

- "What is waiting for me in Groupware?" lists the requests waiting for your approval, new announcements and upcoming company events.
- "Add an all-hands meeting to the company calendar next Monday, 15:00 to 16:00." adds the event, or submits it for approval if your company requires one.
- "Show me the request that is waiting for my approval." shows the whole request on a card. You approve it yourself, with the button on the card or on the screen.
- "What does our purchasing policy say about buying a laptop?" finds the policy page and answers from it.

## Install

In Claude Code:

```
/plugin install workledge-groupware --marketplace workledge/workledge-groupware-plugin
```

Then sign in to Workledge Groupware when Claude asks you to connect.

## If something does not work

- "This organization is not using Groupware yet": an admin of your company starts it at https://groupware.workledge.ai. You do not need to connect again after that.
- You connected the wrong account or company: disconnect the connector in Claude, then connect again and choose the right one.
- Anything else, including security reports: contact@workledge.ai

Support: contact@workledge.ai / Privacy: https://app.workledge.ai/privacy/en

The files in this plugin are under the MIT License. The Workledge Groupware service itself is provided under its own terms: https://app.workledge.ai/terms/en
