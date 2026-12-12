---
name: account-research
description: Know one company completely with DataForB2B. Opens by asking the GOAL and where the user's own context lives (CRM, call recorder, team chat, email), then routes to 4 modes - account deep-dive and plan, org chart, hiring and stack read with the wedge, competitive battlecard. Every fact carries a source and a date, every inference is labeled. Use for "tell me about <company>", "research this account", "account plan for <company>", "org chart for <company>", "who runs <function> at <company>", "what's their tech stack", "what are they hiring for", "battlecard for <competitor>", "how do we beat <X>".
---

# Account Research

One job: **know a company completely**: what is publicly true (firmographics, funding, growth, leadership, job postings, posts) AND what the user's team already knows (CRM, calls, team chat, email). Most research skips the second half; that is where deals are won.

**Always open with the goal menu**, unless the request already names a mode (then confirm it in one line). Run that mode's recipe exactly, gotchas included.

## Step 0: context intake (never blocks)

1. **Config backbone.** If `config/gtm-config.md` or `config/persona-profile.md` exist in the working directory (or were pasted in the conversation or the project instructions), read them for what the user sells, the ICP, buyer titles and the customer list. If there is none, ask 1 or 2 quick questions inline ("What do you sell, and who is your buyer?") or point at the **icp-builder** skill. A missing config never blocks a run.
2. **Ask where the context lives** (once per session): "Which of these do you have connected: a CRM, a call recorder, team chat, email?" Use ONLY what is connected, read-only. With nothing connected, say the deliverable is external-only.
3. Ask the goal and which company. Confirm the ask in one line before spending records.

---

## THE GOAL MENU (show this first)

1. **Account deep-dive and plan**: "everything about one target, and how to attack it"
2. **Org chart**: "who runs it, and who sits under whom" (follow `orgchart-playbook.md` in this folder)
3. **Hiring and stack read**: "what they run today, what they are investing in, and our opening"
4. **Competitive battlecard**: "how do we beat <competitor>"

---

## HOW EVERY SEARCH RUNS (ground rules)

`search_people` and `search_company` take a filter group; the other tools take plain parameters. Every column and value format is in `filters-reference.md`, next to this file: read it before using a column this skill does not spell out.

- **Result size.** A full profile row is about 9,000 characters. Read samples with `count: 10`, and pull a longer list page by page (`count` 10 to 25, then `offset`), keeping from each page only the fields the answer needs.
- **Filter shape.** A condition is `{"column": ..., "type": <operator>, "value": ..., "value2": <for between, and the km radius on the radius columns>}`. A group is `{"op": "and"|"or", "conditions": [...]}` and groups nest. There is no `not` group: exclusions go through `!=`, `not_in`, `not_like`.
- **Same-column alternatives go in ONE `or` group**, AND-ed with the rest.
- **`=` on text is an EXACT PHRASE**; **`like` matches ALL the words ANYWHERE** (right for titles, noisy on long text with common words); **`regex` adds word boundaries** and is required for title acronyms of 3 letters or fewer (`like` "VP" matches "VPS"), with the value as RAW TEXT: `{"type":"regex","value":"CEO"}`, never `\bCEO\b`. **`in` / `not_in` take a JSON array**, never a comma-separated string.
- **Resolve the company first, once.** Cheapest path that fits: (a) a domain: `search_company` with `{"column":"domain","type":"=","value":"acme.com"}` (bare domain, 1 record); (b) a name: `typeahead` type=company, which returns the `org_xxx` id in `metadata.org_id` (0.01 record per suggestion), confirming with the user when several same-name companies come back; (c) a company page URL, a `universal_name` slug or an `org_xxx` id: `enrich_company` directly (1 record).
- **Then search by id, never by name.** `current_company_id` / `past_company_id` with the `org_xxx` id; `company_ids` on `search_jobs`. `current_company` with `=` matches only the exact name written on the profile, and same-name companies leak in.
- **`rank_query` orders, filters define.** Keep it to a line of key terms, in the language of the profiles; seniority and exclusions stay in filters.
- **Counts.** A count query is any search with `count: 1`: read `total`, pay 1 record. On `search_jobs` and `search_posts`, `total` is a lower bound while `has_next` is true: say "at least".
- **Zero results is not "no matches".** Test each condition alone with `count: 1` and fix the one that empties the set.
- **Tenure takes decimals for months.** `years_at_current_company < 0.5` = joined in the last 6 months. `experience[0].start_date` (YYYY-MM) on the row confirms it.
- **Past-job filters apply to the SAME past position.** In an `and` group, `past_company_id`, `past_title`, `past_job_description` and `past_job_end_year` describe one position. `past_company_id` already means "ex-employee": people currently at that company are excluded by the filter itself.
- **Text the person wrote is searchable.** `summary` (the About section), `current_job_description` and `past_job_description` are full-text. Projects, tools and vendors live there, not in the headline. Not every role has a description: OR the same terms on `summary`.
- **Cities go through the radius columns.** `{"column":"current_job_location_radius","type":"=","value":"Berlin","value2":40}` covers the city, its suburbs and metro area (`value2` = km, 1 to 300); `profile_location_radius` does the same on where people live.
- **Null is unknown, not zero.** Null growth or funding is written "n/a", never "flat" or "unfunded". `company_type` is the generic "COMPANY" on more than half of the companies: do not read "private" or "public" into it.
- **Errors.** A failed call returns `{"error": <status>, "detail": ...}` instead of rows. `402` means no records left, or a feature outside the plan (`search_posts` and `search_jobs` are Signals features, included from the Growth plan): relay the message, offer the cheaper path or a plan upgrade (dataforb2b.ai/pricing), and stop paid calls until the user decides. `400` means a value outside the closed list: fix it, do not retry as-is.

