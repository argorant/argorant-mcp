---
name: define-icp-and-size-market
description: Turns a website or a one-line offer into 4 to 6 buyer segments, counts each one with Argorant for free, scores them and picks the 2 or 3 to go after first, saved as lists. Use when the user asks who to sell to, wants an ICP, asks which market or segment to start with, gives a website and asks who would buy, or wants to size a market before building a list.
---

# Define the ICP and size the market

The result is a ranked shortlist of 2 or 3 segments the user can run campaigns against today. Each one has a real count from Argorant, a clean preview, a reason the buyer needs the offer now, and a saved list. Counting, previewing and saving are free, so test several segments instead of betting on one.

## How to work

- Do the research yourself and come back with a ranking, not a questionnaire.
- Treat each segment as a bet until the count, the preview and later the replies back it up. Say which parts come from the user or their website and which are your read.
- Never ask for a password or any other secret in the chat.
- Do not guess or name where the data comes from. If the user asks, point them to the privacy page on our website.

## Step 1. Understand the offer

- **From a website.** If you can browse, read the home page, pricing, case studies and customer logos. If you cannot, `argorant_enrich` with the company domain alone returns the company profile for free.
- **From a one-line offer.** Ask at most three short questions in one message. Who bought so far, what problem it solves in the buyer's words, and what a typical deal is worth.

Write down in a line each the problem solved, the result a buyer gets, the proof the user has (customers, numbers, a case) and the price level. Use only what the user or the website states.

## Step 2. Write 4 to 6 segments

A segment is one buyer role at one kind of company in one place.

| Part | What to decide | Filters it becomes |
| --- | --- | --- |
| Company type | Industry, niche keywords, or "sells to" a group | industry, keywords with keyword_scope, company_category with sells_to, technologies |
| Size | Company size and revenue | employee_range or employees_min and employees_max, revenue_band |
| Place | Countries or regions | country such as DACH, Nordics, North America, state, city |
| Buyer | The person who feels the problem and can say yes | title with title_match, seniority, departments |
| Trigger | Why now | Goes into the copy, not a filter |
| Out | Who looks similar but never buys | exclude_title, exclude_industry, exclude_keywords, exclude_company_domain |

Make segments differ on one axis at a time, so the comparison teaches something. The same buyer at two company sizes, or two buyer roles at the same companies.

Example for "bookkeeping software for construction firms".

1. Owners and founders at construction companies with 11 to 50 people in the US.
2. Finance managers and controllers at construction companies with 51 to 200 people in the US.
3. Owners of trades businesses (electrical, plumbing, HVAC) with 1 to 10 people in Texas and Florida.
4. Office managers at general contractors in Canada.
5. Accounting firms that sell to construction, as a partner channel.

## Step 3. Count every segment

Call `argorant_count_people` once per segment. Read back the number and the industry_note, which says how a plain word such as "construction" was understood. The number counts people, not companies.

- title_match=words (the default) for normal roles, exact when "Owner" must not match "Product Owner", contains only for word stems.
- keywords for niches that are not an industry, such as "freight forwarding" or "dental lab", with keyword_scope=company (the default).
- company_category with sells_to for companies that sell to a group, for example company_category=software and sells_to=restaurants. It returns the sellers, never their customers.
- `argorant_company_people` with the domain of one of the user's best customers shows which titles the buyer really has there.

## Step 4. Preview to check fit

Call `argorant_preview_people` with limit 10 for each segment with a usable count. Mark misfits such as recruiters, students, consultants, freelancers or the wrong industry. Add excludes and count again until at least 8 of 10 rows are people the user would gladly email.

## Step 5. Score and pick 2 or 3

One table, one line per segment, each part scored 1 to 5.

| Segment | People | Fit (pain and budget) | Reachability (clear title, has email) | Proof the user has | Score |
| --- | --- | --- | --- | --- | --- |

Decision rules.

- Below about 300 people a segment is a test, not a campaign. Above about 50,000, narrow it by size, place or a keyword before building the list.
- Fit beats size. A smaller segment where the user already has a customer and a case replies better than a big vague one.
- Prefer segments where one role clearly owns the problem. Committees are slow.
- Pick 2 or 3 that differ, so the first campaigns show which one works. One line on why each was picked.

## Step 6. Save and hand off

- Save each pick as a list right away with `argorant_create_list`, using the final filters and a clear name. It is free.
- Write the first sequence per segment with the cold-email-copywriting skill, using the trigger as the angle.
- When the user wants to go live, the launch-campaign skill takes the saved lists from here.

## Output

- One sentence on what the offer is and who it helps.
- A ranked table of 4 to 6 segments with real counts and a one-line reason each.
- The 2 or 3 picks, saved as lists, and the next move, such as "Next I write the first sequence for segment 1."
