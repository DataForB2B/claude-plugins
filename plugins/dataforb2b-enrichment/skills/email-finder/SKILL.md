---
name: email-finder
description: Email finder and lead enrichment for DataForB2B, in two directions. Person to work email - turn a list of profile URLs or names (with or without company) into work emails, through identity resolution, a verification gate, a quoted cost ceiling and one bulk enrichment call. Email to person - turn a list of work email addresses into the people behind them. Handles CSVs, unresolved rows, progress saving and resume. Use for "find emails for these people", "email finder", "enrich this list", "enrich these leads", "get work emails", "enrich these profile URLs", "who are these people", "reverse email lookup", "email to profile", or when the user pastes or uploads a list of names, profile URLs or email addresses and wants work emails.
---

# Email Finder

Two directions, one skill:

1. **Person to work email** (the main one): a list of people in, their work emails out (GitHub profiles on request).
2. **Email to person**: a list of email addresses in, the matching people out.

This skill returns work emails only. Personal emails and phone numbers are not available through this connector: say so when asked, never substitute a guess.

Both run the same discipline: resolve the identity first, verify it, quote the cost, then pay for contacts. A contact attached to the wrong person is worse than no contact. Every rule below comes from a real failure: follow the phases in order.

Tools used: `enrich_profiles` (core), `find_work_email`, `enrich_profile`, `search_people`, `search_company`, `typeahead`.

## Step 0: context (never blocks)

- If `config/gtm-config.md` or `config/persona-profile.md` exist in the working directory, read them: they give the user's ICP and buyer titles, which helps the title check in Phase 2.
- If there is none, the intake questions in Phase 0 are enough. A missing config never blocks a run.
- Confirm the ask in one line before spending records.

---

## HOW EVERY CALL RUNS (ground rules)

- **Columns and value formats.** The full list is in `filters-reference.md`, next to this file. Read it before using a column or a value format this skill does not spell out; only the columns listed there exist.

