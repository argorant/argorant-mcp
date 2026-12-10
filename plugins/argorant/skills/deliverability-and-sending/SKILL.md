---
name: deliverability-and-sending
description: Keeps Argorant campaigns landing in the inbox and sets how much the user can send. Covers mailbox capacity math, daily limits, the gap between emails, sending windows and time zones, bounce protection and auto-pause, valid-only leads, the blocklist, warm-up on request, and what to fix when bounces rise or replies drop. Use when the user asks how much they can send, sets limits or sending times, asks about spam, bounces, warm-up, a paused campaign or mailbox health, or wants to send more.
---

# Deliverability and sending

Inbox placement comes from a few habits. Low volume per mailbox, separate sending domains, valid addresses only, short plain emails, steady pacing and a fast stop when bounces rise. Argorant's defaults cover all of these. Change them when the user's numbers call for it, and say why in one line.

## How to work

- Change campaign and mailbox settings when the user asks or when the numbers call for it, and report each change with its reason.
- A launch, including a start after an auto-pause, waits for the user's go. So does a mailbox order, after the full quote.
- Never ask for a mailbox password, card details or any other secret in the chat.
- Do not guess or name where the data comes from. If the user asks, point them to the privacy page on our website.

## Capacity

- Plan with 5 cold emails per mailbox per day. New mailboxes from Argorant are set up for that. `argorant_list_inboxes` shows each connected mailbox with its status and its own daily limit.
- Keep cold volume off the user's main company domain. New mailboxes on separate domains protect it, and the get-mailboxes skill quotes and orders them.
- Emails a day = mailboxes x 5. With 3 steps, new contacts a day is about a third of that. For 300 new contacts a day with 3 steps the user needs about 900 emails a day, so about 180 mailboxes.

## Campaign settings

Change them with `argorant_update_campaign`, passing only the keys that change.

| Setting | Default | When to change |
| --- | --- | --- |
| daily_limit | 100 per campaign | Raise it to about mailboxes x 5 when the campaign has many mailboxes |
| per_mailbox_daily_limit | not set, each mailbox keeps its own | Set it, such as 5, to cap every mailbox in this campaign |
| max_active_mailboxes | not set | Cap how many mailboxes send at once |
| gap_minutes_min and gap_minutes_max | 60 and 120 | Keep. A random gap looks human |
| window_start and window_end | 09:00 to 17:00 | An 08:00 start suits most B2B readers |
| timezone and timezone_mode | America/New_York, fixed | timezone_mode=lead sends in each person's own working hours |
| skip_weekends | on | Keep on for B2B |
| stop_on_reply | on | Keep on |
| skip_shared_bounces | on | Keep on. It leaves out addresses that bounced for other Argorant users |
| auto_pause | on | Keep on |
| auto_pause_bounce_rate_pct | 10 | Lower to 5 for the first run on a new list |
| auto_pause_min_sent | 100 | People contacted before the bounce rule applies |
| auto_pause_when_offline and auto_pause_offline_share_pct | on, 100 | Pauses when that share of the mailboxes goes offline. 100 means all of them |
| include_unsubscribe | off | Turn on only when the user asks for an unsubscribe line |
| planned_start_date | launch day | Set when the user names a start day |

Campaigns always send plain text. A paused campaign starts again only when a person launches it, so after an auto-pause find and fix the cause first.

## Mailbox settings

- `argorant_update_inbox` changes one mailbox's daily_limit, warmup, warmup_per_day (0 to 10), active or display_name. The display name is what {{sender_first_name}} reads.
- `argorant_update_inboxes` changes many by domain, tag or status, first with preview=true for the number, then with preview=false. Switching off more than one also needs confirmed=true.
- Keep new mailboxes at about 5 cold emails a day. More on new domains hurts delivery.

## Warm-up

Warm-up is the user's own choice and is not part of a mailbox order, so never offer, sell or price it. When the user asks for it, `argorant_update_inbox` with settings {"warmup": true} turns it on, warmup_per_day sets up to 10 a day, and {"warmup": false} turns it off.

## Clean lists

- Send only to valid addresses. When `argorant_add_campaign_leads` answers needs_choice, call it again with grades=["valid"] and tell the user in one line. Catch-all, unknown and risky addresses bounce more, and bounces hurt the sender's reputation.
- Run the user's own lists through `argorant_quote_verification` and `argorant_start_verification` before they go into a campaign (see the get-contacts skill). Only valid means confirmed.
- Block everyone who asks not to be contacted, and every domain that must never get an email, with `argorant_block`. Matching people stop getting emails at once. `argorant_blocklist` shows the list.

## Copy that helps delivery

- Plain text, short, no images, no attachments, no link in the first email, no link shorteners.
- Heavy spintax so no two emails are the same.
- No spam phrases such as "free", "guarantee", "act now", "100%" or "risk-free", and no ALL CAPS.
- A fallback on every merge field, or the user knowingly lets contacts without the value wait.

## When something goes wrong

| Sign | Likely cause | What to do |
| --- | --- | --- |
| Bounce rate above 2 to 3 percent | Addresses that are not valid, or an old list | Pause the campaign, add only valid addresses, check the user's own rows, then ask to launch again |
| Campaign paused by itself | Bounce rule or mailboxes offline | Read `argorant_get_campaign` and `argorant_list_inboxes`, fix the cause, then ask "Launch it again now?" |
| A mailbox needs attention | Too much volume, many bounces or a lost sign-in | Lower its limit, pause it with `argorant_update_inbox` active=false, or take it off the campaign with `argorant_remove_campaign_sender`. A lost sign-in is fixed on the Mailboxes page in Argorant |
| Sends but almost no replies | Copy, list or delivery | Use the campaign-analytics-and-optimization skill |
| Many unsubscribes or angry replies | Wrong audience or too many steps | Tighten the list, cut to 3 steps, block those who asked |

## Output

- The capacity math in one or two lines with the user's numbers.
- The settings changed, each with a one-line reason.
- "Launch it now?" only when a launch is the next step.