---

## MODES

### Mode 1: account deep-dive and plan

#### A. External sweep

**1. Resolve and read the company.** When only a domain is known:

```json
{"filters": {"op":"and","conditions":[
  {"column":"domain","type":"=","value":"acme.com"}
]}, "count": 5}
```

The row already carries what the plan needs: `description`, `industry`, `categories`, `founded_year`, `size.employees`, `headquarters` and `locations`, `growth.percent_6m` / `percent_12m`, `funding` (`stage`, `last_round_amount`, `last_round_date`, `rounds`, `investors`), `signals.actively_hiring`. If a domain returns several companies, keep the one with the largest `size.employees` and say so. Call `enrich_company` only when the row is thin (no funding rounds, no offices) or the user wants fresh data.

**2. Open roles = pains and investment areas.** Live postings by employer id, newest first, titles only:

```json
{"platform":"linkedin","company_ids":"org_xxx","date_posted":"past_month","count":25}
```

Group the returned `title` and `job_function` values into role families and say what the shape implies: 20 open data engineer roles is a data problem; a first security lead is about to buy security tooling. Any number in the plan ("9 of 19 engineering roles mention data pipelines") is counted on returned postings, with the date of the pull.

**3. What they talk about.** Post search needs a keyword: the company name, or the topic the user sells into, restricted to the company's people with `author_company`. Quote the cost first (3 records per post):

```json
{"platform":"linkedin","keyword":"Acme","author_company":"Acme","date_posted":"past_month",
 "sort_by":"date_posted","count":10}
```

`from_organization` takes a numeric organization id that company rows do not carry: use it only when the user supplies it. Keep the posts that state a priority, a launch, a hire or a pain; ignore job ads and reshares.

**4. Leadership snapshot** in the function the user sells to:

```json
{"filters": {"op":"and","conditions":[
  {"column":"current_company_id","type":"=","value":"org_xxx"},
  {"op":"or","conditions":[
    {"column":"current_title","type":"like","value":"chief"},
    {"column":"current_title","type":"regex","value":"VP"},
    {"column":"current_title","type":"like","value":"vice president"},
    {"column":"current_title","type":"like","value":"head"},
    {"column":"current_title","type":"like","value":"director"}
  ]},
  {"op":"or","conditions":[
    {"column":"current_title","type":"like","value":"data"},
    {"column":"current_title","type":"like","value":"engineering"},
    {"column":"current_title","type":"like","value":"platform"}
  ]}
]},
 "rank_query": "leader of the data platform or engineering organization",
 "count": 25}
```

A leader who joined in the last 6 months is the best timing signal on the account: read `experience[0].start_date` on these rows, or add `{"column":"years_at_current_company","type":"<","value":0.5}` to the filter. Drop advisors, investors, board members and acronym-only matches ("CEO's Office"). Profile links are `links.linkedin`; `last_updated` says how fresh each row is.

**5. What the team says it works on.** Scope by the company id and search the employees' own text for the user's domain, their competitors and the tools that matter (OR the two columns, one `or` group per term family):

```json
{"filters": {"op":"and","conditions":[
  {"column":"current_company_id","type":"=","value":"org_xxx"},
  {"op":"or","conditions":[
    {"column":"current_job_description","type":"like","value":"Snowflake"},
    {"column":"summary","type":"like","value":"Snowflake"},
    {"column":"current_job_description","type":"=","value":"data quality"},
    {"column":"summary","type":"=","value":"data quality"}
  ]}
]}, "count": 25}
```

