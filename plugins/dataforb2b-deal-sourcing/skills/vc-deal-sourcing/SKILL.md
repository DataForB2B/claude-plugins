---
name: vc-deal-sourcing
description: Deal sourcing hub for DataForB2B. Opens by asking the GOAL, then routes to 8 playbooks - thesis screen, about-to-raise, bootstrapped gems, fund-following and co-invest, portfolio lookalikes, market map and counts, future founders (ex-operators of breakout companies, repeat founders, stealth builders), founder watch (with a live monitor). Iterative structured search, THESIS FIT x MOMENTUM x ACCESS scoring, opt-in founder enrichment, handoff to a table or CSV. Use for "deal sourcing", "find startups", "companies matching my thesis", "who just raised", "companies about to raise", "repeat founders", "future founders", "ex-Stripe founders", "portfolio lookalikes", "map this market", or when the user describes an investment thesis and asks who to look at.
---

# VC Deal Sourcing

The deal sourcing hub. **Always open with: "What's your goal?"** and show the 8 playbooks, unless the request already names one (then confirm it in one line and run). Route, then run that playbook's recipe exactly, including the gotchas. Playbooks 1 to 6 source deals (`search_company`); 7 and 8 source founders (`search_people`).

## Step 0: context, the thesis (never blocks)

- If `config/thesis.md` exists, read it (thesis, stage window, geography, disqualifiers, portfolio, tracked funds). A thesis pasted in the conversation counts the same.
- If the brief is one line, ask up to 3 short questions, skipping the ones already answered:
  1. **Deals or founders?** Companies to evaluate now (playbooks 1 to 6), or people to track before or at day zero (7 and 8)?
  2. **What does the target BUILD** (capability, layer, customer)? "AI infra" can mean GPU orchestration, inference serving, vector databases or eval tooling, each with different search terms. The answer becomes the categories and phrase variants.
  3. **Stage window and hard constraints**: pre-seed/unfunded, seed, Series A window, or agnostic; geography; anything eliminatory.
- Explicit answers are **hard constraints**. A skipped question is "no preference". A missing thesis file never blocks a run.
- Confirm the ask in one line before spending records.

---

## THE GOAL MENU (show this first)

1. **Thesis screen**: "companies that match my thesis, ranked by why now"
2. **About-to-raise**: "funded a while ago and visibly scaling: who enters the next-round window?"
3. **Bootstrapped gems / pre-first-round**: "growing without capital"
4. **Fund-following and co-invest**: "the portfolio of fund X, or its seed companies now in the Series A window"
5. **Portfolio lookalikes**: "companies like my winners, at today's entry stage"
6. **Market map and counts**: "how many companies per sub-segment, stage and country, with real numbers?"
7. **Future founders**: "ex-operators of breakout companies, repeat founders, stealth builders"
8. **Founder watch**: "tell me when the people I track move or start something" (list now, live monitor after)

---

## HOW EVERY SEARCH RUNS (ground rules)

Two search tools take a filter group; the others take plain parameters.

- **Result size.** A full profile row is about 9,000 characters. Read samples with `count: 10`, and pull a longer list page by page (`count` 10 to 25, then `offset`), keeping from each page only the fields the answer needs.
- **Filter shape.** Condition: `{"column": ..., "type": <operator>, "value": ..., "value2": <between only>}`. Group: `{"op": "and"|"or", "conditions": [...]}`, nestable.
- **Same-column alternatives go in ONE `or` group**, AND-ed with the rest. AND-ing two titles or two categories returns nothing.
- **`=` on text is an EXACT PHRASE** (words adjacent, in order). Use it for multi-word terms on long text (`keyword`, `description`, `current_company_keyword`) and OR many phrase variants for recall.
- **`like` matches ALL the words ANYWHERE** in the field. Right for short fields (titles), noisy on long text.
- **`regex` adds word boundaries**, required for title acronyms of 3 letters or fewer (`like` "COO" matches "Coordinator"). The value stays RAW TEXT (`"CEO"`): `\bCEO\b`, `^CEO$` or `.*` returns 0.
- **`in` / `not_in` take a JSON array**, never a comma-separated string. Elements match like `like`: a list of multi-word phrases is an `or` group of `=` conditions.
- **Dates** (`last_funding_date`) take comparison operators only: a window is two conditions, not `between`.
- **Categorical values are stored values.** A plausible-but-wrong value returns zero rows without an error: resolve uncertain ones with `typeahead` first.
 Types: `company` (returns the `org_xxx` id in `metadata.org_id`), `category`, `company_industry`, `city` / `region` (companies), `location` (people), `investor`, `title`. On 0 matches, switch type, shorten the term, or use it directly in a `=`/`like` filter; never loop on the same value.
