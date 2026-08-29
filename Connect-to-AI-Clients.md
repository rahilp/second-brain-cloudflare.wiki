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

## Cursor and other MCP clients

Prefer OAuth when the client accepts a remote MCP URL. Configure:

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

Some clients load MCP tools lazily. A connected server may not list
`remember` or `recall` until the model attempts a tool call. Ask it to recall
a simple query before treating a missing initial tool list as a failed
connection.
