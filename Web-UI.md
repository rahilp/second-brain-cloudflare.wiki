Every deployment includes a built-in dashboard — no extra setup, no separate service. Open your Worker URL in any browser to access it.

```
https://<your-worker-url>/
```

Auth is handled client-side. Enter your auth token once and the browser stores it locally — you won't be asked again on that device.


<img width="1032" height="540" alt="device-mockup_1 5x_postspark_2026-05-12_22-15-01" src="https://github.com/user-attachments/assets/a748dc47-e11a-4ee5-a217-656a335ce511" />

---

## Four views

### Recall

The main search view. Type a question, a topic, or a fragment of something you remember storing — the search runs semantic similarity against your full brain, not keyword matching.

You don't need to remember how you phrased something. "payment drop-off" finds "users abandoning checkout." "what did I decide about hosting" finds your architecture note from three weeks ago.

Results are synthesized into a natural answer using Workers AI running on your own Cloudflare account — no external API keys required. Answers cite their sources inline as small numbered chips; tapping one opens the sources and scrolls to the memory that claim came from. Below the answer, a **found · N sources** toggle reveals those memories, each showing its citation number, match strength, origin and age.

**Your brain, lately.** Before you have asked anything, Recall shows what the brain has been doing: how much arrived in the last 48 hours and from where, a two-week activity strip, the topics you have been writing about, any patterns the nightly pass has proposed for you to confirm or dismiss, and one older memory worth re-reading. If nothing has happened, it shows nothing — the view stays a search box.

### Graph

Every memory as a node, clustered by tag, with edges for the relationships your brain inferred or you created explicitly. Tap any node to open that memory.

### Recent

All your entries in reverse chronological order. Filter by tag using the tag input — useful for reviewing everything you stored under `work` or `task` this week.

Each row leads with a title line drawn from the entry's first sentence, followed by a short preview, its origin (Claude, gmail, the CLI, and so on) and its age. Append and Edit sit on the row; Forget is behind the `⋯` menu, since it cannot be undone.

### Remember

A text input for adding new entries directly from the dashboard. Type your note and hit Save.

Use `#tag` anywhere in the text to add tags inline — the UI strips the hashtags out before storing and passes them as the `tags` array. For example:

```
Decided to drop the weekly digest feature for now — not enough demand to justify the complexity #work #second-brain #decision
```

A hashtag that is only digits — `#4821`, a ticket or PR reference — stays in the text rather than becoming a tag.

After saving, the dashboard shows what your brain did with it: what it was filed under, and whether the entry was stored, merged into an existing memory, replaced one that was out of date, or flagged as close to something you already had.

---

## Opening a memory

Click any memory — in Recall's sources, in Recent, or in the Graph — to open it in full, with:

- where it came from, when it was captured, and when it was last edited;
- **what your brain knows** about it: importance, whether it is a fact or an event, whether it is trusted or superseded, how long it is expected to stay true, and how many times it has been recalled;
- its connections to other memories, each of which opens in turn;
- Append, Edit and Forget.

Most of this is decided by the pipeline as memories are written and was previously invisible.

---

## Append

On any entry in Recall or Recent, click **Append** to add a timestamped update without creating a new entry. The original content is preserved — the update is appended below it in D1 and gets its own Vectorize vector so it's independently searchable.

Use this when something has changed. If you stored "using Vercel for API hosting" and later switched to Cloudflare Workers, append the correction rather than storing a new note that will likely get flagged as a near-duplicate.

---

## Forget

Open a memory, or use the `⋯` menu on a row in Recent, and choose **Forget** to permanently delete it. This removes the entry from D1 and all associated chunks from Vectorize — including any update chunks from previous appends.

There's no undo, which is why it takes a deliberate second step rather than sitting beside Append. Forget is not offered on the source cards under an answer; open the memory first.

---

## Tag filtering

Both Recall and Recent support tag filtering. In Recall, the tag filter runs alongside semantic search — results are limited to entries that have that tag. In Recent, it filters the chronological list.

Tag values are exact matches, lowercase. If you stored entries with the tag `work`, filter by `work` — not `Work` or `#work`.

---

## Backing up and restoring

**Settings → Back up as JSON** downloads your whole brain — every entry and every relationship — as a single file. **Export as Markdown** produces a readable copy instead, for archiving rather than restoring.

**Settings → Restore from backup** takes a JSON backup and puts it back. Restoring works page by page and shows its progress; a large brain is many requests, which the dashboard handles for you. Restoring never overwrites: memories that already exist are skipped by id, so re-running a restore is safe and does not create duplicates.

Restored memories carry no embeddings, so recall cannot find them until they are indexed. The dashboard offers **Make searchable** when the restore finishes, which backfills them. That step uses your Workers AI allowance, so it is offered rather than run automatically, and it tells you if the daily limit stops it partway.

---

## Mobile

The dashboard is responsive and works on phone browsers, and can be installed to the home screen as an app. If you want faster capture on mobile, the [iOS Shortcuts](Capture-from-Anywhere#ios-shortcuts) are faster for input — but the dashboard is useful for browsing and recall when you're away from your desk.

---

## Auth token

The dashboard prompts for your auth token on first load and stores it in `localStorage`. If you need to change it (after rotating your token), clear the stored value by opening the browser console and running:

```javascript
localStorage.removeItem('sb_token');
```

Then reload and enter your new token.
