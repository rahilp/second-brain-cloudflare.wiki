# Web UI

Every deployment includes a dashboard. Open the base Worker URL in a browser:

```text
https://YOUR-WORKER-URL/
```

Enter your owner password or individual team-member token. The browser keeps
the credential on that device so you do not sign in on every visit.

## Home

Home combines capture, recall, and a quiet activity summary.

### Remember

Type a note in the composer and choose **Save**. Use `#tags` inline; Second
Brain removes the hashtags from the content and stores them as tags. A
numbers-only hashtag such as `#4821` remains in the text.

After capture, the receipt explains whether the memory was stored, merged,
replaced an outdated memory, flagged as disagreeing with something older, kept
as a draft, or flagged as a near duplicate.

On a team brain the layer picker offers:

- **Default** — use your member override, then the organization default;
- **Personal** — keep this capture private;
- **Shared** — share this capture with the team (writes to the company layer).

An explicit Personal or Shared choice applies only to that capture and always
wins over configured defaults.

A project picker lets you attach the capture to a project. It defaults to no
project and remembers your last choice. See [Projects](Projects).

### Recall

Ask a question, topic, or fragment. Recall searches by meaning, synthesizes an
answer, and cites the memories used. Open the source count to inspect the
individual matches.

On a team brain recall searches your personal and company layers by default.
Use the layer control to search only one. Company sources show their author;
your personal memories do not need an attribution label.

### Your brain, lately

Before a search, Home can show recent capture volume and sources, a two-week
activity strip, current topics, proposed patterns, and an older memory worth
revisiting. Quiet brains stay quiet rather than filling the page with empty
cards.

## Memories

Memories has two views and remembers which one you used last.

### List

The list shows memories in reverse chronological order. Filter by tag, by
project, and, on a team brain, by layer. When the company layer is selected,
an author filter lets you see what one person shared.

Each card leads with the memory itself, followed by compact source, time, tags,
and actions. Indexing indicators appear only when a memory is still indexing or
cannot be found by semantic recall.

Team brains also support bulk selection. Choose **Select**, mark memories, then
move the selection to Company or Personal. Each move still follows the normal
author/admin permissions.

### Graph

The graph displays memories as nodes clustered by subject, with inferred and
explicit relationships as edges. Select a node to open the full memory. A team
brain can show both readable layers or filter to Personal or Company; company
nodes carry author attribution. Nodes cluster by project first, when a node
carries one, before falling back to the frequency-based clustering used
otherwise.

## Projects

Projects group memories by what they're about, independent of who can see
them. Open the **Projects** tab to browse, create, and manage them. See
[Projects](Projects) for the underlying model.

### List

Create a project with a name; the slug previews live as you type. An
optional description can go with it. Active projects appear as rows — name,
slug, a workspace badge showing personal or team, and a memory count.
Archived projects sit in a collapsed section below.

### Detail

Open a project to see:

- its memories, using the same list component as **Memories**, filtered to
  this project;
- an **alias editor** — add or remove tags this project should also match,
  with suggestions drawn from your tag vocabulary and their counts;
- rename and description editing;
- a **digest** panel that synthesizes the project's current state on demand;
- capsule status — which Prompt Capsule slots are filled, based on the same
  scan that built the memory list.

**Archive** hides the project from pickers and the nightly digest rotation
without changing any memory. **Delete** removes only the project itself:

> Memories are kept; only the project grouping is removed.

Re-creating a project with the same slug picks its memories back up.

## Opening a memory

Open a memory from recall, the list, or the graph to see:

- full content, source, capture time, and last update;
- tags, importance, memory kind, lifecycle status, and recall count;
- whether semantic recall has indexed it;
- connected memories;
- attribution and the share/change history when applicable.

Append adds a timestamped update while preserving the original. Edit replaces
the current content. Forget permanently removes the memory and its vectors.

On a team brain, anyone can read a company memory, but only its author or an
admin can append, edit, delete, change its status, or move it back to Personal.
The dashboard hides actions the signed-in person cannot perform.

## Sharing

Use **Share with team** to move a personal memory into the company layer. This
is a move, not a copy: the memory keeps one ID, one history, and one set of
connections. The author or an admin can later choose **Make private**.

Sharing and un-sharing are recorded in the memory timeline and the admin
activity feed.

## Team

The Team tab is available to authenticated v3 identities. For a solo owner, it
is the place to enable team mode or invite the first member; team-layer controls
on Home and Memories remain hidden until team mode is on.

Members can see the team name and roster and can set their own capture default.
Admins can additionally:

- rename the team;
- add members and reveal each one-time token;
- assign member or admin roles;
- reset tokens, suspend or restore access, and remove members;
- set the organization and per-member capture defaults;
- enable or disable team insights;
- review and export the team activity feed.

Private-memory counts shown to admins are counts only. The Team tab never
reveals another person's private content. See [Team Setup](Team-Setup) for the
complete operating model and offboarding consequences.

## Integrations

Settings groups Notion, calendar, and email connections. On a team brain the
connection is organization-wide: members can see its status, while only admins
can connect, synchronize, or disconnect it. The connecting admin chooses
whether mirrored memories go to the owner's personal layer or the company
layer.

## Back up and restore

**Back up as JSON** exports every memory and relationship the signed-in person
can read: their personal layer plus the company layer. **Export as Markdown**
creates a readable archive.

Restore is idempotent and paged. Imported memories always land in the importing
person's personal layer; restoring a backup never shares data automatically.
Afterward, use **Make searchable** to rebuild missing embeddings.

## Mobile

The dashboard is responsive and can be installed on a phone's home screen.
The [iOS Shortcuts](Capture-from-Anywhere#ios-shortcuts) remain the fastest
voice, text, and share-sheet capture paths.

The sidebar footer also offers a **Download the app** button linking to the
latest macOS or Windows installer. It is hidden on mobile browsers and inside
the desktop app itself.

## Signing out or changing credentials

Use the dashboard's sign-out control to remove the saved credential from that
browser. After an owner password change or member-token reset, sign in again
with the new credential.

A suspended or removed member cannot continue using an existing dashboard or
OAuth session. A reset affects only that member; it does not disconnect the
rest of the team.
