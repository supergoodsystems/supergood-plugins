---
name: request-access
description: "Prepare a Supergood access request when someone explicitly wants to apply. Examples include signing up for a new integration or applying while API research is pending. Confirm the exact application and task, preview the request and wait for permission."
---

# Request access to Supergood

## Is the person asking to apply?

- For a question about fit, eligibility or how signup works, answer it and stop. Never collect an email just to answer a question.
- **Existing user.** Help them sign in again for a 401 or check the organization and permissions for a 403. Offer [MCP](https://mcp.supergood.ai/llms.txt) or the [dashboard](https://dashboard.supergood.ai).
- **Pending.** The person confirms their own email if needed and waits for approval. Stop here. Never collect the email again, request a verification code, poll or reapply.
- If the user wants access and their status is unclear, check whether they have already applied or have a workspace. An explicit first-time application is enough to proceed to a draft. Research can continue in parallel. Keep research receipts private and get separate consent for signup.

## Prepare a draft for human review

1. **Identify the target.** Start `use_case` with the exact product name the applicant confirmed, followed by the authorized action. If they gave only a category, ask which application they use without suggesting names. For multiple targets, keep each exact name with its action. Preserve the edition, version or desktop access method when supplied. For an internal app, use the name the person gives you. Never invent a target, add vendor examples, replace a name with a category or decide which vendors should be approved. Leave the decision to the reviewer.
2. **Confirm only missing details.** Follow [auth.md](https://supergood.ai/auth.md). Reuse the task already described. Ask the person to provide or explicitly confirm their own work email. Never infer it from configuration or unrelated context. Keep credentials, verification codes, customer records, private links and chat history out of the request.
3. **Show the complete preview.** Include the agent client, model, optional fields and the change to the consent flag. A draft-only request ends here. For submission, ask “May I request access to Supergood on your behalf? Supergood will email you to confirm your work address.” Wait for explicit agreement to this exact request. Applying requires no account or API key.

## Submit only with consent

On consent, use the [Signup API](https://supergood.ai/api-report-card/api#request-an-api) or offer the [signup form](https://supergood.ai/get-api) if the client cannot send HTTP requests. For the form, give the person their confirmed email and use case as two separate fields. At `202`, retain `application_id` and say “Supergood received your application. Please confirm your work email so the team can review it.” Stop here. Wait for approval before setup. Never ask for a link or code, poll for approval or treat the receipt as permission to use an application.

**Request fields.** Send JSON with `Content-Type: application/json` to `POST https://supergood.ai/api/v1/signup`. Set `work_email` and a `use_case` of 10–2,000 characters naming the app and action. Include `caller.kind` = `agent`, `caller.client` and the actual model ID in `caller.model` or `unknown` if unavailable. Omit display annotations such as a bracketed context size. Omit `source`. Include `platform` only for a known, matching Report Card slug. Keep the exact name in `use_case` even if a slug exists. Skip any extra lookup just to fill this optional field. Set `on_behalf_confirmed` to `true` only after consent. Generate one UUID for `Idempotency-Key`.

**Example preview before permission**

Replace the bracketed placeholder and sample details with the person’s confirmed information and use the actual agent client and model when known. Show that `on_behalf_confirmed` will change to `true` only if they authorize the submission. Never send this preview.

```json
{
  "work_email": "operator@company.example",
  "use_case": "[confirmed product name] | read approved orders and write the tracking number back to each shipment.",
  "caller": { "kind": "agent", "client": "example-agent", "model": "unknown" },
  "on_behalf_confirmed": false
}
```

**Retries.** Keep the body under 16 KB. On a timeout or `503`, back off and retry the unchanged request at most once, then stop if the outcome is unclear. On `429`, wait for `Retry-After`. Reuse the key only for the identical request. On `409`, stop. Compare the previous approved request with the new one and check for an existing receipt. Never reuse a key with a different body. On `413` or `422`, correct the input. Reconfirm any change and generate a fresh key.
