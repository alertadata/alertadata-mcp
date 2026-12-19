# Daily public tenders by sector or keyword (Make)

Imports a Make scenario that runs [Alertadata Public Tenders & Awards API](https://apify.com/alertadata/public-tenders-contracts-api) every morning, appends each newly detected open tender to Google Sheets, and emails you a single HTML digest.

- **Blueprint:** [blueprint.json](blueprint.json)
- **Endpoint:** `POST https://api.apify.com/v2/acts/alertadata~public-tenders-contracts-api/run-sync-get-dataset-items`
- **Default filters:** `tiposRegistro: ["licitacion"]`, `sectores: ["tecnologia"]`, `paises: ["ES"]`, `soloPlazoAbierto: true`, `detectadosDesde` = yesterday, `orden: "detectados"`, `maxResultados: 50`.
- **Google Sheet columns (`Tenders` tab):** `id, titulo, organismo, pais, region, sector, cpv, importe, moneda, f_publicacion, f_limite, estado, url, fuente`.

## Setup

1. Import [blueprint.json](blueprint.json) into a new Make scenario.
2. Replace `YOUR_APIFY_API_TOKEN` in Module 1 with your Apify token and adjust `paises`, `sectores`, `cpv`, or `texto` as needed.
3. Connect Google Sheets (`YOUR_GOOGLE_SHEET_ID`) and Email (`YOUR_EMAIL_ADDRESS`).
4. Run once to test, then schedule daily at 08:00.

Need managed tender alerts with zero setup? → https://alertadata.com/custom-alerts?ref=make
