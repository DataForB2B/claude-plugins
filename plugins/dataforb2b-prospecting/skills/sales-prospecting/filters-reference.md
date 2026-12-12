# DataForB2B filter reference

Every column of `search_people` and `search_company`, with the exact value formats. Read this file when a recipe needs a column or a value format that the skill itself does not spell out. Only these columns exist: a criterion with no column (revenue, ARR, tech stack as a stored field, gender, age, ethnicity, nationality) is not filterable. Do not invent a column or approximate it with a proxy (first names for gender, graduation year for age): say plainly it cannot be filtered and run the rest.

Filter groups take `"op": "and"` or `"or"` and nest. Text columns take `=`, `like`, `in`, `!=`, `not_in`, `not_like`, plus `regex` for short title acronyms. Numeric and year columns take `=`, `>`, `>=`, `<`, `<=`, `between` (`value` + `value2`). Booleans take `=` true/false. `is_null` / `is_not_null` are not accepted on numeric columns (growth, funding amounts): a comparison leaves out the rows with no value.

## `search_people`

Use the EXACT value formats shown. Only these columns exist.

**Profile**
- `first_name`, `last_name`
- `profile_location_radius`: people living within a distance of a city. `=` only, `value` = the city in any common spelling ("Munich" or "München", "NYC"), with its state or country for homonyms ("Paris, TX", "Birmingham, UK"), `value2` = km (1 to 300). Returns the city, its suburbs and metro area. A name shared by several places resolves to the one with the most profiles. A region or country as center returns 400
- `profile_location`: free-text city/state ("Paris", "San Francisco Bay Area"), for regions and as a fallback. `=` with a shorter value also matches the full stored name ("Amsterdam" finds "Amsterdam, North Holland, Netherlands")
- `profile_country`: ISO-2 UPPERCASE (US, FR, GB not UK, DE). No "Europe" value: use `in` with the country list, e.g. `["FR","DE","GB","NL","SE","ES","IT","CH","IE","BE","AT","DK","NO","FI","PT","PL"]`
- `profile_industry`: the person's own self-declared industry label, loose. "People in a particular sector" almost always means the COMPANY's sector: filter `current_company_category` (niche lowercase values) or `current_company_industry` instead; keep `profile_industry` for when the person's own function is the sector, whoever employs them
- `follower_count`: numeric
- `keyword`: full-text on the person's HEADLINE. Good for self-described specializations ("MLOps", "growth marketing"); a company trait placed here matches unrelated people
- `summary`: full-text on the About section (`=` exact phrase, `like` all the words), where experience and topics are usually described. Words are matched whole and as written

**Current job**
- `current_company`: employer name. `=` matches the exact name written on the profile ("McKinsey & Company", not "McKinsey"): prefer the id. Employers without a company page (small businesses, the self-employed) have no id: reach them by name with `like`
- `current_company_id`: `org_xxx` id from typeahead/search_company, the precise way to scope one or several companies
- `current_company_keyword`: full-text on the EMPLOYER's name/tagline/description (`=` exact phrase, `like` all-words; OR many `=` phrase variants for recall). Resolved server-side to the matching companies (capped at the 10,000 best matches): the one-call way to source from companies doing something no category covers
- `current_title`
- `current_job_location_radius`: same as `profile_location_radius`, on where the current job is. About 8% of job locations are free text that cannot be placed on a map and are not matched
- `current_job_location`: free text, the fallback for those and for regions
- `current_job_description`: full-text on what the person wrote about their current role (`=` exact phrase, `like` all the words). Not every role has one: OR the same terms on `summary`
- `current_company_industry`: broad Capitalized taxonomy ("Software Development", "IT Services and IT Consulting", "Financial Services"). An industry's older name ("Computer Software") matches the same profiles, so either works. Niche terms (fintech, saas, AI) are NOT industries
- `current_company_category`: lowercase, holds broad AND niche values ("saas", "fintech", "artificial intelligence"). The precision lever for company nature; resolve with typeahead type=category first
- `current_company_size`: "2-10","11-50","51-200","201-500","501-1000","1001-5000","5001-10000","10001+"
- `current_employment_type`: "Full-time","Part-time","Self-employed","Freelance","Contract","Permanent","Internship","Apprenticeship","Seasonal","Temporary". Each value also matches its other spellings and translations ("Self Employed", "Independiente", "Freelancer"). Empty on about half of the profiles, and salaried staff are mostly stored as "Permanent": use it to target interns, freelancers or apprentices, not to require full-time staff
- `years_in_current_position`, `years_at_current_company`: years, decimals for months (0.25 = 3 months, 0.5 = 6 months)
- `current_company_has_funding`: true/false
- `current_company_funding_stage`: snake_case (pre_seed, seed, angel, series_a ... series_h, series_unknown, private_equity, grant, debt_financing, convertible_note, corporate_round, equity_crowdfunding, post_ipo_equity, post_ipo_debt, undisclosed). Both spellings of a stage match (`seed` = `seed_round`), so one form is enough
- `current_company_total_funding_usd`: total raised by the employer in USD (sum of disclosed rounds, debt included), numeric operators
- `current_company_investor`: backer/accelerator/fund. Expand abbreviations (YC becomes "Y Combinator")

**Past jobs** (in an `and` group, all of these describe the SAME past position): `past_company`, `past_title`, `past_company_industry`, `past_company_size` (same ranges), `past_company_id` (org_xxx), `past_employment_type`, `years_at_past_company` (a whole number counts full years, a decimal is months), `past_job_description` (full-text, like `current_job_description`), `past_job_start_year`, `past_job_end_year` (4-digit years, numeric operators)

