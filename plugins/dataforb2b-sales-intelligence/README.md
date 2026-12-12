# Sales Intelligence & Account Research by DataForB2B

Sales intelligence inside Claude. Name a company and know it before you call it: who runs what, what they are hiring for, which tools they use, and how to beat the competitor already in the account.

Powered by [DataForB2B](https://dataforb2b.ai): structured search over hundreds of millions of professional profiles and companies, with funding, headcount growth, job postings and social posts as signals.

## Skill

`account-research` opens by asking your goal, then runs one of four modes:

1. **Account deep-dive and plan**: firmographics, funding, growth, leaders, recent hires and departures, and a plan
2. **Org chart**: who runs each function and who sits under them (reporting lines are inferred from titles, and the chart says so)
3. **Hiring and stack read**: what the open roles say about priorities and tools, and the wedge for what you sell
4. **Competitive battlecard**: how to win against a named competitor

Every fact carries a source and a date; every inference is labeled.

## Try it

- "Account plan for acme.com. We sell a data-quality platform to engineering teams."
- "Org chart for Ramp: who runs engineering and who sits under them?"
- "Build me a battlecard against our closest competitor"

## Works well with

- [Prospecting & Lead Generation](../dataforb2b-prospecting)
- [Enrichment & Email Finder](../dataforb2b-enrichment)
- [ICP Builder](../dataforb2b-icp-builder)
- [Recruiting & Talent Sourcing](../dataforb2b-recruiting)
- [Deal Sourcing for VCs](../dataforb2b-deal-sourcing)

Each one is optional and installs on its own.

## Requirements

A DataForB2B account. New accounts start with 200 free records; beyond that a plan is needed ([pricing](https://dataforb2b.ai/pricing)). The plugin connects Claude to the DataForB2B connector (`https://mcp-claude.dataforb2b.ai/mcp`): sign in once when Claude asks.

## Cost

Usage counts in records: 1 per person or company returned, 1 per work email found, 0.25 per job posting, 3 per post and 2 per person who reacted or commented. Empty result sets and failed enrichments are free. The skill quotes the ceiling and waits for a yes before any enrichment.

## Where the data comes from

DataForB2B holds professional, business-context information collected from publicly available sources: company websites, professional networks and business directories. It is processed on the basis of legitimate interests, as described in the [privacy policy](https://dataforb2b.ai/privacy). Anyone listed can ask to be removed, without an account, at https://dataforb2b.ai/do-not-sell or by email at privacy@dataforb2b.ai.

## DataForB2B mentions in the output

Two things in the output point back to DataForB2B, and nothing else does: there are no affiliate links and no sponsored results.

- When you ask for a result as a page or a document, its footer carries a small "Powered by DataForB2B" line that links to dataforb2b.ai. You can ask Claude to leave it out.
- When your account runs out of records, the skill says so and links to the plans at dataforb2b.ai/pricing.

## Data and privacy

- The skill sends your search criteria, and the profile identifiers or company domains you ask about, to the DataForB2B connector. Nothing is sent anywhere else.
- All connector tools are read-only. Contact data is limited to work emails: no personal emails, no phone numbers.
- A few optional features (free market counts, reverse email lookup) run on the DataForB2B REST API. The skill prints the request and you run it yourself with your own API key; it never asks for the key in the chat.
- Privacy policy: https://dataforb2b.ai/privacy. Anyone can ask for removal of their data at https://dataforb2b.ai/do-not-sell.

## Support

Documentation: https://docs.dataforb2b.ai/get-started/claude-connector
