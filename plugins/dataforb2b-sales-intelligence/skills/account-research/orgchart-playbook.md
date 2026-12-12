# Org Chart Playbook (account-research mode 2)

Produce an org chart that reads like one: the top leader first, their leaders under them, each leader's people nested beneath. The job is three things: get the RIGHT people, build an honest structure, deliver it readable. Miss one and the chart is worthless.

**What the data gives and does not give.** DataForB2B returns people at a company with their titles, tenure, role descriptions and profile links (`links.linkedin`). It holds NO reporting-line data. Every edge in the chart is inferred from titles, and the chart says so. A reporting line the user confirms, or one found in a connected CRM, replaces the inferred one and is marked "confirmed".

Read `config/gtm-config.md` for what the user sells (it picks the relevant function). If missing, proceed with defaults.

## Step 1: resolve and calibrate

- Resolve the company to its `org_xxx` id (domain through `search_company`, name through `typeahead` type=company, or `enrich_company`). Read `size.employees`: size drives the pull.
- Calibrate what titles mean here before placing anyone: a "VP" at a 40-person startup is not a "VP" at a bank. A quick count per level tells the shape (1 record each):

```json
{"filters": {"op":"and","conditions":[
  {"column":"current_company_id","type":"=","value":"org_xxx"},
  {"column":"current_title","type":"regex","value":"VP"}
]}, "count": 1}
```

  40 VPs in a 300-person company means title inflation: "VP" sits at manager level there.

## Step 2: scope and depth (size-branch)

- **Small (about 50 people or fewer):** map the whole senior layer, every function. No questions.
- **Large (more than about 50):** do NOT pull everyone. Offer two scopes and default to the first: (a) the function the user sells into, from its top leader down to managers; (b) the top executive layer across the company. Ask depth: exec only, through directors, or through managers.

State the pull size and cost before running it (1 record per person returned).

## Step 3: pull the people

Small company, the whole senior layer:

```json
{"filters": {"op":"and","conditions":[
  {"column":"current_company_id","type":"=","value":"org_xxx"},
  {"op":"or","conditions":[
    {"column":"current_title","type":"like","value":"founder"},
    {"column":"current_title","type":"like","value":"chief"},
    {"column":"current_title","type":"regex","value":"CEO"},
    {"column":"current_title","type":"regex","value":"CTO"},
    {"column":"current_title","type":"regex","value":"CFO"},
    {"column":"current_title","type":"regex","value":"COO"},
    {"column":"current_title","type":"regex","value":"CRO"},
    {"column":"current_title","type":"regex","value":"CMO"},
    {"column":"current_title","type":"regex","value":"VP"},
    {"column":"current_title","type":"like","value":"vice president"},
    {"column":"current_title","type":"like","value":"head"},
    {"column":"current_title","type":"like","value":"director"},
    {"column":"current_title","type":"like","value":"lead"},
    {"column":"current_title","type":"like","value":"manager"}
  ]},
  {"column":"is_currently_employed","type":"=","value":true}
]}, "count": 100}
```

Large company, one function. Keep the level group, AND a function group, and pull the executive layer in a separate call so the top of the tree is anchored:

```json
{"filters": {"op":"and","conditions":[
  {"column":"current_company_id","type":"=","value":"org_xxx"},
  {"op":"or","conditions":[
    {"column":"current_title","type":"like","value":"chief"},
    {"column":"current_title","type":"regex","value":"VP"},
    {"column":"current_title","type":"like","value":"vice president"},
    {"column":"current_title","type":"like","value":"head"},
    {"column":"current_title","type":"like","value":"director"},
    {"column":"current_title","type":"like","value":"manager"}
  ]},
  {"op":"or","conditions":[
    {"column":"current_title","type":"like","value":"engineering"},
    {"column":"current_title","type":"like","value":"platform"},
    {"column":"current_title","type":"like","value":"infrastructure"},
    {"column":"current_title","type":"like","value":"data"}
  ]}
]}, "count": 100}
```

