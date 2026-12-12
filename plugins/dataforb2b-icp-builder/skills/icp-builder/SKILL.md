---
name: icp-builder
description: One-time GTM setup for DataForB2B. Paste one professional profile URL and it is enriched into a persona profile - who you are, what your company sells, your inferred ICP with filter-ready values, your writing voice - saved as config/gtm-config.md and config/persona-profile.md, the files the sales-prospecting and account-research skills read at startup. Use when the user says "build my ICP", "set up my GTM config", "create my persona profile", "onboard me", "get me started", "who should I sell to" with no config yet, or when another GTM skill reports the config is missing.
---

# ICP Builder

One profile URL in, a working GTM config out. This skill enriches the user's own profile and employer, derives an ICP expressed in the exact values the search tools accept, and writes `config/persona-profile.md` + `config/gtm-config.md`: the files **sales-prospecting** and **account-research** read at startup.

Three steps, always in this order:

1. **Stack** (optional, fully skippable): which tools they use.
2. **Persona**: one profile URL, turned into who they are, what they sell, an inferred ICP and their writing voice.
3. **Write the config and hand off.**

**Never interrogate the user.** Do not ask "what do you sell" or "who is your ICP" before enriching. Those answers are derived from the URL, shown back, and corrected by the user. The URL is the entire interview.

Tools used: `enrich_profile`, `enrich_company`, `typeahead`, `search_company` (fallback), `search_posts` (optional, voice only).

---

## Step 0: check for an existing config

If `config/gtm-config.md` or `config/persona-profile.md` already exist in the working directory (or a config block is pasted in the conversation or the project instructions), read them, summarize what is there in two lines, and ask whether to refresh the whole persona or update specific fields.

- Never silently overwrite a config the user already corrected. A field marked `User-confirmed: yes` survives a refresh unless the user names it.
- On a refresh, carry the existing Stack and Customers entries forward unchanged and do not re-ask the stack question unless the user asks to change it.
- Missing files are the normal case: this skill creates them.

## Step 1: welcome + optional stack question

Open with one short welcome line, then ONE optional question: **which tools do you use?** One quick pass through the slots; the user names a tool or says skip. If they skip the whole question, write `none` everywhere and move on.

- **CRM**, or skip
- **Sequencer / outreach tool**, or skip
- **Email**, or skip
- **Calendar**, or skip
- **Call recorder**, or skip
- **Team chat**, or skip

Rules for this step:

- **Never assume the stack from connected tools.** A connected connector is not the user's choice. Ask, or write `none`.
- Every slot is skippable; never pressure or re-ask a declined tool.
- A skipped slot is `none` in the config, and downstream skills run that slot draft-only: drafts and CSV exports instead of pushing to the tool.

## Step 2: profile URL to persona

Ask for one thing: their **profile URL**. Then run three stages. Confirm in one line before spending records ("this uses about 3 records, go?") unless the user already said go.

### Stage 1: the person (1 record)

```json
{"profile_identifier": "https://www.linkedin.com/in/janedoe", "enrich_profile": true}
```

`enrich_profile` with the profile flag only. Leave `enrich_work_email` and `enrich_github` false: contact data adds cost and has no use here.

Read from `profile`:

- `first_name`, `last_name`, `headline`, `location`, `country`
- `summary`: the About section, in the person's own words. This is the first voice sample.
- `experience[0]` (most recent first, check `is_current`): `title`, `start_date` (YYYY-MM, tenure = today minus this), `company.id` (`org_xxx`), `company.name`, and `description`: what the person wrote about their current role, the second voice sample and the best statement of what they actually do
- `links.linkedin` (the profile URL to store) and `last_updated` (when the data was last refreshed: if it is old and the title looks stale, ask the user to confirm their current role)
- `experience[1..5]`: past roles for the one-line background
- `skills`, `languages`, `profile_language`

### Stage 2: the employer (1 record)

```json
{"company_identifier": "org_xxx"}
```

