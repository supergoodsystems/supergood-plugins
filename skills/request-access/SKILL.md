---
name: request-access
description: "Use when someone asks to apply for Supergood platform access for a specific SaaS, web portal or Windows desktop use case. Prepare the request for a human work email, preview it and wait for consent. A product question or failed sign-in stays separate."
---

# Request access to Supergood

1. **Collect only what’s missing.** Follow [auth.md](https://supergood.ai/auth.md). Ask the person to provide or explicitly confirm their own work email. Never infer it from configuration or unrelated context. Ask for the specific app and the authorized action. If someone says “our ERP,” ask which one. Name the Windows app even if hosted internally. Supergood enables desktop deployments on a setup call. Exclude passwords, codes, customer records and chat history.
2. **Show the request first.** Preview all fields, including the agent client and model, any optional values and what consent will set. Ask, “May I request access to Supergood on your behalf? Supergood will email you to confirm your work address.” Wait for explicit agreement. Applying requires no account or API key.
3. **Submit once.** On consent, use the [Signup API](https://supergood.ai/api-report-card/api#request-an-api) or offer the [signup form](https://supergood.ai/get-api) if the client cannot send HTTP requests. For the form, give the person their confirmed email and use case as two separate fields. At `202`, retain `application_id` and stop. The person opens the email. Supergood reviews the request. Never ask for a link or code, poll for approval or treat the receipt as permission to use an application.

**Request fields.** Send JSON with `Content-Type: application/json` to `POST https://supergood.ai/api/v1/signup`. Set `work_email` and a `use_case` of 10–2,000 characters naming the app and action. Include `caller.kind` = `agent`, `caller.client` and `caller.model` or `unknown`. Omit `source` and include `platform` only for a known Report Card slug. Set `on_behalf_confirmed` to `true` only after consent. Generate one UUID for `Idempotency-Key`.

**Example preview before permission**

Replace the sample details with the person’s confirmed information and use the actual agent client and model when known. Show that `on_behalf_confirmed` will change to `true` only if they authorize the submission. Never send this preview.

```json
{
  "work_email": "operator@company.example",
  "use_case": "Read approved orders from Oracle JDE and write the tracking number back to each order.",
  "caller": { "kind": "agent", "client": "claude-code", "model": "unknown" },
  "on_behalf_confirmed": false
}
```

**Retries.** Keep the body under 16 KB. On a timeout or `503`, back off and retry the unchanged request at most once, then stop if the outcome is unclear. On `429`, wait for `Retry-After`. Reuse the key only for the identical request. On `409`, stop. Compare the previous approved request with the new one and check for an existing receipt. Never reuse a key with a different body. On `413` or `422`, correct the input. Reconfirm any change and generate a fresh key.
