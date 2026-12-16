# Alertadata: this week's official economic calendar every Monday (Apify)

## This week's official economic calendar, every Monday

Every Monday at 07:30 this workflow runs the **Alertadata – Economic Calendar API & Official Central Bank Rates** actor on Apify for the next 7 days, writes the scheduled releases and central bank events to a Google Sheet and e-mails you the week's agenda grouped by day.

### Setup
1. Install the Apify node: **Settings → Community nodes → Install →** `@apify/n8n-nodes-apify`.
2. Open the **Apify** node and select your **Apify API** credential (your own Apify API token, from Apify Console → Settings → API & Integrations).
3. In the Apify node, edit the input: `countries` (e.g. `EA`, `US`, `GB`, `JP`), `importance` (`high`, `medium`, `low`) and `timezone` (e.g. `Europe/Madrid`, `America/New_York`).
4. **Google Sheets**: select your credential and replace `YOUR_GOOGLE_SHEET_ID`.
5. **Gmail**: select your credential and replace `YOUR_EMAIL_ADDRESS`.

Google Sheets and Gmail are optional: delete the one you do not need.

**Actor:** `alertadata~official-economic-calendar-rates`

## Default actor input

```js
JSON.stringify({
  dataset: "calendar",
  countries: ["EA", "US", "GB"],
  importance: ["high"],
  dateFrom: $now.toFormat("yyyy-MM-dd"),
  dateTo: $now.plus({ days: 6 }).toFormat("yyyy-MM-dd"),
  timezone: "Europe/Madrid",
  fieldLanguage: "en",
  maxItems: 100
})
```

### Cost and other datasets
- You pay Apify per record returned; the first 10 records of every run are free. `maxItems` (default 100) caps each run, and **Max total charge (USD)** in the Apify node adds a safety limit.
- The same actor also serves `policy_rates`, `central_bank_meetings`, `indicators`, `yield_curves` and `fx_reference`: change `dataset` to use them.
- Data: [Alertadata on Apify](https://apify.com/alertadata/official-economic-calendar-rates) · https://alertadata.com

## File

- [`workflow.json`](workflow.json): import it in n8n (Workflows → Import from file, or paste it on the canvas).

[All Alertadata n8n templates](../README.md)
