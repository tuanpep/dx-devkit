---
name: fe-errors
description: >-
  React SPA client resilience: route and remote error boundaries, failed
  dynamic-import recovery, transport/API errors to user-visible states,
  correlation ids. Binding fe-errors. Use for boundaries, white screen after
  deploy, HTTP failure mapping, toast vs exception page. Field 422 → fe-forms.
  UX copy → dx-ui. Reporting emit → fe-observability.
---

# FE errors (client resilience)

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#errors-fe-errors) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). Schema: [project-binding-schema](references/project-binding-schema.md).

## Principles

1. **Isolate blast radius** — one route or MF remote failure must not white-screen the shell ([boundaries](references/boundaries.md)).
2. **Stale chunks** — failed dynamic import after deploy → one controlled reload ([chunk-recovery](references/chunk-recovery.md)).
3. **Map once** — shared transport → UI mapper in `data/` / `domain/`. No raw HTTP strings in `ui/` ([api-to-ux](references/api-to-ux.md)).
4. **Correlation** — show or log request/correlation id when support must recover ([correlation-ids](references/correlation-ids.md)).
5. **Binding wins** — boundary components, mapper module, header names live in repo binding.

## Read by task

| Change or review | Read |
| ---------------- | ---- |
| App / route / remote crash UI | [boundaries](references/boundaries.md) |
| Blank page after release / lazy fail | [chunk-recovery](references/chunk-recovery.md) |
| HTTP / network → toast, banner, P7 | [api-to-ux](references/api-to-ux.md) |
| Support needs request id | [correlation-ids](references/correlation-ids.md) |
| Toast vs page | [@dx-ui feedback-states](../dx-ui/references/feedback-states.md), [notifications-and-messaging](../dx-ui/references/notifications-and-messaging.md) |
| Binding fields | [project-binding-schema](references/project-binding-schema.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: boundary components, chunk policy, correlation header, mapper path |
| 1 | Classify: render crash / chunk / transport |
| 2 | Smallest recovery: boundary fallback, one reload, or mapped message |
| 3 | Emit via `@fe-observability` with tags. No PII |
| 4 | [verify-matrix](../fe-kit/references/verify-matrix.md) if binding defines error smoke |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Query/mutation placement, HTTP envelope | `@fe-architecture` [api-errors](../fe-architecture/references/api-errors.md), [server-state](../fe-architecture/references/server-state.md) |
| Field-level 422 | `@fe-forms` |
| Empty / error / P7 copy | `@dx-ui` [feedback-states](../dx-ui/references/feedback-states.md), P7 in [page-templates](../dx-ui/references/page-templates.md) |
| 401 / session expired UX | `@fe-session` (token storage: `@fe-security`) |
| Report to Sentry/RUM | `@fe-observability` |
| Lazy `*Page` | `@fe-architecture` [code-splitting](../fe-architecture/references/code-splitting.md) |

## Out of scope

Backend retry, circuit breakers, WAF, status-page product, native crash reporting. CDN keep-old-asset policy is platform. FE does one reload.