Quote the sentence and the person's title. This evidence is tagged `employee-stated` (one person's wording, dated by the row's `last_updated`), never presented as a company statement.

**6. Where the teams sit** (when territory or an on-site visit matters). One count query per hub:

```json
{"filters": {"op":"and","conditions":[
  {"column":"current_company_id","type":"=","value":"org_xxx"},
  {"column":"current_job_location_radius","type":"=","value":"Berlin","value2":40}
]}, "count": 1}
```

**7. Who left recently.** Former employees are a risk read (a wave of departures in one function) and a warm path (an ex-insider who will talk):

```json
{"filters": {"op":"and","conditions":[
  {"column":"past_company_id","type":"=","value":"org_xxx"},
  {"column":"past_job_end_year","type":">=","value":2026},
  {"op":"or","conditions":[
    {"column":"past_title","type":"like","value":"data"},
    {"column":"past_title","type":"like","value":"engineering"}
  ]}
]}, "count": 25}
```

Departures are stated as counts with the pull date ("at least 9 data and engineering people left since January 2026"), never with a reason: the data shows that people left and when, not why.

**8. News (optional).** If the host has its own web search, run 1 to 3 queries for the last 90 days (funding, launches, exec moves, layoffs) and cite each URL with its date. Otherwise say the plan carries no press sweep.

#### B. Internal sweep (use whatever is connected, read-only)

- **CRM**: past and open deals, known contacts, notes, why past deals died
- **Call recorder**: their words, objections, promises
- **Team chat**: internal chatter on the account, warm intros, who knows them
- **Email**: past threads with their domain

Summarize as "our history with them": who we know, what was said, where it stalled.

#### C. The ACCOUNT PLAN (the deliverable)

- **One-line read**: what they do, where they are going, why now
- **Signals**: size and growth, last round, hiring shape, new leaders, recent departures. Each with its source and date
- **Data freshness**: the pull date, and the oldest `last_updated` among the people named
- **Why we win here**: their pains, each evidenced by a posting, a post, an employee-stated line or a company field, mapped to what the user sells
- **Who to talk to**: champion and economic-buyer hypotheses with profile links (labeled hypotheses), or run the org chart mode
- **Our history**: relationships and past context from B, or "external-only"
- **Entry play**: first move, warm path if any (former employees, known contacts), the opener angle
- **Risks**: incumbent, timing, past failed deal
- **Next steps**: dated, over 90 days

Offer: the org chart, or work emails for the people named (cost quoted first).

### Mode 2: org chart

Follow `orgchart-playbook.md` in this folder EXACTLY: size-branch the pull, read every title by hand, label every reporting line as inferred, deliver an indented text tree (standalone HTML only when asked).

### Mode 3: hiring and stack read, with the wedge

**Job postings are the ground truth.** A tool named in a live posting is a tool the company runs or is adopting. There is no technographic field: every stack item comes from a posting, an employee's own profile text, a post or the company's description.

1. **Resolve the company** to its `org_xxx` id.
2. **Pull the postings with descriptions** (slower: keep `count` at 25 or under and quote it):

```json
{"platform":"linkedin","company_ids":"org_xxx","fetch_description":true,"count":25}
```

3. **Probe named tools** the user cares about (their product, competitors, complements). One call per tool:

```json
{"platform":"linkedin","company_ids":"org_xxx","keyword":"Snowflake","fetch_description":true,"count":5}
```

   Keyword search is not an exact-token match: a short or common name ("dbt", "Ramp", "Notion") returns postings that do not name the tool. Read each `description` and count only the postings where the name appears as the tool.
4. **Employee-stated evidence** (available on every plan): the Mode 1 step 5 search, one `or` group per tool. A tool named by three engineers in their current role is strong evidence even with no posting. `past_job_description` with `past_company_id` shows what the company used before (label it "past").
5. **Round out**: the company's `description` and `categories`, and posts by its people on the topic (Mode 1 step 3).
6. **Classify each item against what the user sells**: **incumbent competitor** (displacement play: name the switching cost), **complement** (integrate, land alongside), **gap** (greenfield).
7. **Output**: a stack map with a confidence tag per item: `posting-confirmed` (named in a live posting: cite its title, URL and date), `employee-stated` (named in a current employee's role description or About section: cite the title, how many people name it and the row's `last_updated`) or `inferred` (category, description or post signal: say which). Never present an `inferred` item as fact. Then the hiring shape (role families, seniority, locations, freshness). Then **THE WEDGE**: the one specific opening, phrased as an opener the rep could say out loud.

