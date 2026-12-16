# Alertadata: new public tenders in your sector every morning (Apify)

## New public tenders in your sector, every morning

Every day at 08:00 this workflow runs the **Alertadata – Public Tenders & Awards API** actor on Apify, keeps the tenders first detected since yesterday in your sector and countries, adds them to a Google Sheet and e-mails you one digest.

### Setup
1. Install the Apify node: **Settings → Community nodes → Install →** `@apify/n8n-nodes-apify`.
2. Open the **Apify** node and select your **Apify API** credential (your own Apify API token, from Apify Console → Settings → API & Integrations).
3. In the Apify node, edit the input: `sectores` (e.g. `tecnologia`, `construccion_ingenieria`, `salud`, `energia_agua`), `paises` (e.g. `ES`, `DE`, `FR`), optionally `texto` (keywords that must all appear, e.g. `solar panels`) and `maxResultados`.
4. **Google Sheets**: select your credential and replace `YOUR_GOOGLE_SHEET_ID`.
5. **Gmail**: select your credential and replace `YOUR_EMAIL_ADDRESS`.

Google Sheets and Gmail are optional: delete the one you do not need.

**Actor:** `alertadata~public-tenders-contracts-api`

## Default actor input

```js
JSON.stringify({
  tiposRegistro: ["licitacion"],
  sectores: ["tecnologia"],
  paises: ["ES"],
  soloPlazoAbierto: true,
  detectadosDesde: $now.minus({ days: 1 }).toFormat("yyyy-MM-dd"),
  orden: "detectados",
  maxResultados: 50
})
```

### Cost and filters
- You pay Apify per record returned; the first 10 records of every run are free. `maxResultados` (default 50) caps each run, and **Max total charge (USD)** in the Apify node adds a safety limit.
- `detectadosDesde` is set to yesterday, so each morning brings the tenders first detected since then.
- Use `texto` to filter by keyword, or `cpv` instead of `sectores` to filter by CPV code prefix (e.g. `72` for IT services).
- Data: [Alertadata on Apify](https://apify.com/alertadata/public-tenders-contracts-api) · https://alertadata.com

## File

- [`workflow.json`](workflow.json): import it in n8n (Workflows → Import from file, or paste it on the canvas).

[All Alertadata n8n templates](../README.md)