`enrich_company` with `experience[0].company.id`. Read from `company`:

- `name`, `tagline`, `description`: what the company does, in its own words
- `categories` (lowercase niche labels), `industry`
- `size.employees`, `headquarters.country`, `locations`
- `funding.stage`, `funding.last_round_date`, `funding.investors`
- `links` for the website domain

**Company fallback: no `company.id` on the current role.** Resolve the employer first, then enrich by id:

- by name: `typeahead` with `{"type": "company", "q": "<company name>", "limit": 5}` and take `metadata.org_id` of the right match (read the names, same-name companies exist);
- by domain, when the user gives one: `search_company` with `{"filters": {"op":"and","conditions":[{"column":"domain","type":"=","value":"acme.com"}]}, "count": 1}` and take `id`.

If neither resolves, keep the persona from the person data and ask one line: "what does <company> sell?".

### Stage 3: voice and topics (optional)

There is no call that lists a person's own posts from their profile URL, so voice comes from what is already in hand, plus what the user chooses to add:

1. **Always**: the `summary`, the `headline` and the current role's `description` (`experience[0].description`) from stage 1. They are the person's own writing, and they cost nothing more.
2. **Optional, ask once**: "Paste 2 or 3 of your posts, or one post URL, if you want the voice tuned to how you actually write. Skip is fine."
   - Pasted text costs nothing: use it as is.
   - A post URL is read with `search_posts`: `{"platform": "linkedin", "post_url": "<url>"}`, with no `include` (3 records per post). Read `text` on the returned post.
   - Post search is a Signals feature. If it returns `402`, say so in one line and ask for pasted text instead. Do not retry.
3. **Nothing usable** (empty summary and role description, no posts): write `neutral` and move on. A missing voice is never a failed run.

### Derive the persona from the returned data

- **Identity**: name, title, company, tenure (from `start_date`), a one-line background from the past roles.
- **Company and what we sell**: product and category from `description`, `tagline` and `categories`; keywords to monitor from the company description and the user's topics.
- **Voice**: tone and style notes from the actual text: sentence length, first vs third person, jargon level, how they open. Note the language (`profile_language`).
- **Topics they care about**: recurring themes in the summary, the role descriptions and the posts.

### Inferred ICP: label it, and make it filter-ready

Derive the ICP from what the company sells plus who typically buys it. **Always label it `inferred`**: it is a hypothesis for the user to correct, not a fact.

The ICP is written in the exact values the search tools accept, so the downstream skills can filter without re-resolving. A plausible-but-wrong value returns zero rows without an error, so resolve every categorical through `typeahead` (0.01 record per suggestion, keep `limit` at 5) before writing it:

```json
{"type": "category", "q": "fintech", "limit": 5}
{"type": "company_industry", "q": "financial", "limit": 5}
{"type": "title", "q": "head of sales", "limit": 5}
```

`title` returns the common wordings with how many people hold each: use it to pick the role words, not to copy one full title.

What to write, and in which format:

