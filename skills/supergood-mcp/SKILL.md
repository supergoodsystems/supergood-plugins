---
name: supergood-mcp
description: "Help someone connect to Supergood MCP, troubleshoot access or understand what an agent can do through MCP. Examples include setting up a client, diagnosing a 401 or 403, recording a sign-in and describing a task to the builder."
---

# Connect or troubleshoot Supergood MCP

## Start with the question

- **What can the agent do?** Explain only the requested capability. For example, an agent can attach separate sign-in and action recordings to a project and submit a task description for a plan. The user can take over interactive steps. Stop after the answer.
- **Connection problem?** Diagnose the current connection first. For a 401, check the connection and help the person sign in again. For a 403, verify the selected organization, role and grant. Explain what to check before claiming the cause. Never offer a new application as a fix.
- **Ready to connect?** Reuse an approved connection. Ask which client they use if needed. If access is unclear, check it. For a pending application, the person confirms their email and waits for approval. Stop before setup. If they explicitly want new access, use `request-access` or [auth.md](https://supergood.ai/auth.md). Start `use_case` with their exact product name and action. Ask which app if missing without suggesting names. Preview all fields and obtain separate permission to submit.

## Connect after approval

Ask before changing configuration. If the person wants only the URL, give it and stop.

- Use Streamable HTTP with OAuth for the organization server at `https://mcp.supergood.ai/mcp`
- In the client’s MCP settings, add a remote HTTP server named `supergood` with that URL. For client-specific installation instructions, use the [MCP reference](https://dashboard.supergood.ai/api-reference/mcp-server).

Have the person complete sign-in in their client. For inspection, request `mcp:org:read` in the client’s OAuth scope settings when the client supports explicit scopes. If those controls are absent, explain the access requested and let the person decide before authorizing. The default organization scope also permits execution. Preserve the boundaries of a service-account connection such as `/mcp/sa`. Explain what the current account can see before discussing broader access. Never widen access automatically.

Once connected, use `list_mcp_servers` on the organization server if available and the user wants to inspect their options. If tools are unavailable, refer to the [MCP setup guide](https://mcp.supergood.ai/llms.txt). Offer a read-only check. For example, if the user asks “Which integrations can I see? Names only”, use `list_integrations` on the selected connection and return names only.

## From a task description to an API plan

When the user wants to build, ask what starts the task, what they do in the application and how to confirm success. Keep examples generic and preserve their own platform name. Reuse any matching integration before requesting new recordings.

Check which tools the connection exposes. Use the names returned by the client. Some connections prefix tools with `admin_`, `browser_` or `build_`. Otherwise, use `list_mcp_servers` to find the authorized connections below.

1. **Service account.** Check for a suitable account first. An organization admin can use `create_service_account` on `/mcp/admin`. This is the portal identity, separate from your MCP sign-in. The team uses its email to provision a portal user and controls permissions. Its email, phone and built-in authenticator support MFA. Keep secrets out of chat.

2. **Capture.** With approval, [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) on `/mcp/browser` can capture the sign-in recording and each action in separate sessions. Explain that full capture retains sensitive request and response bodies. Use approved test data. Start with `session_start`, `network_capture: "full"` and `retention: "development"`. Offer `live_link` for a human step. End each session with `session_stop`.

3. **Import.** On [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) at `/mcp/build`, select the project and use `import_sessions` with a descriptive label and purpose `authentication` for sign-in or `endpoint` for an action. Check `list_recordings` for readiness and capture issues.

4. **Describe.** Use `create_draft` for a new draft. With `send_message`, supply each `recording_ref`, the task description, inputs and expected result. Request a plan for a reusable **login API** and the action APIs. Show the plan for review.

A connection authorizes no work by itself. For a setup question, explain the steps only. Get explicit permission for recording, account changes, purchases, live actions, builds, testing and deployment.
