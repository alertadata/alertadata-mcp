# Alertadata n8n workflow templates

Free, ready-made [n8n](https://n8n.io) workflows that use the official **Apify** node for n8n (`@apify/n8n-nodes-apify`) to run the Alertadata actors on [Apify](https://apify.com/alertadata). Each workflow runs on a schedule, formats the results, adds them to a Google Sheet and e-mails you one digest.

| Template | Actor on Apify | Schedule | What you get |
| --- | --- | --- | --- |
| [New public tenders in your sector or by keyword, every morning](daily-public-tenders-by-sector/workflow.json) | [Public Tenders & Awards API](https://apify.com/alertadata/public-tenders-contracts-api) | Daily 08:00 | Tenders first detected since yesterday in your sector, keywords and countries, still open for submission |
| [Licitaciones públicas nuevas de España y Portugal cada mañana, por Telegram o correo (en castellano)](alertadata-daily-tenders-es-pt/) | [Public Tenders & Awards API](https://apify.com/alertadata/public-tenders-contracts-api) | Daily 08:00 | ES and PT tenders first detected since yesterday, filtered by your keywords, sent to Telegram or e-mail (HTTP Request node only) |
| [New job postings, every morning](daily-new-job-postings/workflow.json) | [Job Postings API](https://apify.com/alertadata/ofertas-empleo-espana-ue) | Daily 08:00 | Job postings from employer career pages first seen in the last 24 hours, by title and country |
| [Newly registered companies for prospecting, every morning](daily-new-companies-for-prospecting/workflow.json) | [Company Registry API: New Firms & Changes](https://apify.com/alertadata/company-registry-changes-api) | Daily 08:00 | Companies registered in your countries and business activity, first detected since yesterday |
| [This week's official economic calendar, every Monday](weekly-economic-calendar/workflow.json) | [Economic Calendar API & Official Central Bank Rates](https://apify.com/alertadata/official-economic-calendar-rates) | Monday 07:30 | High-importance releases and central bank events for the next 7 days, grouped by day |
| [Weekly public contract awards and winners](weekly-contract-awards-and-winners/workflow.json) | [Public Tenders & Awards API](https://apify.com/alertadata/public-tenders-contracts-api) | Monday 08:30 | Contract awards of the last 7 days with the winning company, largest first |

Schedule times use the workflow time zone, set to `Europe/Madrid`; change it in the workflow settings if you prefer another one.

## How to use a template

1. In n8n, install the Apify node: **Settings → Community nodes → Install →** `@apify/n8n-nodes-apify`.
2. Download the `workflow.json` file of the template and import it: **Workflows → Import from file**, or copy the file content and paste it on the canvas.
3. Open the **Apify** node and select your own **Apify API** credential with your Apify API token (Apify Console → Settings → API & Integrations). The templates contain no keys or tokens.
4. Edit the actor input in the Apify node (sector, keywords, countries, job titles, business activity, importance…) to match what you follow.
5. Select your Google Sheets and Gmail credentials and replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_EMAIL_ADDRESS`. Both destinations are optional: delete the one you do not need, or replace them with Slack, Microsoft Teams, Airtable or any other n8n node.
6. Run the workflow once to check the result, then activate it.

Each workflow also includes these instructions as notes on the canvas.

## Tested

The templates were imported into n8n 2.50 with the Apify community node 0.10 and run against the live Alertadata actors on Apify (small runs of 5 records). The actor calls, the formatting steps and the e-mail digests produced the expected rows.

## Cost

Apify bills the records returned by each run to your own Apify account; the first 10 records of every run are free. Every template caps the records per run (`maxResultados` or `maxItems`, 50 or 100 by default) and sets a maximum charge per run in the Apify node.

## More Alertadata data

- All Alertadata actors: https://apify.com/alertadata
- Templates on the web: https://alertadata.com/n8n
- Custom alerts, delivered for you: https://alertadata.com/custom-alerts?ref=n8n
- MCP server for AI assistants: https://alertadata.com/mcp
- Website: https://alertadata.com
- The same templates are also in [`integrations/n8n`](../integrations/n8n).

## License

MIT, see the [LICENSE](../LICENSE) file.
