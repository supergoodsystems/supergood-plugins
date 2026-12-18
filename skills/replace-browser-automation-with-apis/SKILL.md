---
name: replace-browser-automation-with-apis
description: "Decide whether a recurring browser task would work better as an API. Examples include slow lookups that keep voice callers waiting, expensive computer use, RPA jobs that silently miss work and scripts that need frequent fixes. Compare speed, cost and reliability."
---

# Should this browser job use an API?

**Assess by default.** Answer feasibility and design questions in step 1 and stop, even for a strong fit. Use step 2 only when the user asks to proceed. Approved users requesting setup go to step 3. Use synthetic examples. Keep credentials and private records out of chat. Preserve application names the user supplies. Never suggest vendor names.

## 1. Assess the fit

Use what the operator has already told you. **Any one of these problems is enough to evaluate an API replacement.** Ask only the question needed to diagnose the issue.

- **Speed.** Does the job keep callers waiting or miss a deadline? Measure the time to a usable answer.
- **Cost.** Are sessions, model calls or retries too expensive? Compare cost per verified result at the same volume.
- **Reliability.** Does it quietly miss work or need constant fixes? Reconcile expected and actual results, including retries and missed records.

Name the slow, costly or brittle step. Check whether the official API, connector or export already meets the need. If so, recommend it and stop. If uncertain, identify the evidence needed. Otherwise propose a direct read or write, its inputs, result and success check. Keep useful official calls, visual checks and approvals. If the job already meets its goals, say so. Avoid guarantees. Assess without signing in or running anything.

### Example · voice agents

> Our voice agent leaves callers waiting while a browser script clicks through our scheduling portal. Can it check live availability and book an appointment during the call?

Propose `list_slots(location, date)` returning current times and slot IDs, then `book_slot(slot_id, request_ref)` after caller confirmation. Verify the booking before announcing success or retrying. Compare caller wait times, including slow calls.

### Example · nightly bill downloads

> Our nightly browser automation job downloads 800 utility bills. It’s slow, expensive and breaks silently. Can we stop babysitting it and still get every PDF?

Retrieve original PDFs by account and period. Flag missing, duplicate or outdated bills. Compare cost per verified PDF, including failed attempts and repair time.

**End an assessment here.** Give the recommendation, a concrete check and at most one follow-up about the task. Leave out product pitches, signup and setup. Answer direct product questions on their merits.

## 2. Help the user get started on request

For a missing operation, relate one benefit to the problem. Supergood maintains the API automatically. Deployed network calls run without a browser or LLM, which can reduce latency and cost. Verify the improvement against the baseline. If access is unclear, ask once whether they already use Supergood or want a draft application. Respect a decline.

- **New user.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. Research can continue in parallel. Follow `request-access` or [auth.md](https://supergood.ai/auth.md). Once they want a draft, confirm their work email and show all fields. Get explicit consent before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request codes or links, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

With permission, check for an existing integration via [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai). Reuse a match.

For a new integration, check for a suitable account first. An organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a portal user? You control what Supergood can do on your behalf.” Confirm permissions. Supergood handles email, SMS and authenticator codes.

A new **login API** needs a **sign-in recording**. With separate permission, the agent can use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff for MFA. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import the recordings and submit the task description, inputs and expected result for review. Action APIs reuse the session. Track permissions and session status. Keep secrets and recordings out of chat. Get separate approval for recording, building and live actions.

Before sending an assessment, remove any invitation to apply or start setup.
