## Semantic search

Every entry is embedded using `bge-small-en-v1.5` via Cloudflare Workers AI — a model that converts text into 384 numbers representing its *meaning*. Those numbers are stored in a Vectorize index alongside the original text in D1.

When you call `recall`, your query is embedded the same way. Vectorize finds the stored entries whose numbers are closest to your query's numbers using cosine similarity, and returns them ranked by match score.

The practical result: you can store "users drop off at the payment step" and later query "onboarding problems" and it surfaces correctly. The keyword never appears — the meaning matches.

This is what separates Second Brain from a keyword search or tag system. You don't need to remember how you phrased something to find it again.

---

## Keyword recall

Recall does not rely on meaning alone. Every query also runs a keyword arm, and that arm now searches a full-text index instead of scanning every memory: an FTS5 table in D1 using a trigram tokenizer, with matches ranked by relevance (bm25) rather than recency.

The practical effect: exact words, names, and identifiers such as `#149` or `v1.9` are found reliably even in older memories, and Chinese, Japanese, and Korean text matches inside words rather than requiring spaces. Previously the keyword arm read every memory on each recall and kept only the newest 500 matches, so a rare word in an older memory could be missed.

This also keeps cost flat as a brain grows. The keyword arm reads only the rows that match instead of the whole table, which stays well inside D1's free-plan daily read limit. New memories are indexed when they are written, a small extra write per capture.

Two boundaries:

- Queries containing any word shorter than 3 characters use the previous keyword search, since the trigram tokenizer cannot match below 3 characters. Those queries lose nothing.
- If the index is not yet built or fails, recall falls back to the previous keyword search automatically.

Semantic search, the memory graph, and all API and MCP tools and response shapes are unchanged; no client needs updating. An existing brain fills its index in over successive nights; see [How to Upgrade](How-to-Upgrade) for the schedule.

---

## Time-decay reranking

Semantic search alone has a weakness: stale memories can dominate retrieval when they're semantically similar. If you stored "Meeting Tuesday 2pm" a month ago and updated it to "Meeting moved to Wednesday 3pm" today, pure vector similarity might return the old version first.

Time-decay reranking solves this by applying exponential decay to match scores based on age.

**How it works:**
- `recall` retrieves 3x more semantic matches than requested (e.g., top 15 for topK=5)
- Each match's score is multiplied by a recency factor that decays toward a floor, not zero: `recencyFloor + (1 - recencyFloor) * e^(-age / halfLife)`
- Results are re-sorted by the adjusted score
- Deduplication and final topK selection happen after reranking

**The half-life depends on the entry's tag:** 7 days for `task`, 90 days for `work`, 180 days for `context`, 30 days by default.

**The floor depends on volatility, importance, and status:** 0.9 for canonical, durable, or `importance_score >= 4` entries; 0.15 for volatile or `task` entries; 0.6 by default. A strong old match can never be buried entirely, only outranked by fresher ties.

The practical result: semantic search finds the right *topic*, time decay finds the right *version*. Old high-scoring matches can still surface if nothing recent is relevant, but fresh updates naturally win when the semantic scores are close.

This is especially powerful with the `append` workflow — update chunks get fresh timestamps, so they automatically outrank the original when you query for current information.

Recency is the primary lever, but it isn't the only one. The final ranking also factors in how often an entry has been recalled, its importance score, and its contradiction track record (see [Contradiction-aware scoring](#contradiction-aware-scoring) below).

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

## Duplicate detection, contradictions, and smart merging

