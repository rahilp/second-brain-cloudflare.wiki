# Connect to AI Clients

Every MCP-compatible client connects to the same endpoint:

```text
https://YOUR-WORKER-URL/mcp
```

Most current clients discover Second Brain's OAuth support automatically. Add
the URL, let the client open the hosted sign-in page, and enter your Second
Brain password there. The password is your `AUTH_TOKEN` on a solo brain or the
individual sign-in token an admin gave you on a team brain.

> [!IMPORTANT]
> Do not put a token in the URL. Query-string authentication such as
> `/mcp?token=...` was removed in v3 because URLs leak into browser history,
> proxy logs, and referrer headers.

## Team brains

Every person connects with their **own** token. Identity follows the token, not
the client:

- recall searches that person's private layer plus the company layer;
- personal captures belong only to that person;
- company memories are attributed to their author;
- suspending, removing, or resetting a member invalidates their access without
  affecting anyone else's connection.

Do not share the owner's password or reuse one member's token for another
person.

## Projects

Every connected agent auto-detects the current project — the repository,
workspace, or topic a conversation is clearly about — and passes it as
`project` on `remember`/`recall` instead of only a topic tag. Ask an agent to
run `list_projects` at any point to see what's already registered before it
guesses a new one; an unknown project passed to `remember` is created
automatically. See [Projects](Projects) for how projects, aliases, and the
`project` parameter work.

## One-line setup for Claude Code and Codex CLI

The setup scripts install the global Second Brain instructions and register the
OAuth MCP endpoint for whichever supported CLIs are present.

```bash
# macOS, Linux, WSL, or Git Bash
curl -fsSL https://raw.githubusercontent.com/rahilp/second-brain-cloudflare/main/scripts/connect-ai-clients.sh | bash -s -- https://YOUR-WORKER-URL
```

```powershell
# Windows PowerShell
iex "& { $(irm https://raw.githubusercontent.com/rahilp/second-brain-cloudflare/main/scripts/connect-ai-clients.ps1) } -WorkerUrl https://YOUR-WORKER-URL"
```

The token is entered only on the Worker's hosted sign-in page; it does not pass
through the script, shell history, or client configuration. The scripts are
safe to run again and skip registrations and instruction blocks already in
place.

## Claude Code

Manual equivalent:

```bash
claude mcp add --transport http second-brain https://YOUR-WORKER-URL/mcp
```

