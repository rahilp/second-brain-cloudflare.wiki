Common questions and honest answers about Second Brain.

-----

## Why not just use local files or my Obsidian vault?

Local files work well when your AI tools all share the same machine and you have a small number of notes. The tradeoff is that as your memory grows, you end up stuffing the entire context window with files hoping the relevant one is in there.

Second Brain retrieves only what’s relevant to the current conversation. Instead of loading everything, it queries by meaning and returns the most relevant memories. That keeps context usage low and scales much better as your knowledge base grows.

The other difference is cross-device. If you use Claude on your phone, in the browser, or on a different machine, local files don’t travel with you. Second Brain lives on Cloudflare so it’s available from anywhere.

If your tools all share the same local vault and you work from one machine, that setup is probably already working for you.

-----

## Why embeddings instead of a virtual filesystem?

A virtual filesystem approach stores memories as files the AI reads directly. That works at small scale but has limits:

- As memory grows, you end up loading everything into the context window hoping the right file is in there
- There’s no way to retrieve by meaning — search is keyword or file-path based
- Context costs go up with every new memory you add

Embeddings let you retrieve only what’s relevant. Every note gets converted to a vector representing its meaning. When you query, the system finds the closest vectors by meaning, not by exact words. “Users dropping off at checkout” surfaces from a search for “onboarding problems” with no keyword overlap.

The tradeoff is that embeddings are more complex to set up and require an embedding model. Second Brain handles all of this automatically — you don’t need to think about it.

-----

## Why not just use Claude’s built-in memory?

Claude’s built-in memory is a black box. You can’t search it, audit it, or control what gets stored. It occasionally surfaces something useful but you have no visibility into what it holds or why.

Second Brain gives you full control. You can see every memory in the dashboard, search across all of them, append updates, and delete anything you didn’t intend to keep. Nothing gets stored without going through the same endpoints you control.

It also works across AI tools. Claude’s built-in memory only works in Claude. Second Brain works with Claude, ChatGPT, Cursor, and any MCP-compatible client.

-----

## Does this eat a lot of tokens?

No. The recall call at conversation start adds maybe 500-2000 tokens depending on how many entries come back — negligible against a 200k context window. You can also tune `topK` down if you want to minimize it.

Store calls are tiny, effectively free.

The only real cost is if Claude is storing its own responses after every turn. The fix is to only store responses that contain something genuinely reusable — a decision, a recommendation, a solution — not every reply.

Net effect for most conversations: neutral to slightly positive on context efficiency. Instead of re-pasting context manually at the start of every session, recall does it in one targeted call.

-----

## What about stale or outdated memories?

Real problem. If you store a decision and later change course without updating the memory, Claude might confidently surface the outdated version.

The fix: use `append` when something changes rather than storing a new conflicting entry — it adds a timestamped update to the existing entry, so the history is preserved and the most recent state is clear. Use `update` instead if the old content should be replaced entirely rather than appended to.

For anything that’s completely outdated, use `forget` to remove it entirely.

You also don't need to manage this by hand in most cases — `recall` already applies **time-decay reranking**, which automatically deprioritizes older memories so the freshest relevant version surfaces first (see [How It Works](How-It-Works) for the details). `remember` also runs contradiction detection and smart merging, so storing an updated version of something often resolves the conflict for you automatically.

-----

## How does recall know what’s relevant?

Every note gets embedded as a 384-dimensional vector using `bge-small-en-v1.5` on Workers AI. When you call `recall`, your query gets embedded the same way and Cloudflare Vectorize finds the closest stored vectors by cosine similarity.

This means recall works by meaning, not keywords. You don’t need to remember exactly how you phrased something when you saved it.

-----

## Can recall find exact words, or only meaning?

Both, and the keyword side is built to find the things meaning-based search is bad at: an exact name, a ticket number like `#149`, a version like `v1.9`, a phrase in Chinese, Japanese, or Korean, or a word from a memory captured long ago, ranked by relevance so an old exact match is not buried under newer, weaker ones. Finding those specific things is also dramatically cheaper to run than the previous keyword search, and stays that way as the brain grows rather than getting slower with every memory added.

Under the hood, recall keeps a full-text index of every memory and always uses the cheapest method that can answer a given query correctly. Most queries use the index. A query containing a word shorter than three characters, such as "go" or "ai", cannot be matched by the index, so it is answered by the previous full-scan method instead; nothing is lost, that word is just not sped up. The same is true if the index is not built yet for a brain, or an index read fails for any reason: recall falls back automatically and the query still works.

Semantic search, the graph, and every API and MCP tool are unchanged, so no client needs updating. On an upgraded brain the index fills in over successive nights; see [How to Upgrade](How-to-Upgrade) and [How It Works](How-It-Works) for the details.

-----

## Can I use a different embedding model?

Yes. Community members have already swapped in Qwen with 1024 dimensions for better multilingual performance. To change the model, update the embedding model name in the Worker and update the Vectorize index dimensions to match.

-----

## What happens to my data?

