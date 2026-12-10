---
name: build-target-list
description: Sizes a B2B market and turns it into a saved lead list, all for free. Use when the user describes who they sell to, asks how many people or companies fit (such as heads of procurement at manufacturers in Germany), wants example prospects, wants companies that sell to a group such as restaurants or dentists, asks who works at a company, or wants to save, grow, clean, rename or delete a lead list.
---

# Build a target list

Turn "who we sell to" into filters, count the market, check a preview and save the whole search as a list the campaign can use. Counting, previewing and saving cost nothing and show no contact details, so run as many counts as it takes to get the search right.

## How to work

- Do the work, then report. Count, preview and save without asking first. Saving is free and is the step every campaign and export builds on.
- When the user's goal is contacts or a campaign, move straight on to the get-contacts or launch-campaign skill. Those spend credits to deliver the result and report the cost afterwards.
- Never ask for a password or any other secret in the chat.
- Do not guess or name where the data comes from. If the user asks, point them to the privacy page on our website.

## Steps

1. **Turn the request into filters.** title for job titles (commas mean any of them, and short forms such as CFO work both ways), seniority, departments, industry for broad sectors, keywords for niches, country for countries or regions such as DACH, Nordics, EMEA or North America, state and city, employee_range or employees_min and employees_max for company size, revenue_band or revenue_min and revenue_max, technologies for what the company uses, and company_domain for named accounts. Every filter has an exclude twin, such as exclude_title, exclude_industry or exclude_company_domain. Use them whenever the user says "but not" or "without".
2. **Companies that sell to a group.** For companies that serve restaurants, construction, dentists, salons, auto repair, hotels, logistics, trades, retailers or small businesses, set company_category and sells_to, or write it in q, for example "software companies selling to restaurants". This returns the sellers, never their customers. Say so if the user seems to expect the customers.
3. **Count** with `argorant_count_people`. Read back the number and the industry_note, which says how a plain word such as "logistics" was understood. The number counts people, not companies. When the answer is an estimate with a count_id, call again with only that count_id about a minute later for the exact number.
4. **Preview** with `argorant_preview_people`, limit 10. Show a short table (initials, job, company, place). Mark rows that do not fit and fix them with excludes, then count again. Stop when at least 8 of 10 rows are people the user would email.
5. **One company.** For "who do you have at this company", use `argorant_company_people` with the domain. It shows how many people Argorant has there and example roles, names hidden, and takes the same people filters.
6. **Quick lookups.** `search` answers a one-line question about a domain or two plain words, and `fetch` opens one of its results. Anything with jobs, places or exclusions goes to the count and preview tools.
7. **Save** with `argorant_create_list` and the same filters you counted with, so the whole search is saved, not just the rows on screen. Pass record_ids with only_these=true only when the user picked those people by hand. Give it a clear name such as "US construction owners 11-50".
8. **Wait for it to fill.** `argorant_list_status` says when the list is ready and how many people it holds. A size that is still being counted shows as unknown, never as 0.
9. **Grow, never duplicate.** "Add more" or "add the rest" means the same or a wider search into the SAME list_id. Never create a second list for it.
10. **Manage lists.** `argorant_list_lists` shows every saved list and saved search. `argorant_rename_list` renames one. `argorant_remove_list_items` takes people out, first with preview=true for the number, then with preview=false and confirmed=true. `argorant_delete_list` deletes a list for good. When the user asks for a removal or a deletion, that request is the go, so pass confirmed=true and say what was removed.

## Useful defaults

- has_email is on by default, so every count, preview, list and export looks only at people with a work email.
- exclude_assistants is on by default, so a title search leaves out executive and personal assistants. Set it to false only when the user wants them.
- business_email_only=true keeps only addresses at the company's own domain. Use it when the user wants no private addresses.
- industry_match=primary counts only a company's main industry, so a bank with a software tag stays out of a software search.
- has_phone=true keeps only people with a phone number on file, for call lists.

## Daily limits

Counts, previews and company lookups count toward free daily safety limits that reset every day. If one is reached, say so in one line, save what you have as a list and continue with the list.

## Deeper playbooks

To decide who to target first, use the define-icp-and-size-market skill. For title matching, keyword scope, dedupe and sizing a list to the mailboxes, use the advanced-list-building skill.

## Output

- The count first, in one line, such as "About 4,200 marketing directors at US software companies."
- A small preview table, never a wall of raw fields.
- The saved list with its name and size, and the next move, such as "Next I pull their emails and set up the campaign."
