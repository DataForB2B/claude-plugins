---
name: sales-prospecting
description: Prospecting hub for DataForB2B. Opens by asking the GOAL, then routes to 7 playbooks - find new accounts and buyers, lookalikes of best customers, rank my accounts, intent and event leads, expansion radar, TAM builder, champion tracker (with a live job-change monitor). Iterative search, FIT x TIMING x WARMTH scoring, opt-in enrichment. Use for "find prospects", "build a lead list", "find companies that...", "decision makers at...", "companies like <customer>", "rank my accounts", "who's hot in my book", "who is talking about <topic>", "upsell targets", "how big is this market", "track champions who leave customers", or a product described with "who should I target".
---

# Sales Prospecting

The prospecting hub. **Always open with: "What's your goal?"** and show the 7 playbooks, unless the request already names one (then confirm it in one line). Run that playbook's recipe exactly, gotchas included.

## Step 0: context (never blocks)

- If `config/gtm-config.md` or `config/persona-profile.md` exist (or a config is pasted in the conversation), read them: what the user sells, ICP, buyer titles, customers, stack.
- If not, ask 1 or 2 quick questions ("What do you sell, and to whom? Which titles buy?") or point to the **icp-builder** skill. A missing config never blocks a run.
- Confirm the ask in one line before spending records.

## THE GOAL MENU (show this first)

1. **Find new accounts and buyers**: "I have an ICP, build me a fresh list"
2. **Lookalikes**: "find companies like my best customers"
3. **Rank my accounts**: "here are my accounts (book, territory, CSV): who do I work first?"
4. **Intent and event leads**: "who is talking about <pain, competitor, conference> right now?"
5. **Expansion radar**: "where can I grow inside my existing customers?"
6. **TAM builder**: "how big is my market, with real numbers?"
7. **Champion tracker**: "tell me when champions leave my customers" (list now, live monitor after)

## HOW EVERY SEARCH RUNS (ground rules)

- **Result size.** A full profile row is about 9,000 characters. Read samples with `count: 10`, and pull a longer list page by page (`count` 10 to 25, then `offset`), keeping from each page only the fields the answer needs.
- **Filter shape.** A condition is `{"column": ..., "type": <operator>, "value": ..., "value2": <only for between>}`. A group is `{"op": "and"|"or", "conditions": [...]}` and groups nest. Only the columns in `filters-reference.md` exist.
- **Same-column alternatives go in ONE `or` group**, AND-ed with the rest: AND-ing two titles returns nothing.
- **`=` on text is an EXACT PHRASE** (words adjacent, in order). Use it for multi-word terms on long text (`keyword`, `description`, `current_company_keyword`), OR-ing many variants.
- **`like` matches ALL the words ANYWHERE** in the field. Right for titles (`like` "revenue operations" also matches "Director, Revenue Operations"). Noisy on long text: keyword `like` "AI sales agent" returns about 14x more rows, mostly off-target.
- **`regex` adds word boundaries**, required for title acronyms of 3 letters or fewer (CEO, CTO, VP, SDR): `like` "COO" matches "Coordinator". The value stays RAW TEXT (`{"type":"regex","value":"CEO"}`): `\bCEO\b`, `^CEO$` or `.*` break the query and return 0.
- **`in` / `not_in` take a JSON array** (`["FR","DE"]`), never a comma-separated string. Elements match like `like`: a list of multi-word phrases is an `or` group of `=` conditions.
- **Categorical values are stored values.** A wrong value returns zero rows without an error. Resolve uncertain ones with `typeahead` first:

  Types: `company` (returns the `org_xxx` id in `metadata.org_id`), `category`, `company_industry`, `city` / `region` (company), `location` (people), `investor`, `title` (common wordings with their popularity).
  On 0 matches, switch type, shorten the term, or use it directly in a `=`/`like` filter. Never loop on the same value.
