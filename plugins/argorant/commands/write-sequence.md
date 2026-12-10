---
description: Writes a reviewed 3-step cold email sequence with spintax and safe fallbacks and saves it to a campaign
argument-hint: "[campaign name or audience, and what you offer]"
---

Use the cold-email-copywriting skill, and the sequences-and-subsequences skill for timing. The request is $ARGUMENTS

Read the user's website first if they gave one. If the audience, the offer, a piece of proof or the ask is still missing, ask for all of it in one short message.

Write a 3-step sequence with a new angle per step, lowercase subject lines, heavy spintax in every sentence and a fallback on every merge field such as {{first_name|there}}. Never write placeholders or invent facts. Run the copy-reviewer agent and apply its fixes, save the emails to the campaign with argorant_set_campaign_emails, and show each email rendered for one example contact and once with every fallback. Do not launch in this command. A launch needs the user's go to "Launch it now?".
