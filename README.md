# AI Website Audit

An n8n workflow that receives a website URL through a webhook, fetches and extracts the page data, asks an LLM for an audit, and responds to the caller.

![n8n](https://img.shields.io/badge/n8n-2.46.6-orange) ![Docker Compose](https://img.shields.io/badge/Docker%20Compose-blue) ![OpenRouter](https://img.shields.io/badge/OpenRouter-purple)

## Workflow

![Workflow](docs/workflow_website_audit.png)

1. **Webhook** — `POST /website-audit`, responds through a response node.
2. **Validate URL** — Code node that validates `url` and `language` and normalizes the URL.
3. **Valid URL?** — IF node checking `$json.valid`; invalid URLs take the false branch.
4. **Fetch Website** — HTTP Request node fetching `{{ $json.url }}` as text into `html`.
5. **Extract HTML** — extracts title, meta tags, headings, images, links and body text.
6. **Build Payload** — Code node that builds the facts and the payload text.
7. **OpenRouter Chat Model** — supplies `nvidia/nemotron-3-ultra-550b-a55b:free` to **AI Audit**.
8. **AI Audit** — Chain LLM node that generates the audit.
9. **Respond Success** — JSON response with `status`, `project`, `url`, `facts` and `audit` (HTTP 200).
10. **Respond Invalid URL** — JSON response with `status` and `message` (HTTP 400), on the false branch of **Valid URL?**.

## Prerequisites

- Docker and Docker Compose v2
- OpenRouter credentials for the LLM provider used by the workflow
- `curl`

## Quick start

1. Copy the example environment file:

   ```sh
   cp .env.example .env
   ```

2. Generate the secret asked for by `.env.example` and set it in `.env`:

   ```sh
   openssl rand -hex 32
   ```

   Use the output as the value of `N8N_ENCRYPTION_KEY`.

3. Start n8n and check its status:

   ```sh
   docker compose up -d
   docker compose ps
   ```

4. Open `http://localhost:5678/` (the port mapped in `docker-compose.yml`) and create the owner account.

5. Import `workflows/ai-website-audit.json`.

6. Create the OpenRouter credential the workflow needs (`openRouterApi`, named "OpenRouter account").

7. Replace any placeholder token you left in the nodes, then **Publish** the workflow.

## Usage

Test URL — click **Execute workflow** in n8n first; it listens for one request only:

```sh
curl -X POST http://localhost:5678/webhook-test/website-audit \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","language":"en"}'
```

Production URL (published workflow):

```sh
curl -X POST http://localhost:5678/webhook/website-audit \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com","language":"en"}'
```

`language` accepts `fr`, `en` or `ar` and defaults to `fr`. An invalid URL is rejected by **Validate URL**, for example an internal host:

```sh
curl -i -X POST http://localhost:5678/webhook/website-audit \
  -H 'Content-Type: application/json' \
  -d '{"url":"http://localhost","language":"en"}'
```

Response (HTTP 400, from **Respond Invalid URL**):

```json
{"status":"error","message":"Hote interne refuse"}
```

## Environment variables

| Variable | Description |
| --- | --- |
| `GENERIC_TIMEZONE` | Timezone passed to n8n (`Africa/Tunis` in the example). |
| `TZ` | Container timezone (`Africa/Tunis` in the example). |
| `N8N_ENCRYPTION_KEY` | Secret used by n8n to encrypt stored credentials; replaces `YOUR_RANDOM_SECRET_KEY`. |
| `N8N_HOST` | Host used by n8n (`localhost`). |
| `N8N_PORT` | Port used by n8n (`5678`). |
| `N8N_PROTOCOL` | Protocol used by n8n (`http`). |
| `WEBHOOK_URL` | Base URL used for webhooks (`http://localhost:5678/`). |

## Project structure

```text
.
├── .env.example
├── .gitignore
├── README.md
├── docker-compose.yml
└── workflows/
    └── ai-website-audit.json
```

## Security notes

- Never commit `.env`; it is excluded by `.gitignore`.
- Never commit workflow exports containing tokens.
- Keep n8n bound to `127.0.0.1` as defined in `docker-compose.yml`.
- Back up `N8N_ENCRYPTION_KEY`.
