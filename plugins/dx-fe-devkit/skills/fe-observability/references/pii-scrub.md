# PII scrub

Before send:

| Never send | Prefer |
| ---------- | ------ |
| Passwords, tokens, cookies | Redact / drop |
| Email, phone, national id | Omit; do not assume hashing makes identifiers anonymous |
| Free-text form values | Event name only |
| Full URL with secrets in query | Path pattern + allowlisted params |

Use binding scrub hooks (SDK `beforeSend`). Features must not bypass the helper.

Apply privacy controls to every enabled channel, not just error events: breadcrumbs, spans, logs, replay, attachments and automatic network capture may use different hooks. Disable any channel that cannot be scrubbed before transmission. Allowlist fields and route templates; drop raw paths, query strings, headers, request/response bodies, and free-text error messages unless explicitly approved. Verify actual outgoing payloads in staging using synthetic data. See [MDN Referer](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referer).

If a product requires a pseudonymous identifier, use only a privacy-approved, purpose-limited mechanism provided by the platform; do not hash raw identifiers in the client. Treat the result as potentially identifying data and follow retention and access policy.