- **Filter names differ from response paths** (`employee_growth_6m` is read at `growth.percent_6m`): the mapping is in `filters-reference.md`. The company id is `id` (`org_xxx`) on company rows and `experience[].company.id` on profile rows.
- **One precise company = its id** (`current_company_id` / `past_company_id`). `current_company =` matches only the exact name written on the profile.
- **A user-given list of companies resolves in one call**: `search_company` with `{"column":"domain","type":"in","value":["stripe.com","adyen.com"]}` (bare domains, up to 100 per page). Names go through `typeahead` type=company.
- **Company traits never go in the people `keyword`** (the person's own headline). They go on the `current_company_*` columns, including `current_company_keyword` (full-text on the employer's name/tagline/description, capped at the 10,000 best-matching companies).
- **`rank_query` orders, filters define.** On `search_people`, pass the ask as `rank_query`: rows come back by relevance with a `relevance_score`. Keep it to a line of key terms, without what the filters already enforce; for a mixed market, put the terms in both languages. Company searches sort with `order_by` on a numeric or date column (`employee_growth_6m`, `last_funding_date`, `employee_count`, `founded_year`, `last_funding_amount_usd`), `order_direction` "desc" by default, rows with no value last.
- **Read `total` on every search.** People totals cap at 10,000 (`total_is_capped: true`): too broad, tighten. A count query is a search with `count: 1` (1 record).
- **Zero results is not "no matches".** Test each condition alone with `count: 1` and fix the one that empties the set.
- **Tenure takes decimals for months**: `years_at_current_company < 0.5` = joined in the last 6 months (`experience[0].start_date` confirms).
- **Past-job filters apply to the SAME past position**: `past_company_id` = X + `past_title like "product"` + `past_job_end_year >= 2025` = held a product role at X until 2025 or later. Same for education: `school` + `education_end_year` is one entry.
- **Cities go through the radius columns.** `{"column":"profile_location_radius","type":"=","value":"Lyon","value2":30}` = people living within 30 km of Lyon. A region or a country as the center returns 400: use `profile_location` or `profile_country`.
- **`max_per_company`** (e.g. 3) puts at most that many profiles of one employer at the front, nothing filtered out. Use it on every people search that spans several companies.
- **Text the person wrote is searchable**: `summary` (About), `current_job_description`, `past_job_description`. Not every role has a description: OR the same terms on `summary`.
- **Only `and` / `or` groups.** Exclusions are `!=`, `not_in`, `not_like` on a column. Company `not_in` works on country, industry, category and company type only: known companies (portfolio, passed deals) are removed from the rows by website (`links.website`).
- **Keep `enrich_live` false**; live refresh is slow, opt-in to verify a shortlist.
- **Errors.** A failed call returns `{"error": <status>, "detail": ...}`. `402` = no records left: relay the amounts, offer the cheaper path (lower `count`, enrich only the shortlist) or a plan upgrade (dataforb2b.ai/pricing), and stop paid calls until the user decides. `search_posts` and `search_jobs` are Signals features, included from the Growth plan: without them they return `402` saying so. Relay it, continue with what the plan covers (the company-side `job_title` filter still gives the hiring signal), offer the upgrade once. `400` on a listed value = not in the closed list: fix it, do not retry as-is.

Deal-specific rules:

