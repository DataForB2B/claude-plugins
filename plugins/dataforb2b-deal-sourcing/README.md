# Deal Sourcing for VCs by DataForB2B

Deal sourcing inside Claude, for venture capital and angel investors. Describe your investment thesis and get a screened list of startups and founders, each row with its momentum signals and their dates.

Powered by [DataForB2B](https://dataforb2b.ai): structured search over hundreds of millions of professional profiles and companies, with funding, headcount growth, job postings and social posts as signals.

## Skill

`vc-deal-sourcing` opens by asking your goal, then runs one of eight playbooks:

1. **Thesis screen**: companies that match your thesis, ranked on momentum
2. **About to raise**: growing companies whose last round is getting old
3. **Bootstrapped gems**: traction without outside funding
4. **Fund-following and co-invest**: what a given fund backs, and who invests alongside
5. **Portfolio lookalikes**: companies that share the traits of your winners
6. **Market map and counts**: how many companies per stage, size and country
7. **Future founders**: ex-operators of breakout companies, repeat founders, stealth builders
8. **Founder watch**: a list of people to follow, with an optional monitor

Every row is scored THESIS FIT x MOMENTUM x ACCESS. Founder work emails come on request only.

## Try it

- "Find seed-stage AI infrastructure startups in the US and Europe growing fast that have not raised in 18 months"
- "Which ex-Stripe and ex-Datadog operators are now founding companies in France, the UK or Germany?"
- "Map the vector database market: how many companies per stage and country?"

## Works well with

- [Prospecting & Lead Generation](../dataforb2b-prospecting)
- [Enrichment & Email Finder](../dataforb2b-enrichment)
- [Sales Intelligence & Account Research](../dataforb2b-sales-intelligence)
- [ICP Builder](../dataforb2b-icp-builder)
- [Recruiting & Talent Sourcing](../dataforb2b-recruiting)

Each one is optional and installs on its own.

## Requirements

A DataForB2B account. New accounts start with 200 free records; beyond that a plan is needed ([pricing](https://dataforb2b.ai/pricing)). The plugin connects Claude to the DataForB2B connector (`https://mcp-claude.dataforb2b.ai/mcp`): sign in once when Claude asks.

## Cost

Usage counts in records: 1 per person or company returned, 1 per work email found, 0.25 per job posting, 3 per post and 2 per person who reacted or commented. Empty result sets and failed enrichments are free. The skill quotes the ceiling and waits for a yes before any enrichment.

## Data and privacy

- The skill sends your search criteria, and the profile identifiers or company domains you ask about, to the DataForB2B connector. Nothing is sent anywhere else.
- All connector tools are read-only. Contact data is limited to work emails: no personal emails, no phone numbers.
- A few optional features (monitors, free market counts, reverse email lookup) run on the DataForB2B REST API. The skill prints the request and you run it yourself with your own API key; it never asks for the key in the chat.
- Privacy policy: https://dataforb2b.ai/privacy. Anyone can ask for removal of their data at https://dataforb2b.ai/do-not-sell.

## Support

Documentation: https://docs.dataforb2b.ai/get-started/claude-connector
