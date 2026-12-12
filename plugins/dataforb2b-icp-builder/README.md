# ICP Builder by DataForB2B

Your ideal customer profile, built in one conversation. Paste your own profile URL: the skill reads who you are and what your company sells, infers the ICP and the buyer titles, shows it back for correction, and saves it.

Powered by [DataForB2B](https://dataforb2b.ai): structured search over hundreds of millions of professional profiles and companies, with funding, headcount growth, job postings and social posts as signals.

## Skill

`icp-builder` runs once, then again whenever your market changes:

1. It reads your profile and your company, and asks only what the data leaves open.
2. It writes the ICP in filter-ready values (categories, sizes, stages, countries, buyer titles) so the next search runs on exact values.
3. It captures your writing voice from text you choose, for drafts that sound like you.
4. It saves two config files, or prints them to paste when there is no working directory.

## Try it

- "Set me up, here is my profile URL"
- "Build my ICP and save it for the other skills"
- "Refresh my GTM config, we moved upmarket"

## Works well with

- [Prospecting & Lead Generation](../dataforb2b-prospecting)
- [Enrichment & Email Finder](../dataforb2b-enrichment)
- [Sales Intelligence & Account Research](../dataforb2b-sales-intelligence)
- [Recruiting & Talent Sourcing](../dataforb2b-recruiting)
- [Deal Sourcing for VCs](../dataforb2b-deal-sourcing)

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