**Skills & education**: `skill` ("Python", "Machine Learning"), `school`, `degree`, `degree_level` ("Bachelor","Master","PhD","Associate","High School","Certificate"; set on a small share of profiles, so use `degree like "master"` for coverage), `field_of_study`, `education_start_year`, `education_end_year` (4-digit years; in an `and` group they apply to the same education entry as school, degree and field)

**Languages**: `language` ("English"), `language_iso` ("en"), `language_proficiency` ("NATIVE_OR_BILINGUAL","FULL_PROFESSIONAL","PROFESSIONAL_WORKING","LIMITED_WORKING","ELEMENTARY"; "fluent" is `in` with the first three)

**Certifications**: `certification`, `certification_authority`

**Experience & contact**: `years_of_experience` (a whole number counts full years: `=` 5 is 5 years to 5 years 11 months; a decimal is months), `num_total_jobs` (numeric); `is_currently_employed`, `has_email`, `has_phone` (true/false)

Numeric columns take `>`, `>=`, `<`, `<=`, `between` (value + value2). Booleans take `=` true/false. `is_null` / `is_not_null` are not accepted on numeric columns (growth, funding amounts): a comparison leaves out the rows with no value. Every text column takes `!=`, `not_in`, `not_like`.

**Operator placement on this tool**: `like` for titles, which are short (`like` "engineering manager" catches "Manager, Engineering"); `=` for multi-word terms on long text (`current_company_keyword`, `summary`, the job descriptions), not for titles; the `_radius` columns for cities. `regex` for short acronyms (CTO, CEO, COO, CFO, VP, PM, HR, QA, UX, SRE, SDR, AE): `like` "COO" matches "Coordinator" and "Cook", "VP" matches "VPS", "PM" matches "PMO". Regex still matches the acronym ANYWHERE in the title ("CEO" also matches a "Data Analyst, CEO's Office"), and some acronyms are ambiguous (CRO is also conversion rate optimization, PM is product or project manager): the sample check catches these, refine with `not_like` exclusions.

**Criteria with no column are not filterable.** If the brief includes gender, age, ethnicity, nationality or anything else with no column, do NOT invent a column or approximate it with a proxy (first names for gender, graduation year for age). Keep the rest of the search and say plainly that this criterion cannot be filtered.

## `search_company`

Company `not_in` works on country, industry, category and company type only. `order_by` sorts on a numeric or date column, rows with no value last.

- **Basic**: `name`, `tagline`, `description`, `domain`, `universal_name`; `keyword` (full-text across name/tagline/description)
- `industry`: broad lowercase taxonomy ("software development", "financial services"). Niche terms (fintech, saas, AI) are NOT industries
- `category`: lowercase, broad AND niche values (saas, fintech, artificial intelligence, marketplace, edtech). The precision lever for niche targeting
- **Size**: `employee_count`, integer with comparison operators or `between`, or range strings "1-10","11-50","51-200","201-500","501-1000","1001-5000","5001-10000","10001+" with `=`/`in`
- **Headquarters**: `country_iso_code` (ISO-2 UPPERCASE: US, FR, GB not UK; no "Europe" value, use `in` with the country list), `city`, `region` (use `like` on the name)
- **Offices**: `office_country`, `office_city`, `office_region` (any office, not just HQ)
- **Growth**: `employee_growth_1m` / `_6m` / `_12m` (percent), `recent_hires_count`
- **Metadata**: `founded_year`; `company_type` UPPERCASE snake_case ("PRIVATELY_HELD","PUBLIC_COMPANY","NON_PROFIT","PARTNERSHIP","SELF_OWNED","EDUCATIONAL","SELF_EMPLOYED","GOVERNMENT_AGENCY"; more than half of the companies carry the generic "COMPANY" value, so this filter leaves them out: use it for public, non-profit or government targeting, not as a default); `follower_count`; `page_verified`
- **Funding**: `has_funding` (true/false); `funding_stage_normalized` snake_case (pre_seed_round, seed_round, series_a ... series_h, series_unknown, angel_round, grant, private_equity_round, debt_financing, convertible_note, corporate_round, equity_crowdfunding, post_ipo_equity, post_ipo_debt, undisclosed); `last_funding_amount_usd`; `last_funding_date` ("YYYY-MM-DD", comparison operators only, two conditions for a window)
- `investor`: backer, accelerator or fund
- **Live job postings**: `job_title`, `job_location` (operators `=`, `in`, `like` only: `regex` returns a 400, so write a short acronym such as SDR with `like`)

**Consumer app / B2C targeting (a known trap):** app categories are polluted by dev AGENCIES and missing on many real consumer apps. (a) Exclude agencies: never use a category containing "development", "consulting" or "design" as a positive filter, and add `category not_in ["mobile app development","app development","web development","it consulting","consulting","web design","digital marketing","advertising","staffing"]`. (b) Add recall: OR the consumer industries (`industry in ["social networking platforms","internet marketplace platforms","computer games"]`) and OR `description = "App Store"` / `"Google Play"` / `"download the app"`, one `=` condition each.

## Response fields worth knowing

Filter names differ from response paths. Company rows: `id` (`org_xxx`), `links.website` (there is no `domain` field on rows: compare the website's host to the domains you passed), `size.employees`, `headquarters.country`, `funding.stage` / `last_round_date` / `last_round_amount` / `investors`, `growth.percent_1m` / `percent_6m` / `percent_12m`, `signals.actively_hiring`, `categories`. Profile rows: `id` (`prof_xxx`), `links.linkedin` (the profile URL, also the identifier for enrichment), `links.github`, `last_updated`, `headline`, `summary`, `experience[]` (`company.id`, `title`, `description`, `start_date`, `end_date`, `is_current`), `education[]`, `skills`, `languages`.