- **Filter names differ from response paths** (`employee_count` reads as `size.employees`, `last_funding_date` as `funding.last_round_date`; full map in `filters-reference.md`). The company id is `id` (`org_xxx`) on company rows and `experience[].company.id` on profile rows.
- **One precise company = its id.** `current_company_id` / `past_company_id` with the `org_xxx` id. `current_company` with `=` matches the exact name written on the profile ("McKinsey & Company", not "McKinsey"). Employers without a company page have no id: reach them by name with `like`.
- **A user-given company list resolves in one call**: `search_company` with `{"column":"domain","type":"in","value":["stripe.com","adyen.com"]}` (bare domains, up to 100 per page). Names go through `typeahead` type=company.
- **Company traits never go in the people `keyword`.** It is the person's own headline: "marketing automation" there returns marketers. Company traits go on the `current_company_*` columns, including `current_company_keyword` (full-text on the employer's name/tagline/description, capped at the 10,000 best-matching companies).
- **One-step beats company-first for people.** When `current_company_*` columns express the ICP, search people directly. Go company-first (`search_company`, then `search_people` with `current_company_id in [ids]`) only for a user-given account list, or for company-only columns: live job postings (`job_title`, `job_location`), growth, `last_funding_date`, `founded_year`.
- **`rank_query` orders, filters define.** On `search_people`, `rank_query` returns rows by relevance (`relevance_score`) on role, domain and vocabulary. Seniority, years, employment type and exclusions stay in filters. Keep it short (key terms or one to three sentences) and leave out what the filters enforce: off-topic text lowers the ranking. Terms match profiles in the same language: for a mixed market, use both. Company searches sort with `order_by` on a numeric or date column (`employee_growth_6m`, `last_funding_date`, `employee_count`), descending by default, rows with no value last.
- **Read `total` on every search.** People totals cap at 10,000 (`total_is_capped: true`): too broad, tighten. A count query is a search with `count: 1` (1 record).
- **Zero results is not "no matches".** Test each condition alone with `count: 1`, find the one that empties the set, fix it.
- **Tenure takes decimals for months.** On `years_in_current_position` and `years_at_current_company`, `< 0.25` = started in the last 3 months, `< 0.5` = last 6. `experience[0].start_date` (YYYY-MM) confirms it.
- **Past-job filters apply to the SAME past position.** In an `and` group, the `past_*` columns describe one position: `past_company_id` = X + `past_title like "revenue operations"` + `past_job_end_year >= 2026` = held a RevOps role at X until 2026 or later.
- **Cities go through the radius columns.** `{"column":"profile_location_radius","type":"=","value":"Lyon","value2":30}` returns people living in the city and its metro area (`value2` = km, 1 to 300; "Paris, TX" for homonyms). `current_job_location_radius` does the same on the current job. A region or country as center returns 400: use `profile_location` or `profile_country`.
- **`max_per_company` spreads a people list across accounts.** `"max_per_company": 3` puts at most 3 profiles per employer at the front of the results; nothing is filtered out. Use it on every account-spread list.
- **Text the person wrote is searchable**: `summary` (About), `current_job_description`, `past_job_description`. Not every role has a description: OR the same terms on `summary`.
- **Keep `enrich_live` false**: live refresh is slow and opt-in, for a shortlist before outreach.
- **Errors.** A failed call returns `{"error": <status>, "detail": ...}` instead of rows. `402` = no records left: relay the amounts, offer the cheaper path (lower `count`, enrich only the shortlist) or a plan upgrade (dataforb2b.ai/pricing), and stop paid calls until the user decides. `search_posts` and `search_jobs` are Signals features, included from the Growth plan: without it they return `402` saying so. Relay it, continue without them (the company-side `job_title` filter still gives the hiring signal), offer the upgrade once. `400` on a listed value = not in the closed list: fix it, do not retry as-is.

## PLAYBOOKS

### 1. Find new accounts and buyers (net-new)

Intake: ICP + signals (palette below) + target titles + rows wanted (~100 when the user gives none).

**Step 1: pin the ICP. Ask, do not guess.** Up to 4 short questions, each with 2 to 4 concrete suggestions, skipping those the brief or the config answers:

