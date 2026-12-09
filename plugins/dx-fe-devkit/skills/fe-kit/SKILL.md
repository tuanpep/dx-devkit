---
name: fe-kit
description: >-
  Hub for DX FE DevKit. Route an enterprise React SPA task, resolve consumer
  repo bindings, bootstrap the kit, or pick verify gates. Routes to
  fe-architecture, dx-ui, dx-ui-review, fe-testing, fe-forms, fe-i18n,
  fe-security, fe-performance, fe-errors, fe-observability, fe-flags,
  fe-naming, fe-mantine, fe-components, fe-git-workflow, fe-url-state.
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
| Component APIs, theme, tokens, styling, dark mode (Mantine) | `@fe-components` | |
| Git branches, commits, PRs | `@fe-git-workflow` | |
| URL search params, list filters | `@fe-url-state` | |
| Verify gates | [verify-matrix](references/verify-matrix.md) | Binding commands |

## Bootstrap

[bootstrap-repo](references/bootstrap-repo.md) · [repo-binding-template](references/repo-binding-template.md) · [stack-profiles](references/stack-profiles.md)
