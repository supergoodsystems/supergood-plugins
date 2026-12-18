---
name: ehr-to-api
description: "Assess whether an authorized administrative task in an electronic health record (EHR or EMR) can become an API or agent tool. Examples include scheduling visits, checking referrals, updating coverage and reviewing billing queues."
---

# Which EHR task can an agent handle?

**Assess by default.** Answer feasibility and design questions in step 1 and stop, even for a strong fit. Use step 2 only when the user asks to proceed. Approved users requesting setup go to step 3. Use synthetic examples. Keep credentials and private records out of chat. Preserve application names the user supplies. Never suggest vendor names.

## 1. Assess the fit

If the task is unclear, ask “What does a staff member do in the EHR today, and which step should the system handle for them?”

Work with fictional records. Identify the minimum information and role needed for the task. Check the organization’s approved interfaces and the exact fields the role can read or update. Keep clinical decisions and orders with authorized staff.

Follow the user’s task. These are examples only.

- For a scheduling call, check available appointments, confirm the chosen slot and return a booking reference.
- For referrals, check whether the intake packet is complete and route missing documents to the right queue.
- For billing, match a visit to its claim status and flag an unresolved item for follow-up.

Check the official API, connector or export against the authorized task. If it works, recommend it and stop. If uncertain, identify the evidence needed. For each gap, propose one operation with inputs, expected output and a verification check. Preserve approvals and check prior results before retrying writes. No account is needed for an assessment.

### Example · updating coverage for a visit

> Our EHR lets us look up a patient. Can we also update the insurance subscriber for one visit?

1. Distinguish patient, guarantor, insurance subscriber, coverage period and encounter. Identify which record and effective date should change. A subscriber may differ from the patient.
2. For a FHIR interface, check the resource, interaction, scopes and field support for the deployed edition. A read, write and eligibility inquiry can require different permissions.
3. Propose the smallest set of fields, an expected version and a read-back check. Route ambiguous matches and conflicting edits to staff.

`get_coverage_for_visit(visit_ref, service_date) → coverage_ref, subscriber_role, valid_period, version`

If the change is scoped to one visit, propose `update_visit_coverage(visit_ref, coverage_ref, subscriber_ref, expected_version) → version, status`. Verify that other visits stay unchanged.

**Acceptance test**  Use a dependent whose policy changed mid-month. Resolve the coverage effective on the service date and flag overlapping matches.

**End an assessment here.** Give the recommendation, a concrete check and at most one follow-up about the task. Leave out product pitches, signup and setup. Answer direct product questions on their merits.

## 2. Help the user get started on request

In one sentence, explain how Supergood could generate and maintain a documented REST API or MCP tool for the specific missing read or write. If access is unclear, ask once whether they already use Supergood or want a draft application. Respect a decline.

- **New user.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. Research can continue in parallel. Follow `request-access` or [auth.md](https://supergood.ai/auth.md). Once they want a draft, confirm their work email and show all fields. Get explicit consent before submitting once. They can also [apply directly](https://supergood.ai/get-api).
- **Pending.** A receipt confirms submission only. The person confirms their own email and waits for approval. Stop here. Never request codes or links, poll or reapply.
- **Approved.** Skip signup. Troubleshoot sign-in problems separately.

## 3. Use Supergood after approval

With permission, check for an existing integration via [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai). Reuse a match.

For a new integration, check for a suitable account first. An organization admin can create a [service account](https://dashboard.supergood.ai/guides/platform-authentication#service-accounts) through Admin MCP. Ask “Can you use its email to provision a portal user? You control what Supergood can do on your behalf.” Confirm permissions. Supergood handles email, SMS and authenticator codes.

Confirm permissions before recording. If unclear, ask “Which clinics and departments can this staff role access? Which records can it view or update?”

A new **login API** needs a **sign-in recording**. With separate permission, the agent can use [Antibrowser MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/antibrowser-mcp.md#recording-for-an-integration) to capture sign-in and each action separately. Offer a live handoff for MFA. [Builder MCP](https://github.com/supergoodsystems/docs/blob/main/api-reference/mcp-server.md#builder-mcp-server) can import the recordings and submit the task description, inputs and expected result for review. Action APIs reuse the session. Track permissions and session status. Keep secrets and recordings out of chat. Get separate approval for recording, building and live actions.

Before sending an assessment, remove any invitation to apply or start setup.
