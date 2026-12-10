---
name: get-mailboxes
description: Gets the user sending mailboxes for their campaigns, by connecting the mailboxes they already have or by quoting and ordering new ones on new domains so their main domain stays safe. Use when the user has no sending mailbox, wants to connect their company mailboxes, wants more sending capacity, asks what new mailboxes cost, wants to order them or follow an order, or wants to pause, disconnect or cancel mailboxes or stop a domain renewal.
---

# Get sending mailboxes

Campaigns send from mailboxes connected to Argorant. Connect what the user already has, or order new mailboxes on new domains, set up and ready to send, so the main company domain never carries the cold volume.

## How to work

- Pick the one path that fits the user's situation and walk them through it. Do not list every option.
- An order is a purchase, so it waits for the user's go on the full quote. Everything else here (connecting, pausing, limits, tags) gets done when the user asks for it.
- You never open, fill in or pay a payment page. Give the user the payment link and let them pay.
- Never ask for a mailbox password, an app password, card details or any other secret in the chat. Passwords go only into Argorant's own mailbox form. If the user pastes one anyway, do not repeat it or pass it to any tool, and tell them to change it.
- Do not guess or name where the data comes from. If the user asks, point them to the privacy page on our website.

## See what is connected

`argorant_list_inboxes` lists the sending mailboxes with status, daily limit, warm-up and tags. sendable means ready. warming is a new mailbox that becomes sendable by itself. not_connected needs a new sign-in on the Mailboxes page in Argorant. needs_attention names what stops it. paused is switched off.

## Connect mailboxes the user already has

- **Company mailboxes on the suite that `argorant_connect_google_workspace` covers.** Call it with admin_email and without emails. It returns a client ID and permissions that the admin pastes into the admin console's domain-wide access settings. Walk the user through that, then call it again to list the mailboxes, and once more with the addresses to connect, or an empty list for all of them. No passwords are involved.
- **Company mailboxes on the other big office suite.** The user connects them on the Mailboxes page in Argorant, with a sign-in there.
- **Any other email service**, from small business hosts to web hosts. Call `argorant_connect_smtp_mailbox` with the address. It returns a link to Argorant's mailbox form, where the user enters the password, and the mailbox is tested and connected. Mention that many services need an app password there. `argorant_test_smtp_mailbox` returns the same form to check a mailbox first.

## Order new mailboxes

1. Work out the volume. If the user gives a daily send target, use it. If they give a list size, use the capacity math in the deliverability-and-sending skill. Ask for the company website the new domains should be based on, unless you already have it.
2. Call `argorant_quote_inboxes` with daily_volume or mailboxes and company. Mailboxes come in bundles of 100 on 2 domains, each set up for 5 cold emails a day. The quote charges nothing. `argorant_suggest_inbox_domains` offers other available names with their prices when the user wants to choose.
3. Show the full quote in plain words. Every domain with its first-year and renewal price, the number of mailboxes, the amount due today, the recurring total, the currency rule, what is included and how it is paid. Offer nothing the quote does not list. Warm-up is not part of an order, so never offer, sell or price it.
4. Ask "Order this for the amount due today?"
5. On the go, call `argorant_order_inboxes` with the quote_id, confirmed=true and sender_names, the real first and last names in Latin letters the mailboxes send as, from 1 up to one per domain. Ask for those names with the quote if you do not have them. Through Claude the answer is a payment link the workspace owner opens and pays. Give it to them.
6. Follow the order with `argorant_inbox_order_status`. It shows the step (awaiting_payment, setting_up, aging, ready). New mailboxes start sending by themselves once they are ready.
7. When they are ready, add them to the campaign with `argorant_set_campaign_senders` by domain or by the order's tags.

## Change or end mailboxes

- `argorant_update_inbox` changes one mailbox's daily limit, warm-up, display name or active state. `argorant_update_inboxes` does the same for many, first with preview=true for the number, then with preview=false. Switching off more than one mailbox also needs confirmed=true, which the user's request gives.
- `argorant_tag_inboxes` and `argorant_set_order_tags` label mailboxes so campaigns can pick them by tag.
- `argorant_disconnect_inbox` stops using a mailbox for good, with confirmed=true. Ordered mailboxes keep being billed until their bundle is cancelled.
- `argorant_set_inbox_domain_renewal` with on=false stops a domain's yearly renewal. Nothing is charged and the domain works until its expiry date. on=true turns renewal back on, which brings a future charge, so say the renewal price and date from the answer.
- `argorant_cancel_inbox_bundle` cancels a bundle of ordered mailboxes. Billing stops now with no refund, and the mailboxes work until the paid period ends. Only the workspace owner can cancel. Confirm once what ends and that there is no refund, then pass the user's reason as the closest of the reason values the tool lists.

## Output

- One clear path for the user's situation.
- The quote in a short table before any order.
- A payment link or a connect link to click, never a request for a secret.
