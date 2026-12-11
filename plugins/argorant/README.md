# Argorant

Run your entire B2B outreach inside Claude. Tell Claude who you sell to, and Argorant finds the companies and people that fit, gets their work emails, writes and launches the campaign from your own mailboxes, and brings the replies back into the chat.

This plugin connects Claude to your Argorant account and adds skills that turn Argorant's tools into finished outcomes. Claude uses your credits to get the job done and tells you what each step cost. Only launching a campaign, sending email and buying something wait for your go.

## What you can do

- **Build a target list.** Count your market for free, preview example people with names hidden, leave roles, industries or countries out, and save the whole search as a private list.
- **Get contact details.** Reveal work emails and, where available, phone numbers for the people you pick, find one person's email from their name and company website, find emails for a whole spreadsheet, export a CSV file, or check the addresses on a list you already have. You only pay for emails that work.
- **Launch a campaign.** Argorant drafts the emails and follow-ups, adds a personal first line for each contact, fills in names with safe fallbacks such as {{company_normalized|your team}}, and launches from your own mailboxes only when you clearly say launch.
- **Work the reply inbox.** See interested replies first with ready answers, and answer or forward in the same email thread on your go.
- **Get sending mailboxes.** Order new mailboxes on new domains after a full price quote, paid through a payment link, and manage the ones you have. Mailboxes you already have are connected in the Argorant app at https://app.argorant.com.
- **Check your account and credits.** See credits left and today's limits, learn how to get more credits by changing plan, and set up webhooks.

## Try it

- "How many heads of procurement work at manufacturers in Germany?"
- "Find software companies that sell to restaurants and show me their founders."
- "Find the work email of Jane Doe at Acme."
- "Write a 3-email campaign for my list and personalize the first line for each person."
- "Show me today's interested replies and help me answer them."
- "Who should I sell to? Here is our website."
- "Write a 3-step sequence for heads of logistics at manufacturers in DACH and review it before launch."

## Skills, agents and commands

Skills load on their own when a request fits.

| Skill | What it does |
| --- | --- |
| define-icp-and-size-market | Turns a website or a one-line offer into segment ideas, counts each for free and picks the best 2 or 3 |
| build-target-list | Counts a market, previews people with names hidden and saves the search as a list |
| advanced-list-building | Include and exclude on every filter, title matching, keyword scope, sells-to searches, saved searches, dedupe, valid-only lists and list size planning |
| get-contacts | Reveals work emails and phones, finds emails for names, exports CSV files and checks your own lists, with the cost reported after each run |
| cold-email-copywriting | Short peer-level emails and 3-step sequences, lowercase subjects, spintax, safe fallbacks, A/B variants and a review checklist |
| personalization-at-scale | A personal line per contact from facts that were looked up, 5 examples first, fallback for the rest |
| sequences-and-subsequences | Follow-up timing, same-thread follow-ups, stop on reply and keyword-triggered branches |
| launch-campaign | Sets up the campaign, adds people and mailboxes, checks it and launches on your yes |
| deliverability-and-sending | Mailbox capacity, daily limits, pacing, warm-up as your choice, bounce protection and clean lists |
| campaign-analytics-and-optimization | Reads results, finds the weak link and tests one change at a time |
| work-reply-inbox | Interested replies first, full threads, answers and forwards after your yes, labels and blocklist |
| reply-handling-playbook | Answers by kind of reply, objection templates, meeting booking and handing over to a colleague |
| get-mailboxes | Orders new mailboxes on new domains after a full quote and manages the ones you have |
| account-and-credits | Credits, daily limits, getting more credits by changing plan, and webhooks |

Two agents help in the background. lead-researcher researches one contact or company from public facts and suggests a personal line with its source. copy-reviewer checks a sequence against the copywriting rules and the merge field and placeholder rules before launch. Both only read and never change anything.

In Claude Code and Cowork, six commands start the main flows directly.

| Command | What it starts |
| --- | --- |
| /argorant:icp | Ranked segments with real counts from a website or an offer |
| /argorant:prospect | A counted, previewed and saved lead list |
| /argorant:write-sequence | A reviewed 3-step sequence |
| /argorant:personalize | A personal line for every contact in a campaign |
| /argorant:campaign | A full campaign, launched only on your yes |
| /argorant:replies | Interested replies with draft answers |

## Setup

1. Add the plugin with `/plugin install argorant --marketplace argorant/argorant-mcp`, or from the directory, then connect Argorant from the plugin's Connectors tab. On Claude Team and Enterprise, an owner adds the connector first.
2. Sign in with your Argorant account and approve the permissions. New accounts start with a free trial on our website.
3. To send campaigns, connect at least one mailbox in the Argorant app at https://app.argorant.com, or order new ones with the get-mailboxes skill.

## Safety

- Campaigns launch, and answers go out, only on your go in the chat. Mailbox orders wait for your go on the full quote.
- Credits are spent to deliver what you ask for, sized to the task, and every run reports what it cost.
- Claude never asks for card details or any other secret. Mailboxes are connected in the Argorant app at https://app.argorant.com, and purchases are paid on Argorant's own payment page.
- Searching, counting, previewing and saving lists are free.

## Where the contact data comes from

Argorant's contact data is publicly available business information plus licensed business data. We use it for business-to-business outreach on the basis of legitimate interest, as set out in our privacy policy at https://argorant.com/privacy. Anyone can ask to be removed at https://argorant.com/privacy/opt-out.

## Opting out of campaigns

A reply asking to stop means no further campaign emails to that address, and the address goes on the suppression list for every campaign in that workspace. Bounced addresses and replies that mark the email as spam are suppressed the same way.

## What the tools do

Most tools only read: counts, previews, lists, campaigns, results, mailboxes, replies and your account. Saving a list or a draft campaign sends nothing. These are the ones that do more, and each waits for your yes or your clear request.

- **Send email or data.** `argorant_launch_campaign` starts, pauses or stops sending a campaign. `argorant_send_test_email` sends one test email to you. `argorant_inbox_reply` and `argorant_inbox_forward` answer or forward a reply in the same thread. `argorant_create_webhook` and `argorant_test_webhook` send events to an address you give. `argorant_push_to_integration` sends people into a campaign in another tool you connected.
- **Delete or remove.** `argorant_delete_campaign`, `argorant_delete_list`, `argorant_delete_webhook` and `argorant_delete_reply_status` delete. `argorant_remove_campaign_lead`, `argorant_remove_campaign_leads`, `argorant_remove_list_items`, `argorant_remove_campaign_sender` and `argorant_unblock` take things out. `argorant_cancel_inbox_bundle` cancels ordered mailboxes and `argorant_set_inbox_domain_renewal` stops a domain renewal.
- **Change access.** `argorant_disconnect_inbox` stops using a mailbox. `argorant_set_campaign_senders` picks which mailboxes a campaign sends from. `argorant_update_inbox` and `argorant_update_inboxes` switch mailboxes on or off and change their limits.
- **Spend credits or money.** Revealing, exporting, finding, enriching and checking emails, and adding people to a campaign, spend credits after the price is shown. `argorant_order_inboxes` returns a payment link for new mailboxes after a full quote.

Mailboxes are connected in the Argorant app at https://app.argorant.com, not in the chat.

## Data

The plugin itself contains only instructions and stores nothing. It talks to one service, the Argorant connector, which you sign in to with OAuth. What you ask for in the chat, such as search filters, campaign text, reply answers and contact rows you provide, is sent to your Argorant account to do the work. Argorant's handling of that data is described in its privacy policy and terms, both linked in this plugin's details.

## More

- Documentation, pricing, privacy policy, terms and support are linked in this plugin's details.