Without Signals (`search_jobs` returns 402), the read still runs: the company-side `job_title` filter says whether they hire a role, and step 4 carries the stack. Say the stack map has no posting evidence.

Gotcha: `company_ids` is honored on the "linkedin" job platform only. On "indeed", `company_name` is an approximate search keyword: extra coverage, never a strict employer filter.

### Mode 4: competitive battlecard

1. **Profile the competitor** with the Mode 1 external sweep run on the competitor: company row (size, growth, funding posture), postings (hiring = roadmap), posts by their people in the last month (their messaging, in their own words), new leaders, recent departures and what their people say they build. When one people call spans the competitor and its peers (`current_company_id in [ids]`), add `"max_per_company": 10` so the largest one does not fill the page.
2. **The market's voice** (optional, cost quoted): `search_posts` on the competitor's name, without `author_company`. Pull engagers only on the 2 or 3 posts worth it.

```json
{"platform":"linkedin","keyword":"<competitor name>","date_posted":"past_month","match":"strict","count":10}
```

3. **The battlecard**:
   - Their ICP and strengths. **Be honest: pretending they are weak gets reps killed**
   - Their gaps against the user's differentiation
   - Landmine discovery questions: questions the prospect can ask the competitor that expose the gaps
   - Top 3 objections the rep will hear, with responses
   - Traps to avoid: claims of theirs that cannot be beaten head-on
4. **Last-90-days rule**: every messaging or momentum claim comes from a post or a posting dated inside the last 90 days, or is flagged as possibly stale. Pricing, packaging and customer names are not in the data: take them from the user or the host's web search, never invent them.
5. For a live deal: mark which differentiators matter for THIS prospect's stated pains (from the internal sweep or the user).

---

## RULES

- **Internal context is half the job.** Always ask what is connected and sweep it. Research never writes to a connected system.
- **Facts get sources** (the returned field, the posting or post URL, the person's profile, the call, the CRM note) and a date. **Inference is labeled as inference**: reporting lines, champion hypotheses, stack items named in no posting and by no employee.
- **Costs are real.** State the expected spend before post, engager and posting pulls and people pulls over 50 rows: "25 postings = about 6 records, go?".
- **Contacts on request only.** Work emails for the people named run through ONE `enrich_profiles` call (`enrich_work_email: true`, `enrich_profile: false`) after quoting the ceiling and getting a yes. Failed profiles return an `error` and cost nothing.
- **Freshness.** Cached data can lag reality: state how fresh the people data is (`last_updated`) in every deliverable and offer a live refresh for the few rows that matter.
- **Any text you draft**: no em dashes, no "delve" / "leverage" / "streamline", no filler. If there is nothing real to say, cut the section.
- **Rendered output.** Chat-native by default. If the user asks for a page or a document, nothing is truncated (say "showing 40 of 112 leaders" when capped), no emojis, and the footer carries a small "Powered by DataForB2B" line linking to dataforb2b.ai.
- **Handoff (always offer):** lookalikes of this account with **sales-prospecting**; no ICP defined yet: **icp-builder**; first touch: a CSV of the named people for the sequencer.

## COST CHEAT SHEET

Usage counts in records. Every response carries `records_used`: read it rather than estimating.

| Call | Cost |
|---|---|
| `search_people` / `search_company` | 1 record per row returned; empty result sets free |
| Count query (`count: 1`, read `total`) | 1 record |
| `typeahead` | 0.01 record per suggestion; empty free |
| `enrich_company` | 1 record |
| `enrich_profiles` with `enrich_work_email` | 1 record per work email found; failures free. Pass `enrich_profile: false`: the full profile is on by default and bills 1 record per profile |
| `search_jobs` | 0.25 record per job posting returned (Signals, from the Growth plan) |
| `search_posts` | 3 records per post returned (Signals, from the Growth plan) |
| `search_posts` with `include` | 2 records per reaction or comment returned: set `engagement_count` deliberately |

Accounts created before October 24, 2026 keep their previous rates. A typical account plan (25 postings, 10 posts, 25 leaders, 25 employee-stated rows, 25 departures) is about 115 records; about 85 without the post pull.

## Tool dependencies

- **DataForB2B connector** (`https://mcp-claude.dataforb2b.ai/mcp`, bundled with this plugin; setup at [docs.dataforb2b.ai/get-started/claude-connector](https://docs.dataforb2b.ai/get-started/claude-connector)): `search_company`, `enrich_company`, `search_people`, `search_jobs`, `search_posts`, `typeahead`, `enrich_profiles` (opt-in).
- **Optional**: the user's CRM, call recorder, team chat and email (read-only, internal sweep), and the host's web search (news, pricing). The skill runs without them and says what is missing.
