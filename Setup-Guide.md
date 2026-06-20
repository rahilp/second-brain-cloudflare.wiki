<html><head></head><body><h1>Setup Guide</h1><p>The recommended setup uses Cloudflare's one-click deployment. It provisions the required resources and deploys Second Brain automatically.</p><h2>One-click deployment</h2><p><a href="https://deploy.workers.cloudflare.com/?url=https://github.com/rahilp/second-brain-cloudflare"><img src="https://deploy.workers.cloudflare.com/button" alt="Deploy to Cloudflare"></a></p><p>Click the button above to begin.</p><p>Cloudflare will:</p><ul><li><p>Fork the repository into your GitHub account</p></li><li><p>Create the D1 database</p></li><li><p>Create the Vectorize index</p></li><li><p>Create the OAuth KV namespace</p></li><li><p>Prompt you for the required configuration values</p></li><li><p>Deploy the Worker</p></li></ul><h3>Before you deploy</h3><p>Create an authentication token. This token acts as the password for your Second Brain.</p><p>A randomly generated token is recommended:</p><pre><code class="language-bash">openssl rand -base64 32
</code></pre><p>You may also use a memorable phrase, such as:</p><pre><code class="language-text">coffee-lover-2026
</code></pre><p>Store the token somewhere secure. You will need it to authorize AI clients, test the deployment, and regain access later.</p><h3>Deployment values</h3><p>When Cloudflare displays the configuration form, enter these values exactly:</p>
FIELD | VALUE
-- | --
AUTH_TOKEN | The token you created above
DIMENSION | 384
METRIC | cosine

<p>An index created with different dimensions or a different metric will not work correctly with the configured embedding model.</p><h3>Worker URL not found</h3><p>Open the Cloudflare dashboard and go to:</p><p><strong>Workers &amp; Pages → second-brain</strong></p><p>The Worker URL appears near the top of the deployment page.</p></body></html># Setup Guide

The recommended setup uses Cloudflare's one-click deployment. It provisions the required resources and deploys Second Brain automatically.

## One-click deployment

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/rahilp/second-brain-cloudflare)

Click the button above to begin.

Cloudflare will:

* Fork the repository into your GitHub account
* Create the D1 database
* Create the Vectorize index
* Create the OAuth KV namespace
* Prompt you for the required configuration values
* Deploy the Worker

### Before you deploy

Create an authentication token. This token acts as the password for your Second Brain.

A randomly generated token is recommended:

```bash
openssl rand -base64 32
```

You may also use a memorable phrase, such as:

```text
coffee-lover-2026
```

Store the token somewhere secure. You will need it to authorize AI clients, test the deployment, and regain access later.

### Deployment values

When Cloudflare displays the configuration form, enter these values exactly:

| FIELD      | VALUE                       |
| ---------- | --------------------------- |
| AUTH_TOKEN | The token you created above |
| DIMENSION  | `384`                       |
| METRIC     | `cosine`                    |

> [!IMPORTANT]
> Keep `DIMENSION` set to `384` and `METRIC` set to `cosine`. These values must match the embedding model used by Second Brain.

Continue through the Cloudflare deployment prompts. The remaining resources will be provisioned automatically.

## After deployment

### Find your Worker URL

In the Cloudflare dashboard, open:

**Workers & Pages → second-brain**

Your Worker URL will look similar to:

```text
https://second-brain.your-subdomain.workers.dev
```

Copy this URL. You will use it when connecting AI clients.

### Open the dashboard

Visit your Worker URL in a browser:

```text
https://YOUR-WORKER-URL
```

The database schema is created automatically on the first request. You do not need to run SQL commands or apply a migration manually.

### Test the deployment

Replace `YOUR-WORKER-URL` and `YOUR-AUTH-TOKEN` with your own values:

```bash
curl -X POST https://YOUR-WORKER-URL/capture \
  -H "Authorization: Bearer YOUR-AUTH-TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content":"second brain is working","source":"test"}'
```

