# How to Upgrade

Upgrading Second Brain is simple: **get the latest Worker deployed.** You do **not** need to run any database migrations by hand — the Worker migrates its own schema automatically on the first request after each deploy.

> No new environment variables are needed unless a release note says otherwise.

Whichever way you upgrade, your memories, password, and connected tools are
preserved. The new Worker updates its database schema automatically and keeps
the existing data in place.

---

## Desktop app (easiest — works however you originally deployed)

The [desktop app](https://github.com/rahilp/second-brain-cloudflare/releases/latest) can upgrade any Second Brain on a `.workers.dev` address, including ones set up with the one-click button or manually.

**If you already use the app:** it checks your deployed version on launch and offers the upgrade automatically — accept the prompt, sign in to Cloudflare when asked, done.

> On a team brain, only the owner's device is offered the update prompt. Other members' computers do not see it even if the Worker is behind.

**If you don't have the app yet:**

1. [Download it](https://github.com/rahilp/second-brain-cloudflare/releases/latest) and open it.
2. Choose **"Already have a Second Brain?"** and enter your brain's address and password. This doesn't touch your Cloudflare account — it just connects the app.
3. The app notices your deployed Worker is behind the version it ships with and offers to update it. Accept, sign in to Cloudflare once in the browser window that opens, and the app redeploys the Worker in place.

If your brain is behind a **custom domain** (not `.workers.dev`), the app can't auto-locate the account — use one of the git methods below instead.

> **Note for one-click deployers:** the app updates the Worker directly, so the copy of the repo in your GitHub account stays on the old version. That's harmless — but if you later push a change to that repo, Cloudflare will rebuild from it and roll the Worker back. If you actively use your repo, keep it synced too (next section).

---

## One-Click Deploy

The "Deploy to Cloudflare" button creates a **standalone copy** of this repo in your GitHub account — not a fork — so GitHub's "Sync fork" button won't appear. To pull in the latest release, add this repo as a remote and merge:

```bash
# Clone the repo the deploy button created in your account
git clone https://github.com/YOUR-USERNAME/second-brain.git
cd second-brain

# One-time: add this repo as the upstream remote
git remote add upstream https://github.com/rahilp/second-brain-cloudflare.git

git fetch upstream
git merge upstream/main
git push
```

The push triggers Cloudflare's connected build, which redeploys the Worker automatically. To confirm: **Workers & Pages → your Worker → Deployments** should show a recent timestamp.

(No terminal handy? The desktop app above upgrades the deployed Worker without touching git.)

---

## Manual Deploy (local clone + terminal)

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

## Upgrading from v2 to v3 Team Edition

The v3 schema migration is private by default:

- the existing owner password becomes the owner-admin identity;
- every existing memory and relationship is assigned to the owner's personal
  workspace;
- nothing is placed in the company layer;
- existing OAuth and bearer connections continue to act as the owner;
- semantic search continues over the same memories and vectors.

The migration runs on the first authenticated request after deployment. Open
the dashboard as the owner and confirm that your memories and recall results are
present before inviting anyone.

The desktop app asks whether the brain is for you or for a team so it can show
the appropriate handoff. In the dashboard, team mode can also be enabled while
you are alone. Adding a second person forces team mode on; after every other
member is removed, the owner can turn it off again. Turning the controls off
does not delete or move memories already in the company layer.

Read [Team Setup](Team-Setup) before adding the first member, especially the
sections on one-time tokens, capture defaults, and removal.

---

## What about database migrations?

**You don't need to run them manually.** The Worker calls `initializeDatabase()` on the first request after every deploy. It creates the table if it's missing and adds any new columns idempotently — already-present columns are skipped safely. So an upgrade just needs a redeploy; the schema catches up on its own.

(If you're setting up a brand-new database from the terminal, `npm run db:migrate:remote` still initializes it — but that's for first-time setup, not upgrades.)

---

## Full-text keyword indexing

Recall's keyword search finds exact names, ticket numbers, versions, and phrases in any language reliably, including in old memories, and it does this without reading more of the database as the brain grows. The index that makes this possible builds itself; there is nothing to run by hand:

- A brand-new brain's index is complete from the first memory, since every capture is indexed as it is written.
- An existing brain indexes its current memories in a nightly job, 2,000 per night, so a brain of N memories takes about N/2,000 nights. Until that finishes, recall keeps using the previous keyword search; it loses nothing in the meantime, just none of the speed or cost improvement yet.
- Once the index is complete and verified, it can take up to 5 minutes for every server instance to notice and switch over, since each instance only checks periodically rather than on every request.
- A nightly check also verifies the index against the real memory table and rebuilds it automatically if it ever drifts.

Recall results and all API and MCP responses are unchanged throughout. See [How It Works](How-It-Works) for what the index changes and how recall decides which method to use for a given query.

---

## Upgrading to 3.7.0

No action is needed: redeploy as usual. There is no migration and no new setting to configure.

- The answer reranker is on by default (`RERANK_MODE` is `auto`). It turns on by itself after a self-check passes on the first search that would use it, and it uses Workers AI, which your Worker already has. To turn it off, an admin sets `RERANK_MODE` to `off` through the config API (`PATCH /config`); search then returns the previous ranking exactly. See [How It Works](How-It-Works#answer-reranking-cross-encoder).
- `GET /export` now lists memories oldest first, and `POST /import` accepts a backup in either order, so backups taken before this version still restore.
- A brain whose keyword index is still filling in keeps working as before, and the compute savings for brains with many long notes apply to both search methods.

---

## Projects after upgrading

There are no migration steps. The `projects` table is created automatically
the same way every other table is, on the first request after you deploy a
version that includes it. Existing tags are not converted into projects
automatically — create a project and add your existing tag as an alias to
adopt it retroactively; see
[Projects → Aliases](Projects#aliases-adopting-memories-you-already-have).
Project counts shown in the dashboard reflect explicitly tagged memories
only — an alias-adopted memory is included in the project everywhere else,
but not in that count.

Backups made after this version carry your projects: `GET /export` is now a
version 3 payload with a `projects` array, and `POST /import` restores them
(names, descriptions, aliases, archived status) into your workspace. A
Worker that has not been upgraded yet rejects a version 3 file with
"version must be 2" — upgrade the target Worker before restoring into it.
Version 2 backups still import fine; they just contain no projects.

---

## Troubleshooting

If something looks off after an upgrade:

- Give it one request — the schema migration runs on the first request after deploy.
- Confirm the deploy actually landed (Deployments tab shows a recent timestamp).
- Check the **release notes** for the version you're moving to in case it calls out anything special.

Still stuck? [Open an issue](https://github.com/rahilp/second-brain-cloudflare/issues) with your upgrade method, the error message, and which version you upgraded from and to.
