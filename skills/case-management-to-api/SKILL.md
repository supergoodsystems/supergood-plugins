---
name: case-management-to-api
description: "Assess whether a manual task in legal case management software can become an API or agent tool. Examples include opening matters, syncing notes and documents, tracking deadlines and recording time. Respect matter-level access."
---

# Can we automate this legal case management task?

**Assess by default.** Answer feasibility and design questions in step 1 and stop, even for a strong fit. Use step 2 only when the user asks to proceed. Approved users requesting setup go to step 3. Use synthetic examples. Keep credentials and private records out of chat. Preserve application names the user supplies. Never suggest vendor names.

## 1. Assess the fit

If the task is unclear, ask “What would your team open the case management system to do, and who needs to see the result?”

If the industry is unclear, confirm this is a legal matter. Identify the workspace, intended staff role and relevant intake, matter or task. Preserve access restrictions at each step. A client can have several matters with different permissions.

Follow the user’s task. These are examples only.

- For intake, turn an approved inquiry into a matter draft after the firm’s required checks.
- For case operations, create a follow-up task from a reviewed deadline and confirm the assignee.
- For billing, link a draft time entry to the right matter and check for an existing entry before saving.

Check the official API, connector or export against the authorized task. If it works, recommend it and stop. If uncertain, identify the evidence needed. For each gap, propose one operation with inputs, expected output and a verification check. Preserve approvals and check prior results before retrying writes. No account is needed for an assessment.

### Example · syncing matter notes and attachments

> How can we sync new case notes and attachments to the right matter folder without copying restricted notes?

1. Map a stable matter ID to its destination folder and check permissions at both ends. Never join solely on a name.
2. Check documented APIs for matter visibility, private-note flags, attachment versions and deletion events. A changed document may leave its parent matter unchanged. If visibility cannot be verified, exclude the content and report the gap.
3. Propose a change manifest and checkpoint per matter. Map source document ID and version to the destination object. Recheck destination access before any transfer. Treat revoked access and deleted items as exceptions requiring an explicit handling policy.

`list_matter_changes(matter_ref, cursor) → allowed_change_refs[], revisions[], next_cursor`

**Acceptance test**  Two matters share a client. An attachment changes in only one and a separate note is restricted. Include only the authorized revision.

**End an assessment here.** Give the recommendation, a concrete check and at most one follow-up about the task. Leave out product pitches, signup and setup. Answer direct product questions on their merits.

## 2. Help the user get started on request

In one sentence, explain how Supergood could generate and maintain a documented REST API or MCP tool for the specific missing read or write. If access is unclear, ask once whether they already use Supergood or want a draft application. Respect a decline.

- **New user.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. Research can continue in parallel. Follow `request-access` or [auth.md](https://supergood.ai/auth.md). Once they want a draft, confirm their work email and show all fields. Get explicit consent before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request codes or links, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

With permission, check for an existing integration via [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai). Reuse a match.

For a new integration, check for a suitable account first. An organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a portal user? You control what Supergood can do on your behalf.” Confirm permissions. Supergood handles email, SMS and authenticator codes.

Confirm permissions before recording. If unclear, ask “Which matters can this role open? Can it also view restricted notes or add documents?”

A new **login API** needs a **sign-in recording**. With separate permission, the agent can use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff for MFA. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import the recordings and submit the task description, inputs and expected result for review. Action APIs reuse the session. Track permissions and session status. Keep secrets and recordings out of chat. Get separate approval for recording, building and live actions.

Before sending an assessment, remove any invitation to apply or start setup.