Everything lives in your own Cloudflare account — including D1, Vectorize, KV,
and the Worker. Cloudflare provides that infrastructure. The Second Brain
project and its maintainers have no access to your deployment, memories, or
credentials. Integrations contact only the services you explicitly connect.

-----

## Does this work with AI tools other than Claude?

Yes. Second Brain is an MCP server. MCP-compatible clients can connect to it —
including Claude, Claude Code, Cursor, Codex, ChatGPT, and others. Exact menu
names and plan availability change over time; see [Connect to AI
Clients](Connect-to-AI-Clients) for the current connection methods.

The Obsidian plugin syncs your vault notes directly to Second Brain, making them available to any of these clients.

-----

## Is this production-ready?

It is stable for personal use and small teams. The [desktop
app](https://github.com/rahilp/second-brain-cloudflare/releases/latest) handles
setup without technical steps, while the one-click deployment provisions D1,
Vectorize, KV, and the Worker.

Team Edition isolates every member's personal workspace, provides a shared
company layer, uses individual credentials, author-locks shared memories, and
records administrative and sharing activity. It is still self-hosted software:
the owner is responsible for the Cloudflare account, deployment, backups, team
membership, and any organizational compliance requirements.

-----

## Does Team Edition cost extra?

There is no separate Second Brain team service or deployment. The same Worker
supports solo and team use. Your practical capacity and cost depend on the D1,
Vectorize, Workers AI, KV, and Worker usage in your own Cloudflare plan. A small
team can often stay within free-tier budgets; monitor Cloudflare usage as the
number of people and memories grows.

-----

## What is my bearer token (auth token)?

For the owner, it is the password chosen during setup and stored as
`AUTH_TOKEN`. The desktop app may call it a password while API documentation
calls it a bearer or auth token; those names refer to the same owner credential.

On a team brain every added member receives a separate, one-time sign-in token.
That member uses their token everywhere the owner would use the owner password.
Only the token's hash is stored, so an admin can reset it but cannot reveal it
again.

When a client connects, it sends the applicable credential in the
`Authorization: Bearer <token>` header or exchanges it through the hosted OAuth
flow. Never place it in a query string.

The owner can change `AUTH_TOKEN` through the desktop app or Cloudflare. A team
admin can reset an individual member token from the Team tab. Changing one
member's token disconnects that member, not the whole team.

-----

## Can an admin read another person's private memories?

No. An admin can manage membership, credentials, defaults, integrations, and
the activity log. Those privileges do not grant access to another person's
personal workspace. Admins can see a private-memory count for offboarding, but
never the content.

-----

## Who can edit a company memory?

Everyone on the team can read it. Its author and team admins can edit, append,
delete, change status, or move it back to Personal. Other members cannot quietly
rewrite someone else's shared decision.

-----

## Where do new memories go on a team brain?

An explicit `workspace` on the capture wins. Otherwise Second Brain uses the
member's override, if set, then the organization default. The dashboard calls
that inherited choice **Auto** and shows where it currently resolves before the
capture is sent.

-----

## What happens when a member is removed?

Their access is revoked and their personal memories are permanently deleted.
Memories they authored in the company layer remain, with their name attached,
because those memories already belong to the team. Suspension is the reversible
alternative: it blocks access without deleting anything.

-----

## How are projects different from tags and teams?

A team (or workspace) controls *who can see* a memory — personal or shared.
Tags are free-form facets, with no structure behind them. A project sits
between those two: it’s a managed, named container for *what a memory is
about*, independent of who can see it. A project lives in whichever
workspace you create it in, and it can pull in memories you already tagged
before the project existed, using aliases — see [Projects](Projects) for how
that works. Use a team when the question is who can read something, use a
project when the question is what it belongs to, and use a plain tag for
everything else.

-----

## What happens to my memories if I delete a project?

Nothing happens to the memories. Deleting a project only removes its
registry row — the name, description, and alias list. Every memory that
carried the project's tag keeps that tag; it's just hidden from the Projects
page because there's no project left to group it under. If you create a new
project with the same slug later, it picks those memories right back up. See
[Projects → Archiving and deleting a project](Projects#archiving-and-deleting-a-project).

-----

## Do my devices sync? How does multi-device work?

There is nothing to sync. You run one Worker in your own Cloudflare account, and every install (the desktop app, CLI, browser extension, Obsidian plugin, and each AI client) is a client pointed at that same Worker. Think of it as one house with many doors: the memory lives in one place, and every app is a door into it.

So when you save something on your laptop and later recall it on your phone or in a different tool, it is already there. You do not copy or sync anything between devices; they all read and write the same memory.

Connecting a new device means pointing it at the same Second Brain address and
signing in with your owner password or individual member token. See [Connect to
AI Clients](Connect-to-AI-Clients) for the supported authentication paths.

-----

## How do I contribute or suggest features?

Open a [Discussion](https://github.com/rahilp/second-brain-cloudflare/discussions) — not an Issue — for feature requests and ideas. Issues are for bugs with steps to reproduce. Discussions is also where releases get announced and the roadmap gets shaped.
