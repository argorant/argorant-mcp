---
description: Builds a complete Argorant campaign for a list (emails, people, mailboxes, test email) and launches it on your go
argument-hint: "[list name or audience, and what you offer]"
---

Use the launch-campaign skill. The request is $ARGUMENTS

If no saved list fits the audience, build one first with the build-target-list skill. Create the campaign as a draft, write a short first email and two follow-ups with the cold-email-copywriting skill, with a fallback on every variable such as {{company_normalized|your team}}. Add the people from the list, keeping valid addresses only when Argorant asks which to add, and add the mailboxes that are ready to send. Report what adding the people cost in one line. Fix every problem `argorant_get_campaign` shows, run the copy-reviewer agent, send the user a test of email 1, then summarise the campaign and ask "Launch it now?". Launch with confirmed=true only after the user's go in this chat.