- **Every deal screen carries `founded_year`.** Category and description filters match 15-year-old companies that fit the words but not the thesis.
- **Niche terms live in `category` and in description phrases, never in `industry`** (the broad lowercase taxonomy, "software development").
- **Categories are self-tagged.** For a specific thesis, AND a broad category with BROAD description evidence (single domain words in `like`), or use only categories as specific as the thesis. Exact phrases on both sides of an AND empty the screen.
- **Builders, not agencies.** Remove agency noise with `category not_in` (consulting, it consulting, outsourcing, web development, digital marketing), not per-row cleanup.
- **No `company_type` filter by default.** Over half of the companies carry the generic "COMPANY" value, so `"PRIVATELY_HELD"` drops them: remove public companies and non-profits from the rows instead.
- **Null growth is unknown, never zero.** Growth fields are null for many small companies: keep the company and mark it "n/a".
- **Widen the expression, never the constraint.** A narrow thesis legitimately returns a small pool: deliver it and say so, never pad. When `total` is below the number asked, check the filter first: more vocabulary variants, adjacent categories OR-ed in, acronyms OR their spelled-out form, a wider radius. Never relax stage, geography or a disqualifier, and never widen through a proxy ("early-stage" into a size range).
- **Data honesty.** Funding data lags reality by weeks for very recent rounds, and categories are self-tagged. State freshness caveats in the output instead of over-claiming.

---

## PLAYBOOKS

### 1. Thesis screen

**Step 1: design 2 or 3 distinct screens.** (a) niche category (plus industry), (b) description/keyword `=` phrase variants OR-ed together, at least 15, drawn from how those companies describe themselves (product, buyer, outcome, jargon), not rewordings of one label, (c) investor-following. The final screen can OR several branches together.

**Step 2: run each with `count: 10`, compare `total`, READ the samples** ("would the user take a first call with these?"), then scale the winner.

```json
{"filters": {"op":"and","conditions":[
  {"op":"or","conditions":[
    {"column":"category","type":"=","value":"developer tools"},
    {"column":"description","type":"=","value":"vector database"},
    {"column":"description","type":"=","value":"inference serving"},
    {"column":"description","type":"=","value":"LLM infrastructure"}
  ]},
  {"column":"founded_year","type":">=","value":2022},
  {"column":"employee_count","type":"between","value":5,"value2":60},
  {"column":"country_iso_code","type":"in","value":["US","GB","FR","DE","NL"]},
  {"column":"category","type":"not_in","value":["consulting","it consulting","outsourcing","web development","digital marketing"]}
]}, "count": 10}
```

**Step 3: layer momentum signals and rank by why NOW.**

- **Headcount growth**: `employee_growth_6m` / `_12m` (percent), the best pre-funding traction proxy.
- **Funding timing**: raised 12 to 24 months ago at seed and growing = likely raising soon; `has_funding = false` + strong growth = pre-first-round.
- **Hiring** (LIVE postings, verifiable spend): `job_title = "founding engineer"` = building at pre-seed; `job_title like "account executive"` = first go-to-market hires.
- **Founder noise**: `search_posts` (launch terms or the niche topic, `date_posted: "past_month"`) surfaces founders building in public.

**Step 4: attach the founders** of the shortlisted companies:

```json
{"filters": {"op":"and","conditions":[
  {"column":"current_company_id","type":"in","value":["org_aaa","org_bbb"]},
  {"op":"or","conditions":[
    {"column":"current_title","type":"regex","value":"CEO"},
    {"column":"current_title","type":"like","value":"Founder"},
    {"column":"current_title","type":"like","value":"Co-Founder"}
  ]}
]}, "max_per_company": 3, "count": 50}
```

Each deal row gets a name and profile (`links.linkedin`). Contacts follow the enrichment rule below: offer it as the next step.

**User-given list (domains or names):** resolve in one call with `domain in [...]`, then `enrich_company` for full profiles and `search_people` on the ids for the founders.

### 2. About-to-raise

Companies funded a while ago and visibly scaling are entering their next-round window.

```json
{"filters": {"op":"and","conditions":[
  {"column":"last_funding_date","type":">=","value":"<24 months ago, YYYY-MM-DD>"},
  {"column":"last_funding_date","type":"<=","value":"<12 months ago, YYYY-MM-DD>"},
  {"column":"funding_stage_normalized","type":"in","value":["seed_round"]},
  {"column":"employee_growth_6m","type":">","value":15},
  {"column":"country_iso_code","type":"in","value":["US","GB","FR","DE"]}
]}, "order_by": "employee_growth_6m", "count": 25}
```

