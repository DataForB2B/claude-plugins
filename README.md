# DataForB2B plugins for Claude

Skills that turn Claude into a prospecting, recruiting and deal-sourcing analyst, on top of the [DataForB2B](https://dataforb2b.ai) connector: structured search over hundreds of millions of professional profiles and companies, with funding, hiring and intent signals, and work emails for the shortlist you approve.

| Plugin | For | Skill |
|---|---|---|
| [Prospecting & Lead Generation](./plugins/dataforb2b-prospecting) | Sellers | `sales-prospecting` |
| [Enrichment & Email Finder](./plugins/dataforb2b-enrichment) | Sellers, RevOps | `email-finder` |
| [Sales Intelligence & Account Research](./plugins/dataforb2b-sales-intelligence) | Sellers | `account-research` |
| [ICP Builder](./plugins/dataforb2b-icp-builder) | Sellers, founders | `icp-builder` |
| [Recruiting & Talent Sourcing](./plugins/dataforb2b-recruiting) | Recruiters | `talent-sourcing` |
| [Deal Sourcing for VCs](./plugins/dataforb2b-deal-sourcing) | Investors | `vc-deal-sourcing` |

## Install

In Claude (claude.ai, the desktop app or Cowork): open the plugin directory, search for the plugin name and add it.

In Claude Code:

```
/plugin marketplace add DataForB2B/claude-plugins
/plugin install dataforb2b-prospecting@dataforb2b
```

Each plugin connects Claude to the DataForB2B connector (`https://mcp-claude.dataforb2b.ai/mcp`). Sign in with your DataForB2B account when Claude asks. New accounts start with 200 free records ([pricing](https://dataforb2b.ai/pricing)).

## Data and privacy

The connector tools are read-only. Contact data is limited to work emails. Privacy policy: https://dataforb2b.ai/privacy.

## License

MIT
