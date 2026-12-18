---
name: construction-management-to-api
description: "Assess whether a manual task in construction management software can become an API or agent tool. Examples include routing RFIs, checking drawing revisions, updating field reports and syncing approved change orders."
---

# Can we automate this construction project update?

**Assess by default.** Answer feasibility and design questions in step 1 and stop, even for a strong fit. Use step 2 only when the user asks to proceed. Approved users requesting setup go to step 3. Use synthetic examples. Keep credentials and private records out of chat. Preserve application names the user supplies. Never suggest vendor names.

## 1. Assess the fit

If the task is unclear, ask “What needs to move between the field, the office or a subcontractor, and what would someone normally do in the project system?”

Identify the project, responsible party and source record. Track revisions and approval status wherever the task crosses systems. Confirm who is allowed to see or change the information.

Follow the user’s task. These are examples only.

- For field coordination, turn a daily report into assigned follow-up tasks and return their status.
- For design review, route a request for information to the right reviewer and sync the approved response.
- For closeout, compare the punch list with inspection records and flag missing sign-offs.

Check the official API, connector or export against the authorized task. If it works, recommend it and stop. If uncertain, identify the evidence needed. For each gap, propose one operation with inputs, expected output and a verification check. Preserve approvals and check prior results before retrying writes. No account is needed for an assessment.

### Example · syncing approved change orders

> Can we sync approved change orders to accounting without counting the same change twice when a budget is revised?

1. Identify the company, project, contract and cost code. Determine whether the change affects the owner contract, a subcontractor commitment or the internal budget. Confirm which system owns each amount and which one receives the update.
2. Check the documented API or export for stable change-order IDs, line items, revisions and approval states. Establish whether the current budget already includes approved changes. Keep proposed amounts, approved changes, invoiced work and payments separate.
3. Map each approved line to a destination job and cost code. For a proposed write, check the destination for the source line and last applied revision first. Reconcile an amended amount before applying a difference. Flag unmapped codes and conflicting revisions for the project accountant. Preserve existing approvals.

`list_change_order_lines(project_ref, since) → lines[{contract_ref, change_ref, line_ref, revision, cost_code, status, amount}]`

**Acceptance test**  An approved line changes from $1,000 to $1,200. If accounting already includes $1,000, show a $200 adjustment for review. If it already includes $1,200, propose no posting. A pending change stays out of the approved total.

**End an assessment here.** Give the recommendation, a concrete check and at most one follow-up about the task. Leave out product pitches, signup and setup. Answer direct product questions on their merits.

## 2. Help the user get started on request

In one sentence, explain how Supergood could generate and maintain a documented REST API or MCP tool for the specific missing read or write. If access is unclear, ask once whether they already use Supergood or want a draft application. Respect a decline.

- **New user.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. Research can continue in parallel. Follow `request-access` or [auth.md](https://supergood.ai/auth.md). Once they want a draft, confirm their work email and show all fields. Get explicit consent before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request codes or links, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

With permission, check for an existing integration via [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai). Reuse a match.

For a new integration, check for a suitable account first. An organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a portal user? You control what Supergood can do on your behalf.” Confirm permissions. Supergood handles email, SMS and authenticator codes.

Confirm permissions before recording. If unclear, ask “Which companies and projects can this user access? Which records can they view, edit or approve?”

A new **login API** needs a **sign-in recording**. With separate permission, the agent can use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff for MFA. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import the recordings and submit the task description, inputs and expected result for review. Action APIs reuse the session. Track permissions and session status. Keep secrets and recordings out of chat. Get separate approval for recording, building and live actions.

Before sending an assessment, remove any invitation to apply or start setup.
