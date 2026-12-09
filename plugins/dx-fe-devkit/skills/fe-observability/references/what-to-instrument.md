# What to instrument

| Signal | Capture | Skip |
| ------ | ------- | ---- |
| **Errors** | Uncaught, boundary, failed chunk, user-visible API failures | Extension noise, filtered third-party “Script error” |
| **CWV RUM** | LCP, INP, CLS (p75); segment device | Lab-only metrics as production SSOT |
| **Custom route timing** | Binding `route-ready` marks for SPA nav | Every micro-interaction |
| **Ops / product events** | Allowlisted key tasks (e.g. submit success) | PII-rich form field changes, every click |

Prefer one shared helper (`reportError`, `trackEvent`) over ad-hoc SDK calls in features.

Task/funnel events: [product-events](product-events.md). Consent gate and replay: [consent-and-privacy](consent-and-privacy.md). Console: no PII/tokens, `warn`+ in production (see consent-and-privacy).
