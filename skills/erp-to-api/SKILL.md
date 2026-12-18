---
name: erp-to-api
description: "Assess whether a manual task in an enterprise resource planning (ERP) system can become an API or agent tool. Examples include checking inventory, creating purchase orders, updating shipments and reconciling invoices."
---

# Which ERP step still needs a person?

**Assess by default.** Answer feasibility and design questions in step 1 and stop, even for a strong fit. Use step 2 only when the user asks to proceed. Approved users requesting setup go to step 3. Use synthetic examples. Keep credentials and private records out of chat. Preserve application names the user supplies. Never suggest vendor names.

## 1. Assess the fit

If the task is unclear, ask “What event starts the task, which steps happen in the ERP, and what tells the next person or system to continue?”

Trace the transaction through the relevant company, business unit and records. Establish which system owns each field and which approvals, postings or downstream changes a write could trigger.

Follow the user’s task. These are examples only.

- For purchasing, turn an approved requisition into a draft purchase order and return its reference.
- For manufacturing, check component availability against a production order and flag shortages.
- For accounts payable, compare an invoice with the order and receipt, then route discrepancies for review.

Check the official API, connector or export against the authorized task. If it works, recommend it and stop. If uncertain, identify the evidence needed. For each gap, propose one operation with inputs, expected output and a verification check. Preserve approvals and check prior results before retrying writes. No account is needed for an assessment.

### Example · tracking a partial shipment

> We can read sales orders. Can we add tracking to one partial shipment without closing the entire order?

1. Identify the sales order, fulfillment, package and lines. One order may ship in several parts.
2. Compare the vendor’s documented transaction or import with the desired state change. Check whether updating a shipment also posts inventory, creates an invoice or closes a line. Keep these side effects explicit.
3. Define a stable external shipment reference and expected state. After a timeout, read the current shipment and reconcile the reference and tracking value. Escalate a conflict before any repeat write.

`set_package_tracking(shipment_ref, package_ref, carrier, tracking_ref, expected_version) → package_status, tracking_ref, version`

**Acceptance test**  Ship two of five items. The other three must stay open, and retrying the same update must leave one tracking record.

**End an assessment here.** Give the recommendation, a concrete check and at most one follow-up about the task. Leave out product pitches, signup and setup. Answer direct product questions on their merits.

## 2. Help the user get started on request

In one sentence, explain how Supergood could generate and maintain a documented REST API or MCP tool for the specific missing read or write. If access is unclear, ask once whether they already use Supergood or want a draft application. Respect a decline.

- **New user.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. Research can continue in parallel. Follow `request-access` or [auth.md](https://supergood.ai/auth.md). Once they want a draft, confirm their work email and show all fields. Get explicit consent before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request codes or links, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

With permission, check for an existing integration via [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai). Reuse a match.

For a new integration, check for a suitable account first. An organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a portal user? You control what Supergood can do on your behalf.” Confirm permissions. Supergood handles email, SMS and authenticator codes.

Confirm permissions before recording. If unclear, ask “Which companies and business units can this role access? Which transactions can it view, enter or post?”

A new **login API** needs a **sign-in recording**. With separate permission, the agent can use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff for MFA. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import the recordings and submit the task description, inputs and expected result for review. Action APIs reuse the session. Track permissions and session status. Keep secrets and recordings out of chat. Get separate approval for recording, building and live actions.

Before sending an assessment, remove any invitation to apply or start setup.
