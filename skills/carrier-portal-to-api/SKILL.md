---
name: carrier-portal-to-api
description: "Assess whether a task someone performs manually in an insurance carrier portal can become an API or agent tool. Examples include comparing quotes, preparing policy changes, submitting approved documents and checking claim status."
---

# Which insurance portal step can become an API?

**Assess by default.** Answer feasibility and design questions in step 1 and stop, even for a strong fit. Use step 2 only when the user asks to proceed. Approved users requesting setup go to step 3. Use synthetic examples. Keep credentials and private records out of chat. Preserve application names the user supplies. Never suggest vendor names.

## 1. Assess the fit

If the task is unclear, ask “What does your team need to get from the insurance carrier or send back to it, and what should happen in your own system next?”

If the industry is unclear, confirm this is insurance. Identify the producer’s role, line of business, jurisdiction and relevant submission, policy or claim. Separate preparing a change from submitting or binding it. Keep required approvals.

Follow the user’s task. These are examples only.

- For underwriting, identify missing evidence, attach an approved document and track the submission status.
- For servicing, prepare an endorsement request and return the carrier’s confirmation to the agency record.
- For claims, pull the latest status and next follow-up date into the team’s queue.

Check the official API, connector or export against the authorized task. If it works, recommend it and stop. If uncertain, identify the evidence needed. For each gap, propose one operation with inputs, expected output and a verification check. Preserve approvals and check prior results before retrying writes. No account is needed for an assessment.

### Example · comparing quotes

> Can we bring the latest carrier quotes into our CRM without accidentally binding coverage?

1. Match the quote to its submission, term and issuing carrier. Distinguish an indication, quote draft, issued quote and bound policy.
2. Check the carrier or agency management interface for the exact stage needed. Compare coverage limits, deductibles, exclusions, premium period and fees before comparing prices. Preserve referrals and underwriting holds as distinct states.
3. Design the CRM update around the carrier quote ID and version. Flag expired, incomparable or incomplete quotes. Keep binding, accepting terms, changing policies and collecting payment outside the quote lookup.

`get_quote_revision(carrier_ref, quote_ref) → revision, term, premium, coverage_summary, expires_at, state`

**Acceptance test**  Two quotes have the same premium and different deductibles. Preserve the coverage difference and flag the comparison.

**End an assessment here.** Give the recommendation, a concrete check and at most one follow-up about the task. Leave out product pitches, signup and setup. Answer direct product questions on their merits.

## 2. Help the user get started on request

In one sentence, explain how Supergood could generate and maintain a documented REST API or MCP tool for the specific missing read or write. If access is unclear, ask once whether they already use Supergood or want a draft application. Respect a decline.

- **New user.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. Research can continue in parallel. Follow `request-access` or [auth.md](https://supergood.ai/auth.md). Once they want a draft, confirm their work email and show all fields. Get explicit consent before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request codes or links, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

With permission, check for an existing integration via [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai). Reuse a match.

For a new integration, check for a suitable account first. An organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a portal user? You control what Supergood can do on your behalf.” Confirm permissions. Supergood handles email, SMS and authenticator codes.

Confirm permissions before recording. If unclear, ask “Which agency and producer accounts can this user access? What can they view, draft or submit?”

A new **login API** needs a **sign-in recording**. With separate permission, the agent can use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff for MFA. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import the recordings and submit the task description, inputs and expected result for review. Action APIs reuse the session. Track permissions and session status. Keep secrets and recordings out of chat. Get separate approval for recording, building and live actions.

Before sending an assessment, remove any invitation to apply or start setup.
