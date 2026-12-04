# Correlation / request ids

## Purpose

Support and logs need a stable id tying UI failure to API traces.

## FE rules

| Rule | Detail |
| ---- | ------ |
| Source | Binding header name (e.g. `x-request-id`) from response or client-generated UUID sent on request |
| Show | Optional on P7 / fatal banners (“Reference: …”) when product wants self-serve support |
| Report | Always attach to observability events (`fe-observability` tags) |
| Privacy | Ids are opaque; still scrub query strings that embed PII |

Do not invent a second id scheme per feature-use the binding contract.

Treat response IDs as untrusted: accept only the binding's bounded opaque format before display or reporting, and omit invalid or missing IDs rather than copying arbitrary header text. For cross-origin responses, coordinate exposure of the configured response header with the API owner. Reporting remains subject to the observability privacy policy.
