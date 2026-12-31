# StepStone Jobs MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-stepstone-jobs/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-stepstone-jobs) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-stepstone-jobs%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-stepstone-jobs&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-stepstone-jobs)](https://www.npmjs.com/package/@mambalabsdev/mcp-stepstone-jobs) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-stepstone-jobs)](https://www.npmjs.com/package/@mambalabsdev/mcp-stepstone-jobs) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-stepstone-jobs)](https://github.com/mambalabsdev/mcp-stepstone-jobs/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-stepstone-jobs) <a href="https://serverdex.io/server/com-mambabuilt-mcp-stepstone-jobs?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Stepstone Jobs: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-stepstone-jobs-1c8a1fa5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-stepstone-jobs-1c8a1fa5)


An MCP server for the Mamba Labs StepStone Jobs actor on Apify. StepStone job searches as rows.

![StepStone Jobs output sample](docs/screenshots/stepstone-jobs.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes job keywords and optional cities and returns one row per StepStone job (up to 25 per search) with title, company, location, days online, salary when shown (also as a yearly amount), posted and expiry dates, and job link.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-stepstone-jobs": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-stepstone-jobs"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_stepstone_jobs` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Find data engineer jobs on StepStone in Berlin posted this week."
- "Which companies are hiring sales managers in Vienna on StepStone?"

## Tool

`search_stepstone_jobs`. One tool. Example arguments:

```json
{
  "keywords": [
    "data engineer"
  ],
  "locations": [
    "Berlin"
  ],
  "country": "de",
  "max_jobs_per_search": 25
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `keywords` | array | no | Job titles or skills, for example data engineer, Vertrieb, or sales manager. Each keyword is one StepStone search. From Clay, wrap a column in a one item list. |
| `locations` | array | no | Optional. Cities or regions, for example Berlin, München, Wien, or Amsterdam. Each keyword is searched in each location. Leave empty to search the whole country. |
| `country` | string | no | de (Germany, default), at (Austria), be (Belgium), or nl (Netherlands). |
| `max_jobs_per_search` | number | no | Jobs to return per keyword and location, 1 to 25. The actor reads the first results page of each search, which holds up to 25 jobs. |
| `posted_within_days` | number | no | Optional. Keep only jobs posted in the last N days, 1 to 365. Older jobs are not charged. |
| `include_similar` | boolean | no | yes also returns the similar jobs StepStone shows below the exact matches. Default no: exact matches only. |
| `include_benefits` | boolean | no | yes adds the benefits list StepStone shows on the search page, as plain text. The price is the same either way. Default no. |
| `dedupe` | boolean | no | yes (default) returns a job once per run even when several searches find it. Repeats are not charged. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `job-row`, one job | $0.002 | $0.0019 | $0.0018 | $0.0017 |
| `search-page`, one search read | $0.002 | $0.0019 | $0.0018 | $0.0017 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

Repeats, older jobs, refused searches, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/stepstone-jobs](https://apify.com/mambalabs/stepstone-jobs)

## License

MIT. See [LICENSE](LICENSE).
