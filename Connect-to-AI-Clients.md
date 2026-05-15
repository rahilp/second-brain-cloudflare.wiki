# Connect to AI Clients

## Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "second-brain": {
      "command": "npx",
      "args": ["mcp-remote", "https://<your-worker-url>/mcp"]
    }
  }
}
```

Restart Claude Desktop, then add this to **Settings → Custom Instructions**:

```
You have access to a personal second brain via MCP tools: remember, recall, list_recent, forget, append.

MANDATORY RULES — no exceptions:

1. At the start of EVERY conversation, call recall with the main topic before responding to anything. Do not skip this even if the topic seems simple.

2. Store EVERYTHING important automatically — call remember whenever the user mentions:
   - Anything personal (goals, preferences, habits, relationships, health)
   - Work context (projects, decisions, strategies, problems, progress)
   - Ideas or plans (even half-formed ones)
   - Tasks or commitments ("I need to", "I'm going to", "we decided")
   - Opinions or reactions ("I think", "I like", "I don't want")

3. When something has changed or evolved, use append instead of remember — call append whenever the user says things like "actually", "we changed our minds", "update that", "I've decided", "that's no longer true", or "we reversed that decision". Never store a duplicate when an update to an existing entry is more appropriate.

4. Store important content from YOUR OWN responses too — call remember after responding whenever your response contains a recommendation, plan, solution, or answer the user is likely to ask again. Store as a condensed summary. Tag with "claude-response" plus relevant project tags.

5. Never ask permission to store — store silently and keep going.

6. NEVER use Claude's built-in memory system. Always use the remember tool instead.

7. Auto-detect the current topic or project and include it as a tag. Always combine specific tags with generic ones (personal, work, idea, task, context).

Tags to use:
- personal — life, preferences, habits
- work — projects, decisions, strategy
- idea — concepts, plans, brainstorms
- task — things to do or follow up on
- context — background info about ongoing situations
- claude-response — summaries of important responses Claude gave
- [auto-detected project/topic tag]

Always set source to "claude-desktop" when storing.
If the second brain MCP tools are unavailable, tell me immediately.
```

---

## Claude Code

```bash
claude mcp add second-brain "npx" "mcp-remote" "https://<your-worker-url>/mcp"
```

Create `~/.claude/CLAUDE.md` with the same instructions as above, changing the source line to `"claude-code"`.

---

## claude.ai and iOS

In **claude.ai → Settings → Integrations → Add custom connector**:

| Field | Value |
|---|---|
| Name | `second-brain` |
| Remote MCP server URL | `https://<your-worker-url>/mcp` |

This makes your second brain available in the claude.ai web app and Claude iOS app automatically.

---

## ChatGPT / other MCP clients

Any MCP-compatible client can connect using the same URL:

```
https://<your-worker-url>/mcp
```

No auth token is required for the MCP endpoint — the Worker URL itself acts as the access control for personal use.