Claude Code discovers OAuth and opens a browser on first use. Add the repository's
[Claude instructions](https://github.com/rahilp/second-brain-cloudflare/blob/main/AI_Instructions/CLAUDE_INSTRUCTIONS.md)
to `~/.claude/CLAUDE.md`.

## Codex CLI

Manual equivalent:

```bash
codex mcp add second-brain --url https://YOUR-WORKER-URL/mcp
```

Follow the authorization URL printed by Codex. Add the repository's
[Codex instructions](https://github.com/rahilp/second-brain-cloudflare/blob/main/AI_Instructions/CODEX_INSTRUCTIONS.md)
to `~/.codex/AGENTS.md`.

## ChatGPT

1. Open **Settings → Security and login** and turn on **Developer mode**.
2. Open [ChatGPT Plugins](https://chatgpt.com/plugins) and select the plus button.
3. Enter `Second Brain` as the name and a short description.
4. Under **Connection**, enter `https://YOUR-WORKER-URL/mcp` as the public MCP
   server URL, then create the connection.
5. Review the discovered tools and start a new conversation with the connection
   enabled from the tools menu.

ChatGPT opens the Second Brain OAuth sign-in page when authorization is needed.
Enter your own password or member token. Add the
[ChatGPT instructions](https://github.com/rahilp/second-brain-cloudflare/blob/main/AI_Instructions/CHATGPT_INSTRUCTIONS.md)
to your personalization settings so ChatGPT knows when to remember and recall.

Developer mode availability can depend on your account and workspace policy.

## Claude.ai and Claude mobile

Open Claude's connector settings, add a custom connector, and use:

```text
https://YOUR-WORKER-URL/mcp
```

Claude opens the Worker's OAuth sign-in page. Once authorized, the same
connection is available anywhere that Claude account supports custom
connectors, including supported mobile clients.

## Claude Desktop

If your Claude Desktop build supports remote custom connectors, use the same
OAuth URL as Claude.ai. For builds that require an MCP configuration file, use
`mcp-remote` with an authorization header:

```json
{
  "mcpServers": {
    "second-brain": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://YOUR-WORKER-URL/mcp",
        "--header",
        "Authorization: Bearer YOUR-TOKEN"
      ]
    }
  }
}
```

Treat the configuration file as a secret because it contains the token.

## Cursor

Cursor connects over MCP like other compatible clients. Add the OAuth URL in
**Cursor Settings → MCP**:

```text
https://YOUR-WORKER-URL/mcp
```

If OAuth is not available, use a bearer header — never put a token in the URL:

```json
{
  "mcpServers": {
    "second-brain": {
      "url": "https://YOUR-WORKER-URL/mcp",
      "headers": {
        "Authorization": "Bearer YOUR-TOKEN"
      }
    }
  }
}
```

MCP alone does not tell the agent to use your brain. Install the **Cursor
instructions** so every chat recalls first and remembers as you work:

- **[Cursor Instructions](Cursor-Instructions)** — copy the user rule, optional
  CLI fallback, and link to
  [AI_Instructions/CURSOR_INSTRUCTIONS.md](https://github.com/rahilp/second-brain-cloudflare/blob/main/AI_Instructions/CURSOR_INSTRUCTIONS.md)

Quick install (user rule, all projects):

```bash
mkdir -p ~/.cursor/rules
curl -fsSL https://raw.githubusercontent.com/rahilp/second-brain-cloudflare/main/.cursor/rules/second-brain-memory.mdc \
  -o ~/.cursor/rules/second-brain-memory.mdc
```

## Devin Desktop (formerly Windsurf)

The editor formerly called Windsurf was renamed Devin Desktop by Cognition on
2 June 2026. Its default agent, Devin Local, reads MCP servers from the Devin
CLI configuration.

Add Second Brain with the `devin` CLI:

```bash
devin mcp add second-brain https://YOUR-WORKER-URL/mcp
devin mcp login second-brain
```

Passing a URL implies the Streamable HTTP transport. `devin mcp add` writes to
the local scope (`.devin/mcp_config.local.json`, gitignored) by default; add
`-s user` to configure the server across all projects.

`devin mcp login second-brain` opens the hosted OAuth sign-in page, the same
flow Cursor and Claude use; enter your password or member token there. You are
also prompted to sign in automatically the first time the agent uses the
server.

Manual config entry, in `~/.config/devin/mcp_config.json` (user scope) or
`.devin/mcp_config.local.json` (local scope):

```json
{
  "mcpServers": {
    "second-brain": {
      "url": "https://YOUR-WORKER-URL/mcp"
    }
  }
}
```

If the browser flow is not wanted, add a bearer header instead. Never put the
token in the URL:

```json
{
  "mcpServers": {
    "second-brain": {
      "url": "https://YOUR-WORKER-URL/mcp",
      "headers": {
        "Authorization": "Bearer YOUR-TOKEN"
      }
    }
  }
}
```

`YOUR-TOKEN` is your `AUTH_TOKEN` on a solo brain or your own member token on
a team brain.

Verify with `devin mcp list`, then ask the agent to run a `recall` query. Tools
reach the agent as `mcp__second-brain__recall` and the other Second Brain
tools.

### If you are still on the Cascade agent

The legacy Cascade agent reached end of life on 1 July 2026. On older builds
it reads `~/.codeium/windsurf/mcp_config.json` (macOS and Linux) and uses the
`serverUrl` field name, not `url`:

```json
{
  "mcpServers": {
    "second-brain": {
      "serverUrl": "https://YOUR-WORKER-URL/mcp"
    }
  }
}
```

Add the same `headers` object with `Authorization: Bearer YOUR-TOKEN` if OAuth
is not available, then refresh the MCPs panel. A config block copied between
Cascade and the Devin CLI fails silently because the field names differ.

## Other MCP clients

For clients that are not Cursor, Claude, ChatGPT, or the CLIs above, prefer
OAuth when the client accepts a remote MCP URL. Configure:

```text
https://YOUR-WORKER-URL/mcp
```

If the client cannot open an OAuth flow but supports custom HTTP headers, use:

```json
{
  "mcpServers": {
    "second-brain": {
      "url": "https://YOUR-WORKER-URL/mcp",
      "headers": {
        "Authorization": "Bearer YOUR-TOKEN"
      }
    }
  }
}
```

A client that supports neither OAuth nor custom headers cannot connect securely
to v3. Do not work around that limitation by putting a token in the URL.

## Reconnecting and revoked sessions

- **Changed password:** reconnect clients that used the old owner password.
- **Member token reset:** reconnect that member's clients with the newly issued
  token.
- **Suspended or removed member:** existing bearer and OAuth sessions stop
  authorizing requests.
- **Stale OAuth registration:** remove the MCP connection, add the base
  `/mcp` URL again, and complete a fresh sign-in.

## Troubleshooting

### Opera shows “Did you mean gmail.com?” during Authenticate

Some browsers flag a **false phishing warning** when your Cloudflare account
subdomain contains `gmail-com`. Cloudflare auto-generates that label for
accounts linked to a Gmail address, so your Worker URL can look like:

```text
https://second-brain.your-name-gmail-com-s-account.workers.dev
```

Opera may treat `gmail-com` in the hostname as a fake Gmail site and block the
OAuth login page before it loads.

**Quick workarounds**

- Click **Ignore** on Opera's warning page, then enter your password or member
  token on the Second Brain sign-in page.
- Use another browser (Chrome, Edge, Firefox) as your system default, or open
  the auth link there.
- In Cursor: remove the MCP server, add it again, then click **Connect**.

**Permanent fix — change your `workers.dev` subdomain**

1. Open [Workers subdomain settings](https://dash.cloudflare.com/?to=/:account/workers/subdomain) in the Cloudflare dashboard.
2. Click **Change** next to your current subdomain.
3. Pick a name **without** `gmail`.
4. Update every client config to the new URL:

   ```text
   https://second-brain.YOUR-NEW-SUBDOMAIN.workers.dev/mcp
   ```

5. Remove and re-add the MCP connector in Cursor (or other clients), then
   authenticate again.

**Alternative — custom domain**

Attach a domain you control under **Worker → Settings → Domains & Routes**.
Browsers will not confuse a custom hostname with Gmail.

### Stale OAuth registration in Cursor

If the browser opens a plain error instead of the sign-in form (“invalid
authorization request” or similar), Cursor may be using an old OAuth
`client_id`. Remove the Second Brain MCP entry, add it again with the correct
Worker URL, then authenticate once more.

### Claude Code says Second Brain is “not available”

Some MCP clients (notably **Claude Code** and **Cursor**) load tool schemas
**lazily**. `/mcp` can show **connected** while `remember` / `recall` do not
appear in the session's visible **tool list** at first. That does **not** mean
the server is down.

**Verify with a real tool call** — ask the agent to run `recall` with a
natural-language query. If it returns results (or “no memories found”), MCP is
working.

Only treat Second Brain as unavailable **when a tool call returns** an **error**
(auth failure, network error, 5xx). Re-run `scripts/connect-ai-clients.sh` or
`.ps1` if your global instructions still tell the agent to report unavailable
without calling a tool.
