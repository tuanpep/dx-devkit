# Tag schema

Required on error and RUM payloads (names from binding):

| Tag | Meaning |
| --- | ------- |
| `release` | Build / version id matching source maps |
| `route` | Active app route pattern (not raw PII query) |
| `module` | Product module or MF remote name |

Optional: `env`, `tenant` (non-PII id), correlation id from `@fe-errors`.

Tenant and correlation identifiers can still be linkable or sensitive; include them only when privacy-approved and within the binding's retention and access policy. Validate correlation IDs before reporting.

- Update the `tenant` tag on scope switch and clear it on logout: `@fe-session`.

Without `module`/`route`, MF and multi-product apps cannot triage ownership.
