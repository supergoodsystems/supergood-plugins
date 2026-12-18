# Supergood Plugin

Turn recurring actions behind a login into a suite of automatically maintained RESTful APIs and MCP tools. [Supergood](https://supergood.ai) helps teams work with enterprise SaaS, web portals and Windows desktop apps when the vendor API is missing or lacks a required read or write.

This is the official Supergood plugin for Codex, Claude Code and Cursor. Each client uses the same four skills and the hosted [Supergood MCP server](https://mcp.supergood.ai/llms.txt). The repository also includes an [Open Plugins manifest](.plugin/plugin.json).

## Included skills

| Skill | Try asking |
| --- | --- |
| [replace-browser-automation-with-apis](skills/replace-browser-automation-with-apis/SKILL.md) | Our voice agent leaves callers waiting while a browser script clicks through our scheduling portal. Can it check live availability and book an appointment during the call? |
| [portal-to-api](skills/portal-to-api/SKILL.md) | We can read orders from our ERP, but enter tracking numbers by hand. Could an agent do that through an API? |
| [request-access](skills/request-access/SKILL.md) | Help me apply for Supergood to download utility statements. Show me the request before you send it. |
| [supergood-mcp](skills/supergood-mcp/SKILL.md) | I already have access. Help me connect my workspace and list integration names without running anything. |

You can assess a task or [apply for access](https://supergood.ai/auth.md) without an account. Applying requires a human work email and a specific use case. The applicant confirms their email and Supergood reviews the request.

## Installation

### Codex

```sh
codex plugin marketplace add supergoodsystems/supergood-plugins
codex plugin add supergood@supergood
```

Start a new session and try `$portal-to-api` with your application and the action you need.

### Claude Code

```text
/plugin marketplace add supergoodsystems/supergood-plugins
/plugin install supergood@supergood
```

Start a new session and try `/supergood:portal-to-api`.

### Cursor

Install the plugin locally and reload Cursor.

```sh
mkdir -p ~/.cursor/plugins/local
git clone https://github.com/supergoodsystems/supergood-plugins.git ~/.cursor/plugins/local/supergood
```

### Individual skills

To install a single skill without configuring MCP, choose a name from the table above.

```sh
npx skills add supergoodsystems/supergood-plugins --skill replace-browser-automation-with-apis
```

## Connect Supergood MCP

The plugin includes [the remote MCP configuration](.mcp.json). If you already have an approved workspace, sign in through your client and approve the requested OAuth permissions. For inspection, prefer `mcp:org:read` when the client offers scope selection. The default organization grant also permits execution. Keep credentials and codes in the sign-in flow.

If you only need MCP, connect `https://mcp.supergood.ai/mcp` in your client. Reuse an existing connection when available.

```sh
# Claude Code
claude mcp add --transport http supergood https://mcp.supergood.ai/mcp

# Codex
codex mcp add supergood --url https://mcp.supergood.ai/mcp
```

Use the connection for tasks you're authorized to perform. A Supergood connection and a [service account for a target application](https://dashboard.supergood.ai/guides/platform-authentication) serve different purposes. Authorizing MCP alone doesn't approve a vendor sign-in or a live operation.

[Dashboard](https://dashboard.supergood.ai) · [MCP reference](https://dashboard.supergood.ai/api-reference/mcp-server) · [Signup guide](https://supergood.ai/auth.md) · [API Report Card](https://supergood.ai/api-report-card)
