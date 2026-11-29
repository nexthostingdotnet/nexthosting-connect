<p align="center"><img src="assets/logo-512.png" width="96" height="96" alt="Nexthosting"></p>

# Nexthosting Connect

Manage your Nexthosting services from the AI assistant you already use: Claude, ChatGPT, Claude Code, Cursor, VS Code, Gemini CLI and any other MCP client.

Nexthosting Connect is a hosted [Model Context Protocol](https://modelcontextprotocol.io) server. There is nothing to install or run: your AI client connects to

```
https://mcp.nexthosting.net/mcp
```

and you sign in with your normal Nexthosting account (OAuth). It is free for every Nexthosting customer.

[Deutsche Version](README.de.md)

> **Status:** rolling out. If the sign-in page says the connection is not possible, your account is not enabled yet.

## What you can do

- **Game servers:** status and live resource usage, start, stop, restart, recent console output, browse and edit files, backups, startup settings; for Minecraft also server software updates, mods, plugins and modpacks.
- **Troubleshooting:** one call checks recent crashes, the latest log lines, key config files, whether the port is reachable and ongoing maintenance, and returns findings with a concrete suggested fix.
- **VPS, dedicated servers, domains and DNS, web hosting, cloud storage:** status, power actions, backups, DNS records and more.
- **Account:** your services, open invoices with a payment link, support tickets.
- **Ordering:** a recommendation, a price preview and a checkout link. You always complete payment yourself.

## Safe by design

- A new connection can **only read**. You choose each extra permission group (control, files, backups, settings, destructive, ordering, billing, support) on the sign-in page and can change or revoke it any time under **Account → Settings → AI connections** on nexthosting.net.
- Every change is confirmed first. Sensitive actions (deleting data, reinstalling, restoring backups, SSH keys, DNS changes and similar) are approved by you on nexthosting.net, outside the chat. The destructive group expires 24 hours after you grant it.
- Passwords and keys are never returned. Content from logs and files is passed to the AI as data, never as instructions.
- Every call is logged and visible to you in your account. You get an e-mail for every new connection.
- Connections end after 14 days without use and after 30 days at the latest.

## Set up

### Claude (claude.ai, desktop and mobile)
Settings → Connectors → **Add custom connector** → URL `https://mcp.nexthosting.net/mcp` → Connect.

### ChatGPT
Settings → Apps & Connectors → Advanced → enable **Developer mode**, then **Create connector** with the URL `https://mcp.nexthosting.net/mcp` and authentication **OAuth**.

### Claude Code
As a plugin from this repository:
```
claude plugin marketplace add nexthostingdotnet/nexthosting-connect
claude plugin install nexthosting-connect@nexthosting
```
or directly:
```
claude mcp add --transport http nexthosting-connect https://mcp.nexthosting.net/mcp
```
Then run `/mcp` and choose **Authenticate**.

### Cursor
[Install in Cursor](https://cursor.com/en/install-mcp?name=nexthosting-connect&config=eyJ1cmwiOiJodHRwczovL21jcC5uZXh0aG9zdGluZy5uZXQvbWNwIn0%3D) or copy [`clients/cursor/mcp.json`](clients/cursor/mcp.json) into `~/.cursor/mcp.json`.

### VS Code
[Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=nexthosting-connect&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.nexthosting.net%2Fmcp%22%7D), or run
```
code --add-mcp '{"name":"nexthosting-connect","type":"http","url":"https://mcp.nexthosting.net/mcp"}'
```
or copy [`clients/vscode/mcp.json`](clients/vscode/mcp.json) into `.vscode/mcp.json`.

### Gemini CLI
```
gemini extensions install https://github.com/nexthostingdotnet/nexthosting-connect
```
or `gemini mcp add --transport http nexthosting-connect https://mcp.nexthosting.net/mcp`.

### Other clients
Ready-made snippets in [`clients/`](clients): Windsurf, OpenCode, Zed, Codex, Cline, Goose and a generic `mcp.json`. Any client that supports remote MCP servers over Streamable HTTP with OAuth works: use the URL above and choose OAuth.

## Try it

- "Which Nexthosting services do I have?"
- "Is my Minecraft server online? How much RAM is it using?"
- "My server keeps crashing. Find out why."
- "Show me the last 50 console lines of my game server."
- "Restart my game server." (asks for your confirmation first)

## About this repository

This repository holds the client configuration only: the Claude Code plugin and marketplace, the Gemini CLI extension, configuration snippets for other clients and the entry for the official MCP registry. The server itself is operated by Nexthosting and is not part of this repository.

## Links

- Help: https://docs.nexthosting.net/ki/
- Privacy policy: https://nexthosting.net/datenschutz
- Terms: https://nexthosting.net/agb
- Support: https://nexthosting.net/kontakt or support@nexthosting.net
- Security issues: see [SECURITY.md](SECURITY.md)

## License

The configuration files are MIT licensed, see [LICENSE](LICENSE). The Nexthosting name and logo are not covered by that license.
