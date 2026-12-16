# Alertadata: newly registered companies for prospecting, every morning (Apify)

## Newly registered companies for prospecting, every morning

Every day at 08:00 this workflow runs the **Alertadata Company Registry API: New Firms & Changes (EU/UK/US)** actor on Apify and keeps the companies registered in the countries and business activity you choose and first detected since yesterday. It adds them to a Google Sheet, one row per company, ready for prospecting, and e-mails you one digest.

### Setup
1. Install the Apify node: **Settings → Community nodes → Install →** `@apify/n8n-nodes-apify`.
2. Open the **Apify** node and select your **Apify API** credential (your own Apify API token, from Apify Console → Settings → API & Integrations).
3. In the Apify node, edit the input: `paises` (e.g. `FR`, `GB`, `NO`, `FI`), `actividad` (activity code prefix such as `62` for IT, or words such as `software` or `restaurant`), optionally `zonas` (e.g. `Lyon`) and `maxResultados`.
4. **Google Sheets**: select your credential and replace `YOUR_GOOGLE_SHEET_ID`.
5. **Gmail**: select your credential and replace `YOUR_EMAIL_ADDRESS`.

Google Sheets and Gmail are optional: delete the one you do not need.

**Actor:** `alertadata~company-registry-changes-api`

## Default actor input

```js
JSON.stringify({
  paises: ["FR"],
  tiposEvento: ["alta"],
  detectadosDesde: $now.minus({ days: 1 }).toFormat("yyyy-MM-dd"),
  orden: "detectados",
  maxResultados: 50
})
```

### Cost and filters
- You pay Apify per record returned; the first 10 records of every run are free. `maxResultados` (default 50) caps each run, and **Max total charge (USD)** in the Apify node adds a safety limit.
- `tiposEvento: ["alta"]` keeps new registrations, and `detectadosDesde` is set to yesterday, so each morning brings the companies first detected since then.
- Only company records are returned, never personal data.
- Data: [Alertadata on Apify](https://apify.com/alertadata/company-registry-changes-api) · https://alertadata.com

## File

- [`workflow.json`](workflow.json): import it in n8n (Workflows → Import from file, or paste it on the canvas).

[All Alertadata n8n templates](../README.md)