Before storing, a representative sample of the entry is embedded and checked against existing vectors (the whole note if it's 1,500 characters or fewer, otherwise 500 characters each from the start, middle, and end), and an LLM call checks whether the new note contradicts or overlaps with an existing one. Several outcomes are possible:

| Outcome | What happens |
|---|---|
| **Blocked** (similarity ≥ 95%) | Near-exact duplicate — nothing stored, existing entry's ID returned |
| **Merged** | The new note overlaps with an existing entry; the LLM combines them into one entry and re-embeds it — no new row is created |
| **Replaced** | The new note supersedes an existing one outright; the existing entry's content is overwritten and re-embedded |
| **Contradiction resolved** | The LLM detects the new note conflicts with an older one. The outdated entry is *deprecated* — its vectors are deleted so it drops out of recall, but the row is kept for audit — and the new note is stored tagged `contradiction-resolved`. If the older entry is **canonical**, it's protected instead: the canonical entry stays and the new note is demoted to a `draft`. |
| **Flagged** (similarity 85–95%) | Stored as a new entry tagged `duplicate-candidate`, with the matching entry's ID and score returned |
| **Unique** (similarity < 85%) | Stored normally |

A few safeguards: high-importance memories (`importance_score >= 4`) are protected from being silently merged or replaced — they're flagged instead so nothing critical gets overwritten without your awareness. Memories you've marked **canonical** get the same protection in a contradiction: the canonical version always wins, and the conflicting newcomer is kept as a `draft` rather than overwriting it. Transcript-sourced entries get the same protection against conflicting content from a different source: a session log saying "we decided X… actually Y" is not treated as evidence that an existing memory of X is wrong, so the transcript's version becomes a draft instead of overwriting it.

This prevents the brain from filling up with repeated or conflicting context — the same article saved twice from the bookmarklet, Claude storing similar notes across sessions, or "the meeting is Tuesday" sitting around after you've since said "actually it moved to Wednesday."

The check adds ~300ms to each capture since it requires an embed call (and sometimes an LLM call) before inserting.

---

## Contradiction-aware scoring

Contradictions aren't just resolved once and forgotten — their outcomes feed back into how memories rank in future searches. The idea is loosely inspired by the "surprise" signal in Google's Titans research: a memory that keeps surviving challenges is more trustworthy than one that keeps getting overturned.

Every resolved contradiction records two things — a **win** for the memory that survived, and a **loss** for the one that didn't (stored in `contradiction_wins` / `contradiction_losses` columns on each entry). Each contradiction credits exactly one win and one loss.

At `recall` time, this history nudges a memory's *effective* importance:

- A memory that has survived contradictions — for example a canonical fact that repeatedly beat conflicting newcomers — gets a small ranking **boost**. It's battle-tested.
- A memory that has lost contradictions — for example a draft that conflicted with a canonical entry — gets a small **penalty**.
- The effect has **diminishing returns** (the fifth contradiction moves the needle far less than the first) and is **bounded**, so contradiction history nudges ranking without ever overpowering semantic relevance or recency.

This is derived at search time from the win/loss counts — the memory's original importance score is never overwritten, and entries that have never been in a contradiction rank exactly as they did before. The two columns are added automatically on your next deploy; no manual migration is needed.

---

## Append

When information changes, `append` adds a timestamped update to an existing entry rather than creating a near-duplicate. The original content is preserved in D1 — the full entry grows over time. The addition gets its own Vectorize vector (ID: `{parentId}-update-{timestamp}`) so both the original and the update are independently searchable.

`forget` deletes everything — original chunks and all update chunks.

---

## Semantic compression

High-volume tags accumulate dozens of small, repetitive notes that crowd out more useful memories in `recall`. A nightly cron job (limited to the 4 highest-volume tags per run) and the on-demand `/digest` endpoint compress a tag's *compressible* entries into a single synthesized digest, but only once at least 10 eligible entries have accumulated for that tag in a workspace: the LLM writes one cohesive paragraph describing the current state of that area, stored as a new `synthesized` entry, and the source entries are tagged `rolled-up` (which also drops their recall weight to 0.4×).

Not every memory is compressible. An entry is **protected** — kept whole and full-weight — when any of these hold:

- **Important** — `importance_score >= 4`.
- **Proven useful by recall** — recalled 2+ times, or recalled once and still under 60 days old.
- **Battle-tested** — it has survived a contradiction (`contradiction_wins > 0`, see [Contradiction-aware scoring](#contradiction-aware-scoring)).

This is an adaptive forgetting gate, inspired by Google's Titans research: how often a memory is actually used is a stronger signal of its value than how many entries happen to share its tag. Compression only ever folds away the genuinely low-signal notes — anything you keep returning to, or that has proven correct under conflict, stays.

---

## Projects

Project membership is stored as an ordinary reserved tag, `project:<slug>`,
on each entry, plus a small registry row holding the project's name,
description, and alias list. Filtering by project reuses the exact same tag
matching every other filter already uses, expanded to an OR-group covering
the project tag and its aliases — so `list`, `recall`, `digest`, and `graph`
all understand projects without any re-indexing, new Vectorize metadata, or
migration of existing rows. See [Projects](Projects) for the full model.

---

## Architecture

```
POST /capture  →  resolve identity + workspace  →  duplicate/contradiction check  →  D1 insert  →  embed + chunk
POST /append   →  D1 update (preserve + timestamp)  →  re-embed addition chunk
POST /update   →  D1 overwrite  →  re-embed  →  delete old vectors
POST /share    →  move canonical row + edges  →  audit  →  restamp vector workspace
GET  /list     →  identity-scoped D1 query (filterable by tag/time/workspace/author)
GET  /recall   →  identity-scoped Vectorize search  →  time-decay rerank  →  MMR diversity rerank  →  optional graph-hop expansion  →  D1 hydrate  →  LLM insight
POST /forget   →  D1 delete  →  Vectorize cleanup
GET+POST /mcp  →  MCP server  →  same shared logic as the REST routes above
GET  /         →  web dashboard (static HTML)
```

Every authenticated identity resolves to one personal workspace and the
company workspaces it belongs to. That readable set is applied at D1 queries,
Vectorize metadata filters, graph traversal, duplicate detection, insights,
imports, integrations, and MCP tools. An admin role changes what a person may
manage; it does not add another member's personal workspace to that set.

All application storage is in your own Cloudflare account. The project
maintainers cannot read or log your memories. Connected integrations contact
only the external services you configure.
