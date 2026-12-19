# Daily company registry changes (Make)

Imports a Make scenario that runs [Alertadata Company Registry API: New Firms & Changes](https://apify.com/alertadata/company-registry-changes-api) every morning, logs newly registered companies or official registry changes to Google Sheets, and sends you a single HTML email digest.

- **Blueprint:** [blueprint.json](blueprint.json)
- **Endpoint:** `POST https://api.apify.com/v2/acts/alertadata~company-registry-changes-api/run-sync-get-dataset-items`
- **Default filters:** `paises: ["FR"]`, `tiposEvento: ["alta"]`, `detectadosDesde` = yesterday, `orden: "detectados"`, `maxResultados: 50`.
- **Google Sheet columns (`Companies` tab):** `id, nombre, numero_registro, pais, forma_juridica, actividad_codigo, actividad, tipo_evento, f_evento, f_constitucion, municipio, codigo_postal, capital, moneda, estado, fuente_url_ficha, fuente`.

## Setup

1. Import [blueprint.json](blueprint.json) into a new Make scenario.
2. Replace `YOUR_APIFY_API_TOKEN` in Module 1 with your Apify token and adjust `paises`, `tiposEvento`, `actividad`, or `zonas` as needed.
3. Connect Google Sheets (`YOUR_GOOGLE_SHEET_ID`) and Email (`YOUR_EMAIL_ADDRESS`).
4. Run once to test, then schedule daily at 08:00.

Need managed company registry alerts with zero setup? → https://alertadata.com/custom-alerts?ref=make