1. **What does the user SELL, concretely?** Capability, channel, who feels the pain: it decides the persona titles and the signals.
2. **What do the target companies DO?** Push past the label: "fintech" can mean payment processors, neobanks, lending, accounting SaaS or crypto, each with different categories and phrases.
3. **Value-chain position** (the number one source of off-target lists): companies that BUILD/SELL the product, agencies that DEPLOY it, or companies that USE it? Builders get product categories plus agency exclusions; deployers get agency/consulting categories; users get buyer-side industries.
4. **Firmographics and persona**: size, geography, stage, which titles sign and which champion.

Explicit answers are **hard constraints**. A skipped question is "no preference".

**Step 2: translate the answers into filters.** The domain answer goes through `typeahead` type=category (keep every niche category that matches), OR-ed with `current_company_keyword` `=` phrase variants. For a niche, variants cover the target's VOCABULARY, not rewordings of one label ("AI sales startups" call themselves "digital workers", "revenue agents", "AI SDRs"): draw from the product, the market category, the persona served, the outcome and the jargon, at least 15 on the first try. A broad target (saas, fintech) needs only its category. When the target sells TO a sector, exclude that sector as employer (`current_company_category not_in`): the buyers match the same words.

**Categories are self-tagged**: a broad one catches companies that merely touch the theme. For a specific product subtype, AND the generic category with BROAD description evidence (single domain words in `like`), and OR that branch with the phrase variants. Exact phrases on both sides of an AND empty the list.

**Step 3: test 2 or 3 filter sets with `count: 10`, read the rows, scale the winner.** For example (A) category, (B) phrase variants, (C) both OR-ed plus a stricter size. Compare `total` and the samples.

```json
{"filters": {"op":"and","conditions":[
  {"op":"or","conditions":[
    {"column":"current_title","type":"regex","value":"CRO"},
    {"column":"current_title","type":"like","value":"chief revenue officer"},
    {"column":"current_title","type":"like","value":"vp sales"},
    {"column":"current_title","type":"like","value":"head of sales"}
  ]},
  {"op":"or","conditions":[
    {"column":"current_company_category","type":"=","value":"fintech"},
    {"column":"current_company_keyword","type":"=","value":"payment orchestration"},
    {"column":"current_company_keyword","type":"=","value":"payment routing"}
  ]},
  {"column":"current_company_funding_stage","type":"in","value":["series_a","series_b"]},
  {"column":"current_company_size","type":"in","value":["51-200","201-500"]},
  {"column":"profile_country","type":"in","value":["FR","DE","GB","NL","ES"]}
]},
 "rank_query": "sales leader, payments, payment orchestration, B2B fintech",
 "max_per_company": 2,
 "count": 10}
```

**Step 4: volume check against the number asked.** Below it, the filter is too narrow far more often than the market is small. Widen how the target is EXPRESSED, one step at a time, and report what each round added:

1. **Titles** (the biggest lever). Role words in `like`, never a full title in `=` (`like` "revenue operations" returns 113 where `=` "head of revenue operations" returns 9). AND a separate `or` group of LEVEL words ("head", "director", "vp", "lead") when a level is asked. OR an acronym with its spelled-out form, and add feminine or unaccented forms: for `like` they are other words.
2. **Location.** The radius columns (20 to 50 km covers a metro area), profile and job OR-ed. About 8% of job locations cannot be placed on a map: `current_job_location like "<city>"` still reaches them.
3. **Company side.** OR every branch (vocabulary variants OR category) instead of keeping the best one.

Never swap a constraint for a proxy ("senior" into `years_of_experience`, "startup" into a size range, a city into its country). Some off-target rows are fine, `rank_query` sinks them. Stop when `total` covers the ask or all three steps are tried, then name the limiting constraint.

**Step 5: layer signals** (palette below). Filters when the user asked for them, ranking keys otherwise. A hiring or funding-date signal lives on the company side, so that variant runs company-first:

