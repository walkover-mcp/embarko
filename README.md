<p align="center"><img src="assets/embarko-logo.png" alt="Embarko" width="120"></p>

# Embarko

[![MCP Badge](https://lobehub.com/badge/mcp/embarko?style=plastic)](https://lobehub.com/mcp/embarko) [![Embarko MCP connector](https://glama.ai/mcp/connectors/io.github.swayammaheshwari/embarko-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.swayammaheshwari/embarko-mcp)

A shared workspace to publish, use and improve anything built with AI. [Embarko](https://embarko.ai) runs the app at `https://<app-name>.embarko.app`.

This is a remote MCP server (Streamable HTTP) at `https://mcp.embarko.ai/mcp`. Nothing to install: your AI tool connects to it, and you sign in to Embarko once through OAuth (the same account as embarko.ai).

## Tools
| Tool | What it does |
|---|---|
| `deploy_app` | Deploy or update an app from its files (`appName`, `files`, optional `appType`, `version`) |
| `read_app` | App status, logs, deployments, env vars, domains, analytics |
| `update_app` | Set env vars, add and verify a custom domain, roll back, send feedback |
| `app_danger_zone` | Delete an env var or domain, rename or delete an app |

## Connect from Cline
Install it from the Cline MCP Marketplace, or open **MCP Servers → Configure MCP Servers** and add this to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "embarko": {
      "type": "streamableHttp",
      "url": "https://mcp.embarko.ai/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```
Then click **Authenticate** next to `embarko` in the MCP Servers list and sign in to Embarko in the browser. `type` must be `streamableHttp` (the server has no SSE endpoint). Agent-driven install steps are in [llms-install.md](llms-install.md).

## Connect from Claude
Add it from the Claude directory: https://claude.ai/directory/embarko

Or in Claude Code:
```bash
claude mcp add --transport http embarko https://mcp.embarko.ai/mcp
```
then run `/mcp` and sign in.

## Connect from Kiro
[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=embarko&config=%7B%22url%22%3A%22https%3A%2F%2Fmcp.embarko.ai%2Fmcp%22%2C%22disabled%22%3Afalse%7D)

Or add it manually to `.kiro/settings/mcp.json` ([docs](https://kiro.dev/docs/mcp/configuration/)):
```json
{
  "mcpServers": {
    "embarko": {
      "url": "https://mcp.embarko.ai/mcp",
      "disabled": false
    }
  }
}
```

## MCP Registry
The server is listed in the official MCP Registry as `io.github.swayammaheshwari/embarko-mcp`; [server.json](server.json) is the listing. The logo shown there comes from `icons` in `server.json`. To publish a change, bump `version` in `server.json`, then:
```bash
mcp-publisher login dns --domain embarko.ai --private-key "..."
mcp-publisher publish
```

## Docs
- Quickstart: https://embarko.ai/docs/quickstart
- Connectors: https://embarko.ai/docs/connectors

## Support
- Email: hello@embarko.ai
- Privacy Policy: https://embarko.ai/privacy

## Using with GitHub Copilot

This repository is also a GitHub Copilot plugin (Agent Plugins v1.0.0): `plugin.json`, `mcp.json` for the remote server, and a skill, [`skills/embarko-app-publishing`](skills/embarko-app-publishing/SKILL.md), that tells Copilot how to use the Embarko tools and what to ask you before it acts.

### Install
In Copilot CLI:
```bash
copilot plugin install walkover-mcp/embarko
```
or, inside an interactive session, `/plugin install walkover-mcp/embarko`. To add only the server, without the skill:
```bash
copilot mcp add --transport http embarko https://mcp.embarko.ai/mcp
```

### Sign in
There is no API key. The first time a tool needs your account, Copilot CLI opens a browser window for the Embarko sign-in (OAuth). If `/mcp` shows the `embarko` server as `needs-auth`, run `/mcp auth embarko` (use the server name `/mcp` shows). The plugin stores no credentials.

### First test prompt
> Using Embarko, check the status of my app `my-app` and tell me its URL. Read only; change nothing.

### What the skill adds
- **Publish a project and verify it is live**: picks the files to ship, scans them for secrets before upload, shows the file list and URL, asks for a yes, then calls `deploy_app`, polls `read_app` status and opens the URL to check the main feature.
- **Diagnose a failing app and recover**: reads `read_app` status, logs and deployments, names the cause from the evidence, fixes it as a normal edit, redeploys or rolls back (`update_app` rollback) after a yes.
- **Environment variables and a custom domain**: reads variable names only, keeps secret values out of chat, sets and applies variables and registers and verifies a domain with separate confirmations.

### Safety
- Every `deploy_app`, `update_app` and `app_danger_zone` call needs a yes that names the app and the action.
- `delete_app` and `rename_app` need you to type the app name.
- No token, key or environment variable value is printed, written to a file, committed or sent in chat.
- Sign-in is OAuth in your browser; the plugin stores no credentials.
- What each tool reads, sends and changes is listed in [`skills/embarko-app-publishing/references/safety-and-data.md`](skills/embarko-app-publishing/references/safety-and-data.md).
