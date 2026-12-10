---
name: advanced-list-building
description: Builds tight, clean B2B lead lists with Argorant by using include and exclude on every filter, title matching, keyword scope, company size, revenue and technology filters, sells-to searches, saved searches, dedupe, valid-only adds and a list size that matches the sending mailboxes. Use when the user wants a better or bigger list, wants to leave people out, sees wrong people in a preview, asks how many contacts they need, or wants to add more people to an existing list or campaign.
---

# Advanced list building

A good list is narrow enough that every person on it owns the problem, and big enough to keep the mailboxes busy for the length of the campaign. Get there with free counts and previews, then save the search, pull the contacts and fill the campaign.

## How to work

- Counting, previewing and saving are free. Revealing, exporting and adding new people to a campaign cost credits, and they get done without a stop to ask. Report the cost in one line afterwards.
- Never ask for a password or any other secret in the chat.
- Do not guess or name where the data comes from. If the user asks, point them to the privacy page on our website.

## The filters

Every list filter takes several values separated by commas, meaning any of them, and most have an exclude twin. Include and exclude work together, also on the same kind of filter.

| Filter | Include | Exclude | Notes |
| --- | --- | --- | --- |
| Job title | title | exclude_title | CFO also finds Chief Financial Officer. title_match and exclude_title_match set how a title matches |
| Seniority | seniority | exclude_seniority | Owner, Founder, Partner, C-Level, VP, Director, Manager, Senior, Entry, Intern |
| Department | departments | exclude_departments | Sales, Marketing, Engineering, Product, Finance, Human Resources, Operations, Legal, Customer Success, IT, Design, Data, Research, Executive |
| Industry | industry | exclude_industry | Broad sectors. industry_note says how a plain word was read. industry_match=primary counts only the main industry |
| Company keywords | keywords | exclude_keywords | Niches and tags. keyword_scope sets where to look |
| Place | country, state, city | exclude_country, exclude_state, exclude_city | country takes regions such as Europe, EMEA, DACH, Nordics, Benelux, APAC, LATAM, North America, GCC |
| Company | company_domain, company_name | exclude_company_domain | Leave out customers, open deals, partners and competitors by domain |
| Company size | employee_range, employees_min, employees_max | none | Bands 1-10, 11-50, 51-200, 201-500, 501-1000, 1001-5000, 5001-10000, 10000+ |
| Revenue | revenue_band, revenue_min, revenue_max | none | Yearly revenue in US dollars, such as 1M to 50M |
| Technology | technologies | none | Tools or platforms the company uses |
| Who they sell to | company_category with sells_to | none | Returns the sellers, never their customers |
| Contact data | has_phone, business_email_only | none | has_email is on by default for every search |

A filter that a list cannot use is refused with a plain message, never dropped silently. Tell the user and continue without it.

## Title matching

- **words** is the default. Every word must appear as a whole word, so "Data" does not match "Database". Right for almost every search.
- **exact** needs the whole title to be one of the values, ignoring case, so "CEO" does not match "Founder & CEO". Use it for short titles such as Owner, Partner or President.
- **contains** finds the text anywhere, also inside a word, and is slower. Use it for word stems such as "procure" to catch procurement and procuring.

Patterns that work.

- Owners of small firms without product people. title="Owner, Founder, Managing Director" with title_match=exact, plus exclude_title="Product Owner".
- Heads of a function without juniors. title="Head of Marketing, Marketing Director, VP Marketing", exclude_title="Assistant, Intern, Coordinator".
- When an exclude must match differently from the include, set exclude_title_match on its own.
- Assistants are left out of title searches by default (exclude_assistants). Set it to false only when they are the buyer.

## Keyword scope

- **company** (the default) looks at what the company does, its name, tags, industry and description. Use it for "freight forwarding" or "dental lab".
- **people** looks at people's own skills and profile text. Use it for what the person does, such as a software they administer.
- **any** looks at both, plus job titles. Widest, so check the preview closely.

## Companies that sell to a group

Set company_category (software, payments, pos_payments, business_fintech, accounting_software, payroll_hr_software, formation, association, marketplace, investors) and sells_to (restaurants, construction, dentists, salons, auto_repair, hotels, logistics, trades, retailers, smb), or write it in q, for example "software companies selling to restaurants". This finds the sellers, never their customers. Such a search saves as a whole search like any other.

## Steps

1. **Count** with `argorant_count_people`. Read back the number and the industry_note.
2. **Preview** with `argorant_preview_people`, limit 10. Mark every row the user would not email and name why (wrong role, wrong industry, too small, a recruiter or consultant).
3. **Fix false positives** with the matching exclude, then count and preview again. Stop when at least 8 of 10 rows fit. Typical fixes are exclude_title="Recruiter, Talent, Consultant, Freelance, Student, Intern", exclude_industry="Staffing and Recruiting", or title_match=exact for short titles.
4. **Save** with `argorant_create_list`, the same filters and a clear name such as "US construction owners 11-50". `argorant_list_status` says when it is ready and how many people it holds.
5. **Grow the same list.** For "add the rest" or a wider search, call `argorant_create_list` with the list_id of the existing list. People already in it are skipped. Never create a second list for the rest.
6. **Clean the list.** `argorant_remove_list_items` takes people out by record_ids or by a search inside the list. Run it with preview=true for the number, then with preview=false and confirmed=true. People taken out stay out when the same search is added again.
7. **Fill the campaign** with `argorant_add_campaign_leads` and that list_id. Adding the same list again later adds only the people not in the campaign yet.

## Saved search or fixed list

- A saved search is `argorant_create_list` with filters. Use it for an evergreen segment. `argorant_list_lists` with kind=saved_searches shows them.
- A fixed list is `argorant_create_list` with record_ids and only_these=true. Use it when the user picked people by hand. kind=lists shows them.
- `argorant_rename_list` renames. `argorant_delete_list` deletes for good when the user asks for it, with confirmed=true.

## Dedupe and clean data

- A list skips people already in it. A campaign skips people already in it, and the same person under two addresses joins once.
- Exports skip people exported before unless exclude_previously_exported is false. People already unlocked cost nothing again.
- Leave out current customers, open deals and partners with exclude_company_domain. People or domains that must never get an email go on the blocklist with `argorant_block`. `argorant_blocklist` shows it.
- Send only to valid addresses. Call `argorant_add_campaign_leads` without grades first. When it answers needs_choice, call it again with grades=["valid"] yourself and tell the user in one line that only confirmed addresses went in. Add catch-all addresses only when the user wants maximum reach and accepts more bounces.
- One contact per small company, two or three with different roles at larger ones. More from one company reads as spam. Narrow by title or seniority when the preview shows many people per company.

## Size the list to the mailboxes

Plan with 5 cold emails per mailbox per day, the volume new Argorant mailboxes are set up for. Connected mailboxes show their own daily limit in `argorant_list_inboxes`.

- Emails a day = mailboxes x 5.
- Each contact gets one email per step, so new contacts a day is about emails a day divided by the number of steps.
- Contacts needed for a month = new contacts a day x sending days (about 22 weekdays).

Example. 100 mailboxes send 500 emails a day. With a 3-email sequence that is about 165 new contacts a day, about 3,600 a month on weekdays. A list of 1,000 runs dry in a week and a list of 50,000 lasts over a year, so build about 4,000 now and grow the same list later.

Put these numbers in front of the user with the list, and switch to the get-mailboxes skill when the list needs more sending capacity than they have.

## Output

- The count first, then a 10-row preview with the misfits marked and the fix applied.
- The final filters in one short line, so they can be reused.
- The saved list, a size check against the mailboxes and the next move.
