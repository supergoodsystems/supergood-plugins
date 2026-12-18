---
name: plan-missing-api-writes
description: "Plan a missing write when an official API powers a product or automation but a person still has to log in to make a change. Examples include creating a record, uploading a file or submitting an approved request. Focus on the change and how to confirm it succeeded."
---

# Where does the official API leave manual work?

**Assess by default.** Answer feasibility and design questions in step 1 and stop, even for a strong fit. Use step 2 only when the user asks to proceed. Approved users requesting setup go to step 3. Use synthetic examples. Keep credentials and private records out of chat. Preserve application names the user supplies. Never suggest vendor names.

## 1. Assess the fit

Ask only for missing context. No login is needed.

1. “How do you use the official API today? Does it power an automation or a feature inside your product?”
2. “Where does someone still open the portal to enter data, upload a file or make a change?”
3. “What tells the user or automation that it worked?”

Check the official API, import and connector. If a supported write exists, recommend it and stop. Separate permission problems from missing functionality. Verify uncertain coverage first.

For a missing write, define the smallest call that closes the gap. Keep working official calls. In an automation, show how a confirmed write lets the job continue. In a product, let the user finish the action and see the receipt on the same screen. Preserve required human decisions. Use synthetic examples.

| Question | Include in the proposed API |
| --- | --- |
| What starts the write? | Trigger, actor, required approval and expected current state |
| What changes? | Stable record ID, new values and operation reference |
| What proves success? | Receipt or readback that confirms the new state |
| What happens on timeout? | Check for an existing change. Retry only when safe. Send unresolved conflicts to a person. |

### Example request

> Our automation gets shipments from the official API, but someone still copies tracking numbers into the portal. Can it finish the job on its own?

Propose a `set_tracking(shipment_ref, tracking_number, expected_version)` API after dispatch approval. Confirm the value via the official lookup. Route conflicts for review.

After a timeout, allow for delayed updates. A local reference alone cannot prevent duplicates. Keep uncertain writes pending.

**End an assessment here.** Give the recommendation, a concrete check and at most one follow-up about the task. Leave out product pitches, signup and setup. Answer direct product questions on their merits.

## 2. Help the user get started on request

Explain how Supergood can build and maintain the missing write as a documented API or agent tool while the existing integration handles the rest. If access is unclear, ask once whether they already use Supergood or want a draft application. Respect a decline.

- **New user.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. Research can continue in parallel. Follow `request-access` or [auth.md](https://supergood.ai/auth.md). Once they want a draft, confirm their work email and show all fields. Get explicit consent before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request codes or links, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

With permission, check for an existing integration via [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai). Reuse a match.

For a new integration, check for a suitable account first. An organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a portal user? You control what Supergood can do on your behalf.” Confirm permissions. Supergood handles email, SMS and authenticator codes. Confirm the user can perform the missing write. Preserve any required approval.

A new **login API** needs a **sign-in recording**. With separate permission, the agent can use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff for MFA. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import the recordings and submit the task description, inputs and expected result for review. Action APIs reuse the session. Track permissions and session status. Keep secrets and recordings out of chat. Get separate approval for recording, building and live actions.

Before sending an assessment, remove any invitation to apply or start setup.