Add the thesis `or` group from playbook 1 and `founded_year`. Both spellings of a stage match (`seed` = `seed_round`). The growth condition drops companies with null growth: run a second pass without it when the pool is thin, and mark those rows "growth n/a".

### 3. Bootstrapped gems / pre-first-round

Growth without capital is the strongest cold-outreach angle a fund has.

```json
{"filters": {"op":"and","conditions":[
  {"column":"has_funding","type":"=","value":false},
  {"column":"founded_year","type":">=","value":2021},
  {"column":"employee_growth_12m","type":">","value":30},
  {"column":"category","type":"=","value":"saas"},
  {"column":"category","type":"not_in","value":["consulting","it consulting","outsourcing","web development","digital marketing"]}
]}, "count": 25}
```

Gotcha: recent or undisclosed rounds may be missing, so write "no funding on record", never "bootstrapped" as a fact.

### 4. Fund-following and co-invest

`investor` is THE column for portfolio membership. Expand abbreviations (YC = "Y Combinator", a16z = "Andreessen Horowitz") and resolve with `typeahead` type=investor. Descriptions rarely name investors: keyword "Y Combinator" finds about 30 companies, `investor` about 2,800.

```json
{"filters": {"op":"and","conditions":[
  {"column":"investor","type":"=","value":"Y Combinator"},
  {"column":"founded_year","type":">=","value":2022},
  {"column":"funding_stage_normalized","type":"in","value":["seed_round","pre_seed_round"]}
]}, "count": 25}
```

For "seed portfolio of fund X now in the Series A window", add the playbook 2 timing filters. Several tracked funds go in one `or` group of `investor` conditions.

### 5. Portfolio lookalikes

1. `enrich_company` on 2 or 3 portfolio winners (1 record each), or resolve them in one `search_company` call with `domain in [...]`.
2. Read their profile AT ENTRY (`categories`, `size`, `headquarters`, `funding.investors`, `description` vocabulary), state the shared traits in two lines and let the user correct them.
3. `search_company` mirroring those attributes at TODAY's stage window (`founded_year`, stage, size), then remove the winners and other known companies from the rows by website (`links.website`) and say how many were dropped.

Gotcha: winners that share nothing but a geography are not a pattern. Say so and ask which one is the model.

### 6. Market map and counts

Bottom-up, with real counts. Each cell of the map is a `search_company` count query: `count: 1`, read `total`, 1 record each.

1. Split the thesis into 3 to 6 sub-segments, each defined by its own category or `or` group of `=` description phrases (for vector search: "vector database", "embedding store", "semantic search engine").
2. Count each sub-segment, then cross it with the dimensions the user cares about: stage (`funding_stage_normalized`, `has_funding`), geography (`country_iso_code`), age (`founded_year`), momentum (`employee_growth_12m > 20`).

```json
{"filters": {"op":"and","conditions":[
  {"op":"or","conditions":[
    {"column":"description","type":"=","value":"vector database"},
    {"column":"description","type":"=","value":"vector search"}
  ]},
  {"column":"founded_year","type":">=","value":2019},
  {"column":"funding_stage_normalized","type":"in","value":["seed_round"]}
]}, "count": 1}
```

Rules:
- **State the filters behind every number** so the count is defensible.
- `total` is an estimate. A cell at the 10,000 cap is split by size band or country and summed.
- Sub-segments overlap: say the cells are not additive unless you made them exclusive.
- Then pull a `count: 10` sample of the cells worth a look and hand them to playbook 1.

**The free path, for users who can run REST.** `POST https://api.dataforb2b.ai/search/count` is free: same filter group plus a `category` ("people" or "company"), returns `total_results` (capped at 10,000) and `total_results_is_capped`. On a map with many cells, print the requests for the user to run with their own key (never ask for the key in the chat).