```json
{"filters": {"op":"and","conditions":[
  {"column":"category","type":"=","value":"fintech"},
  {"column":"job_title","type":"like","value":"sales development"},
  {"column":"last_funding_date","type":">=","value":"2026-05-01"},
  {"column":"employee_count","type":"between","value":50,"value2":500},
  {"column":"country_iso_code","type":"in","value":["FR","DE","GB","NL","ES"]}
]}, "count": 25}
```

Then `search_people` with `{"column":"current_company_id","type":"in","value":[<org_xxx ids>]}` AND the persona title `or` group. Put EVERY company-level criterion in the company call.

**Step 6: score FIT x TIMING x WARMTH** (section below) and deliver.

### 2. Lookalikes

1. Resolve the seed customers in one call: `search_company` with `domain in [<seed domains>]`, `count` = number of seeds. A seed that does not come back is flagged, never dropped.
2. Read the traits the seeds SHARE: `categories`, `industry`, `size.employees` band, `headquarters.country`, `funding.stage`, `growth.percent_12m`, `founded_year`, and the vocabulary of their `description`. State them back in two lines and let the user correct it.
3. Those shared traits become the filters: run playbook 1 from step 3 on `search_company`. Remove the seeds and existing customers from the returned rows yourself, by website (`links.website`) (company `not_in` works on country, industry, category and company type only), and say how many were dropped.

Gotcha: three seeds that share nothing but a country are not a pattern. Say so and ask which one is the model.

### 3. Rank my accounts (book, territory, or pasted CSV)

1. Resolve ALL rows: `search_company` with `domain in [...]`, `count: 100`, paginate with `offset` above 100 accounts. **Flag unresolved rows**: an input domain missing from the results is listed as "not found", never dropped. If one domain returns several companies, keep the largest by `size.employees` and say so.
2. The ranking data is already on those rows: `funding.last_round_date` and `funding.stage`, `growth.percent_6m` / `percent_12m`, `size.employees`, `signals.actively_hiring`.
3. Optional depth on the hot accounts only: `search_jobs` with `company_ids: "<org_xxx>,<org_xxx>"` and `date_posted: "past_month"` to read WHAT they hire for (`count` 10 to 25).
4. Score, TIMING-weighted. Funding under 3 months = HOT; 3 to 9 months = WARM; over 12 months or none = COLD. Growth over 20% in 12 months, or live postings for the role whose pain the user solves, bumps one tier. Null growth is unknown, not zero: mark it "n/a".

Output: the ranked table with a one-line "why" per row, the "top 5 this week" shortlist, the unresolved list. On request, the right people at each hot account (playbook 1 step 5, people call).

### 4. Intent and event leads

**Never invent attendees or engagers: every lead comes from a returned post.**

