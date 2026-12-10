---
name: sequences-and-subsequences
description: Sets the follow-up structure of an Argorant campaign, with the number of steps, the days between them, same-thread follow-ups and stop on reply, plus keyword-triggered subsequences that send the right next email when a reply says something like later, pricing or wrong person. Use when the user asks how many follow-ups to send and when, wants a branch for replies with a keyword, wants follow-ups to stop or continue after a reply, or wants to change the steps of a running campaign.
---

# Sequences and subsequences

The main sequence works on people who have not answered. Subsequences catch people who answered with a clear signal and send them the right next email automatically. Real conversations still go to the reply inbox, where a person answers.

## How to work

- Save steps and subsequences directly. Saving sends nothing.
- A launch waits for the user's go.
- A running campaign refuses copy with placeholders unless the user wants the text sent exactly as written.
- Never ask for a password or any other secret in the chat.
- Do not guess or name where the data comes from. If the user asks, point them to the privacy page on our website.

## The main sequence

- **Steps.** 3 emails by default, 4 at most for cold outreach. More steps rarely add replies and add complaints.
- **Timing.** delay_days counts from the email before. The default is delay_days 3, then 4 or 5, which lands on day 0, day 3 and day 7 or 8. For senior buyers or long sales cycles use 4, then 6, which lands on day 0, 4 and 10.
- **Same thread.** Follow-ups stay in the same thread by default, with "Re:" plus the first subject. Leave their subject empty. Start a new thread (same_thread=false with its own subject) only for a deliberate fresh start, such as a fourth email two weeks later.
- **Angles.** Each step brings a new reason to talk. See the cold-email-copywriting skill.
- **Stop on reply** is on by default, so any reply ends that person's emails. Keep it on. With stop_on_reply=false, emails keep going unless the reply starts a subsequence or asks to stop.

Save with `argorant_set_campaign_emails` as [{subject, body}, {body, delay_days 3}, {body, delay_days 4}]. Every call replaces the whole sequence, so always send all steps.

## Subsequences

A subsequence is 1 to 8 emails that start when a reply contains one of its keywords. A campaign holds up to 5. When a reply matches, that person leaves the main emails and gets the first matching subsequence, in the same thread.

How matching works.

- A keyword also counts in capitals, as a plural, with a small typo or inside a short sentence. "interested" matches "Interested!", "intrested" and "very interested", but never "interesting".
- A keyword after "not" or "no" never counts. "not interested" does not start the "interested" branch, and "no meeting" does not start a "meeting" branch.
- Replies asking to stop never start one. Quoted text from earlier emails is ignored.
- The order of the list decides which subsequence wins when several match. Put the most specific first.
- The first email goes out delay_days after the reply, where 0 means the next sending window. Its subject is "Re:" plus the thread's subject unless you set one.

Save with `argorant_set_campaign_subsequences` as [{name, keywords, emails}], keywords 1 to 10 words or short phrases, emails in the same shape as the main sequence. Every call replaces the whole list, and an empty list removes them all. `argorant_get_campaign` shows the current ones with their ids. `argorant_set_subsequence_enabled` switches one off or on. When switching off, existing_leads=finish (the default) lets people already in it get the rest, and existing_leads=stop ends them now with confirmed=true, used only when the user says to stop them now.

## Subsequences that work

| Name | Keywords | What it sends |
| --- | --- | --- |
| Later | later, next quarter, next month, after the summer, busy right now | One short email 30 to 45 days later that picks the thread back up with a new reason |
| Pricing | pricing, price, cost, how much | Only when the user has a public price or a clear range. A short answer and a call to fit it. Otherwise leave these to a person |
| Wrong person | not the right person, wrong person, colleague, someone else | A thank you and a question about who owns the topic. A person still checks these in the inbox |
| Info | more info, send details, deck, brochure | A short summary in plain text and one question. No attachment, no link unless the user gives one |

Keep "yes", "interested" and "let's talk" with a person in the reply inbox. A meeting gets booked by a human answer, not an automatic one.

Example.

```
[
  {"name": "Later",
   "keywords": ["later", "next quarter", "next month", "busy right now"],
   "emails": [{"body": "{Hi|Hey} {{first_name|there}},\n\n{You mentioned|You said} the timing would be better {around now|about now}, so {picking this back up|coming back to this}.\n\n{Still worth a short call?|Worth 15 minutes next week?}\n\n{{sender_first_name}}", "delay_days": 40}]}
]
```

## Changing a running campaign

- New copy applies to emails not sent yet. Nobody gets a step twice.
- Removing a step drops it for everyone who has not reached it.
- For a bigger rework, pause with `argorant_launch_campaign` action=pause, make the changes, and ask "Launch it again now?"

## Output

- The sequence as a short table (step, day, angle) before the full text.
- Each subsequence with its keywords, what it sends, one reply that would trigger it and one that would not.
