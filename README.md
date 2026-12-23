# Alertadata MCP Server

<!-- alertadata-conversion-start -->
> **Explore & Download Full Daily Data on Alertadata**
> - **Interactive live explorer:** [Search public tenders, grants & new companies in your browser](https://alertadata.com/explorer/?ref=github)
> - **Free updated samples:** [Download fresh CSV/JSON samples](https://alertadata.com/samples?ref=github)
> - **Full catalog (53 unique products):** [44 live APIs & 31 daily CSV/JSON packs](https://alertadata.com/catalog?ref=github) · [AI Agents & MCP](https://alertadata.com/agents?ref=github)
> - **Launch offer:** **50% off** with code `LAUNCH50` until 16 March 2027 on standard Gumroad full data packs (excludes Apify API plans and the $9.90 Spain & Portugal starter pack).
<!-- alertadata-conversion-end -->

<!-- alertadata-quickstart-start -->
### 10-line quickstart (call the remote MCP endpoint)
```bash
# List all 13 Alertadata MCP tools over JSON-RPC 2.0 (no install needed)
curl -sS https://alertadata.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | head -c 500
# Interactive explorer: https://alertadata.com/explorer/?ref=github
# Full catalog & docs:  https://alertadata.com/catalog?ref=github
```
<!-- alertadata-quickstart-end -->

**Endpoint (remote, Streamable HTTP):** `https://alertadata.com/mcp`
**Website:** https://alertadata.com/?ref=github
**Catalog:** https://alertadata.com/catalog · **Free samples:** https://alertadata.com/samples

Alertadata is a remote [Model Context Protocol](https://modelcontextprotocol.io/) server for structured public data:

- **Job postings** taken directly from employer career pages (Spain, EU and other regions), not from LinkedIn or Indeed.
- **Public tenders and contract awards** from official procurement portals.
- **Official economic calendar, central bank rates, indicators, yield curves and FX reference rates.**

Nothing to install: point your MCP client at the URL above.

## Try the data in Google Colab (free, no install)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/alertadata/alertadata-mcp/blob/main/notebooks/alertadata_public_tenders_permits_quickstart.ipynb)

One-click notebook: load the live free sample of public tenders and building permits, filter by country or city and export to CSV/Excel. No sign-up, no API key. ([notebook source](notebooks/alertadata_public_tenders_permits_quickstart.ipynb))

## Add it to your client

### Cursor, VS Code and other clients that read `mcp.json`

Free tools only:

```json
{
  "mcpServers": {
    "alertadata": {
      "url": "https://alertadata.com/mcp"
    }
  }
}
```

Free and full (paid) data, with your own Apify API token:

```json
{
  "mcpServers": {
    "alertadata": {
      "url": "https://alertadata.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http alertadata https://alertadata.com/mcp
```

With your Apify token:

```bash
claude mcp add --transport http alertadata https://alertadata.com/mcp --header "Authorization: Bearer <YOUR_APIFY_TOKEN>"
```

### Claude.ai / ChatGPT

Add `https://alertadata.com/mcp` as a custom connector under Settings → Connectors.

### Quick check

```bash
curl -X POST https://alertadata.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Tools

### FREE PREVIEW (no token needed)

| Tool | What it does |
| --- | --- |
| `alertadata_list_datasets` | Lists the Alertadata datasets with price per record, record-count summary and data cut-off. Start here. |
| `alertadata_describe_dataset` | Input filters, typed output fields, pricing, freshness rules and copy-paste examples for one dataset. |
| `alertadata_sample_rows` | Rows from the free public samples (job postings and official economic calendar), paginated. |
| `alertadata_list_samples` | Lists the free public samples with row counts, data date and download/REST URLs. |
| `alertadata_get_sample` | Rows from one free public sample (max 50 rows per call), with an optional text filter. |

### FULL DATA (paid, with your own Apify token)

| Tool | What it does |
| --- | --- |
| `alertadata_count_jobs` | Counts matching job postings without downloading rows. |
| `alertadata_search_jobs` | Fetches job postings from employer career pages with your filters. |
| `alertadata_count_tenders` | Counts matching public tenders and contract awards. |
| `alertadata_search_tenders` | Fetches public tenders and contract awards from official procurement portals. |
| `alertadata_count_calendar` | Counts matching official economic calendar events, rates and indicators. |
| `alertadata_search_calendar` | Fetches official economic calendar events, central bank rates, yield curves and FX reference rates. |
| `alertadata_get_run` | Checks a run started by a search/count tool that did not finish in time. |
| `alertadata_get_rows` | Pages through the rows a finished run already fetched. |

Paid records are billed to your own Apify account. The first 10 records of every run are free. Without an Apify token, paid tools return an `access_required` message with the links to buy access.

## Examples

See [examples/EXAMPLES.md](examples/EXAMPLES.md): free previews, job postings in Madrid, public tenders published this week, and upcoming official economic releases.

## Main datasets on Apify

- Job postings: [Spain / EU and all sources](https://apify.com/alertadata/ofertas-empleo-espana-ue) · [Global ATS jobs](https://apify.com/alertadata/global-ats-jobs-api) · [USA](https://apify.com/alertadata/usa-jobs-api) · [UK](https://apify.com/alertadata/uk-jobs-api) · [Spain](https://apify.com/alertadata/spain-jobs-api) · [LatAm](https://apify.com/alertadata/latam-jobs-api) · [Greenhouse](https://apify.com/alertadata/greenhouse-jobs-api) · [Lever](https://apify.com/alertadata/lever-jobs-api) · [Ashby](https://apify.com/alertadata/ashby-jobs-api) · [JazzHR](https://apify.com/alertadata/jazzhr-jobs-api) · [ATS job board scraper](https://apify.com/alertadata/ats-job-board-scraper)
- Public tenders and contract awards: [all sources](https://apify.com/alertadata/public-tenders-contracts-api) · [EU TED](https://apify.com/alertadata/eu-ted-tenders-api) · [EU TED live search](https://apify.com/alertadata/ted-tenders-search) · [Spain](https://apify.com/alertadata/spain-public-tenders-api) · [Catalonia (PSCP)](https://apify.com/alertadata/catalonia-public-tenders-api) · [UK Find a Tender](https://apify.com/alertadata/uk-find-a-tender-api) · [US federal awards](https://apify.com/alertadata/us-federal-contract-awards-api) · [Australia AusTender](https://apify.com/alertadata/australia-austender-contracts-api) · [Latin America (Brazil + Colombia)](https://apify.com/alertadata/latin-america-public-tenders-api) · [Brazil PNCP](https://apify.com/alertadata/brazil-pncp-licitacoes-api) · [Colombia SECOP II](https://apify.com/alertadata/colombia-secop-contracts-api)
- [Official economic calendar and rates](https://apify.com/alertadata/official-economic-calendar-rates)
- Company records: [LEI company search (GLEIF)](https://apify.com/alertadata/lei-company-search) · [France company registry (BODACC + SIREN)](https://apify.com/alertadata/france-company-registry-api) · [Norway company registry (Enhetsregisteret)](https://apify.com/alertadata/norway-company-registry-api)
- All Alertadata actors: https://apify.com/alertadata

## Other ways to get the data

- Apify: https://apify.com/alertadata
- Gumroad (downloadable files): https://alertadata.gumroad.com
- Official MCP Registry: `com.alertadata/alertadata`
- Glama connector: https://glama.ai/mcp/connectors/com.alertadata/alertadata

## n8n workflow templates

Ready-made n8n workflows that use the Apify node for n8n: [n8n-templates](n8n-templates/README.md) (also in [integrations/n8n](integrations/n8n/README.md)).

- New public tenders in your sector, every morning
- New job postings, every morning
- Newly registered companies for prospecting, every morning
- This week's official economic calendar, every Monday
- Weekly public contract awards and winners

## Make scenario templates

Ready-to-import Make blueprints (`blueprint.json`) using the Alertadata Apify API: [make-templates](make-templates/README.md).

- Daily public tenders by sector or keyword (Google Sheets + Email)
- Daily new job postings by country or role (Google Sheets + Slack)
- Daily company registry changes (Google Sheets + Email)

## Custom alerts

Need a custom alert on this data? Request it here → https://alertadata.com/custom-alerts?ref=github

¿Necesitas un aviso a medida con estos datos? Pídelo aquí → https://alertadata.com/es/avisos-a-medida?ref=github

## Feedback

Found this server useful? A star on GitHub or a short issue on what you use it for helps other analysts find it. If you need an extra field, country or source, let us know at soporte@alertadata.com.

## License

This README and the documentation in this repository are released under the [MIT License](LICENSE).

## Try it on Glama

[![alertadata/alertadata-mcp MCP server](https://glama.ai/mcp/servers/alertadata/alertadata-mcp/badges/score.svg)](https://glama.ai/mcp/servers/alertadata/alertadata-mcp)

On the [Glama listing](https://glama.ai/mcp/servers/alertadata/alertadata-mcp) you can read the tool list, check the server score and test it online with the MCP Inspector before adding it to your client.
