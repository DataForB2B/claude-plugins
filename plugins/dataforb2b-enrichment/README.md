# Enrichment & Email Finder by DataForB2B

Lead enrichment and email finder inside Claude. Paste or upload a list of people and get their work emails, each one attached to a verified identity, with the cost quoted before anything is spent.

Powered by [DataForB2B](https://dataforb2b.ai): structured search over hundreds of millions of professional profiles and companies, with funding, headcount growth, job postings and social posts as signals.

## Skill

`email-finder` works in two directions:

1. **Person to work email**: profile URLs, or names with or without a company, in; work emails out. Rows without a URL are resolved to a profile first and pass a verification gate (name, employer, title) before any enrichment.
2. **Email to person**: a list of work email addresses in, the matching people out.

Ambiguous and unresolved rows stay in the output with their reason: the row count in equals the row count out. Long lists save their progress and resume.

## Try it

- "Find work emails for these 40 profile URLs"
- "Here is a CSV of names and companies, enrich it with work emails"
- "Who is behind these email addresses?"

## Works well with

- [Prospecting & Lead Generation](../dataforb2b-prospecting)
- [Sales Intelligence & Account Research](../dataforb2b-sales-intelligence)
- [ICP Builder](../dataforb2b-icp-builder)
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
