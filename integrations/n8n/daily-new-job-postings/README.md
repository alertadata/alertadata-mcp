# Alertadata: new job postings every morning (Apify)

## New job postings for your search, every morning

Every day at 08:00 this workflow runs the **Alertadata – Job Postings API** actor on Apify in `nuevas` mode, which returns only the postings first seen in the last 24 hours, so a daily schedule brings no duplicates. It adds them to a Google Sheet and e-mails you one digest.

Job postings come directly from employer career pages (Greenhouse, Lever, Ashby, Workable and similar).

### Setup
1. Install the Apify node: **Settings → Community nodes → Install →** `@apify/n8n-nodes-apify`.
2. Open the **Apify** node and select your **Apify API** credential (your own Apify API token, from Apify Console → Settings → API & Integrations).
3. In the Apify node, edit the input: `titulos` (job titles to match), `paises` (e.g. `ES`, `DE`, `FR`), optionally `ciudades`, `remoto` or `empresas`, and `maxResultados`.
4. **Google Sheets**: select your credential and replace `YOUR_GOOGLE_SHEET_ID`.
5. **Gmail**: select your credential and replace `YOUR_EMAIL_ADDRESS`.

Google Sheets and Gmail are optional: delete the one you do not need.

**Actor:** `alertadata~ofertas-empleo-espana-ue`

## Default actor input

```js
JSON.stringify({
  modo: "nuevas",
  ventanaHoras: 24,
  paises: ["ES"],
  titulos: ["data analyst", "analista de datos"],
  maxResultados: 50
})
```

### Cost and filters
- You pay Apify per job returned; the first 10 records of every run are free. `maxResultados` (default 50) caps each run, and **Max total charge (USD)** in the Apify node adds a safety limit.
- `ventanaHoras: 24` matches a daily schedule. For a weekly schedule use `168`.
- For Spain only you can also use the actor `alertadata~spain-jobs-api` (same inputs, without `paises`).
- Data: [Alertadata on Apify](https://apify.com/alertadata/ofertas-empleo-espana-ue) · https://alertadata.com

## File

- [`workflow.json`](workflow.json): import it in n8n (Workflows → Import from file, or paste it on the canvas).

[All Alertadata n8n templates](../README.md)