Rules for the pull:
- Scope by `current_company_id`, never by `current_company` (the name matches other companies).
- Short acronyms go in `regex` with the raw value; spelled-out forms go in `like` in the same `or` group. Feminine or unaccented forms of a title are other words: add them when the company is not English-speaking.
- The filter group takes `and` and `or` only: exclusions go through `not_like` on the title ("advisor", "board", "intern") in the same `and` group.
- When a large function is spread over sites, add `current_job_location_radius` (city in `value`, km in `value2`) to pull one hub at a time.
- Paginate with `offset` when `total` exceeds the page. If `total` is far above what the scope should hold, the level group is too loose for this company: drop "manager" and "lead" first.
- Do not rank importance by `follower_count`: a visible junior outranks the CFO that way.
- Use the title of the experience entry whose `company.id` is the target id. People carry advisory, board and side-company titles: never stamp those onto this chart.

## Step 4: curate the people who matter

For a 10,000-person company, the honest answer to "who matters" is the 50 to 80 leaders that can be named and placed, not every row returned.

- **Read every title yourself.** Keyword bucketing mis-files people ("Head of Lending" is a business line, not Risk; "Chief of Staff to the CTO" is not the CTO). List names and titles, read them, place each person by hand.
- **Use the role description to place the ambiguous ones.** `experience[].description` on the row often says the team led, its size or who the person reports to ("reporting to the CTO", "leading 3 squads"). An edge taken from that sentence is marked "stated on profile": stronger than inferred, weaker than confirmed.
- **Nest by title scope.** Breadth of scope is seniority: Group or Global above region, region above country, country above team. "Head of Risk, Credit" sits under the Chief Risk Officer; "Head of Retail Credit Risk" sits under that; "GM Germany" sits under the head of country operations. This is what makes a tree rather than a flat department list.
- **Clean every title by hand.** Raw titles are noisy ("CISO | Senior Manager Information Security | Speaker" becomes "CISO"). Short, human, consistent.
- **Drop the noise:** advisors, investors and board members, interns and students, former employees still listed, placeholder headlines, and vague titles that cannot be placed with confidence (a bare "Director" or "Partner"). A smaller correct chart beats a large messy one.
- **Flag fresh arrivals.** `experience[0].start_date` within the last 6 months gets a "new" marker with the month: new leaders reshape their org and buy. To pull only them, add `{"column":"years_at_current_company","type":"<","value":0.5}` (decimals are months) to the same filter.

## Step 5: deliver

**Default: an indented text tree in chat.** One line per person: clean title, name linked to the profile URL (`links.linkedin` on the row), and markers. Inferred edges are the default and the legend says so.

```
Acme (412 people) - Engineering org. Reporting lines inferred from titles unless marked confirmed.

CTO: [Marcus Webb](profile url)
  VP Engineering, Platform: [Priya Raman](profile url)  (new, 2026-08)
    Director, Data Platform: [Tom Ito](profile url)
      Engineering Manager, Pipelines: [Ana Souza](profile url)
    Director, Infrastructure: [Lee Chen](profile url)
  VP Engineering, Product: [Sara Klein](profile url)
Unplaced (title too vague to position): [J. Doe](profile url), Director
```

Always include: the scope and depth chosen, how many leaders are shown out of how many were returned ("showing 38 of 112"), the "Unplaced" line rather than a guessed position, the date of the pull, and the oldest `last_updated` among the rows shown (how fresh the people data is).

**Standalone HTML only when the user asks for it.** One self-contained file: top leader card, connector lines down to their leaders, each leader's people stacked beneath. Each card: name, clean title, profile link (`links.linkedin`), and the photo from `profile_picture_url` when the environment can download and base64-inline it (a self-contained file cannot rely on remote images); otherwise an initials monogram. Long titles wrap, cards grow to fit, a wide tree scrolls inside its own container, nothing is clipped. A legend states "reporting lines inferred from titles", inferred edges are drawn dashed, "stated on profile" and confirmed ones solid with their label. No emojis, one accent color, a small "Powered by DataForB2B" footer linking to dataforb2b.ai. Look at the rendered page (screenshot in a shell environment, preview otherwise) and fix truncation or overlap before handing it over.

## Rules

- A flat "exec plus a list of their department" is a directory, not an org chart. Build nesting.
- No fabricated people, titles or reporting lines. Every edge is inferred from titles and labeled, unless the person's own role description states it or a source confirms it.
- Curate to the people that can be placed with confidence; list the rest as unplaced.
- Never rank by follower count. Never use a title from another company.
- Quote the pull size before running it. Contact enrichment for the people on the chart is opt-in, cost quoted first.