- **Filter shape.** A condition is `{"column": ..., "type": <operator>, "value": ..., "value2": <only for between and the radius columns>}`. A group is `{"op": "and"|"or", "conditions": [...]}` and groups nest. The group `op` is `and` or `or` only; exclusions go through `!=`, `not_in` and `not_like`, which every people text column takes.
- **Same-column alternatives go in ONE `or` group**, AND-ed with the rest.
- **`=` on text is an EXACT PHRASE** (words adjacent, in order). **`like` matches ALL the words ANYWHERE** in the field.
- **`in` / `not_in` take a JSON array** (`["stripe.com","adyen.com"]`), never a comma-separated string.
- **One precise company = its id.** `current_company_id` / `past_company_id` with the `org_xxx` id. `current_company` with `=` matches the exact name written on the profile ("McKinsey & Company", not "McKinsey"), so a name typed from memory often matches nothing. Employers without a company page (small businesses, the self-employed) have no id: reach them by name with `like`.
- **Past-job filters apply to the SAME past position.** In an `and` group, `past_title`, `past_company_id`, `past_job_start_year` and `past_job_end_year` describe one position: `past_company_id` = X with `past_job_end_year >= 2025` means "left X in 2025 or later".
- **Cities go through the radius columns.** `{"column":"profile_location_radius","type":"=","value":"Lyon","value2":30}` returns people living in the city, its suburbs and metro area (`value` = a city in any common spelling, with its state or country for homonyms: "Paris, TX"; `value2` = km, 1 to 300). A region or a country as the center returns 400: use `profile_country` for those.
- **A user-given list of companies resolves in one call**: `search_company` with `{"column":"domain","type":"in","value":["stripe.com","adyen.com"]}` (bare domains, up to 100 per page, 1 record per company found). Names go through `typeahead` type=company, one each (returns the `org_xxx` id in `metadata.org_id`).
- **Filter names differ from response paths.** The company id is `id` (`org_xxx`) on every company row, and `experience[].company.id` on every profile row. The profile id is `id` (`prof_xxx`), the profile URL is `links.linkedin`, and `last_updated` says when the row was last refreshed.
- **A profile identifier is any of**: a profile URL (the `links.linkedin` value of a search row), a public id slug (`john-doe`), or a `prof_xxx` id (the most reliable, taken from the row's `id`). All three work in `enrich_profile` and `enrich_profiles`.
- **Zero results is not "no matches".** Drop one condition at a time (company first, then first name) and look at what comes back before declaring a person unfindable.
- **Keep `enrich_live` false** on searches. Cached data is fast and enough to confirm an identity.
- **Errors.** A failed call returns `{"error": <status>, "detail": ...}` instead of rows. `402` means no records left: relay the message, offer the cheaper path (a smaller shortlist) or a plan upgrade (dataforb2b.ai/pricing), and stop paid calls until the user decides.

---

## DIRECTION A: PERSON TO WORK EMAIL

### Phase 0: parse the input

Read the list (CSV, spreadsheet, pasted text). Keep the user's original row order and any id column: the output must join back to their file.

Classify every row into one of three classes:

| Class | What the row has | Path |
|---|---|---|
| **URL** | a profile URL, public id slug or `prof_xxx` id | straight to Phase 3 |
| **NAME+COMPANY** | a name plus a company name or domain | Phase 1, then Phase 2 |
| **NAME ONLY** | a name and nothing else | Phase 1 name-only path, never auto-accepted |

Normalize profile URLs (strip tracking parameters and trailing slashes) and deduplicate before counting. Report the split in one line: "212 rows: 140 with a profile URL, 61 with name and company, 11 with a name only".

The output is each person's work email. Offer the GitHub profile (free) when the list is engineers.

### Phase 1: resolve identities (rows without a profile URL)

**Step 1: resolve the companies, once for the whole list.** Collect the distinct companies from the NAME+COMPANY rows.

Domains resolve in one call:

```json
{"filters": {"op":"and","conditions":[
  {"column":"domain","type":"in","value":["stripe.com","adyen.com","checkout.com"]}
]}, "count": 100}
```

Company names go through `typeahead`, one per name:

```json
{"type": "company", "q": "Checkout.com", "limit": 5}
```

Take the suggestion whose name matches the row. When two plausible companies share the name, keep both ids and let Phase 2 decide on the person. Always resolve to the id: `current_company` with `=` only matches the exact name as written on the profile, so the name from a spreadsheet often matches nothing.

A company that does not resolve is either a small employer without a company page or a typo. Try it once by name, `{"column":"current_company","type":"like","value":"<distinctive words of the name>"}` in place of the id in step 2, and treat any hit as AMBIGUOUS at best (no id to check the employer against). If that returns nothing, the row goes to the name-only path, flagged "company not found".

**Step 2: find the person at that company.** One `search_people` per row:

```json
{"filters": {"op":"and","conditions":[
  {"column":"first_name","type":"=","value":"Jane"},
  {"column":"last_name","type":"=","value":"Smith"},
  {"column":"current_company_id","type":"=","value":"org_aaa"}
]}, "count": 5}
```

**Step 3: fall back for people who moved.** If step 2 returns nothing, the list is probably older than the person's last job change. Look for them as an alumnus:

```json
{"filters": {"op":"and","conditions":[
  {"column":"first_name","type":"=","value":"Jane"},
  {"column":"last_name","type":"=","value":"Smith"},
  {"column":"past_company_id","type":"=","value":"org_aaa"},
  {"column":"past_job_end_year","type":">=","value":2024}
]}, "count": 5}
```

`past_company_id` already leaves out people still employed at that company, and the two `past_*` conditions describe the same position: "left this company in 2024 or later". Set the year to the age of the list, or drop the condition when the list is old. A hit here is a real finding: the person left. Carry "moved to <new company>" on the row, and tell the user the work email will be the NEW employer's.

**Step 4: loosen the name, never the company.** Still nothing: retry with `last_name` only plus the company id (nicknames and middle names break first names: Bob / Robert, Kate / Katherine), then read the returned first names. Composite and accented last names are stored as written: try the other spelling ("Müller" / "Muller", "de la Cruz" / "Cruz") in an `or` group.

**Name-only path.** `first_name` + `last_name`, plus whatever else the row carries: a country in `profile_country`, a city in `profile_location_radius` (`"value": "Lyon", "value2": 30`, with the state or country for a homonym city), a title in `current_title` with `like`, a school in `school`. The same city condition separates two homonyms at one company in step 2. Read `total`: a common name returns hundreds of people. This path produces candidates for the user to pick from, not matches.

### Phase 2: verification gate (before paying for any contact)

Every candidate from Phase 1 passes this gate. Rows that came with a profile URL skip it: the user named the person.

A candidate is **ACCEPTED** only when all three hold:

1. **Name match.** First and last name on the profile equal the row's, allowing case, accents, a known nickname, or a middle name. A different last name is a fail, whatever else matches.
2. **Employer match.** The row's company is on the profile: as the current job (`experience[0].company.id` equals the resolved `org_xxx`), or as a past job when found through the fallback (then the row is marked "moved").
3. **Title plausibility.** When the row carries a title or a function, the profile's title is in the same family. A "VP Sales" row matching an intern with the same name at the same company is a fail.

Read `last_updated` on the candidate: a row refreshed long ago may show an employer the person has left, which is a soft doubt, not a fail.

Outcomes:

| Outcome | When | What happens |
|---|---|---|
| **ACCEPTED** | exactly one candidate passes all three | goes to Phase 3 |
| **AMBIGUOUS** | two or more candidates pass, or one passes with a soft doubt (nickname, title mismatch) | shown to the user with the candidates side by side; never guessed |
| **UNRESOLVED** | no candidate passes | kept in the output with the reason; never dropped |

Hard rules:
- **A name-only row with several candidates is never auto-accepted.** Show up to 5 candidates (name, title, company, location, profile URL) and let the user pick.
- **A name-only row with exactly one candidate is still AMBIGUOUS** unless something else on the row confirms it (city, title, country). One result for a name proves the name is rare here, not that it is the right person.
- **No company, no employer check.** Do not accept a NAME+COMPANY row whose company did not resolve on the strength of the name alone.
- Never pick the "most senior" or "most followed" candidate as a tiebreak.

Report the gate result before moving on: "61 rows resolved: 49 accepted, 7 ambiguous (listed below), 5 unresolved".

### Phase 3: quote the cost ceiling and get a yes

Contacts are billed when found, so the ceiling is the worst case. State it, then wait:

"189 people. Work emails: at most 189 records. Go?"

- Work email: 1 record, only when found.
- GitHub profile: free.
- **The full profile object costs 1 record per profile, and the `enrich_profile` flag is on by default in the tool.** For a contacts-only run, pass `enrich_profile: false`. Turn it on only when the user also wants title, company and history refreshed.
- Accounts created before October 24, 2026 keep their previous rates: `records_used` on the response is the reference.
- Offer the cheaper cut when the ceiling is high: accepted rows only, or the priority rows first.

No enrichment call runs before an explicit yes.

### Phase 4: enrich in bulk

ONE `enrich_profiles` call per 100 identifiers (profiles are enriched concurrently server-side), never `enrich_profile` in a loop:

```json
{"profile_identifiers": ["prof_abc123", "https://www.linkedin.com/in/jane-smith", "john-roe"],
 "enrich_profile": false,
 "enrich_work_email": true,
 "enrich_github": false}
```

- The response is `results`: one object per input identifier, carrying the requested fields (`work_email`, `git_profile`, `profile`) or an `error`.
- A profile that fails returns an `error` and costs nothing. A field that comes back empty was not found and costs nothing.
- Send batches of 100 one after the other, and tell the user a large list takes minutes.
- One person only: `find_work_email` with the profile identifier returns the work email alone.
- Retry a batch that failed as a whole once. Retry individual `error` rows once at the end, in one call. After that they are reported as failed.
- Map results back to input rows by identifier, not by position, and save progress after every batch.
- The work email is looked for on the domains of the profile's current companies. The REST endpoint (`POST /enrich/profile`) also takes a `company_domain` to try first, for a user who starts from a CRM record with a known domain; the chat tools do not expose it. Mention it only when a known domain keeps returning nothing.

### Phase 5: output

**CSV**, the user's original columns first, then:

| Column | Content |
|---|---|
| `match_status` | `url_provided`, `accepted`, `accepted_moved`, `ambiguous`, `unresolved`, `enrich_failed` |
| `match_note` | the reason for anything not accepted ("2 candidates at Acme", "company not found", "moved to Globex") |
| `profile_url` | the resolved profile (`links.linkedin`) |
| `profile_last_updated` | `last_updated` of the matched row |
| `resolved_name`, `resolved_title`, `resolved_company` | what the profile says, so the user can eyeball the match |
| `work_email`, `github_url` | `github_url` only when requested; empty when not found |

Up to 25 rows also go in a chat table; above that, the CSV plus the top 10.

**Summary**, always:

```
Input rows:            212
  with profile URL:    140
  resolved by search:   49   (4 of them moved to a new company)
  ambiguous:             7   (need your pick)
  unresolved:            5
Enriched:              189
  work email found:    151
  not found:            36
  failed:                2
Records used:          151
```

Report counts from the actual responses and `records_used`, never an expected coverage rate. Then one line of next steps: resolve the ambiguous rows, or retry the unresolved with more context.

### Progress saving and resume (lists over 100 rows)

Write a progress file next to the output after every phase and every enrichment batch:

```json
{
  "input_file": "contacts.csv",
  "contact_types": ["work_email"],
  "approved_ceiling": {"records": 189},
  "companies": {"stripe.com": "org_aaa", "Checkout.com": "org_bbb"},
  "rows": {
    "17": {"class": "NAME+COMPANY", "status": "accepted", "identifier": "prof_abc123", "note": ""},
    "18": {"class": "NAME ONLY", "status": "ambiguous", "candidates": ["prof_x", "prof_y"], "note": "2 candidates"}
  },
  "enriched": {"prof_abc123": {"work_email": "jane@acme.com"}},
  "batches_done": 1,
  "records_used": 97
}
```

Resume logic: if the progress file exists, load it, say where the run stopped, and continue from the first row without a status or the first identifier missing from `enriched`. Never re-enrich an identifier already in `enriched`: found contacts are billed again. The approved ceiling carries over.

---

## DIRECTION B: EMAIL TO PERSON

Input: a list of email addresses. Classify each one first:

- **Work email**: a company domain. Resolvable.
- **Personal email** (gmail.com, outlook.com, yahoo.com, icloud.com, proton.me and the like): there is no company to anchor on and no personal-email lookup here. Mark these `unsupported_personal` up front and say so, rather than guessing from the prefix.
- **Role address** (info@, sales@, contact@, support@): not a person. Mark `role_address`.

Two paths for work emails. Offer the REST path when the user can run a request; otherwise use the connector path.

### Path 1: the reverse-email endpoint (REST, optional)

A REST endpoint, not a chat tool. It resolves the email's domain to exactly one company, then matches the local part to a person there. Print the request; the user runs it with their own API key. Never ask them to paste the key in the chat.

```bash
curl -X POST https://api.dataforb2b.ai/enrich/reverse-email \
  -H "api_key: YOUR_API_KEY" \
  -H "content-type: application/json" \
  -d '{"email": "jane.doe@acme.com"}'
```

- One email per request. Returns `profile` (same shape as a profile enrichment), `match_method` and `credits_used`.
- `match_method` is `known_email` when the address is already on record for that person, `email_pattern` when it is exactly one of the addresses built from the name of a single person currently at the company, or `former_employee` when nobody current matches and a single former employee does. Carry it on the output row: a `former_employee` match deserves a human glance.
- The matched profile is refreshed live and must confirm the company, otherwise the endpoint answers `404`. `404` also covers "no company for this domain" and "no confirmed person". A `404` costs nothing.
- Cost: 1 record per email resolved.

A second REST endpoint checks whether an address is deliverable, useful before sending to a list the user already owns:

```bash
curl -X POST https://api.dataforb2b.ai/enrich/verify-email \
  -H "api_key: YOUR_API_KEY" \
  -H "content-type: application/json" \
  -d '{"email": "jane.doe@acme.com"}'
```

It returns `status` (`deliverable`, `undeliverable`, `risky` for catch-all domains that cannot be confirmed, `unknown`, `invalid` for bad syntax), `is_deliverable`, `is_catch_all`, `mail_provider` and `reason`. Cost: 1 record per conclusive verdict (`deliverable`, `undeliverable`, `risky`); `unknown` and `invalid` are free.

### Path 2: the connector path

**Step 1: company from the domain.** Deduplicate the domains first (50 emails at one company = one lookup), then resolve them in one call (`domain in [...]`, as in Direction A), or one at a time:

```json
{"filters": {"op":"and","conditions":[
  {"column":"domain","type":"=","value":"acme.com"}
]}, "count": 5}
```

**For a work email, no company means no match.** If the domain does not resolve, the email is `unresolved`: there is nothing to verify a name against.

**Step 2: name tokens from the prefix.** Split the local part on `.`, `_` and `-`, drop digits and single letters:

```
jane.doe@acme.com        -> ["jane", "doe"]
doe_jane@acme.com        -> ["doe", "jane"]      (order unknown: try both)
j.doe@acme.com           -> ["doe"]              (initial + last name)
jdoe@acme.com            -> ["jdoe"]             (try last_name "doe")
jane@acme.com            -> ["jane"]             (first name only)
```

**Step 3: search by last name at the company.**

```json
{"filters": {"op":"and","conditions":[
  {"column":"last_name","type":"=","value":"Doe"},
  {"column":"current_company_id","type":"=","value":"org_aaa"}
]}, "count": 10}
```

With two tokens and no hit, swap them (the other token as `last_name`). With a first name only, search `first_name` + `current_company_id` and expect several people.

**Step 4: the gate, with a strict name rule.** A candidate is accepted only when:

1. **Every name token from the prefix appears in the profile name.** Two tokens: both the first and the last name match. Initial + last name: the last name matches and the first name starts with the initial. A similar-looking name is a fail ("zacharin" does not match "Zacharie").
2. **The profile's current company is the resolved company** (`experience[0].company.id`).
3. **Exactly one candidate passes.** Two "J. Doe" at the same company is `ambiguous`: list them.

A first-name-only or single-token prefix is accepted only if the company has exactly one person with that name AND the token is not a common first name; otherwise `ambiguous`. A right-company, wrong-name candidate is never accepted because the company matched.

**Output**: `email`, `match_status` (`matched`, `ambiguous`, `unresolved`, `unsupported_personal`, `role_address`), `match_method` (the endpoint's value, or `name_search` on the connector path), name, title, company, profile URL, and the same summary block as Direction A.

---

## UNIVERSAL RULES

- **Identity before contact.** Never enrich a row that has not passed the gate or been confirmed by the user.
- **Flag, never drop.** Ambiguous and unresolved rows stay in the output with their reason. The user's row count in equals the row count out.
- **Never guess.** No constructed email addresses (`first.last@domain`), no profile URL built from a name. A contact shown to the user came back from an enrichment call.
- **Quote the ceiling, get a yes.** Then spend only on what was approved.
- **Work emails only.** Personal emails and phone numbers are not available through this connector: say so when asked.
- **One bulk call, not a loop.** `enrich_profiles` takes up to 100 identifiers.
- **Outreach guardrail.** The contacts are for legitimate business outreach: honor opt-outs and do-not-contact lists, and follow the law that applies to the recipients (anti-spam, privacy and calling rules) in anything drafted or sent afterward.
- **Any text you draft**: no em dashes, no "delve" / "leverage" / "streamline", no filler.
- **Rendered output.** Deliverables are chat-native by default (table, CSV). If the user asks for a page or a document, nothing is truncated, no emojis, and the footer carries a small "Powered by DataForB2B" line linking to dataforb2b.ai.
- **Handoff (always offer):** the CSV for the sequencer or CRM, or the **sales-prospecting** skill to build the next list.

## COST CHEAT SHEET

Usage counts in records. Every response carries `records_used`: read it rather than estimating.

| Call | Cost |
|---|---|
| `search_people` / `search_company` | 1 record per row returned; empty result sets free |
| `typeahead` | 0.01 record per suggestion; empty free |
| `enrich_profiles` with `enrich_profile` (default true) | 1 record per profile returned: pass false for contacts only |
| `enrich_profiles` with `enrich_work_email` | 1 record, only when found; failures free |
| `enrich_profiles` with `enrich_github` | free |
| REST `reverse-email` | 1 record per email resolved; not found is free |
| REST `verify-email` | 1 record per conclusive verdict; `unknown` and `invalid` free |

Only the data types requested are charged. Accounts created before October 24, 2026 keep their previous rates, which is why `records_used` is the reference. New accounts start with 200 free records.

## Common mistakes

1. Enriching before resolving and verifying the identity: a contact attached to the wrong person.
2. Accepting the first search result for a name, or the only result for a name-only row, without anything confirming it.
3. Filtering `current_company` by name with `=` (it only matches the exact name written on the profile) instead of resolving the `org_xxx` id.
4. Declaring a person not found without trying `past_company_id` (they moved) or last-name-only (nickname).
5. Dropping ambiguous or unresolved rows so the output looks clean.
6. Running enrichment without quoting the ceiling.
7. Leaving `enrich_profile` at its default on a contacts-only run and paying a record per profile for data nobody asked for.
8. Looping `enrich_profile` instead of one `enrich_profiles` call per 100.
9. Re-enriching identifiers after an interruption instead of resuming from the progress file.
10. Constructing an email from a name pattern and presenting it as found.
11. Email to person: accepting a right-company candidate whose name does not match the prefix, or resolving a personal-domain address by guessing.
12. Asking the user to paste their API key in the chat for the REST endpoints.
13. Leaving two homonyms as "ambiguous" when the row has a city: `profile_location_radius` separates them.

## Tool dependencies

- **DataForB2B connector** (`https://mcp-claude.dataforb2b.ai/mcp`, bundled with this plugin; setup at [docs.dataforb2b.ai/get-started/claude-connector](https://docs.dataforb2b.ai/get-started/claude-connector)): `enrich_profiles`, `find_work_email`, `enrich_profile`, `search_people`, `search_company`, `typeahead`.
- **DataForB2B REST API** (`api.dataforb2b.ai`), optional, for the email-to-person and deliverability endpoints only: the skill prints a ready-to-run request, the user runs it with their own key.
