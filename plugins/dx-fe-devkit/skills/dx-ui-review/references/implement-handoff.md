# Implement handoff (after gap report)

Maps **gap families** to kit skills and `@dx-ui` criteria. UX plans stop at pattern + minimal fix; **code** uses the consumer project binding—do not invent primitives.

## Resolve binding first

Same rule everywhere in this skill:

1. Follow `@fe-kit` [resolve-binding](../../fe-kit/references/resolve-binding.md), including module instructions and either the monolith's UI section or the split `dx-ui` binding.
2. If UI facts are missing, ask for or discover them; add them to the existing binding style using the [project-binding-template](../../dx-ui/references/project-binding-template.md), rather than creating a duplicate binding.
3. Kit [project-binding-compliance-mantine](../../dx-ui/references/examples/project-binding-compliance-mantine.md) is a **shape example only**—not product component names.

## Rules

- Edit **binding primitives** (toolbar, page shell, form actions, table host)—do not invent one-off layout chrome.
- One **pattern family** per PR when possible ([incremental-refactor](incremental-refactor.md)).
- Re-run [verification](verification.md) + scorecard after code lands.

## Gap family → skills

Use one exact **Family** name below per handoff row and reuse its finding ID and tier. If one change addresses several findings, keep their IDs traceable and group the work in the phase plan rather than inventing a combined family.

| Family | `@dx-ui` criterion | Implement with | Binding area |
| ------ | ------------------ | -------------- | ------------ |
| Queue / filter persistence | [search-and-filters](../../dx-ui/references/search-and-filters.md), [layout-design](../../dx-ui/references/layout-design.md) | `@fe-url-state` when URL-backed | Bound state owner; decoded URL state drives committed filters and query key where applicable |
| List chrome | [page-templates](../../dx-ui/references/page-templates.md) § P1, [feedback-states](../../dx-ui/references/feedback-states.md) | `@fe-architecture` | Page shell, list toolbar, result region |
| Table density | [data-tables-density](../../dx-ui/references/data-tables-density.md) | `@fe-architecture` (+ `@fe-performance` if virtualize) | Table host / scroll contract |
| Selection & bulk | [selection-and-bulk-actions](../../dx-ui/references/selection-and-bulk-actions.md) | `@fe-architecture` | Selection bar; confirm destructive bulk |
| Overlay choice | [overlays-decision-tree](../../dx-ui/references/overlays-decision-tree.md) | `@fe-architecture` | Route for P2/P3; modal/drawer only per tree |
| Detail sub-template | [page-templates](../../dx-ui/references/page-templates.md) § P2 | `@fe-architecture` | Detail frame, section stack, workflow actions |
| Forms | [forms-validation-ux](../../dx-ui/references/forms-validation-ux.md), [multi-step-flows](../../dx-ui/references/multi-step-flows.md) | `@fe-forms` | Field wrappers, form footer, dirty-back |
| Permissions | [permissions-ux](../../dx-ui/references/permissions-ux.md) | `@fe-security` [authorization-ui](../../fe-security/references/authorization-ui.md) | Action visibility; never client-only authz |
| Messaging / copy | [notifications-and-messaging](../../dx-ui/references/notifications-and-messaging.md), [microcopy-voice](../../dx-ui/references/microcopy-voice.md) | `@fe-i18n` + binding toast/banner | Notification API + locale strings |
| Accessibility | [accessibility-wcag](../../dx-ui/references/accessibility-wcag.md) | Bound component owner; verify with `@fe-testing` [accessibility-testing](../../fe-testing/references/accessibility-testing.md) | Labels; focus return from overlays |
| Power interaction | [keyboard-and-power-use](../../dx-ui/references/keyboard-and-power-use.md), [accessibility-wcag](../../dx-ui/references/accessibility-wcag.md) | `@fe-components` (bound wrappers); verify keyboard paths with `@fe-testing` [accessibility-testing](../../fe-testing/references/accessibility-testing.md) | Shortcut map, command palette, drag reorder with keyboard alternative, inline edit, undo |
| Error recovery / boundaries | [feedback-states](../../dx-ui/references/feedback-states.md), P7 | `@fe-errors` | Boundary fallback, chunk reload, transport mapper |
| Workbench (P4) | [page-templates](../../dx-ui/references/page-templates.md) § P4 | `@fe-architecture` | Hub modules; drill to P1/P2—not embedded full list |
| Color / contrast | [color-and-contrast](../../dx-ui/references/color-and-contrast.md), [accessibility-wcag](../../dx-ui/references/accessibility-wcag.md) | Bound theme owner; verify with `@fe-testing` [accessibility-testing](../../fe-testing/references/accessibility-testing.md) | Theme tokens / contrast overrides |
| Spacing | [spacing-hierarchy](../../dx-ui/references/spacing-hierarchy.md) | Binding tokens only | Parent stack gaps; no ad-hoc margin chains |
| Naming / placement | — (not UX criteria) | `@fe-naming`, `@fe-architecture` | Slice `ui/` paths |

## Handoff block (paste into gap report)

```markdown
### Implement handoff
| Gap ID | Tier | Family | Skill | Binding area |
| ------ | ---- | ------ | ----- | ------------ |
| G01 | P1 | Queue / filter persistence | @fe-url-state | list search params |
```

Then: run binding verify commands → [verification](verification.md).
