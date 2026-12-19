# Daily new job postings by country or role (Make)

Imports a Make scenario that runs [Alertadata Job Postings API](https://apify.com/alertadata/ofertas-empleo-espana-ue) every morning, logs every job posting first seen in the last 24 hours to Google Sheets, and posts a single digest to Slack (or swap Module 6 for Email/Gmail).

- **Blueprint:** [blueprint.json](blueprint.json)
- **Endpoint:** `POST https://api.apify.com/v2/acts/alertadata~ofertas-empleo-espana-ue/run-sync-get-dataset-items`
- **Default filters:** `modo: "nuevas"`, `ventanaHoras: 24`, `paises: ["ES"]`, `titulos: []` (leave empty for all roles, or add e.g. `["Data Engineer", "DevOps"]`), `maxResultados: 50`.
- **Google Sheet columns (`Jobs` tab):** `id, titulo, empresa, pais, ciudad, remoto, departamento, nivel_experiencia, jornada, tipo_contrato, fecha_publicacion, visto_por_primera_vez, url, ats`.

## Setup

1. Import [blueprint.json](blueprint.json) into a new Make scenario.
2. Replace `YOUR_APIFY_API_TOKEN` in Module 1 with your Apify token and adjust `paises`, `titulos`, `remoto`, or `empresas` as needed.
3. Connect Google Sheets (`YOUR_GOOGLE_SHEET_ID`) and Slack (`YOUR_SLACK_CHANNEL_ID`).
4. Run once to test, then schedule daily at 08:00.

Need managed job market alerts with zero setup? → https://alertadata.com/custom-alerts?ref=make
