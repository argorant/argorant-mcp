---
name: campaign-analytics-and-optimization
description: Reads Argorant campaign results, finds the weak link (list, copy, offer or delivery), puts one fix live as an A/B version and scales what works. Use when the user asks how a campaign is doing, why replies are low, what to change, which version wins, whether to scale up, or wants a weekly review of their campaigns.
---

# Campaign analytics and optimization

Numbers matter when they lead to one change. Read the results, name the weak link with evidence, make the change and set up how to measure it.

## How to work

- Reading results costs nothing and changes nothing.
- When the user asked to improve a campaign, make the change. On a running campaign, add new copy as an A/B version next to the current text, so the current text keeps running and the test measures itself. When the user only asked how it is doing, end with the one change you would make and offer to put it in.
- Launching, including a start after a pause, waits for the user's go.
- Below about 200 contacted people the numbers are early. Give a direction, not a verdict.
- Never ask for a password or any other secret in the chat.
- Do not guess or name where the data comes from. If the user asks, point them to the privacy page on our website.

## Step 1. Collect the numbers

1. `argorant_list_campaigns` gives every campaign with status, people, emails sent, replies and reply_rate.
2. `argorant_campaign_analytics` with campaign_id and days (30 by default) gives sends, replies, positive replies, bounces and unsubscribes per day, the totals and rates, and the results of every email version. reply_rate counts every reply, out of office and auto replies included. positive_share_of_replies is positive replies as a share of the people who replied.
3. `argorant_get_campaign` shows the copy, the mailboxes and anything that blocks sending.
4. `argorant_inbox` with campaign_id and folder=interested, replies or not_interested shows what people said. Read 10 to 20 replies, because their words explain the numbers.
5. `argorant_list_campaign_leads` with status=held shows contacts waiting on a merge field without a value.

## Step 2. Read the numbers

Rates are per person contacted. Rules of thumb for cold B2B email.

| Measure | Healthy | Needs work | Act now |
| --- | --- | --- | --- |
| Bounce rate | below 2 percent | 2 to 5 percent | above 5 percent |
| Reply rate | above 3 percent | 1 to 3 percent | below 1 percent after 300 contacted |
| Positive share of replies | above 30 percent | 15 to 30 percent | below 15 percent |
| Unsubscribe rate | below 1 percent | 1 to 2 percent | above 2 percent |

The reply rate includes out of office answers, so read the inbox before you call a campaign good.

## Step 3. Find the weak link

| What you see | Weak link | First change |
| --- | --- | --- |
| High bounces | The list | Valid addresses only, check the user's own rows, see the deliverability-and-sending skill |
| Few replies of any kind, low bounces | Delivery or email 1 | Check mailbox status and limits, then rewrite email 1 with a sharper problem and a new subject |
| Replies, mostly "not interested" | The list or the offer | Tighten the filters toward the buyers who did say yes, or change the angle |
| Many "wrong person" replies | The titles | Change title, title_match or seniority in the list |
| Many "send more info", few meetings | The ask | Make the ask smaller and more concrete |
| Most replies come after email 2 or 3 | Email 1 is weak | Move the best angle into email 1 |
| Many contacts held | Merge fields without fallbacks | Add fallbacks or take the field out |

Look at who replied positively. Their titles, company sizes and industries show where to aim the next list. `argorant_inbox_thread` opens each conversation.

## Step 4. Change one thing and measure

- One change at a time, so the result teaches something.
- For copy, add variants to the email in `argorant_set_campaign_emails` as {label, subject, body}, up to 9 per email. Send the whole sequence in the call, read from `argorant_get_campaign` first. Each contact gets one version at random.
- `argorant_campaign_analytics` shows every version's results. best marks the leader, and early marks versions under 200 sends, which are mostly chance. Call a winner only on a clear gap, such as 4 percent against 2 percent.
- Keep the winner as the main text, drop the loser, and test the next idea against the winner.
- For a list change, grow the list or build a new one with the advanced-list-building skill, and add only the new people.

## Step 5. Scale what works

When reply rate and positive share are healthy over 300 or more contacted people, scale in this order.

1. Add the rest of the same search to the same list and to the campaign.
2. Add mailboxes at 5 emails per mailbox per day with the get-mailboxes skill, and raise daily_limit to match.
3. Copy the winning campaign for the next best segment with `argorant_duplicate_campaign` and a new list from the define-icp-and-size-market skill.

## Output

- One line per campaign with contacted, reply rate, positive replies and bounce rate.
- The weak link in one sentence with the evidence.
- The change made, or the one change to make, and how it will be measured.
