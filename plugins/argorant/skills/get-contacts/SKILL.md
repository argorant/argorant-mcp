---
name: get-contacts
description: Gets verified work emails, and phone numbers when needed, for B2B buyers and hands them over as a table or a CSV file. Use when the user wants contact details for people from a search, the work email of one named person, emails for a spreadsheet of names, a lookup of a person or a company, a CSV export of a search or a saved list, or a check of the addresses on their own email list.
---

# Get contacts

Pick the tool that fits the job, run it, hand over the contacts and report the cost in one line at the end. Credits are there to get the user contacts, so do not stop before a reveal, a lookup, a check or an export to ask about the price.

## How to work

- Size the spend to the task. Reveal or export the number of people the user asked for, or what their campaign needs. Before a job of more than a few hundred credits, call `argorant_account` once. If the credits left do not cover the whole job, run the part that fits and say in one line what is left.
- Report after the run, for example "Revealed 25 people for 25 credits, 1,180 credits left."
- Phone numbers cost 10 credits each and nothing when none is found. Set include_phones=true when the user asks for phones or the task needs them, such as a call list. Leave it off otherwise. When the plan does not include phones, the tool charges nothing and says so, so continue without phones and mention it in one line.
- Never ask for a password or any other secret in the chat.
- Do not guess or name where the data comes from. If the user asks, point them to the privacy page on our website.

## Prices

Each tool states its price in its answer, and that number wins over this table.

| Action | Cost |
| --- | --- |
| Reveal a person from a search | 1 credit when the work email is new to this account and works. Free for people already unlocked and for people without a working email |
| Phone number | 10 credits per number returned, nothing when none is found |
| Find an email from a name and company domain | 1 credit when an email is found, also for the best guess at a company that accepts every address. 0.25 credits when nothing is found. Free for invalid input, a domain that cannot receive email, and retry_later |
| Look up one person | 1 credit when it returns a working email new to this account, otherwise free. A company domain on its own is free |
| Export | 1 credit per person with a working email. People exported before are skipped by default |
| Check the user's own addresses | Half a credit per new address, rounded up per run. Addresses checked recently are free |

## Pick the tool

| The user wants | Tool |
| --- | --- |
| Contacts in the chat, up to 100 at a time | `argorant_reveal_people` |
| A file, or more than 100 people | `argorant_create_export` for a search, `argorant_export_list` for a saved list |
| The profile behind an email, a name at a company, or a company | `argorant_enrich` |
| The work email of one named person | `argorant_find_email` |
| Emails for a list of names with company domains | `argorant_find_emails`, from 6 people up, up to 1,000 per job |
| A check of addresses they already have | `argorant_quote_verification`, then `argorant_start_verification` |
| The people in a campaign | `argorant_add_campaign_leads` with a saved list, see the launch-campaign skill |

## Reveal people from a search

1. Use the filters you counted and previewed with in the build-target-list skill. When the user jumps straight to "give me 20 emails of heads of finance at logistics firms in Texas", count and preview first in the same turn. Both are free and catch a wrong search before any credit goes.
2. Call `argorant_reveal_people` with those filters and limit set to the number asked for (10 by default, at most 100 per call).
3. Show a compact table with name, job, company, email, and phone when phones were asked for. Use the short company name.
4. Pass on the cost from the result's summary in one line.
5. When the daily reveal limit is reached, keep going with `argorant_create_export`, or save the search with `argorant_create_list` for a campaign. The limit itself costs nothing.

## Find a named person's email

- One person at one company goes to `argorant_find_email` with first_name, last_name and the company's domain, never a free mail domain. Never repeat a not_found lookup and never loop this tool over a list.
- Status catch_all means the company's mail server accepts every address. The email is the most likely address and unconfirmed, so mark it unconfirmed in the table.
- For 6 or more people use `argorant_find_emails` with people as [{first_name, last_name, domain, ref}]. Set max_credits yourself to the number of people, because 1 credit is the most one person can cost, so the whole list is covered and the limit is never passed. Follow it with `argorant_find_emails_status` about every 30 seconds, then fetch the rows with include_results=true, up to 200 per call, paging with offset.
- If the job pauses at its spending limit, resume it with `argorant_manage_find_emails`, action=resume and a max_credits that covers the people still open. If it pauses because the credits ran out, tell the user in one line how many people are still open.
- `argorant_enrich` looks up one person by email, or by full name plus company domain, or a company by its domain alone. A name returns the closest match at that company, so check the job and company in the result before you use it.

## Export a CSV file

1. For a search, call `argorant_create_export` with the same filters and limit set to the size the user wants (1,000 by default). For a saved list, call `argorant_export_list` (50,000 by default). A search with exclusions or the finer filters exports up to 50,000 people per run, so save a bigger search as a list and export the list.
2. Call it once. A second call can start a second export.
3. Set email_when_done=true for large files so the user gets an email when the file is ready.
4. Follow it with `argorant_export_status`, or with `argorant_export_batch_status` when the answer has a batch_id. Once the file is ready, `argorant_download_export_preview` shows the first rows in the chat, and the whole file downloads in Argorant.
5. Leave exclude_previously_exported on unless the user wants the same people in a file again.

## Check the user's own email list

1. Call `argorant_quote_verification` with the addresses, up to 1,000 different addresses (5,000 rows) per quote. It checks and charges nothing.
2. Start at once with `argorant_start_verification`, passing the quote_id and approved_maximum_charge set to the most the quote can cost, as a whole number of at most 1,000. Argorant never charges more than the quote. Do not wait, because the quote expires.
3. Follow it with `argorant_verification_status`. Only valid means the address was confirmed to work. Unknown, risky and catch-all do not, so send only to valid. The full results and a CSV file are in Argorant at the link in the answer.
4. For more than 1,000 addresses, run one quote and check after the other until the list is done.

## Output

- Contacts in a compact table, with unconfirmed emails marked.
- One line with what it cost and the credits left.
- No raw JSON and no internal field names.
- The next move, for example "Want them in a campaign? I can set it up now."
