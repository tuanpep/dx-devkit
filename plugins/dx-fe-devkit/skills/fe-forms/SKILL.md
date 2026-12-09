---
name: fe-forms
description: >-
  React forms: binding library (RHF/Mantine/Ant), Zod schemas, create and edit,
  server field errors, submit pending, pickers, wizards. UX from dx-ui
  forms-validation-ux. Binding fe-forms. Use for create/edit pages, mutation
  forms, validation mapping, dirty cancel, multi-step flows, or verify-matrix
  form changes.
---

# FE forms

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#forms-fe-forms) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). UX SSOT: [@dx-ui forms-validation-ux](../dx-ui/references/forms-validation-ux.md) (layout, timing, copy). Implement here. Do not copy UX tables into code comments. Schema: [project-binding-schema](references/project-binding-schema.md).

## Principles

1. **One form owner** — single `useForm` / binding equivalent. Fields via binding wrappers ([field-wrappers](references/field-wrappers.md)).
2. **Layers** — shared schema/rules in `domain/`; mutation in `data/`; compose in `ui/` ([architecture-and-ownership](references/architecture-and-ownership.md)).
3. **Client = UX, server = truth** — Zod or binding schema on client. API always re-validates ([client-validation](references/client-validation.md)).
4. **Server errors on fields** — map 400/422 to `setError` / binding helper. `root` for global failures ([server-errors](references/server-errors.md)).
5. **Submit honesty** — disable primary while `isSubmitting` / mutation pending. No double-post ([submit-and-pending](references/submit-and-pending.md)).

## Read by task

| Situation | Read |
| --------- | ---- |
| Where hooks/schemas live | [architecture-and-ownership](references/architecture-and-ownership.md) |
| Zod, modes, shared schema | [client-validation](references/client-validation.md) |
| 400 mapping, root errors | [server-errors](references/server-errors.md) |
| Create vs edit, reset on id | [create-and-edit](references/create-and-edit.md) |
| Loading, disabled, success | [submit-and-pending](references/submit-and-pending.md) |
| Search select, async unique check | [pickers-and-async-fields](references/pickers-and-async-fields.md) |
| Wizard / sections | [multi-step-and-sections](references/multi-step-and-sections.md) |
| ControlledField / Form.Item | [field-wrappers](references/field-wrappers.md) |
| i18n keys, a11y | [i18n-and-accessibility](references/i18n-and-accessibility.md) |
| Footguns | [anti-patterns](references/anti-patterns.md) |
| Binding fields | [project-binding-schema](references/project-binding-schema.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Read dx-ui forms-validation-ux. Binding: form library, schema lib, field wrappers, error payload shape |
| 1 | Match page pattern P3 / wizard from `@dx-ui` |
| 2 | `defaultValues` + validation mode per UX doc |
| 3 | Mutation from `data/`. onSuccess navigates per product |
| 4 | One binding mapper for API errors |
| 5 | [verify-matrix](../fe-kit/references/verify-matrix.md): submit/pending tests ([@fe-testing forms-and-mutations](../fe-testing/references/forms-and-mutations.md)) |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Labels, errors, density, wizard UX | `@dx-ui` [forms-validation-ux](../dx-ui/references/forms-validation-ux.md), [multi-step-flows](../dx-ui/references/multi-step-flows.md) |
| Mantine props / Form API | `@fe-mantine` |
| Mutation + Query invalidate | `@fe-architecture` [server-state](../fe-architecture/references/server-state.md) |
| Form tests | `@fe-testing` [forms-and-mutations](../fe-testing/references/forms-and-mutations.md) |
| Copy / keys | `@fe-i18n` |
| Shareable list filters, sort, page | `@fe-url-state`. This skill owns mutation drafts |
| Transport, auth, retry, page errors | `@fe-errors`. This skill owns field-level and submit business validation |
| Upload fields | `@fe-security` [uploads-and-downloads](../fe-security/references/uploads-and-downloads.md) |

## Out of scope

PDF generation, server-side form builders, non-React forms. Backend validation contract stays with the API team. FE implements the mapper only.

## External SSOT

| Topic | Link |
| ----- | ---- |
| RHF server errors | [`setError`](https://react-hook-form.com/docs/useform/seterror), [`reset`](https://react-hook-form.com/docs/useform/reset) |
| RHF + Zod | [Zod integration](https://react-hook-form.com/integrations/zod) |
| Multi-step | [RHF multi-step](https://react-hook-form.com/advanced-usage/multi-step-forms) |
| Ant forms spec | [data-entry](https://ant.design/docs/spec/data-entry) (UX via `dx-ui`) |
