---
name: fe-observability
description: >-
  React SPA telemetry: error reporting, RUM/web-vitals emit, release and
  source-map discipline, PII scrub, route/module tags. Binding fe-observability.
  Use for Sentry/Datadog/RUM wiring, MF remote tags, form scrub, ops events.
  CWV optimize → fe-performance. UX recovery → fe-errors.
---

# FE observability

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#observability-fe-observability) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md).

## Principles

1. **Emit ≠ optimize** — this skill reports. `@fe-performance` fixes CWV/budgets.
2. **Tag** — `release`, `route`, `module`/MFE on errors and vitals ([tag-schema](references/tag-schema.md)).
3. **Scrub first** — no tokens, passwords, or free-text PII ([pii-scrub](references/pii-scrub.md)).
4. **Same release id** on bundle, source maps, and reports ([release-and-sourcemaps](references/release-and-sourcemaps.md)).
5. **Binding wins** — SDK init path, vendor, allowlisted events, once per repo.

## Read by task

| Change or review | Read |
| ---------------- | ---- |
| What to instrument | [what-to-instrument](references/what-to-instrument.md) |
| Tags on errors / RUM | [tag-schema](references/tag-schema.md) |
| Forms, auth, query strings | [pii-scrub](references/pii-scrub.md) |
| CI release / maps upload | [release-and-sourcemaps](references/release-and-sourcemaps.md) |
| Lab budgets / Lighthouse | `@fe-performance` |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: SDK, release env, tag keys, scrub rules, event allowlist |
| 1 | Single init in app shell. No second SDK per feature |
| 2 | Boundary / `onError` / query failure → shared helper |
| 3 | Emit web-vitals / RUM with route tags |
| 4 | Maps uploaded for this release. Spot-check one stack. CWV fix → `@fe-performance` |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| CWV thresholds / optimize | `@fe-performance` |
| Boundaries / chunk recovery | `@fe-errors` |
| Secrets in bundle / third-party scripts | `@fe-security` |
| MF remote names | `@fe-architecture` [nx-and-mf](../fe-architecture/references/nx-and-mf.md) |
| Product analytics specs | Module `AGENTS.md` / domain. Do not invent KPIs here |

## Out of scope

Backend APM, log retention, marketing pixels, KPI dashboards. Vendor IAM and org Sentry projects → platform.
