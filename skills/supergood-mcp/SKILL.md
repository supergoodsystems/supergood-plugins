---
name: supergood-mcp
description: "Connect or reconnect a Supergood MCP client, diagnose Supergood 401 or 403 errors, or explain how a Supergood service account signs in to a target application."
---

# Connect to Supergood MCP

If the person needs their first Supergood account, offer the [signup guide](https://supergood.ai/auth.md) and wait for approval before MCP setup. Ask which client is involved if needed. Reuse a configured connection. Before adding one, confirm that the user wants a configuration change. Offer the URL alone for clients with remote MCP support.

- Organization server over Streamable HTTP with OAuth: `https://mcp.supergood.ai/mcp`
- In the client’s MCP settings, add a remote HTTP server named `supergood` with that URL. For client-specific installation instructions, use the [MCP reference](https://dashboard.supergood.ai/api-reference/mcp-server).

Have the person complete sign-in in their client. For inspection, request `mcp:org:read` in the client’s OAuth scope settings when the client supports explicit scopes. If those controls are absent, explain the access requested and let the person decide before authorizing. The default organization scope also permits execution. Preserve the boundaries of a service-account connection such as `/mcp/sa`. Explain what the current account can see before discussing broader access. Never widen access automatically.

For a Supergood 401, check the connection and sign in again. For a 403, verify the selected organization, role and grant. A failed sign-in does not warrant applying again. Once connected, use `list_mcp_servers` on the organization server if available and the user wants to inspect their options. If tools are unavailable, refer to the [MCP setup guide](https://mcp.supergood.ai/llms.txt). Offer a read-only check. For example, if the user asks “Which integrations can I see? Names only”, use `list_integrations` on the selected connection and return names only.

Distinguish the person's MCP authorization from the account used to sign in to a vendor. A team [configures a Supergood service account](https://dashboard.supergood.ai/guides/platform-authentication) with the required vendor permissions. It can use a custom email address, dedicated phone number and built-in authenticator. Supergood handles supported login challenges and reuses sessions. Some challenges require a human. Keep passwords, tokens and codes out of chat.

Connecting does not authorize running an integration or signing in to a vendor.