| ICP field | Format | Columns it feeds |
|---|---|---|
| What the targets DO | `category` values (lowercase, niche) resolved via typeahead, plus `=` phrase variants in the targets' own vocabulary when no category fits (at least 5) | company `category`, `keyword` / people `current_company_category`, `current_company_keyword` |
| Value-chain position | one of BUILD (sell the product), DEPLOY (agencies, integrators), USE (run it internally), with the agency categories to exclude for BUILD | `category not_in` |
| Industry (broad) | lowercase for companies ("software development"), Capitalized current taxonomy for people ("Software Development", "Financial Services"; an industry's older name, "Computer Software", matches the same profiles): write both, each resolved through typeahead `company_industry` | company `industry` / people `current_company_industry` |
| Headcount | range strings "1-10","11-50","51-200","201-500","501-1000","1001-5000","5001-10000","10001+" (people side starts at "2-10") | company `employee_count` / people `current_company_size` |
| Geography | countries as an ISO-2 UPPERCASE list (US, FR, GB not UK; no "Europe" value: write the country list). City targets as radius entries, a city and a distance in km (1 to 300): `{"value": "Lyon", "value2": 30}`, with the state or country for a homonym ("Paris, TX"). A region or a country cannot be a radius center | company `country_iso_code`, `city` / people `profile_country`, `profile_location_radius`, `current_job_location_radius` |
| Funding stage | company side: pre_seed_round, seed_round, angel_round, series_a ... series_h, private_equity_round. People side: pre_seed, seed, angel, series_a ... series_h, private_equity. Both spellings of a stage match on either side (`seed` = `seed_round`), so one form per stage is enough. A funding amount floor, when the user gives one, is `current_company_total_funding_usd` on the people side (sum of disclosed rounds) | company `funding_stage_normalized` / people `current_company_funding_stage`, `current_company_total_funding_usd` |
| Buyer titles | role words for `like` (two or three words, never a full title), acronyms of 3 letters or fewer for `regex` with the spelled-out form next to them, level words in a separate group. `like` matches words as written: add feminine or unaccented forms as alternatives when the market's language has them | people `current_title` |
| Account spread | `max_per_company`: how many buyers per account at the front of a list (default 3) | `search_people` parameter |

Two things stay OUT of the ICP by default: `company_type` (more than half of the companies carry the generic "COMPANY" value, so the filter leaves them out; write it only for a public, non-profit or government target) and `current_employment_type` (empty on about half of the profiles).

Inference guide: the user's own employer is evidence of what is sold, never of who buys. Infer buyers from the product ("an email verification API" is bought by growth and RevOps leads at companies that send cold email or fight fake signups), state the reasoning in one line, and let the user correct it. If the description does not make the buyer clear, say so and leave the field for the user rather than guessing.

### Accuracy is non-negotiable

This profile drives every downstream skill; wrong info poisons every list.

- Only write what the returned data supports. If something cannot be confirmed, say so instead of guessing.
- Label every inference (the ICP is always `inferred`).
- **Show the persona back before writing files**: "Here is who I think you are and who I think you sell to. Correct me where I am off." Show identity, what we sell, the ICP in plain words (not the raw values), the BUILD/DEPLOY/USE choice, and the voice in one line. Apply corrections, mark corrected fields as user-confirmed, then write.
- Ask once for customers: "Any customers to list (names or domains)? They power lookalikes. Skip is fine."

## Step 3: write the config files

Write both files in the working directory. `config/persona-profile.md` is the full persona; `config/gtm-config.md` holds the stack, the offer and the filter-ready ICP so every skill finds them in one read.

### `config/persona-profile.md`

```markdown
# Persona Profile
Built by icp-builder on <YYYY-MM-DD>. Read by sales-prospecting and account-research.

## Identity
- Name:
- Title:
- Company: <name> (<domain>, <org_xxx>)
- Tenure: since <YYYY-MM>
- Location: <city>, <ISO-2>
- Profile: <links.linkedin> (data last updated <YYYY-MM-DD>)
- Background: <one line from past roles>

## Company and what we sell
- Product: <one or two lines>
- Category: <categories from the company record>
- Stage and size: <funding stage>, <employees>
- Keywords to monitor: <pain words, competitor names, topics>

## Inferred ICP
Label: inferred from <what the company sells + who typically buys it>. User-confirmed: <yes | no | partly: fields>
- Target companies: <plain words>
- Position: <BUILD | DEPLOY | USE>
- Size:
- Geography:
- Stage:
- Buyers: <who signs>, <who champions>
- Reasoning: <one line>

## Voice
- Language:
- Tone:
- Style notes: <sentence length, person, jargon level, how they open>
- Source: <summary + role description | summary + role description + N posts | neutral>
- Always: no em dashes; never "delve", "leverage" or "streamline"; no filler; write like a colleague.

## Topics they care about
- <from the summary, the role descriptions and the posts>
```

### `config/gtm-config.md`

```markdown
# GTM Config
Built by icp-builder on <YYYY-MM-DD>. Read by sales-prospecting and account-research at startup.

## Stack
- Data provider: dataforb2b
- CRM: <tool> | none
- Sequencer: <tool> | none
- Email: <tool> | none
- Calendar: <tool> | none
- Call recorder: <tool> | none
- Team chat: <tool> | none

`none` = that slot runs draft-only: drafts and CSV exports instead of pushing to the tool.

## What we sell
<one or two lines: capability, who feels the pain>

## ICP (inferred)
User-confirmed: <yes | no | partly: fields>
Position: <BUILD | DEPLOY | USE>

### search_company values
- category (=, one `or` group): ["<value>", "<value>"]
- keyword phrases (=, same `or` group): ["<phrase>", "<phrase>", "<phrase>"]
- category not_in: ["consulting", "it consulting", "web development"]
- industry: ["<lowercase value>"]
- employee_count (in): ["51-200", "201-500"]
- country_iso_code (in): ["FR", "DE", "GB"]
- city (like), only for a city target: ["<city>"]
- funding_stage_normalized (in): ["series_a", "series_b"]
- company_type: not set (generic "COMPANY" on more than half of the companies; add only for public, non-profit or government targets)

### search_people values
- current_company_category (=, one `or` group): ["<value>", "<value>"]
- current_company_keyword phrases (=, same `or` group): ["<phrase>", "<phrase>"]
- current_company_industry: ["<Capitalized value, current taxonomy>"]
- current_company_size (in): ["51-200", "201-500"]
- current_company_funding_stage (in): ["series_a", "series_b"]
- profile_country (in): ["FR", "DE", "GB"]
- profile_location_radius (=), only for a city target: [{"value": "<city>", "value2": 30}]
- max_per_company: 3

## Buyer titles
One `or` group on current_title, AND-ed with the level group when a level is wanted.
- like: ["revenue operations", "sales operations"]
- regex: ["CRO"] (spelled out in like: "chief revenue officer")
- level words (like, separate `or` group): ["head", "director", "vp"]
- Signs: <titles>. Champions: <titles>.

## Customers
none yet. Add names or domains as you close; sales-prospecting uses them for lookalikes, expansion and champion tracking.
- <name> (<domain>)

## Voice
<tone in one line>. No em dashes; never "delve", "leverage" or "streamline"; no filler; write like a colleague.
```

Leave out a line whose value is unknown rather than writing a guess; a missing line means "no preference" to the downstream skills.

### Hosts without a filesystem

When files cannot be written (a chat host with no working directory), output the two configs as two fenced markdown blocks, in full, and say:

> Paste these two blocks into your project instructions (or keep them at hand and paste them at the start of a prospecting chat). sales-prospecting and account-research read a pasted config exactly like the files.

### Hand off

Summarize: stack named vs skipped, the persona in 2 or 3 lines, what was labeled inferred and what the user confirmed. Then:

> You are set up. Try **sales-prospecting** ("build me a list from my ICP") or **account-research** ("research <company>"). Both read this config automatically.

---

## No-data fallback

If the DataForB2B tools are not connected, or enrichment comes back thin (no match, sparse profile, employer not resolved):

- Take 2 or 3 lines from the user instead: name and role, what the company does, who they sell to. That is the whole interview: **never run a long questionnaire.**
- Write both config files from those lines. Voice is `neutral` plus the no-slop rule. The ICP is still labeled `inferred`.
- Without the tools, categorical values cannot be resolved: write the ICP in plain words and add the line `Values not resolved: run typeahead before filtering` under the ICP heading, so downstream skills resolve them on first use.
- If enrichment was partial, keep what was verified, say exactly what could not be inferred, and let the user add a line for just that.

## Costs

Usage counts in records. Every response carries `records_used`: read it rather than estimating.

| Call | Cost |
|---|---|
| `enrich_profile` (profile only) | 1 record |
| `enrich_company` | 1 record |
| `typeahead` | 0.01 record per suggestion; empty results free |
| `search_company` (domain fallback) | 1 record per company returned |
| `search_posts` with `post_url` (optional) | 3 records per post |

A typical full run is about 3 records: 1 for the person, 1 for the employer, well under 1 for five or six typeahead lookups at `limit: 5`. Add 3 records per post URL the user chooses to have read. New accounts start with 200 free records.

## Error handling

- A failed call returns `{"error": <status>, "detail": ...}` instead of data. Check for `error` before reading any field: an unchecked failure looks like an empty profile.
- `enrich_profile` returns an error or no `profile`: confirm the URL with the user (typo, changed slug), retry once with the corrected URL, then use the no-data fallback.
- `402`: no records left, or a feature outside the plan. Relay the detail, offer a plan upgrade (dataforb2b.ai/pricing) or the no-data fallback, and stop paid calls until the user decides.
- `enrich_company` fails: keep the persona from the person data alone, note what is missing, ask one line about what the company sells.
- `typeahead` returns 0 matches: switch type (category vs company_industry), shorten the term, or write the term as a keyword phrase instead. Never loop resolving the same value.
- A failed or skipped post read is not an error: voice comes from the summary, or goes neutral.

## Rules

- **Columns and value formats.** The full list is in `filters-reference.md`, next to this file. Read it before using a column or a value format this skill does not spell out; only the columns listed there exist.

- **Welcome first; one optional stack question; the URL is the entire interview.**
- **Never assume the stack from connected tools.** Ask, or write `none`.
- **Never ask what they sell, their ICP, or their voice before enriching.** Derive, show back, correct. If enrichment is thin, take 2 or 3 lines, never a full interview.
- **Show the persona back** for correction before writing files.
- **Label inferences.** Write `none` for skipped tools. Never invent stack, customers or persona details.
- **Filter-ready or flagged.** Every categorical value in the config is either resolved through typeahead or explicitly flagged as unresolved.
- **No contact enrichment here.** This skill never requests emails.
- **Voice always carries the no-slop rule**: no em dashes; never "delve", "leverage" or "streamline"; no filler; write like a colleague.
- A missing config never blocks anything: this skill creates it, and downstream skills point back here when it is absent.
- **Rendered output.** The config files stay plain markdown: no branding in machine-read files. If the user asks for the persona as a page or a document, nothing is truncated, no emojis, and the footer carries a small "Powered by DataForB2B" line linking to dataforb2b.ai. Never render a page just to render one.

## Common mistakes

1. Opening with "what do you sell?" instead of asking for the URL.
2. Writing ICP values that look right but were never resolved (a `category` that does not exist returns zero rows downstream).
3. Using the user's own employer profile (its size, its country) as the ICP: it describes the seller, not the buyer.
4. Skipping the BUILD/DEPLOY/USE position, which is the main source of off-target lists later.
5. Full titles in the buyer list instead of role words for `like` and acronyms for `regex`.
10. A city written as free text instead of a radius entry (city + km), or a country or region written as a radius center.
11. `company_type` or an employment type written into the ICP by default: both leave out about half of the pool.
6. Overwriting user-confirmed fields on a refresh.
7. Inferring the stack from connected tools.
8. Treating a missing voice sample as a failure, pulling posts without the user choosing to, or ignoring the role description already on the profile.
9. Writing the files before showing the persona back.

## Tool dependencies

- **DataForB2B connector** (`https://mcp-claude.dataforb2b.ai/mcp`, bundled with this plugin; setup at [docs.dataforb2b.ai/get-started/claude-connector](https://docs.dataforb2b.ai/get-started/claude-connector)): `enrich_profile`, `enrich_company`, `typeahead`, `search_company` (fallback), `search_posts` (optional).
- A working directory to write `config/` into. Without one, the skill outputs the two configs as blocks to paste.
