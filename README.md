# Panda Research Tools

[![pandadad0214/panda-research-tools MCP server](https://glama.ai/mcp/servers/pandadad0214/panda-research-tools/badges/score.svg)](https://glama.ai/mcp/servers/pandadad0214/panda-research-tools)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-pandadad0214-panda-research-tools-4d504771/badge.svg)](https://www.tensorblock.co/mcp/servers/github-pandadad0214-panda-research-tools-4d504771)

<!-- mcp-name: io.github.pandadad0214/panda-research-tools -->

Give Claude, Cursor or any MCP client 10 research-integrity and document tools: catch fake or retracted citations, search OpenAlex and PubMed, find experts, pull PDF tables, find Wayback snapshots and track topic trends. Each tool runs one public-data Apify Actor on your own Apify account and is priced per result. Part of the [Panda Federation](https://github.com/pandadad0214/panda-federation-tools) toolkit (48 tools in four focused servers).

> **What it is not:** not an AI essay writer or hosted SaaS — this is a free, MIT-licensed local Python MCP server (`uvx panda-research-tools`) for citation verification and official OpenAlex/PubMed search. **Pricing:** free to install; Apify Actor runs bill per event to your own Apify account ([live list rates](https://pandafederation.com/pricing.html)). **Product page:** [pandafederation.com/mcp/panda-research-tools/](https://pandafederation.com/mcp/panda-research-tools/) · **Try free (no key):** [Free browser Citation Checker](https://pandafederation.com/tools/citation-checker/) · **Free keyless Remote MCP:** `https://mcp.pandafederation.com/mcp`.

[![PyPI](https://img.shields.io/pypi/v/panda-research-tools)](https://pypi.org/project/panda-research-tools/)
[![Latest Release](https://img.shields.io/github/v/release/pandadad0214/panda-research-tools?label=latest%20release)](https://github.com/pandadad0214/panda-research-tools/releases/latest)
[![Umbrella](https://img.shields.io/badge/index-panda--federation--tools-blue)](https://github.com/pandadad0214/panda-federation-tools)
[![Apify Store](https://img.shields.io/badge/Apify_Store-pandadad0214-00a3ff)](https://apify.com/pandadad0214)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

<a href="https://launchmcp.co?utm_source=badge&utm_medium=referral" target="_blank" rel="nofollow noopener noreferrer"><img src="https://launchmcp.co/featured-badge.png?v=1" alt="Featured on Launch MCP" width="200" height="52" /></a>
[![Approved on SaaSHub](https://cdn-b.saashub.com/img/badges/approved-color.png?v=1)](https://www.saashub.com/panda-federation-tools?utm_source=badge&utm_campaign=badge&utm_content=panda-federation-tools&badge_variant=color&badge_kind=approved)
[![Listed on Submit AI Tools](https://submitaitools.org/static_submitaitools/images/submitaitools.png)](https://submitaitools.org/pandadad0214-github-io-panda-federation-tools/)

## Part of [Panda Federation](https://pandafederation.com/)

[![Part of Panda Federation](https://pandafederation.com/assets/badge.svg)](https://pandafederation.com/)

This project is a module of the Panda Federation — public-data tools, MCP servers, and local-first apps in one catalog. See the rest of the work, including books when they publish and the matching free or paid editions of this tool, at the [official site](https://pandafederation.com/).

Follow on X: [@PandaFedHQ](https://x.com/PandaFedHQ)

## How to use this

```bash
uvx panda-research-tools
```

1. **Get a free Apify token** at [console.apify.com/settings/integrations](https://console.apify.com/settings/integrations) (the free plan includes $5 of monthly credit) and install [uv](https://docs.astral.sh/uv/).
2. **Add the server to your MCP client:** command `uvx`, args `["panda-research-tools"]`, env `APIFY_TOKEN` (Cursor JSON below).
3. **Ask in plain words**, e.g. "Check these 12 references for fake or retracted papers and format the good ones in APA." Start with one or two inputs and read the `summary` / `agentSummary` line before widening.

**Claude Desktop setup (local server):** Claude Desktop starts local servers from its config file, so **Add custom connector** is not used here (that option is only for remote servers with an `https://` URL, such as the free [remote MCP server](https://mcp.pandafederation.com/mcp)).

1. Install [uv](https://docs.astral.sh/uv/) so the `uvx` command is available.
2. Open Claude Desktop's settings: on macOS click the **Claude** menu, then **Settings...**; on Windows open **Settings**. Choose **Developer**, then **Edit Config**. This opens `claude_desktop_config.json` (macOS: `~/Library/Application Support/Claude/`, Windows: `%APPDATA%\Claude\`).
3. Add the `panda-research-tools` entry from the JSON below inside `mcpServers`. If the file already lists other servers, add a comma between entries and keep the existing ones.
4. Save the file, then fully quit Claude Desktop (macOS: Cmd+Q) and open it again.
5. In a chat, click **+**, hover over **Connectors**, and choose **Manage connectors** to confirm `panda-research-tools` is listed.

If Claude Desktop cannot find `uvx`, use its full path as the `command` (run `which uvx` on macOS or Linux, or `where uvx` on Windows).

```json
{"mcpServers": {"panda-research-tools": {"command": "uvx", "args": ["panda-research-tools"], "env": {"APIFY_TOKEN": "apify_api_YOUR_TOKEN"}}}}
```

## For AI agents

| Field | Value |
| --- | --- |
| Purpose | Focused MCP server with 10 research-integrity tools: catch fake or retracted citations, search OpenAlex and PubMed, find experts, pull PDF tables, find Wayback snapshots and track topic trends. |
| Use when | A task needs verified scholarly sources: citation checks, literature or PubMed search, expert finding, PDF tables, archived page snapshots or topic trends. |
| Do not use when | The task is about federal money (use `panda-public-funding-tools`), sales leads (`panda-leads-tools`) or site/email safety (`panda-web-security-tools`). |
| Install | `uvx panda-research-tools` (stdio, Python 3.11+) |
| Auth | `APIFY_TOKEN` env var; runs bill to that Apify account. |
| Tools | 10, listed under [Tools](#tools-10) |
| Outputs | JSON rows plus a one-line `summary` / `agentSummary`; Excel/CSV files on the Apify run. |
| Side effects and cost | Starts Apify runs; pay per result; empty runs are not charged per result; `run_max_charge_usd` caps each call. Read-only toward third-party sites. |

## Start-of-year checklist workflow

Before turning a year-end manuscript into its final bibliography, use `wayback_snapshot_finder` to locate archived versions of web sources, `reference_checker` to check retractions and title mismatches, and `citation_formatter` to format the verified references. Treat a missing archived snapshot as unavailable evidence, not proof that a source is false.

Start with one to three items and set `run_max_charge_usd` on each call.

## Recurring check workflow

Prepare for a research interview by building a small evidence table with `pubmed_evidence_table`, finding researchers who publish on the topic with `researcher_expert_finder`, and checking the cited papers with `reference_checker`.

Start with one to three items and set `run_max_charge_usd` on each call.

## Other ways to install

From the umbrella package (same tools):

```bash
uvx --from panda-federation-tools panda-research-tools
```

From this repo instead of PyPI:

```bash
uvx --from git+https://github.com/pandadad0214/panda-research-tools panda-research-tools
```

Cursor / Claude / VS Code: command `uvx`, args `["panda-research-tools"]`, env `APIFY_TOKEN`.

Docker (stdio, non-root). `APIFY_TOKEN` is required:

```bash
docker build -t panda-research-tools .
docker run -i --rm -e APIFY_TOKEN panda-research-tools
```

Official MCP Registry name for this stdio package: `io.github.pandadad0214/panda-research-tools` ([server.json](server.json)). That name is separate from the hosted companion `io.github.pandadad0214/panda-research-mcp`. Registry clients install the PyPI package with `uvx panda-research-tools`. The git command above stays the install path from this repo.

## Use with Gemini CLI

Install this repo as a [Gemini CLI extension](https://geminicli.com/docs/extensions/) (adds the MCP server plus a short `GEMINI.md` context file). Needs [Gemini CLI](https://geminicli.com/), [uv](https://docs.astral.sh/uv/), and a free [Apify token](https://console.apify.com/settings/integrations).

```bash
gemini extensions install https://github.com/pandadad0214/panda-research-tools
```

The extension prompts for `APIFY_TOKEN` on install and launches the server with `uvx panda-research-tools`. Gallery listing is automatic once this public repo carries the `gemini-cli-extension` topic and a root `gemini-extension.json` (crawled daily).

## Tools (10)

- `reference_checker`: fake/AI-hallucinated and retracted citation check, then APA/MLA/BibTeX for the verified ones
- `citation_formatter`: IDs or messy references into 6 styles, BibTeX and RIS
- `literature_search`: real papers from OpenAlex; `mode: experts` ranks the experts on a topic
- `pubmed_evidence_table`: evidence tables for systematic reviews and medical writers
- `researcher_expert_finder`: ranked academic experts and KOLs (same engine as literature_search experts mode)
- `pdf_table_extractor`: PDF tables to Excel/CSV, with bank-statement and financial-report presets
- `wayback_snapshot_finder`
- `topic_trends_tracker`
- `bulk_file_image_downloader`: bulk file and image downloader from URLs or datasets with MIME filter, SHA-256 dedupe and KV Store URLs
- `manual_remake`: rewrite confusing PDF or photo manuals into clear printable English PDFs (free sample, Text-only $9, Standard $39)

Each tool runs one Apify Actor on your account. Empty runs are not charged per result; every call is capped by `run_max_charge_usd`. Full schemas and prices: [umbrella README](https://github.com/pandadad0214/panda-federation-tools#domain-tool-lists).

No install? The hosted [Academic Research MCP Server](https://apify.com/pandadad0214/panda-research-mcp) serves 4 of these tools at one URL, and a normal run there tries one tool so you can see real output first.

## Rate limits, errors, and output shape

- **No double-charge retries:** Inherits `panda-federation-tools` retry behavior—only pre-run failures where no Actor run started (HTTP `429` rate limits and connection errors, up to 2 attempts) are retried, honoring `Retry-After` headers capped at 30s.
- **Fresh runs & free keyless option:** Every tool runs fresh on your `APIFY_TOKEN` (empty runs are not charged per result). For free, keyless, edge-cached lookups (9 tools including USGS Earthquakes), use `https://mcp.pandafederation.com/mcp` (policy & worked examples at `https://mcp.pandafederation.com/metadata.json`).
- **Worked JSON output shape (success):**

```json
{
  "actor": "pandadad0214/academic-reference-checker",
  "count": 1,
  "agentSummary": "reference_checker: returned 1 item(s) from pandadad0214/academic-reference-checker.",
  "items": [
    {
      "status": "verified",
      "doi": "10.1038/nature12373",
      "title": "Nanometre-scale thermometry in a living cell"
    }
  ]
}
```

- **Structured error payload (`isError: true`):**

```json
{
  "error": "Apify rate limit reached. Retry after 12s.",
  "code": "rate_limited",
  "status": 429,
  "retryable": true,
  "retry_after_seconds": 12.0,
  "actor": "pandadad0214/academic-reference-checker"
}
```

## Sibling domain servers

- [`panda-public-funding-tools`](https://github.com/pandadad0214/panda-public-funding-tools) — Public money, filings and safety monitors: grants, contracts, SAM.gov bids, SBIR/STTR topics, SEC financials, clinical trials, Federal Register, recalls, VIN decode, EU tenders.
- [`panda-leads-tools`](https://github.com/pandadad0214/panda-leads-tools) — Public leads and enrichment: NPI providers, podcasts, local businesses, hiring signals, website enrichment, team pages, trucking carriers, IRS nonprofits, building permits, new Florida, Texas, New York and Colorado businesses, H-1B sponsors, French companies.
- [`panda-web-security-tools`](https://github.com/pandadad0214/panda-web-security-tools) — Site, email and agent safety: SPF/DKIM/DMARC audits, AI/SEO readiness, website change monitoring, hidden AI instructions scanner, bulk domain WHOIS/expiry, broken link checker, RSS and Atom feed monitor.

Index / compatibility mega-server: [panda-federation-tools](https://github.com/pandadad0214/panda-federation-tools) (use only when you truly need every tool).

## TDQS standard

New tools join this domain only while the count stays in the 3–15 band. Descriptions follow the checklist in the umbrella repo. See [tdqs-standard](https://github.com/pandadad0214/panda-federation-tools) / project docs.

Built by Panda Federation. MIT licensed.