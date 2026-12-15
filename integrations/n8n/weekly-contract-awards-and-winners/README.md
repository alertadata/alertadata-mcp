# Alertadata: weekly public contract awards and winners (Apify)

## Who won public contracts in your sector, every week

Every Monday at 08:30 this workflow runs the **Alertadata – Public Tenders & Awards API** actor on Apify for contract awards published in the last 7 days, keeps those with a company as winner, sorts them by value, adds them to a Google Sheet and e-mails you one weekly summary.

### Setup
1. Install the Apify node: **Settings → Community nodes → Install →** `@apify/n8n-nodes-apify`.
2. Open the **Apify** node and select your **Apify API** credential (your own Apify API token, from Apify Console → Settings → API & Integrations).
3. In the Apify node, edit the input: `sectores`, `paises`, `importeMin` (minimum value) and `maxResultados`. Add `adjudicatario` to follow one company.
4. **Google Sheets**: select your credential and replace `YOUR_GOOGLE_SHEET_ID`.
5. **Gmail**: select your credential and replace `YOUR_EMAIL_ADDRESS`.

Google Sheets and Gmail are optional: delete the one you do not need.

**Actor:** `alertadata~public-tenders-contracts-api`

## Default actor input

```js
JSON.stringify({
  tiposRegistro: ["adjudicacion"],
  sectores: ["tecnologia"],
  paises: ["ES", "DE", "FR"],
  ultimosDias: 7,
  importeMin: 100000,
  soloConAdjudicatario: true,
  orden: "importe",
  maxResultados: 50
})
```

### Cost and filters
- You pay Apify per record returned; the first 10 records of every run are free. `maxResultados` (default 50) caps each run, and **Max total charge (USD)** in the Apify node adds a safety limit.
- `soloConAdjudicatario: true` keeps only awards that name the winning company.
- Data: [Alertadata on Apify](https://apify.com/alertadata/public-tenders-contracts-api) · https://alertadata.com

## File

- [`workflow.json`](workflow.json): import it in n8n (Workflows → Import from file, or paste it on the canvas).

[All Alertadata n8n templates](../README.md)
