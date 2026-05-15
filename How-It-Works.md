# How It Works

## Semantic search

Every entry is embedded using `bge-small-en-v1.5` via Cloudflare Workers AI — a model that converts text into 384 numbers representing its *meaning*. Those numbers are stored in a Vectorize index alongside the original text in D1.

When you call `recall`, your query is embedded the same way. Vectorize finds the stored entries whose numbers are closest to your query's numbers using cosine similarity, and returns them ranked by match score.

The practical result: you can store "users drop off at the payment step" and later query "onboarding problems" and it surfaces correctly. The keyword never appears — the meaning matches.

This is what separates Second Brain from a keyword search or tag system. You don't need to remember how you phrased something to find it again.

---

## Chunking

The embedding model has a ~512 token limit. Anything longer gets truncated before embedding — meaning the tail of a long note is invisible to search. A single vector for a long multi-topic note also produces a diluted embedding that matches everything vaguely and nothing precisely.

Chunking solves both problems by splitting long content into overlapping segments before embedding. Each segment gets its own vector.

**How it works:**
- Notes under 1,600 characters are stored as a single vector — no change in behavior for short captures
- Longer notes are split at sentence or newline boundaries with 200-character overlap between chunks
- Each chunk gets a Vectorize vector pointing back to the parent entry ID
- `recall` fetches 3x more results than requested, then deduplicates by parent ID — you always get the best-matching chunk per entry, never duplicates from the same note
- `forget` cleans up all chunks for an entry, including update chunks

---

## Duplicate detection

Before storing, the first 500 characters of every entry are embedded and checked against existing vectors. Three outcomes:

| Score | Outcome |
|---|---|
| 95% or higher | Blocked — near-exact duplicate, nothing stored, existing ID returned |
| 85 to 95% | Flagged — stored with `duplicate-candidate` tag, match info in response |
| Under 85% | Unique — stored normally |

This prevents the brain from filling up with repeated context — the same article saved twice from the bookmarklet, or Claude storing similar notes across multiple sessions.

The check adds ~300ms to each capture since it requires an embed call before inserting.

---

## Append

When information changes, `append` adds a timestamped update to an existing entry rather than creating a near-duplicate. The original content is preserved in D1 — the full entry grows over time. The addition gets its own Vectorize vector (ID: `{parentId}-update-{timestamp}`) so both the original and the update are independently searchable.

`forget` deletes everything — original chunks and all update chunks.

---

## Architecture

```
POST /capture  →  duplicate check  →  D1 insert  →  embed + chunk (background)
GET  /list     →  D1 query
GET+POST /mcp  →  MCP server  →  embed  →  Vectorize query  →  D1 lookup
GET  /         →  web dashboard (static HTML)
```

All storage is in your own Cloudflare account. Nothing is shared or logged externally.