A successful response will look like:

```json
{"ok":true,"id":"..."}
```

Your Second Brain is now deployed. Continue to the [[Connect to AI Clients](https://chatgpt.com/wiki/Connect-to-AI-Clients)](../../wiki/Connect-to-AI-Clients) guide to connect ChatGPT, Claude, Claude Code, Codex, and other MCP clients.

<details>
<summary><strong>Manual setup</strong></summary>

Use manual setup when you want to deploy from a local clone or need more control over the Cloudflare resources.

### Prerequisites

* Node.js 18 or newer
* A [[Cloudflare account](https://dash.cloudflare.com/sign-up)](https://dash.cloudflare.com/sign-up)
* Git
* npm

The Cloudflare free tier is sufficient for personal use.

### 1. Clone and install

```bash
git clone https://github.com/rahilp/second-brain-cloudflare.git
cd second-brain-cloudflare
npm install
```

### 2. Authenticate with Cloudflare

```bash
npx wrangler login
```

### 3. Create the D1 database

```bash
npm run db:create
```

Copy the generated database ID into the D1 binding in your Wrangler configuration file.

### 4. Create the Vectorize index

```bash
npm run vectors:create
```

The Vectorize index must use:

| SETTING    | VALUE    |
| ---------- | -------- |
| Dimensions | `384`    |
| Metric     | `cosine` |

### 5. Set the authentication token

Generate a token:

```bash
openssl rand -base64 32
```

Save the generated value, then store it as a Cloudflare secret:

```bash
npx wrangler secret put AUTH_TOKEN
```

Paste the generated token when prompted.

### 6. Deploy

```bash
npm run deploy
```

The database schema and indexes are created automatically on the first request.

### Useful scripts

| SCRIPT                      | DESCRIPTION                                |
| --------------------------- | ------------------------------------------ |
| `npm run dev`               | Start the local development server         |
| `npm run deploy`            | Deploy the Worker to Cloudflare            |
| `npm run db:create`         | Create the D1 database                     |
| `npm run db:migrate`        | Apply the schema to local D1               |
| `npm run db:migrate:remote` | Apply the schema to the remote D1 database |
| `npm run vectors:create`    | Create the Vectorize index                 |

</details>

<details>
<summary><strong>Local development</strong></summary>

Start the local Worker:

```bash
npm run dev
```

The database schema will be created on the first request.

Cloudflare Vectorize and Workers AI are remote services. During fully local development, embedding requests may be unavailable. Entries will still be stored in D1, but semantic search will require the remote services.

To run the Worker against remote Cloudflare resources:

```bash
npx wrangler dev --remote
```

</details>

<details>
<summary><strong>Troubleshooting</strong></summary>

### Unauthorized response

An `Unauthorized` response usually means the supplied token does not match the `AUTH_TOKEN` configured for the Worker.

Confirm that your request includes:

```http
Authorization: Bearer YOUR-AUTH-TOKEN
```

To replace the token for a one-click deployment:

1. Open the Cloudflare dashboard.
2. Go to **Workers & Pages → second-brain**.
3. Open **Settings → Variables and Secrets**.
4. Edit or replace `AUTH_TOKEN`.
5. Redeploy the Worker if Cloudflare prompts you to do so.

To replace the token from a local project:

```bash
npx wrangler secret put AUTH_TOKEN
```

### Database table not found

The database schema should be created automatically on the first request.

To apply it manually:

```bash
npm run db:migrate:remote
```

### Semantic search is not working

Confirm that the Vectorize index was created with these settings:

| SETTING    | VALUE    |
| ---------- | -------- |
| Dimensions | `384`    |
| Metric     | `cosine` |

An index created with different dimensions or a different metric will not work correctly with the configured embedding model.

### Worker URL not found

Open the Cloudflare dashboard and go to:

**Workers & Pages → second-brain**

The Worker URL appears near the top of the deployment page.

</details>