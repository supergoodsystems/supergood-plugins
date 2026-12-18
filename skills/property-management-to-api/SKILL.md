---
name: property-management-to-api
description: "Assess whether a task someone performs manually in a property management system (PMS) can become an API or agent tool. Examples include checking availability, handling resident requests, assigning work orders and reconciling rent."
---

# Which property management task can become an API?

**Assess by default.** Answer feasibility and design questions in step 1 and stop, even for a strong fit. Use step 2 only when the user asks to proceed. Approved users requesting setup go to step 3. Use synthetic examples. Keep credentials and private records out of chat. Preserve application names the user supplies. Never suggest vendor names.

## 1. Assess the fit

If the task is unclear, ask “What would you normally open the property management system to do, and what should happen afterward?”

Follow the task across the property, unit, person or vendor records it touches. A prospect may have no lease yet. A work order may cover a shared area. Use the record that owns the action.

Follow the user’s task. These are examples only.

- For leasing, a voice agent could check showing times, book a tour and return a confirmation while the prospect is on the phone.
- For maintenance, turn a resident’s request into a work order, route it to a vendor and return its status.
- For a move-out, collect inspection results and flag open repairs before marking a unit ready.

Check the official API, connector or export against the authorized task. If it works, recommend it and stop. If uncertain, identify the evidence needed. For each gap, propose one operation with inputs, expected output and a verification check. Preserve approvals and check prior results before retrying writes. No account is needed for an assessment.

### Example · rent balances and payment records

> Can we read rent balances every night and record payments that cleared elsewhere?

1. Identify the property, unit, lease and ledger. A unit may have several leases over time, and roommates may share an obligation. Use a stable lease reference and an as-of date. Treat a resident name or apartment number alone as ambiguous.
2. Check whether the official API or export distinguishes posted charges, credits, reversals and pending payments. Reconcile balances for the same period and property. A balance alone cannot prove a specific payment was posted.
3. Separate recording an external payment from moving money. For an authorized posting, define an external reference and check existing receipts before retrying. Return unresolved matches to an operator.

`get_lease_ledger(lease_ref, as_of) → balance, currency, entries[], last_posted_at`

`record_payment(lease_ref, external_ref, amount, currency, cleared_at) → receipt_ref, status`

**Acceptance test**  Use two successive leases on the same unit. A late adjustment to the previous lease must stay on that lease. Submitting the same cleared payment twice must produce one receipt.

**End an assessment here.** Give the recommendation, a concrete check and at most one follow-up about the task. Leave out product pitches, signup and setup. Answer direct product questions on their merits.

## 2. Help the user get started on request

In one sentence, explain how Supergood could generate and maintain a documented REST API or MCP tool for the specific missing read or write. If access is unclear, ask once whether they already use Supergood or want a draft application. Respect a decline.

- **New user.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. Research can continue in parallel. Follow `request-access` or [auth.md](https://supergood.ai/auth.md). Once they want a draft, confirm their work email and show all fields. Get explicit consent before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request codes or links, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

With permission, check for an existing integration via [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai). Reuse a match.

For a new integration, check for a suitable account first. An organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a portal user? You control what Supergood can do on your behalf.” Confirm permissions. Supergood handles email, SMS and authenticator codes.

Confirm permissions before recording. If unclear, ask “Which properties can this user access, and what can they view or change at each one?”

A new **login API** needs a **sign-in recording**. With separate permission, the agent can use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff for MFA. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import the recordings and submit the task description, inputs and expected result for review. Action APIs reuse the session. Track permissions and session status. Keep secrets and recordings out of chat. Get separate approval for recording, building and live actions.

Before sending an assessment, remove any invitation to apply or start setup.
