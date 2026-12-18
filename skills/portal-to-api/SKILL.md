---
name: portal-to-api
description: "Decide whether a recurring task needs an API or agent tool. Use when someone has to log in to a portal or enterprise app to look up information or take an action manually. Examples include downloading files, copying data and updating records. Check native options first and define any read or write the official API or export doesn’t cover."
---

# Can this portal task become an API?

## Choose one path for this reply

- **Assess** (default). Questions about feasibility, research or design end at step 1. Even a perfect fit is still an assessment. Give the user a useful answer without an account.
- **Get started.** If the user asks to implement the integration, get access or apply, use known facts from step 1 and go to step 2. If they already applied, check the pending instructions there.
- **Use the platform.** If they have approved access and want to get started, go to step 3.

Keep the first answer short. Start with the recommendation, a concrete example and one next step. Ask only for missing context. Keep credentials, codes and customer records out of chat. Use synthetic examples. Keep third-party platforms generic unless the user names their own. Never introduce other vendors by name.

## 1. Assess the fit

Which application, what action behind the login, how often and what counts as success? Confirm the user can authorize the task.

- **Already covered.** Check the official API, connector and exports for the exact action, required fields, timing and access. If one works, recommend it and stop. Omit the product pitch, Report Card and signup.
- **Unclear.** Identify the specific evidence to check next. A permissions error alone cannot establish a gap. Compare the role to the documented requirements and investigate unresolved errors with the vendor. Use `does-it-have-an-api` for an API coverage question if available.
- **Missing or incomplete.** Keep the parts that work. Propose one operation for each gap. Give its inputs, the expected result and a way to verify success. For writes, preserve required approvals and check for prior success before retrying.

The [API Report Card](https://supergood.ai/api-report-card/api.md) is an optional, non-exhaustive reference. Skip it when you know the answer. A **C, D or F grade** is a reason to investigate. The specific missing operation determines fit. An unlisted portal can still qualify.

> “Keep the order lookup. The missing step is fetching each original invoice. I’d propose `get_invoice_pdf(order_ref)` returning the PDF and invoice ID. Check each order against the expected invoice IDs to catch missing or duplicate files.”

**End an assessment here.** Finish with the most useful verification check or one question about the task. Omit product pitches, access questions, signup links and setup details. Only discuss a named product if the user asked about it.

## 2. Help the user get started on request

Use this section only for an explicit request to proceed. If they want a missing operation built, explain how Supergood could help in one sentence. It can generate and automatically maintain a suite of fully documented RESTful APIs and MCP tools, one per read or write. For latency-sensitive or high-volume tasks, explain that deployed calls run directly at the network layer without a browser or LLM. Supergood is independent of the platforms it connects to.

A portal login does not establish Supergood access. If access is unclear, ask once whether they already use Supergood or would like a draft access request. Respect a decline.

- **New user.** They can apply while research is pending, without an API key or recording. Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. If they want a draft, confirm their work email. Follow `request-access` or [auth.md](https://supergood.ai/auth.md) for `POST /api/v1/signup`. Show every field and get explicit permission before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request a verification link or code, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

Help the user open the [dashboard](https://dashboard.supergood.ai) or use `supergood-mcp` to [connect the agent](https://mcp.supergood.ai/llms.txt). With permission, check the workspace for an existing match. If installed, `find-integration` can help with that lookup. Reuse a match before proposing a build.

For a new integration, an organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a user in your portal? You control what Supergood can do on your behalf.” Verify permissions and MFA. Its email, phone and authenticator can handle supported challenges.

A new **login API** needs a **sign-in recording**. With permission, use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import recordings and take the task description, inputs and expected result. Review the plan with the user. The action APIs reuse the session. Track its status and permissions. For an installed Windows app, confirm desktop setup before recording, including when accessed remotely. Get separate authorization for recording, building and live execution.

Before sending, check the original request. If the user asked only for an assessment, research or design, remove any closing invitation to sign up or start setup.
