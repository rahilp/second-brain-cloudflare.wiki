# How to Upgrade

Upgrading Second Brain is simple: **pull the latest code and redeploy.** You do **not** need to run any database migrations by hand — the Worker migrates its own schema automatically on the first request after each deploy.

> No new environment variables are needed unless a release note says otherwise.

---

## One-Click Deploy (recommended)

If you deployed with the "Deploy to Cloudflare" button:

1. Open your fork at `github.com/YOUR-USERNAME/second-brain-cloudflare`.
2. Click **Sync fork → Update branch**. This pulls the latest release and triggers an automatic redeploy.
3. Done. The first request after deploy applies any schema changes for you.

To confirm it deployed: **Workers & Pages → your Worker → Deployments** should show a recent timestamp.

---

## Manual Deploy (fork + terminal)

If you deploy from your machine:

```bash
# One-time: add the upstream remote if you haven't already
git remote add upstream https://github.com/rahilp/second-brain-cloudflare.git

git pull upstream main
npm install
npm run deploy
```

That's it. Send a test recall or open your web UI to confirm everything works.

---

## What about database migrations?

**You don't need to run them manually.** The Worker calls `initializeDatabase()` on the first request after every deploy. It creates the table if it's missing and adds any new columns idempotently — already-present columns are skipped safely. So an upgrade just needs a redeploy; the schema catches up on its own.

(If you're setting up a brand-new database from the terminal, `npm run db:migrate:remote` still initializes it — but that's for first-time setup, not upgrades.)

---

## Troubleshooting

If something looks off after an upgrade:

- Give it one request — the schema migration runs on the first request after deploy.
- Confirm the deploy actually landed (Deployments tab shows a recent timestamp).
- Check the **release notes** for the version you're moving to in case it calls out anything special.

Still stuck? [Open an issue](https://github.com/rahilp/second-brain-cloudflare/issues) with your upgrade method, the error message, and which version you upgraded from and to.
