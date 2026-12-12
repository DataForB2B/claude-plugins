---
name: talent-sourcing
description: Talent sourcing hub for DataForB2B. Opens by asking the GOAL, then routes to 7 playbooks - pipeline for a role, talent mapping at competitors, alumni pools, likely-to-move and available candidates, people who held the role before, market intel on a role, community sourcing - then optional contact info, outreach drafts and a tracker. Use for "find candidates", "source candidates", "talent sourcing", "build a candidate pipeline", "who could fill this role", "find engineers/designers/sales people to hire", "talent mapping", "ex-<company> people", "who else is hiring this role", "find candidates and draft outreach", or when the user describes an open role they need to fill.
---

# Talent Sourcing

The sourcing hub. **Always open with: "What's your goal?"** and show the 7 playbooks, unless the request already names one (then confirm it in one line and run). Route, then run that playbook's recipe exactly, gotchas included. The job: turn a hiring brief into precise filters, test them on real samples, deliver a qualified candidate list, with contacts and outreach drafts on request.

## Step 0: context (never blocks)

- If `config/gtm-config.md` or `config/persona-profile.md` exist (in the working directory, pasted, or in the project instructions), read them for the hiring company and the sender.
- **The role**: title, 2 or 3 core problems, seniority, location or remote policy, how many candidates (~100 in the pool and a top 25 delivered when the user gives none).
- **The hiring company and the sender** (company name, what it does, stage, location, sender's name and title) are needed for outreach only: ask then, never assume them.
- A missing config never blocks a run. Confirm the ask in one line before spending records.

---

## THE GOAL MENU (show this first)

1. **Pipeline for a role**: "I have an open role, build me a candidate list"
2. **Talent mapping at competitors**: "show me the bench at these companies"
3. **Alumni pools**: "ex-<company> people, wherever they are now"
4. **Likely-to-move and available**: "who is ripe for a move, or free right now?"
5. **People who held the role before**: "who has already done this job?"
6. **Market intel on a role**: "who else is hiring this, where, at what pay?"
7. **Community sourcing**: "who writes and engages on <niche topic>?"

Every playbook ends on the same optional tail, each phase on request only: **contact info**, **outreach drafts**, **tracker**.

---

## HOW EVERY SEARCH RUNS (ground rules)

- **Result size.** A full profile row is about 9,000 characters. Read samples with `count: 10`, and pull a longer list page by page (`count` 10 to 25, then `offset`), keeping from each page only the fields the answer needs.
- **Filter shape.** A condition is `{"column": ..., "type": <operator>, "value": ..., "value2": <only for between>}`. A group is `{"op": "and"|"or", "conditions": [...]}` and groups nest.
- **Same-column alternatives go in ONE `or` group**, AND-ed with the rest. AND-ing two titles or two categories returns nothing.
- **`=` on text is an EXACT PHRASE** (words adjacent, in order). The workhorse for multi-word terms on long text (`keyword`, `summary`, `current_company_keyword`): OR many `=` phrase variants for recall.
- **`like` matches ALL the words ANYWHERE** in the field. Right for titles, which are short: `like` "revenue operations" also matches "Director, Revenue Operations". Noisy on long text, where the words match scattered.
- **`regex` adds word boundaries**, required for title acronyms of 3 letters or fewer (CTO, VP, PM, SRE, QA): `like` "COO" matches "Coordinator", `like` "PM" matches "PMO". The value stays RAW TEXT: `{"type":"regex","value":"CEO"}`. Writing `\bCEO\b`, `^CEO$` or `.*` breaks the query and returns 0.
- **`in` / `not_in` take a JSON array** (`["FR","DE"]`), never a comma-separated string. Each element matches like `like`, not as a phrase: a list of multi-word phrases is an `or` group of `=` conditions.
- **Categorical values are stored values.** A plausible-but-wrong value returns zero rows without an error. Resolve uncertain ones with `typeahead` before filtering (0.01 record per suggestion, empty results free):

  `current_company` / `past_company` → `company` (returns the `org_xxx` id in `metadata.org_id`) · `current_title` / `past_title` → `title` (the common wordings with how many people hold each) · `skill` → `skill` · `school` → `school` · location and `_radius` columns → `location` · `profile_industry` → `people_industry` · `current_company_industry` → `company_industry` · `current_company_category` → `category` · `current_company_investor` → `investor`.

  On 0 matches, switch type, shorten the term, or use it directly in a `=`/`like` filter. Never loop on the same value.
- **One precise company = its id.** `current_company_id` / `past_company_id` with the `org_xxx` id. `current_company` with `=` matches the exact name written on the profile, so a name typed from memory often matches nothing. Employers without a company page have no id: reach them by name with `like`.
- **Company traits never go in the people `keyword`.** `keyword` is the person's own headline: a company trait there matches unrelated people. Company traits go on the `current_company_*` columns (category, industry, size, funding stage, investor) and `current_company_keyword` (full-text on the employer's name/tagline/description, capped at the 10,000 best-matching companies).
- **One-step beats company-first.** When the employer is expressible with `current_company_*` columns, search people directly. Go company-first (`search_company`, collect the ids, then `search_people` with `current_company_id in [ids]`) only for a user-given employer list, or for company-only columns: live job postings (`job_title`, `job_location`), growth, `last_funding_date`, `founded_year`. Then put EVERY company-level criterion in the `search_company` call. "Companies hiring X" is always company-first on `job_title`, never words in someone's bio.
- **`rank_query` orders, filters define.** On `search_people`, pass what sets the right profiles apart as `rank_query`: rows come back by relevance with a `relevance_score`. It ranks on role, domain and vocabulary; seniority, years, employment type and exclusions stay in filters. Keep it to a line of key terms or one to three sentences: a pasted job description roughly halves the on-topic profiles in the top 50, so distill it. Terms match profiles written in the same language: for a mixed market, use both.
- **Read `total` on every search.** A cap at 10,000 (`total_is_capped: true`) means too broad: tighten. Zero results is not "no matches": test each condition alone with `count: 1` (1 record), find the one that empties the set, fix it or resolve it through typeahead.
- **Tenure takes decimals for months.** On `years_in_current_position` and `years_at_current_company`, `< 0.25` = started in the last 3 months, `< 0.5` = last 6 months.
- **Past-job filters apply to the SAME past position.** In an `and` group, `past_title`, `past_company_id`, `past_company_industry`, `past_job_description`, `past_job_start_year` and `past_job_end_year` describe one position: `past_company_id` = X with `past_title like "site reliability"` and `past_job_end_year >= 2024` means "was an SRE at X until 2024 or later". Never write "ex-<company> <title>" from conditions that were not in the same `and` group.
- **Cities go through the radius columns.** `{"column":"profile_location_radius","type":"=","value":"Lyon","value2":30}` returns people living in the city, its suburbs and metro area (`value` = a city, with its state or country for homonyms: "Paris, TX"; `value2` = km, 1 to 300). `current_job_location_radius` does the same on where the current job is. A region or a country as center returns 400: use `profile_location` or `profile_country`.
- **`max_per_company` spreads a list across employers.** `"max_per_company": 3` (1 to 25) puts at most 3 profiles of the same employer at the front; the others come after, nothing is filtered out. Use it on talent mapping and any broad pool.
- **Text the person wrote is searchable.** `summary` (the About section), `current_job_description` and `past_job_description` are full-text (`=` exact phrase, `like` all the words). Projects, tools and results live there, not in the headline. Words are matched whole and as written.
- **People text columns all take exclusions**: `!=`, `not_in`, `not_like`. On list fields a profile is excluded if any entry matches: `skill not_in ["PHP"]` removes everyone who lists PHP. Filter groups are `and` / `or` only.
- **Profile URLs and emails are never guessed.** Use `links.linkedin` or the `prof_xxx` id returned on the row. For a name and a company with no URL, find the person with `search_people` (`first_name` + `last_name` + `current_company_id`), confirm by headline and location, and mark it "unverified" if nothing matches.
- **Keep `enrich_live` false.** Cached data is fast and every row carries `last_updated`. Live refresh is slow and opt-in (verifying a shortlist's current employer before outreach).
- **Errors.** A failed call returns `{"error": <status>, "detail": ...}` instead of rows. `402` means no records left: relay the amounts, offer the cheaper path (lower `count`, enrich only the shortlist) or a plan upgrade (dataforb2b.ai/pricing), and stop paid calls until the user decides. `search_posts` and `search_jobs` are Signals features, included from the Growth plan: without them they return `402` saying so. Relay it, continue with what the plan covers (the company-side `job_title` filter still gives the hiring signal), offer the upgrade once. `400` on a listed value means it is not in the closed list: fix it, do not retry as-is.

---

## PLAYBOOKS

### 1. Pipeline for a role

**Step 1: nail the brief. Ask, do not guess.** If the brief is one line ("find me a backend dev"), ask up to 3 short questions, skipping the ones already answered:

- **Role scope**: exact titles that qualify, adjacent titles that qualify with the right skills, seniority floor and ceiling.
- **Hard requirements vs nice-to-haves**: which skills, languages or degrees are eliminatory.
- **Geography and mobility**: city, country or remote; relocation acceptable or not.

Explicit answers are **hard constraints**.

**Step 2: test 2 or 3 filter sets with `count: 10`, read the profiles, scale the winner.** Design sets that qualify the target differently: (A) `current_title` variants + skills, (B) `past_title` (people who held the role before), (C) named companies via `current_company_id`. Compare `total` and READ the sample profiles before scaling.

```json
{"filters": {"op":"and","conditions":[
  {"op":"or","conditions":[
    {"column":"current_title","type":"like","value":"backend engineer"},
    {"column":"current_title","type":"like","value":"software engineer"},
    {"column":"current_title","type":"like","value":"backend developer"}
  ]},
  {"column":"skill","type":"like","value":"Python"},
  {"op":"or","conditions":[
    {"column":"profile_location_radius","type":"=","value":"Paris","value2":30},
    {"column":"current_job_location_radius","type":"=","value":"Paris","value2":30}
  ]},
  {"column":"years_of_experience","type":">=","value":5}
]},
 "rank_query": "backend engineer, Python, Django, payments, high-traffic APIs",
 "count": 10}
```

**Step 3: volume check against the number asked** (~100 when the user gives none). Compare `total` to it after every search. Below it, the filter is too narrow far more often than the market is small. Widen how the target is EXPRESSED, one step at a time, re-running after each, and report what each round added:

1. **Titles**, the biggest lever. ROLE words in `like`, never a full title in `=` (`like` "revenue operations" returns 113 where `=` "head of revenue operations" returns 9). AND a separate `or` group of LEVEL words ("head", "director", "vp", "senior", "lead", "staff", "principal") when a level is asked. Always OR an acronym with its spelled-out form. Many people drop their specialization (a backend engineer is often just "Software Engineer"): add the generic role and let `rank_query` sort. Feminine or unaccented forms are other words: add them to the same `or` group.
2. **Location.** `profile_location_radius` OR `current_job_location_radius`, 30 to 50 km for a metro area; widen the km first when commuters are accepted. About 8% of job locations cannot be placed on a map: add `current_job_location like "<city>"` to the same `or` group.
3. **Skills and evidence.** Search what they wrote, not only what they list: OR `skill` with `current_job_description`, `past_job_description` and `summary` on the same term. Multi-word terms take `=` there ("event sourcing"); include accents and compound-word variants. The matching description is also the proof of work for the outreach opener.
4. **Company side.** OR every branch in one filter (vocabulary variants OR category) rather than keeping the best single branch.

Never swap a constraint for a proxy ("senior" into `years_of_experience`, a city into its country) or relax a hard constraint to inflate the list. Some off-target rows are fine: `rank_query` sinks them. Stop when `total` covers the ask, or once ALL four steps are tried: deliver what exists and name the constraint that limits the pool.

**Step 4: qualify and deliver** (format in the universal rules).

**Sourcing from a type of employer** ("engineers at Series A fintechs") is ONE people search on the `current_company_*` columns:

```json
{"filters": {"op":"and","conditions":[
  {"column":"current_title","type":"like","value":"engineer"},
  {"op":"or","conditions":[
    {"column":"current_company_category","type":"=","value":"fintech"},
    {"column":"current_company_keyword","type":"=","value":"payment orchestration"},
    {"column":"current_company_keyword","type":"=","value":"payment routing"}
  ]},
  {"column":"current_company_funding_stage","type":"in","value":["series_a","series_b"]},
  {"column":"profile_country","type":"in","value":["FR","DE","GB"]}
]}, "max_per_company": 3, "count": 10}
```

For a niche employer, `current_company_keyword` variants cover how those employers describe themselves (product, market, customers, jargon), at least 15, not rewordings of one label. Never AND a category with exact phrases. When the role sells TO a sector, exclude it as employer (`current_company_category not_in`). "Well-funded" is `current_company_total_funding_usd >=`.

**Recent graduates and students.** In an `and` group, year filters apply to the SAME education entry as `school`, `degree` and `field_of_study`: `school = "HEC Paris"` with `education_end_year between 2024 and 2025` is "graduated from HEC in 2024 or 2025"; `education_end_year >=` the current year is "still studying". Only when the brief names a graduation window, never as a proxy for age.

### 2. Talent mapping at competitors

1. Resolve each competitor to its `org_xxx` id: `typeahead` type=company for names, or one `search_company` with `domain in [...]` for domains. An unresolved company is flagged, never dropped.
2. ONE people search across all of them, with the role's title `or` group:

```json
{"filters": {"op":"and","conditions":[
  {"column":"current_company_id","type":"in","value":["org_aaa","org_bbb","org_ccc"]},
  {"op":"or","conditions":[
    {"column":"current_title","type":"like","value":"product designer"},
    {"column":"current_title","type":"like","value":"ux designer"},
    {"column":"current_title","type":"regex","value":"UX"}
  ]}
]}, "max_per_company": 25, "count": 100}
```

3. Deliver **grouped by company** so the recruiter sees each competitor's bench: headcount in the role, the senior layer first, tenure per person. Paginate with `offset` and say how many were pulled out of how many.

Gotcha: a large company has several pages (regional entities, subsidiaries). If the bench looks thin for its size, check typeahead for sibling entities and add their ids.

### 3. Alumni pools ("ex-Datadog engineers now elsewhere")

Resolve the `org_xxx` id via `typeahead` type=company, then:

```json
{"filters": {"op":"and","conditions":[
  {"column":"past_company_id","type":"=","value":"org_datadog"},
  {"op":"or","conditions":[
    {"column":"past_title","type":"like","value":"site reliability"},
    {"column":"past_title","type":"regex","value":"SRE"}
  ]},
  {"column":"past_job_end_year","type":">=","value":2024},
  {"column":"profile_country","type":"in","value":["US"]}
]}, "count": 10}
```

`past_company_id` already means "ex-employee": people whose CURRENT employer is that company are excluded by the filter itself, so no `current_company_id !=` is needed and boomerangs (people who left and came back) are not in this pool. Several alumni sources: `past_company_id in [ids]`.

`past_job_start_year` / `past_job_end_year` window the stint (an early-team cohort is `past_job_start_year <= 2016`), `years_at_past_company` its length, `past_job_description` what they did there. Drop the title group for the whole alumni pool; add a `current_title` group when the role they hold NOW matters.

### 4. Likely-to-move and available

Layer one of these on the playbook 1 filters:

- **Long tenure without a move**: `{"column":"years_in_current_position","type":">=","value":3}`.
- **Just started** (to leave out, or to flag): `{"column":"years_at_current_company","type":"<","value":0.5}`. These people rarely move again.
- **Immediately available**: `{"column":"is_currently_employed","type":"=","value":false}`.
- **Open to work**: `flags.open_to_work` is readable on each row but is NOT a filter. Pull the pool, put the rows where it is true at the top and say so.
- **Employer in trouble**: `enrich_company` on a shortlisted candidate's employer reads `growth.percent_6m`; clearly negative is a reason to reach out now. Null is unknown, not zero.

**Current founders, co-founders and CEOs are unlikely to move.** Flag them instead of spending outreach on them, unless the user wants them or their company is visibly shrinking.

State each signal as a fact with its source ("4 years in role", "open to work flag"), nothing more: these are sourcing priorities, not judgments on the person.

### 5. People who held the role before

`past_title` catches people who did the job and moved up or sideways (current directors who were engineering managers). Often a better pool than `current_title` alone for hard-to-fill roles.

```json
{"filters": {"op":"and","conditions":[
  {"op":"or","conditions":[
    {"column":"past_title","type":"like","value":"engineering manager"},
    {"column":"past_title","type":"like","value":"head of engineering"}
  ]},
  {"column":"past_job_end_year","type":">=","value":2022},
  {"column":"years_at_past_company","type":">=","value":2},
  {"column":"profile_location_radius","type":"=","value":"Berlin","value2":40},
  {"column":"years_of_experience","type":">=","value":8}
]}, "count": 10}
```

Add `past_company_industry` or `past_company_size` for where the role was held, `past_job_description` for what it covered. OR the whole `past_*` block with a `current_title` group when both pools are wanted.

### 6. Market intel on a role (`search_jobs`)

```json
{"platform":"linkedin","keyword":"staff site reliability engineer","location":"Paris, France",
 "date_posted":"past_month","experience_level":"mid_senior","count":25}
```

- `company_name` or `company_ids` (comma-separated `org_xxx` ids) restricts to one employer.
- `fetch_description: true` pulls full descriptions for compensation and stack intel (slower).
- `work_type` ("onsite", "remote", "hybrid") and `job_type` narrow the arrangement. `platform: "indeed"` also takes `country` ("usa", "france", "uk", "germany").

Deliverable: the employers competing for this role, open postings each, posting age, pay ranges where stated (quoted from the posting, never estimated), the requirements that recur.

### 7. Community sourcing (`search_posts`)

Authors and engagers of deep content on a niche topic are practitioners. **Every lead comes from a returned post: never invent an author or an engager.**

1. Search posts on the topic:

```json
{"platform":"linkedin","keyword":"eBPF observability","date_posted":"past_month",
 "match":"strict","sort_by":"date_posted","count":10}
```

   `author_job_title` narrows to the role. `platform` also takes "twitter" and "reddit" (`subreddit` restricts Reddit to one community; Reddit exposes comments only).
2. Read the posts. Keep the 3 to 5 with real technical depth (not vendor promotion).
3. Pull engagers on those posts only, by URL, with the ceiling stated first:

```json
{"platform":"linkedin","post_url":"<post url>","include":["comments","reactions"],"engagement_count":50}
```

   Take comments first when the budget is tight.
4. Qualify authors and engagers against the brief from the profile data attached. Feed the promising ones into `enrich_profiles` with `enrich_profile: true` for the full work history before ranking them.

The post is the best outreach opener for these candidates: keep its URL and what the person wrote on the row.

---

## THE TAIL: contacts, outreach, tracker (each on request only)

### Contact phase

Opt-in: run it only when the user asked for contact info, or after quoting the ceiling and getting a yes ("work emails for 30 candidates = at most 30 records, go?"). Otherwise deliver without contacts and offer it as the next step.

- ONE `enrich_profiles` call (up to 100 identifiers: the profile URLs or `prof_xxx` ids from the rows), never `enrich_profile` in a loop. Failed profiles return an `error` and cost nothing.
- **Work email**: `enrich_work_email: true`, 1 record per email found. It belongs to the current employer: say so, and let the user choose between writing there and reaching the candidate through their profile. Personal emails and phone numbers are not available through this connector.
- **Engineering roles**: add `enrich_github: true` (free); it feeds the outreach opener.
- Set `enrich_profile: false` on a contacts-only run: the full profile object is on by default and costs 1 record per profile.
- Enrich only the qualified shortlist, never the raw search output.

```json
{"profile_identifiers": ["prof_aaa","prof_bbb","prof_ccc"],
 "enrich_profile": false, "enrich_work_email": true, "enrich_github": true}
```

Candidates with no email found stay in the list marked "no contact found".

### Outreach drafting phase

Needs the hiring company, the role, the sender (Step 0) and a 2 to 3 line company blurb: ask for what is missing.

**The one rule that matters: praise specific work, not job titles or implied capabilities.** Find one thing the person actually did and say something honest about it.

**The proof of work comes from these and nowhere else:** an `experience[].description` on the profile, the profile `summary`, the GitHub profile returned by `enrich_github`, or a post they wrote that `search_posts` returned. Never fabricate a paper, a repo, a talk or a project. With no usable detail, write a plain opener about the career path on the row, or flag "no specific hook" and let the user decide.

Every email follows this template:

```
Hi {first_name},

[1-sentence opener: what impressed you, casual, no analysis]

[1-sentence pitch: role + company + location]

[2 to 3 line company blurb]

{sender_name},
{sender_title}
```

Short, no headers, no bullets.

Good opener patterns:
- "Read what you wrote about [specific project from their profile or post]: [genuine reaction]."
- "Your [specific tool or repo from their GitHub profile] is [honest remark with a concrete detail]."
- "The path from [specific point A on their profile] to [B] is impressive."

Bad opener patterns (never use):
- [their work] + [which is relevant because we also do X]: turns the compliment into a pitch.
- [job title at company] + [therefore X skill]: title-based, not work-based.
- [their work] + [is exactly the kind of thinking we need]: evaluates them for them.
- Long parenthetical explanations: breaks the casual flow.

Pitch line: "We're hiring a [role] at [Company] in [location]. Would you be interested?" Subject line default: "[Role] @ [Company]". Vary the blurb slightly across a batch, never write the same opener twice. No em dashes, no "delve" / "leverage" / "streamline", no filler.

**Drafts.** Shown in the chat by default. Created in the user's email tool only if one is connected AND the user says yes: drafts, never sent. With no email tool, they go in the tracker CSV.

### Tracker

When contacts or outreach were run, write a CSV with one row per candidate:

`name, profile_url, current_title, current_company, location, source_playbook, evidence, work_email, github_url, email_status, draft_subject, draft_status, notes`

`email_status` is one of `found`, `not_found`, `not_requested`. `draft_status` is one of `drafted`, `no_contact`, `skipped`, `not_requested`. Skipped rows carry the reason in `notes` ("active founder, company growing").

---

## COLUMN REFERENCE

The full list of columns with their exact value formats is in `filters-reference.md`, next to this file. Read it before using a column or a value format this skill does not spell out. Only the columns listed there exist. A criterion with no column (gender, age, ethnicity, nationality) is not filterable: say so plainly and run the rest, never invent a column or approximate it with a proxy (first names for gender, graduation year for age).

## UNIVERSAL RULES

- Ask the goal first, confirm scope in one line, then run the playbook, saying what each step is doing.
- **Iterate, never dump round-1 results.** Test on `count: 10`, read the profiles, refine, report what each round caught or dropped.
- **Apply exactly the filters the user asked for.** Explicit constraints are never relaxed to reach a volume.
- **Qualify against the stated job requirements only.** "Why they fit" cites evidence on the row that maps to a requirement in the brief. No inference about personal characteristics, no ranking on anything the brief did not ask for.
- **Sources on every claim.** Evidence comes from a returned field; inference is labeled as inference. Say how fresh the shortlist is (`last_updated`) and offer a live refresh before outreach.
- **Junk filter always**: students and interns for a senior role, acronym-only title matches ("CEO's Office"), people already at the hiring company, geography or seniority mismatches.
- Drafts in an email tool and any external write need an explicit yes. Never send.
- **Delivery, in this order:** (1) a 1 to 2 sentence recap: the brief as interpreted, the filters in plain words, the pool size. No raw filter JSON unless asked. (2) The candidate table, up to 25 rows:

| Name | Current title | Company | Location | Exp | Tenure | Key skills | Contact | Why they fit |
|---|---|---|---|---|---|---|---|---|
| [Marie Durand](profile url) | Senior Backend Engineer | [Payfit](company website) | Paris | 8 yrs | 4 yrs | Python, Django, K8s | not enriched yet | Scaled a payments backend at a fintech: matches stack and seniority |

  Name always links to the profile URL (`links.linkedin`), Company to its website (or its company page URL). Contact shows the enriched email or "not enriched yet". "Why they fit" cites the matched evidence in one short line. Above 25 candidates, write a CSV with the same columns (URLs as their own columns) and keep the top 10 in chat. (3) One line of next steps: more of the pool, contacts for selected rows, outreach drafts, or a filter to tighten or widen.
- If `total` is below the number asked, run every volume-check step before delivering.
- **Rendered output** only on request: nothing truncated, no emojis, a small "Powered by DataForB2B" footer linking to dataforb2b.ai.

## COST CHEAT SHEET

Usage counts in records. Read `records_used` on every response rather than estimating.

| Call | Cost |
|---|---|
| `search_people` / `search_company` | 1 record per row returned; empty result sets free |
| Count query (`count: 1`, read `total`) | 1 record |
| `typeahead` | 0.01 record per suggestion; empty free |
| `enrich_company` | 1 record |
| `enrich_profiles` with `enrich_profile` (on by default) | 1 record per full profile: pass `false` on a contacts-only run |
| `enrich_profiles` with `enrich_work_email` | 1 record per work email found; failures free |
| `enrich_profiles` with `enrich_github` | free |
| `search_jobs` | 0.25 record per posting returned |
| `search_posts` | 3 records per post returned |
| `search_posts` with `include` | 2 records per engager returned: set `engagement_count` deliberately |

Current-plan rates; older accounts keep theirs. New accounts start with 200 free records.

## Tool dependencies

- **DataForB2B connector** (`https://mcp-claude.dataforb2b.ai/mcp`, bundled with this plugin; setup at [docs.dataforb2b.ai/get-started/claude-connector](https://docs.dataforb2b.ai/get-started/claude-connector)): `search_people`, `search_company`, `typeahead`, `search_jobs`, `search_posts`, `enrich_profiles` and `enrich_profile` (opt-in), `enrich_company`.
- **Optional**: an email tool connected by the user, for creating drafts on an explicit yes. Without one, drafts are delivered in chat and in the tracker CSV.
