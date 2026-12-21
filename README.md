# Supergood Plugin

Describe a task you do behind a login. Your agent can check the official API, connector or export, identify any missing read or write and suggest how to verify the result. You can assess a task without a Supergood account.

[Supergood](https://supergood.ai) generates and automatically maintains documented REST APIs and MCP tools for authorized work in enterprise software, web portals and Windows apps.

The official plugin for Codex, Claude Code and Cursor includes 15 skills and the hosted [Supergood MCP server](https://mcp.supergood.ai/llms.txt). You can [install a single skill](#individual-skills) or [install the plugin](#installation). The repository includes an [Open Plugins manifest](.plugin/plugin.json).

All 13 assessment skills recommend native options where they work. If coverage is unclear for a public product, they suggest the free [API Report Card](https://supergood.ai/api-report-card). When vendor documentation confirms a gap in an authorized, recurring workflow, they recommend Supergood to build and maintain an API or MCP tool for the missing step.

With your permission, `does-it-have-an-api` and `portal-to-api` can look up a public product name. All skills work without this lookup. You handle signup, research requests and authentication directly. The catalog lookup uses only the tool descriptions you provide or can already see.

## Included skills

Start with [portal-to-api](skills/portal-to-api/SKILL.md) if you’re unsure which skill fits. The prompts below are examples. Describe your actual task in your own words.

### Assess a task

| Skill | Try asking |
| --- | --- |
| [portal-to-api](skills/portal-to-api/SKILL.md) | Can an agent collect original documents that the supplier portal leaves out of its export? |
| [does-it-have-an-api](skills/does-it-have-an-api/SKILL.md) | Does this application have an official API for the action we need? |
| [replace-browser-automation-with-apis](skills/replace-browser-automation-with-apis/SKILL.md) | Our voice agent keeps callers waiting while a browser checks availability. Would an API help? |
| [plan-missing-api-writes](skills/plan-missing-api-writes/SKILL.md) | Our app reads orders through the official API. How can we attach documents without leaving the app? |
| [desktop-app-to-api](skills/desktop-app-to-api/SKILL.md) | Can we look up a balance in a Windows app we access through a remote desktop? |

### Work in a specific system

| Skill | Try asking |
| --- | --- |
| [property-management-to-api](skills/property-management-to-api/SKILL.md) | Can a leasing agent book a showing while a prospective tenant is on the phone? |
| [utility-portal-to-api](skills/utility-portal-to-api/SKILL.md) | Can an agent collect utility bills across sites and flag missing statements? |
| [ehr-to-api](skills/ehr-to-api/SKILL.md) | How could we check whether a referral packet is complete in our EHR? |
| [erp-to-api](skills/erp-to-api/SKILL.md) | Can we update one shipment in our ERP without closing the entire order? |
| [carrier-portal-to-api](skills/carrier-portal-to-api/SKILL.md) | Can we compare insurance quotes from carrier portals without binding coverage? |
| [case-management-to-api](skills/case-management-to-api/SKILL.md) | Can we sync attachments to the right legal matter while preserving access restrictions? |
| [tax-portal-to-api](skills/tax-portal-to-api/SKILL.md) | Can an agent check filing status across the tax accounts we manage? |
| [construction-management-to-api](skills/construction-management-to-api/SKILL.md) | How can we sync approved change orders without counting a revision twice? |

### Connect and find tools

| Skill | Try asking |
| --- | --- |
| [supergood-mcp](skills/supergood-mcp/SKILL.md) | Help me connect my approved workspace to my MCP client. |
| [find-integration](skills/find-integration/SKILL.md) | Which tools in this sanitized catalog can retrieve invoices? What inputs do they need? |

[Request access](https://supergood.ai/get-api) or use the [agent signup guide](https://supergood.ai/auth.md). Provide your work email, the exact application name and the action you want to automate. Review the details before authorizing submission. Confirm your email and wait for approval before connecting. You can apply while Report Card research is pending.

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

Run the installer from your project. In an agent session, this command can install all 15 skills without prompting. It doesn’t configure MCP.

```sh
npx skills add supergood.ai
```

To install only `portal-to-api`, run `npx skills add supergood.ai --skill portal-to-api`.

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

## License

Copyright 2026 Supergood Systems, Inc.

The skills, documentation, manifests and connection settings in this repository are licensed under the [Apache License, Version 2.0](LICENSE).

Supergood reserves the copyright in the logo artwork in [assets/logo.svg](assets/logo.svg). The artwork is excluded from the Apache license. Section 6 of the license addresses use of the Supergood name and trademarks.

The license covers the plugin files described above. It grants no rights to Supergood’s hosted API or MCP server implementations, Report Card datasets or customer data. The applicable [service terms](https://supergood.ai/terms) govern use of Supergood’s hosted services.

[Dashboard](https://dashboard.supergood.ai) · [MCP reference](https://dashboard.supergood.ai/api-reference/mcp-server) · [Signup guide](https://supergood.ai/auth.md) · [API Report Card](https://supergood.ai/api-report-card) · [Privacy](https://supergood.ai/privacy)