1. Pick 2 or 3 keywords (the pain in the buyer's words, a competitor, the event name) and run `search_posts` once per keyword:

```json
{"platform":"linkedin","keyword":"cold email deliverability","date_posted":"past_month",
 "match":"strict","sort_by":"relevance","count":10}
```

   Sort by `relevance`: within the `date_posted` window it returns posts about the topic, where `date_posted` order returns mostly job ads and unrelated news.

   `author_job_title`, `author_company` and `author_industry` narrow to the persona. `platform` also takes "twitter" and "reddit" (`subreddit` for one community; Reddit has comments only).
2. Read the posts. Keep the 3 to 5 genuinely on topic (a vendor's own promotional post is a competitor signal, not a buyer).
3. Pull engagers on those posts only, by URL, with the ceiling stated first:

```json
{"platform":"linkedin","post_url":"<post url>","include":["comments","reactions"],"engagement_count":50}
```

   Commenters carry more intent than reactors: comments first on a tight budget.
4. Qualify authors and engagers against the ICP from the profile data attached (title, company). Drop the vendor's own employees and recruiters. Account data for the survivors comes from one `search_company` on their employers.
5. Deliverable: a list ranked by ICP fit, each row with the triggering post, what the person said or did, the date, and a suggested opener referencing it.

Event variant: keyword = the event name or hashtag. A sponsor or exhibitor list supplied by the user runs through playbook 3.

Cost warning: engagers cost more than search rows. 5 posts x (50 commenters + 50 reactors) is 500 engagers, 1,000 records: quote it before running.

### 5. Expansion radar (revenue hiding in plain sight)

Input: the customer list (config, CRM export or pasted). Resolve it once to ids (playbook 3 step 1), then sweep these surfaces with searches scoped to the whole book, not one call per account.

- **New money**: the playbook 3 rows (a fresh raise is new budget).
- **New people**: ONE `search_people` across all customers for senior hires who joined in the last 6 months. A new exec in the function the user sells to is the best expansion trigger.

```json
{"filters": {"op":"and","conditions":[
  {"column":"current_company_id","type":"in","value":["org_aaa","org_bbb","org_ccc"]},
  {"op":"or","conditions":[
    {"column":"current_title","type":"regex","value":"VP"},
    {"column":"current_title","type":"like","value":"vice president"},
    {"column":"current_title","type":"like","value":"head"},
    {"column":"current_title","type":"like","value":"director"},
    {"column":"current_title","type":"like","value":"chief"}
  ]},
  {"column":"years_at_current_company","type":"<","value":0.5}
]}, "max_per_company": 5, "count": 100}
```

- **New ground**: teams or geographies the user does not touch yet. Same scoped `search_people` with the buyer function's title words and no tenure condition, then group the rows by `location` and team words in the title, against where the user's contacts sit.
- **New roles**: `search_company` with `domain in [customer domains]` AND `job_title like "<role whose pain the user solves>"` returns the customers hiring that role now. `search_jobs` with `company_ids` and `fetch_description: true` reads the tools and priorities named in the postings.
- **Warm paths**: the user's champions there and who they can introduce (config customer list, champion-tracker output).

Output per customer: opportunity, surface, dated evidence, estimated size (seats or teams), warm path, suggested play. Rank the book by expansion-readiness.

### 6. TAM builder (bottom-up, with real counts)

Build THREE layers, each a `search_company` count query (`count: 1`, read `total`).

- **TAM**: anyone who could ever buy.
- **SAM**: what the product and go-to-market serve today (add stage, geography, size).
- **SOM**: SAM x a credible win rate, or capacity (reps x deals per year).

```json
{"filters": {"op":"and","conditions":[
  {"column":"category","type":"=","value":"saas"},
  {"column":"country_iso_code","type":"in","value":["US"]},
  {"column":"employee_count","type":"between","value":51,"value2":1000}
]}, "count": 1}
```

SAM adds `{"column":"has_funding","type":"=","value":true}`; "SAM, growing" adds `{"column":"employee_growth_12m","type":">","value":20}`.

Rules:
- **State the filters behind every number.**
- Counts cap at 10,000: split a capped layer by size band or country and sum the parts.
- For many breakdowns, the REST endpoint `POST https://api.dataforb2b.ai/search/count` (`{"category":"company","filters":{...}}`, returns `total_results`) is free: print the request for the user to run with their own key.
- A buyer count (people holding the buying title in the SAM) is a `search_people` count on the same traits via `current_company_*` columns plus the title group, with the same cap.
- Then **$ = counts x ACV** (ACV from the config or the user). Offer breakdowns by size band, geography and stage. Show the user's own top-down figure next to it if they have one; never invent analyst numbers.

### 7. Champion tracker (list now, monitor after)

**Step 1: the list today.** Resolve customers to ids first (playbook 3 step 1).

```json
{"filters": {"op":"and","conditions":[
  {"column":"past_company_id","type":"in","value":["org_aaa","org_bbb"]},
  {"column":"past_job_end_year","type":">=","value":2026},
  {"op":"or","conditions":[
    {"column":"past_title","type":"like","value":"revenue operations"},
    {"column":"past_title","type":"like","value":"sales operations"}
  ]},
  {"column":"years_at_current_company","type":"<","value":1},
  {"column":"is_currently_employed","type":"=","value":true}
]}, "count": 50}
```

Gotchas:
- `past_company_id` already means "ex-employee": people whose CURRENT employer is one of the listed companies are excluded by the filter itself. No `current_company_id not_in` needed.
- The three `past_*` conditions describe the same position: the champion role, at the customer, ended in the window. Set `past_job_end_year` to the window the user wants.
- The raw list is noisy. Drop: moves to the customer's parent, subsidiary or rebrand (nobody left); advisors, investors and board members; alumni whose customer job was not their last one before the move. Confirm before pitching "congrats".
- With the actual champion names, skip the search: resolve each profile and check `experience[0]`.

**Step 2: the monitor.** Monitors are plain REST, not a chat tool. A `job_change` monitor watches named people and posts to a webhook when one changes company, title or open-to-work status. Run step 1 or take the user's champion list, confirm it, show the request, **create only on an explicit yes**. State the cost first: 0.5 record per watched profile per day (200 champions = 100 a day).

```bash
curl -X POST https://api.dataforb2b.ai/monitors \
  -H "api_key: YOUR_API_KEY" \
  -H "content-type: application/json" \
  -d '{
    "signal": "job_change",
    "watch": ["https://www.linkedin.com/in/jane-doe", "https://www.linkedin.com/in/john-roe"],
    "url": "https://your-endpoint.example.com/champions"
  }'
```

`GET /monitors` lists them, `GET /monitors/{id}/events` reads what fired, `DELETE /monitors/{id}` stops one. The user runs it with their own API key; never ask them to paste the key in the chat.

**Step 3: output.** Person, was [role] at [customer], now [title] at [new company], landed [date]. Score the new company against the ICP (playbook 3 on its domain) so the "congrats" touch goes to those that can buy.

## SCORING: FIT x TIMING x WARMTH

Every delivered row carries a tier and its dated evidence.

- **FIT**: match with the ICP. A missed hard constraint is a dropped row, not a low score.
- **TIMING**: funding under 3 months, a new exec in the last 6, live postings for the pain role, growth over 20% in 12 months, an intent post in the last 30 days.
- **WARMTH**: former customer champion, engaged with the user's content, shared investor, customer alumni.

Tiers: **HOT** = fit plus a timing signal under 90 days, or fit plus warmth. **WARM** = fit plus an older or weaker signal. **COLD** = fit only. Write the tier as a word. Never claim a signal absent from the returned rows.

## SIGNAL PALETTE (offer during intake, composable)

| Signal | Where it lives |
|---|---|
| Fresh funding | company `last_funding_date >= "YYYY-MM-DD"`, `funding_stage_normalized`, `last_funding_amount_usd`; people `current_company_funding_stage` |
| Backed by a given fund | company `investor` / people `current_company_investor` (expand abbreviations: YC = "Y Combinator"). Never keyword: about 30 companies vs about 2,800 |
| Headcount growth | company `employee_growth_1m` / `_6m` / `_12m` (percent), `recent_hires_count` |
| Hiring for a role | company `job_title` / `job_location` (LIVE postings; no people-side column); `search_jobs` to read the postings |
| Tools named in postings | `search_jobs` with `keyword`, `company_ids`, `fetch_description: true` |
| Intent and competitor mentions | `search_posts` keyword + `include` engagers |
| New exec, new hire | people `years_at_current_company < 0.5` + senior title group |
| Champion moved, customer alumni | people `past_company_id` + `past_title` + `past_job_end_year >=` (same position) |
| Same school or former employer; young company | people `school`, `past_company_id`; company `founded_year >=` |
| Well-funded employer | people `current_company_total_funding_usd >=`, paired with the funding stage |
| Works on a given topic or tool | people `current_job_description` / `summary` full-text |
| Disqualifiers OUT | company `not_in` on category, industry, country or company type; customers and competitors removed from the rows by website (`links.website`); people text columns take `!=`, `not_in`, `not_like` |

## COLUMN REFERENCE

Every column with its exact value formats is in `filters-reference.md`, next to this file: read it before using a column or format not spelled out here. A criterion with no column is not filterable: say so and run the rest, never invent a column or a proxy.

## UNIVERSAL RULES

- **Iterate, never dump round-1 results.** Test on `count: 10`, read the rows, refine, report what each round changed.
- **Apply exactly the filters the user asked for.** Offer extra signals as options, never silently. Hard constraints are never relaxed to reach a volume.
- **Contacts on request only.** Enrich when the user asked for emails, or after quoting the ceiling and getting a yes ("work emails for 40 people = at most 40 records, go?"). Then ONE `enrich_profiles` call (up to 100 identifiers) with `enrich_work_email: true` and `enrich_profile: false` (the full profile is on by default and bills 1 record per profile; the search rows already carry it). Failed profiles cost nothing. Enrich the qualified shortlist, never the raw pull.
- **Junk filter always**: advisors, investors, board members, students, interns, titles that only contain the acronym ("CEO's Office"), the user's own colleagues, geography or role mismatches.
- **Sources on every claim.** A signal on a row comes from a returned field, with its date. Inference is labeled. Profile rows carry `last_updated`: say how fresh the shortlist is.
- Monitors and any external write need an explicit yes.
- **Delivery, in this order:** (1) a 1 to 2 sentence recap: the ICP as interpreted (BUILD/DEPLOY/USE included), the filters in plain words, the pool size. No raw filter JSON unless asked. (2) The table, up to 25 rows, HOT before WARM before COLD:

| Tier | Company | Size | Signal (dated) | Contact | Title | Work email | Why now |
|---|---|---|---|---|---|---|---|
| HOT | [Acme Pay](company website) | 51-200 | Series A, 2026-06-12 | [Jane Smith](profile url) | VP Sales | not enriched yet | Raised 6 weeks ago and hiring 3 SDRs: building the team your tool equips |

  Company links to its website (else its company page URL), Contact to the profile URL (`links.linkedin`). "Why now" ties the signal to what the user sells in one line. Above 25 rows, write a CSV with the same columns (URLs as their own columns) and keep the top 10 in chat. (3) One line of next steps.
- **Handoff (always offer):** more of the pool, a CSV for the sequencer or CRM, contact enrichment for selected rows, or **account-research** on the top accounts.
- **Any text you draft** (openers, plays): no em dashes, no "delve" / "leverage" / "streamline", no filler. Write like a colleague who knows the account.
- **Rendered output.** Chat-native by default (tables, CSV). On a requested page or document: nothing truncated (say "showing the top 50 of 214" when capped), no emojis, tiers as text, and a small "Powered by DataForB2B" footer linking to dataforb2b.ai.

## COST CHEAT SHEET

Usage counts in records. Every response carries `records_used`: read it.

| Call | Cost |
|---|---|
| `search_people` / `search_company` | 1 record per row returned; empty result sets free |
| `typeahead` | 0.01 record per suggestion; empty free |
| `enrich_company` | 1 record |
| `enrich_profiles` with `enrich_work_email` | 1 record per work email found; failures free |
| `search_jobs` | 0.25 record per posting returned |
| `search_posts` | 3 records per post returned |
| `search_posts` with `include` | 2 records per engager returned: set `engagement_count` deliberately |
| `enrich_profiles` with `enrich_profile` (on by default) | 1 record per profile: pass `false` on a contacts-only run |
| `enrich_profiles` with `enrich_github` | free |
| `job_change` monitor | 0.5 record per watched profile per day |

Accounts created before October 24, 2026 keep their previous rates. New accounts start with 200 free records.

## Tool dependencies

- **DataForB2B connector** (`https://mcp-claude.dataforb2b.ai/mcp`, bundled with this plugin; setup at [docs.dataforb2b.ai/get-started/claude-connector](https://docs.dataforb2b.ai/get-started/claude-connector)): `search_company`, `search_people`, `typeahead`, `search_jobs`, `search_posts`, `enrich_profiles` (opt-in), `enrich_company`.
- **DataForB2B REST API** (`api.dataforb2b.ai`) for the champion monitor and the free count endpoint: the skill prints the request, the user runs it with their own key.