```bash
curl -X POST https://api.dataforb2b.ai/search/count \
  -H "api_key: YOUR_API_KEY" \
  -H "content-type: application/json" \
  -d '{
    "category": "company",
    "filters": {"op":"and","conditions":[
      {"column":"description","type":"=","value":"vector database"},
      {"column":"founded_year","type":">=","value":2019}
    ]}
  }'
```

### 7. Future founders (`search_people`)

People before (or at) day zero. Same discipline: run 10, read, refine, scale.

The building blocks:

- **Pedigree**: `past_company_id in [breakout company ids]`, the strongest people-side signal. `past_title` adds the role (`like "Founder"` = repeat founder; senior product/eng titles = operator) and `past_job_end_year` the timing, on the same position. `school` + `education_end_year` adds the academic pedigree.
- **Currently building**: an `or` group of founder titles (`regex "CEO"`, `=` "Chief Executive Officer", `like "Founder"`, `like "Co-Founder"`) + `current_company_size in ["2-10","11-50"]`, on-thesis via `current_company_keyword` or `current_company_category`. `years_at_current_company < 0.5` = just started. `current_company_total_funding_usd < 1000000` = raised under $1M. A city hub is `profile_location_radius`. People rows carry no company founded_year: age screens go through playbooks 1 to 6.
- **Possibly about to build**: `is_currently_employed = false` after a senior role at a breakout company, or "stealth" in an `or` group of `keyword`, `summary` and `current_job_description` (`like`). Weaker signals, for relationship pipelines rather than hard screens.
- **Noise check**: `regex "CEO"` also matches "CEO's Office" staff, and `like "Founder"` matches "Founding Engineer" (exclude with `not_like` if unwanted). `past_company_id` already means "ex-employee": people currently at one of the listed companies are excluded by the filter itself.

**Ex-operators of breakout companies now building:**

```json
{"filters": {"op":"and","conditions":[
  {"column":"past_company_id","type":"in","value":["org_<stripe>","org_<revolut>","org_<datadog>"]},
  {"column":"past_job_end_year","type":">=","value":2024},
  {"op":"or","conditions":[
    {"column":"current_title","type":"regex","value":"CEO"},
    {"column":"current_title","type":"like","value":"Founder"},
    {"column":"current_title","type":"like","value":"Co-Founder"}
  ]},
  {"column":"current_company_size","type":"in","value":["2-10","11-50"]},
  {"column":"profile_country","type":"in","value":["FR","GB","DE"]}
]}, "max_per_company": 2, "count": 10}
```

Drop the `past_job_end_year` condition when the exit date does not matter.

**Repeat founders back in the arena:** `past_title like "Founder"` (with `past_job_end_year >=` to time the exit) + the currently-building block + optionally `num_total_jobs >= 3`. On-thesis via `current_company_category` or `current_company_keyword` phrase variants.

**Alumni watchlist:** `past_company_id in [breakout ids]` + `is_currently_employed = false`, or senior `past_title` with a recent `past_job_end_year` + tiny `current_company_size`. Deliver as a track-list (coffee chats, not term sheets); it feeds playbook 8.

**Founders making noise:** `search_posts` with the niche keyword or launch language (`date_posted: "past_month"`, platform "linkedin" or "twitter"): authors announcing what they build are sourceable before any round shows. Cross-check them against the pedigree blocks. Keep `count` at 10.

### 8. Founder watch (list now, monitor after)

**Step 1: the list today.** Run playbook 7 (alumni watchlist or ex-operators) or take the user's own list of people, and confirm it.

**Step 2: the monitor.** Monitors are plain REST, not a chat tool. Show the request, state its cost, **create only on an explicit yes**, and the user runs it with their own API key (never ask them to paste the key in the chat). Two signals fit.

**A. `job_change` on a named list.** Posts a webhook event when a watched person changes company, title or open-to-work / hiring status (event types: `company_changed`, `position_changed`, `position_ended`, `new_company`, `open_to_work_changed`, `hiring_changed`). Cost: 0.5 record per watched profile per day (200 people = 100 records a day).

