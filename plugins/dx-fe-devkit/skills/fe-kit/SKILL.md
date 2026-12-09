---
name: fe-kit
description: >-
  Hub for DX FE DevKit. Route an enterprise React SPA task, resolve consumer
  repo bindings, bootstrap the kit, or pick verify gates. Routes to
  fe-architecture, dx-ui, dx-ui-review, fe-testing, fe-forms, fe-i18n,
  fe-security, fe-performance, fe-errors, fe-observability, fe-flags,
  fe-naming, fe-mantine, fe-components, fe-url-state, fe-api-contract, fe-data-sync, fe-session, dx-tokens,
  fe-upgrades.
---

# FE kit

Catalog, coverage, out of scope: [kit-catalog](references/kit-catalog.md). External picks: [external-catalog](references/external-catalog.md).

## Before you code

1. `AGENTS.md` (root + module).
2. [resolve-binding](references/resolve-binding.md).
3. Route from table. Default entry: that skill `SKILL.md` task table.

## Routing

| Task | Skill | Entry if not task table |
| ---- | ----- | ----------------------- |
| Structure, queries, Nx, MF | `@fe-architecture` | |
| Admin screen UX (implement) | `@dx-ui` | Design workflow (`context-to-choices`) |
| Ant spec slug lookup | `@dx-ui` | `references/ant-spec-index.md` |
| UX audit | `@dx-ui-review` | `references/audit-workflow.md` |
| UX redesign / current-flow audit | `@dx-ui-review` (Redesign mode) | `references/flow-discovery.md` |
| Color budget / contrast | `@dx-ui` | `references/color-and-contrast.md` |
| WCAG 2.2, ARIA widget patterns, screen-reader check | `@dx-ui` | `references/wcag-22-and-aria-patterns.md` |
| Export, import, print | `@dx-ui` (UX), `@fe-architecture` (engineering) | `references/export-import-print.md`, `references/file-transfer.md` |
| Design tokens, theme source, token naming, token lint/drift | `@dx-tokens` | |
| Dependency or major-version upgrade, update-bot PRs, overrides | `@fe-upgrades` | |
| Dates, times, time zones | `@fe-i18n` | `references/datetime-and-timezones.md` |
| Large tables, long forms performance | `@fe-performance` | `references/large-tables-and-forms.md` |
| Architecture decision record (ADR) | `@fe-architecture` | `references/decision-records.md` |
| Names and files | `@fe-naming` | |
| Forms (implementation) | `@fe-forms` | |
| Tests | `@fe-testing` | |
| i18n keys / verify | `@fe-i18n` | |
| SPA security | `@fe-security` | |
| CWV / bundle optimize | `@fe-performance` | |
| Boundaries, chunk recovery, API→UX | `@fe-errors` | |
| Error reporting, RUM emit, release tags | `@fe-observability` | |
| Feature flags | `@fe-flags` | |
| Mantine API lookup | `@fe-mantine` | version + docs workflow |
| Mantine wrapper APIs, theme consumption, styling, dark mode | `@fe-components` | |
| Git branches, commits, PRs | Repository Git policy / `AGENTS.md` | |
| URL search params, list filters | `@fe-url-state` | |
| Session expiry, re-auth, idle timeout, multi-tab logout, tenant/org switch | `@fe-session` | |
| OpenAPI codegen, response validation, list pagination/sort contract | `@fe-api-contract` | |
| Optimistic updates, 409/412 conflicts, polling, SSE/WebSocket, retry/offline | `@fe-data-sync` | |
| Verify gates | [verify-matrix](references/verify-matrix.md) | Binding commands |

## Bootstrap

[bootstrap-repo](references/bootstrap-repo.md) · [repo-binding-template](references/repo-binding-template.md) · [stack-profiles](references/stack-profiles.md)
