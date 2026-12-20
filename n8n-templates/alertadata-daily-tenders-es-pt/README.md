# Alertadata: licitaciones públicas nuevas de España y Portugal cada mañana (n8n)

Plantilla gratuita y lista para importar en [n8n](https://n8n.io). Cada mañana a las 08:00 (hora de Madrid) recibes en **Telegram** o por **correo** las licitaciones públicas de **España y Portugal** detectadas desde el día anterior y todavía abiertas, filtradas por tus palabras clave.

**Fuente de datos:** [API de licitaciones de Alertadata en Apify](https://apify.com/alertadata/public-tenders-contracts-api) (actor `alertadata~public-tenders-contracts-api`), con los países `ES` y `PT`. Solo usa el nodo HTTP Request estándar de n8n: no necesitas instalar nodos de la comunidad.

## Pasos

1. Descarga [`workflow.json`](workflow.json) e impórtalo en n8n: **Workflows → Import from file** (o copia el contenido y pégalo en el lienzo).
2. Nodo **Alertadata – licitaciones ES/PT**: crea una credencial **Header Auth** con nombre `Authorization` y valor `Bearer TU_TOKEN_DE_APIFY` (Apify Console → Settings → API & Integrations). La plantilla no contiene ninguna clave.
3. Nodo **Tus palabras clave**: cambia `palabrasClave` (separadas por comas, p. ej. `obra, limpieza, software`; vacío = todas) y `maxEnResumen`.
4. Elige el canal y **actívalo** (ambos vienen desactivados):
   - **Telegram**: tu credencial de bot y `TU_CHAT_ID`.
   - **Correo**: tu credencial de Gmail y `TU_CORREO` (o cámbialo por el nodo Send Email con SMTP).
5. Pulsa **Execute workflow** para probar y después actívalo.

## Coste
Pagas a Apify por registro devuelto; cada ejecución está limitada a `maxResultados: 50`.

## ¿Quieres la serie completa?
- Serie diaria completa de licitaciones de España y Portugal: https://alertadata.com/es/licitaciones-espana-portugal?ref=n8n
- Paquete de datos descargable (9,90 USD): https://alertadata.gumroad.com/l/espana-portugal-licitaciones-borme?ref=n8n

Dudas o avisos a medida: soporte@alertadata.com
