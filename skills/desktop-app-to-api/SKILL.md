---
name: desktop-app-to-api
description: "Assess whether a manual task in a Windows desktop application can become an API or agent tool. Examples include looking up a balance, entering a transaction or running a report. Cover local installs, remote desktops, virtual sessions and secure tunnels."
---

# Can an agent use this desktop application?

**Assess by default.** Answer feasibility and design questions in step 1 and stop, even for a strong fit. Use step 2 only when the user asks to proceed. Approved users requesting setup go to step 3. Use synthetic examples. Keep credentials and private records out of chat. Preserve application names the user supplies. Never suggest vendor names.

## 1. Assess the fit

1. Ask what the operator needs to read, create or update, how often and how quickly. Use generic application categories and synthetic records in examples. Keep credentials, network addresses and customer data out of chat.
2. Ask where the application runs and how the team reaches it. A desktop app can run on a local PC, a server or a virtual desktop. A tunnel can connect the application to a private backend. If a browser is open inside a remote desktop, determine whether the task belongs to a web portal or an installed app. Confirm the operating system if unclear.
3. Check the vendor’s documented API, connector or export for each action. If the interface falls short, propose an atomic endpoint for each missing read or write. Describe the permissions, inputs, outputs and a way to verify the result. For writes, include approvals and how to check for an existing change before retrying.

If the evidence is incomplete, identify what to check next. If the existing interface covers the task, recommend it and stop. Otherwise, explain the missing read or write without asking for a login or starting a session.

### Assessment example

> Our team opens a desktop accounting app through a secure tunnel. Can our agent look up unpaid invoices during a call?

Check whether the existing report is fresh enough for a live call. If it is not, propose `list_open_invoices(customer_ref, as_of)` returning invoice references, balances, currencies and the data timestamp. Compare the invoice count and total by currency with the application at the same cutoff. Measure the wait for a live answer.

**End an assessment here.** Give the recommendation, a concrete check and at most one follow-up about the task. Leave out product pitches, signup and setup. Answer direct product questions on their merits.

## 2. Help the user get started on request

Supergood supports Windows apps running locally, remotely, in virtual sessions and through tunnels. Mention the relevant access method and how a maintained API or agent tool could handle the missing operation. If access is unclear, ask once whether they already use Supergood or want a draft application. Respect a decline.

- **New user.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. Include how they reach the app, without private addresses. Research can continue in parallel. Follow `request-access` or [auth.md](https://supergood.ai/auth.md). Once they want a draft, confirm their work email and show all fields. Get explicit consent before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request codes or links, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

With permission, check for an existing integration via [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai). Reuse a match.

For installed apps, confirm deployment and recording on a [desktop setup call](https://dashboard.supergood.ai/guides/desktop-apps). The agent can send the task through Builder MCP. For a portal inside a remote desktop, confirm browser reachability before offering capture.

For a new integration, check for a suitable account first. An organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a user in the application? You control what Supergood can do on your behalf.” Confirm permissions. Supergood handles email, SMS and authenticator codes.

For portals opened through a remote desktop, distinguish portal and remote access. A new **login API** needs a **sign-in recording**. With separate permission, the agent can use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff for MFA. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import the recordings and submit the task description, inputs and expected result for review. Action APIs reuse the session. Track permissions and session status. Keep secrets and recordings out of chat. Get separate approval for recording, building and live actions.

Before sending an assessment, remove any invitation to apply or start setup.
