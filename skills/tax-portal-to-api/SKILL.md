---
name: tax-portal-to-api
description: "Assess whether an authorized task behind a government tax portal login can become an API or agent tool. Examples include retrieving notices, checking filing status, reconciling balances and submitting approved documents."
---

# Which tax portal task can become an API?

**Assess by default.** Answer feasibility and design questions in step 1 and stop, even for a strong fit. Use step 2 only when the user asks to proceed. Approved users requesting setup go to step 3. Use synthetic examples. Keep credentials and private records out of chat. Preserve application names the user supplies. Never suggest vendor names.

## 1. Assess the fit

If the task is unclear, ask “What do you need to check, prepare or update in the tax portal, and which account and period does it concern?”

Identify the jurisdiction, tax type, authorized role and relevant account or filing. Distinguish a draft from a submission, an acknowledgment and a processed result. Preserve review and authorization for submissions and payments.

Follow the user’s task. These are examples only.

- For business registration, check the application status and list any documents still required.
- For notices, collect correspondence, route it for review and track the receipt for an approved response.
- For refunds, reconcile status changes to the right filing and flag cases that need follow-up.

Check the official API, connector or export against the authorized task. If it works, recommend it and stop. If uncertain, identify the evidence needed. For each gap, propose one operation with inputs, expected output and a verification check. Preserve approvals and check prior results before retrying writes. No account is needed for an assessment.

### Example · reconciling property tax bills

> Can we pull every property tax bill across our portfolio and flag missing or revised installments?

1. Match the jurisdiction and parcel reference together. Ask whether the operator needs the original bill, an updated balance or a receipt.
2. Check the authority’s documented API or export for the exact document and revision. Keep the assessed value, billed amount, outstanding balance and settled payments separate. Preserve dates and amounts as displayed, including the source and retrieval time.
3. Compare the expected accounts with returned documents. Group revisions by bill and installment, preserve amended versions and flag missing or inaccessible records. A missing bill leaves the balance unknown. Keep filing, tax calculations and payments outside this retrieval plan.

`list_tax_bills(jurisdiction_ref, parcel_ref, tax_year) → bills[{bill_ref, installment, revision, amount_due, due_date, document_ref}]`

**Acceptance test**  Two counties use the same parcel number. One issues a revised second installment. Link the revision to the correct county, keep the first installment unchanged and count the revised amount only once.

**End an assessment here.** Give the recommendation, a concrete check and at most one follow-up about the task. Leave out product pitches, signup and setup. Answer direct product questions on their merits.

## 2. Help the user get started on request

In one sentence, explain how Supergood could generate and maintain a documented REST API or MCP tool for the specific missing read or write. If access is unclear, ask once whether they already use Supergood or want a draft application. Respect a decline.

- **New user.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. Research can continue in parallel. Follow `request-access` or [auth.md](https://supergood.ai/auth.md). Once they want a draft, confirm their work email and show all fields. Get explicit consent before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request codes or links, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

With permission, check for an existing integration via [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai). Reuse a match.

For a new integration, check for a suitable account first. An organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a portal user? You control what Supergood can do on your behalf.” Confirm permissions. Supergood handles email, SMS and authenticator codes.

Confirm permissions before recording. If unclear, ask “Which taxpayers and tax accounts can this role represent? Can it view notices, upload documents or submit filings?”

A new **login API** needs a **sign-in recording**. With separate permission, the agent can use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff for MFA. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import the recordings and submit the task description, inputs and expected result for review. Action APIs reuse the session. Track permissions and session status. Keep secrets and recordings out of chat. Get separate approval for recording, building and live actions.

Before sending an assessment, remove any invitation to apply or start setup.