```bash
curl -X POST https://api.dataforb2b.ai/monitors \
  -H "api_key: YOUR_API_KEY" \
  -H "content-type: application/json" \
  -d '{
    "signal": "job_change",
    "watch": ["https://www.linkedin.com/in/jane-doe", "https://www.linkedin.com/in/john-roe"],
    "url": "https://your-endpoint.example.com/founder-watch",
    "filters": {"to_title_includes": ["founder", "ceo", "stealth"]}
  }'
```

`filters` is optional. `to_title_includes` keeps only events where the new title contains one of the strings (case-insensitive); `event_types` narrows to some of the event types above.

**B. `founder_move`, market-wide.** No list to watch: it broadcasts founder discoveries across the market (event types: `stealth_join`, `fang_exit`, `refounder`, `top_school_founder`, `ai_lab_to_founder`, `faang_to_founder`, `unicorn_to_founder`). No per-profile daily charge.

```bash
curl -X POST https://api.dataforb2b.ai/monitors \
  -H "api_key: YOUR_API_KEY" \
  -H "content-type: application/json" \
  -d '{
    "signal": "founder_move",
    "url": "https://your-endpoint.example.com/founder-moves",
    "filters": {"event_types": ["refounder", "ai_lab_to_founder", "unicorn_to_founder"]}
  }'
```

Also: `GET /signals` (catalog), `GET /monitors`, `GET /monitors/{id}/events` (what fired), `POST /monitors/{id}/targets` with `{"watch": [...]}` (add people to a `job_change` monitor), `DELETE /monitors/{id}`. An optional `secret` in the create body signs the deliveries.

**Step 3: output rows.** Person, pedigree, what changed, date. Screen each new company against the thesis (playbook 1 on its domain) before calling it a lead.

---

## SCORING: THESIS FIT x MOMENTUM x ACCESS

Every delivered row carries a tier and its dated evidence.

- **THESIS FIT**: what they build, stage, geography, age. A missed hard constraint is a dropped row, not a low score.
- **MOMENTUM**: growth over 20% in 6 months, the next-round window (raised 12 to 24 months ago), live postings for founding or first go-to-market roles, a launch post in the last 30 days.
- **ACCESS**: shared investor, portfolio alumni on the team, a founder from a company the fund knows, no lead investor yet.

Tiers: **PRIORITY** = fit plus a momentum signal under 90 days, or fit plus access. **TRACK** = fit plus an older or weaker signal. **WATCH** = fit only. Write the tier as a word. Never claim a signal that is not on a returned row.

## SIGNAL PALETTE (offer during intake, composable)

| Signal | Where it lives |
|---|---|
| Headcount growth | company `employee_growth_1m` / `_6m` / `_12m` (percent), `recent_hires_count` |
| Funding timing | company `last_funding_date` (two comparison conditions), `funding_stage_normalized`, `last_funding_amount_usd` |
| No capital yet | company `has_funding = false` |
| Backed by a given fund | company `investor` / people `current_company_investor`. Never keyword |
| Hiring as traction | company `job_title` / `job_location` (LIVE postings); `search_jobs` with `company_ids` to read them |
| Young company | company `founded_year >=` |
| Founder pedigree | people `past_company_id` + `past_title` + `past_job_end_year`; `school` + `education_end_year` |
| Repeat founder | people `past_title like "Founder"` + current founder title |
| Just started building | people founder title + `years_at_current_company < 0.5` |
| Little capital raised | people `current_company_total_funding_usd <`, paired with the funding stage |
| Possibly about to build | people `is_currently_employed = false`; "stealth" in `keyword`, `summary` or `current_job_description` |
| Building in public | `search_posts` keyword + `date_posted` |
| Disqualifiers OUT | company `not_in` on category, industry, country or company type; known companies removed from the rows by website (`links.website`); people `!=`, `not_in`, `not_like` |

## COLUMN REFERENCE

The full list of columns with their exact value formats is in `filters-reference.md`, next to this file. Read it before using a column or a value format this skill does not spell out. Only the columns listed there exist: a criterion with no column (revenue, ARR, margin) is not filterable, so say so plainly and run the rest, never invent a column or a proxy.

## UNIVERSAL RULES

