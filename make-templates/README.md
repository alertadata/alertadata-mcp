# Alertadata Make scenario templates

Free, ready-to-import [Make](https://www.make.com/) scenario blueprints (`blueprint.json`) that call the Alertadata actors on [Apify](https://apify.com/alertadata) via the built-in Make **HTTP** module (`run-sync-get-dataset-items`). Each scenario runs on a daily schedule, writes every new record to Google Sheets, and sends one digest by Email or Slack.

| Template | Actor on Apify | Destinations | What you get |
| --- | --- | --- | --- |
| [Daily public tenders by sector or keyword](daily-public-tenders-by-sector/blueprint.json) | [Public Tenders & Awards API](https://apify.com/alertadata/public-tenders-contracts-api) | Google Sheets + Email | Open public tenders first detected since yesterday matching your sector, keywords and countries |
| [Daily new job postings by country or role](daily-new-job-postings/blueprint.json) | [Job Postings API](https://apify.com/alertadata/ofertas-empleo-espana-ue) | Google Sheets + Slack (or Email) | Job postings from employer career pages first seen in the last 24 hours, filtered by country and job title |
| [Daily company registry changes](daily-company-registry-changes/blueprint.json) | [Company Registry API: New Firms & Changes](https://apify.com/alertadata/company-registry-changes-api) | Google Sheets + Email | Newly registered companies and official registry events detected since yesterday |

## How to import a blueprint in Make

1. Download the `blueprint.json` file from the template folder you want.
2. In Make, open **Scenarios → Create a new scenario**.
3. Click the **More (`...`)** menu in the bottom toolbar and choose **Import Blueprint**, then select the downloaded `blueprint.json`.
4. Open Module **1 (HTTP – Make a request)** and replace `YOUR_APIFY_API_TOKEN` in the URL with your Apify API token (**Apify Console → Settings → API & Integrations**). No keys or tokens are stored in these blueprints.
5. Edit the JSON request body in Module **1** to adjust your filters (countries, sector, job titles, event types, `maxResultados`, etc.). All input parameters match the official actor input schemas on Apify.
6. Connect your **Google Sheets** account (replace `YOUR_GOOGLE_SHEET_ID`) and your **Email** or **Slack** account (replace `YOUR_EMAIL_ADDRESS` or `YOUR_SLACK_CHANNEL_ID`). Either branch of the Router is optional — delete the one you do not need, or swap Email for Slack, Microsoft Teams, HubSpot, Airtable, etc.
7. Click **Run once** to verify the output, then turn on **Scheduling** (e.g., Every day at `08:00`, time zone `Europe/Madrid`).

## Want managed alerts without maintaining Make scenarios?

If you prefer ready-to-read daily or weekly alerts delivered directly to your inbox, Slack or webhook — filtered by CPV, sector, country, company or role — request a custom alert:

→ https://alertadata.com/custom-alerts?ref=make
