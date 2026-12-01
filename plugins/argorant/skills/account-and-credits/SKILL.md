---
name: account-and-credits
description: Check the Argorant account, credits and daily limits, explain how to get more credits by changing plan, and set up webhooks that notify another app. Use when the user asks how many credits are left, what something will cost, whether they can afford a reveal or export, wants more credits, or wants Argorant to notify a URL when a reply arrives or an export is ready.
---

# Account and credits

Credits pay for revealing contact details, finding emails, exports, list checks and adding new people to a campaign. Searching, counting, previewing and saving lists are free.

## Ground rules

- Credits come with the plan. Nothing is bought in the chat, and you never open, fill in or pay a payment page.
- Never ask for card details, a password or any other secret in the chat.
- Daily limits are safety limits. They cost nothing and are not credits, so never call them credits.
- Speak in plain words. If someone asks where the data comes from, point to https://argorant.com/privacy and do not guess or name sources.

## Check the account

Call `argorant_account` and tell the user, in one or two sentences, their plan, the credits left and how much of today's limits is used. When the user asks whether they can afford something, compare the credits left with the most that step can cost.

## More credits

Credits come with the plan and renew with it. When the user wants more, tell them they can change their plan in the app at https://app.argorant.com/settings?tab=billing. Do not quote prices or plan details from memory; the billing page shows the current ones.

## Webhooks

- `argorant_webhooks` lists the URLs Argorant notifies and every event the user can pick, such as reply.received or export.ready.
- `argorant_create_webhook` adds one after a yes. It needs the Pro plan. The signing secret is shown once, so tell the user to store it safely.
- `argorant_test_webhook` sends one test event. `argorant_delete_webhook` removes a webhook after a yes.

## What good output looks like

- The credit balance in one sentence, with the cost of the next step next to it.
- When the user wants more credits, the billing link above, never a card form in the chat.