- Ask the goal, settle deals vs founders, confirm scope in one line, then run the playbook.
- **Iterate, never dump round 1.** Test on `count: 10`, read the rows, refine, report what each round changed.
- **Apply exactly the filters asked.** Extra signals are offered, never added silently.
- **Search data first, contacts on request.** Enrichment runs only when the user asked for contacts, or after quoting the ceiling and getting a yes ("work emails for 30 founders = at most 30 records, go?"). Then ONE `enrich_profiles` call (up to 100 identifiers) with `enrich_work_email: true` and `enrich_profile: false` (the full profile is on by default and bills 1 record each). Failures cost nothing. Enrich the shortlist only.
- **Sources on every claim.** A signal on a row comes from a returned field, with its date; inference is labeled. Profile rows carry `last_updated`: say how fresh the shortlist is.
- Monitors and any external write need an explicit yes.
- **Delivery, in this order:** (1) a 1 to 2 sentence recap: the thesis as interpreted, the branch, the filters in plain words, pool size, ranking signal. No raw filter JSON unless asked. (2) The table, up to 25 rows, strongest signal first.

Deals (playbooks 1 to 6):

| Tier | Company | Founded | HQ | Size (6m growth) | Funding | Investors | Founder | Why it fits |
|---|---|---|---|---|---|---|---|---|
| PRIORITY | [Acme Vector](company website) | 2024 | Berlin | 18 (+64%) | Seed $4M, 2025-09 | Point Nine | [Jane Doe](profile url) | Serverless vector search, hiring founding AE, thesis-core |

Founders (playbooks 7 and 8):

| Tier | Founder | Pedigree | Now | Company | Location | Signal | Why they fit |
|---|---|---|---|---|---|---|---|
| TRACK | [Jane Doe](profile url) | Stripe, Product Lead 5y | Co-Founder | [Acme Vector](company website) | Berlin | Building 8 months, hiring founding eng | Infra operator turned founder, thesis-core |

  Both links are ALWAYS present: Company to its website (or its company page URL), the person to `links.linkedin`. "Why it fits" ties the row to the thesis and the signal in one line. Above 25 rows, write a CSV (website and profile URL as their own columns) and keep the top 10 in chat. (3) One line of next steps: deepen a screen, pull contacts (on approval), or monitor the pool (playbook 8).
- **Drafted text** (intro notes, outreach): no em dashes, no "delve" / "leverage" / "streamline", no filler.
- **Rendered output** only on request: nothing truncated, no emojis, tiers as text, a small "Powered by DataForB2B" footer linking to dataforb2b.ai.

## COST CHEAT SHEET

Usage counts in records. Every response carries `records_used`: read it rather than estimating.

| Call | Cost |
|---|---|
| `search_people` / `search_company` | 1 record per row returned; empty result sets free |
| Count query (`count: 1`, read `total`) | 1 record |
| `POST /search/count` (REST, run by the user) | free |
| `typeahead` | 0.01 record per suggestion; empty free |
| `enrich_company` | 1 record |
| `enrich_profiles` with `enrich_work_email` | 1 record per work email found; failures free. Pass `enrich_profile: false` on a contacts-only run |
| `search_jobs` | 0.25 record per posting returned |
| `search_posts` | 3 records per post returned |
| `search_posts` with `include` | 2 records per engager returned: set `engagement_count` deliberately |
| `job_change` monitor | 0.5 record per watched profile per day |
| `founder_move` monitor | no per-profile daily charge |

Rates are those of current plans; older accounts may differ, hence `records_used`. New accounts start with 200 free records.

## Tool dependencies

- **DataForB2B connector** (`https://mcp-claude.dataforb2b.ai/mcp`, bundled with this plugin; setup at [docs.dataforb2b.ai/get-started/claude-connector](https://docs.dataforb2b.ai/get-started/claude-connector)): `search_company`, `search_people`, `typeahead`, `enrich_company`, `search_jobs`, `search_posts`, `enrich_profiles` (opt-in).
- **DataForB2B REST API** (`api.dataforb2b.ai`) for the founder-watch monitors and the free count endpoint: the skill prints a ready-to-run request, the user runs it with their own key after an explicit yes.
