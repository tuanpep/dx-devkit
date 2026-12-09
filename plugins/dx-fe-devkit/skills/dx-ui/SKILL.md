---
name: dx-ui
description: >-
  Admin UI design language. Ant Design spec is SSOT (values, proximity,
  layout grid, navigation, templates, global rules). Page templates, tables,
  forms, overlays, feedback, spacing tiers, color budget and contrast, a11y,
  microcopy, motion, layout
  regions. Use for admin list/detail/form screens, P1–P7, or layout/density/
  overlay choice from a feature brief. Library-neutral pattern names; map
  tokens in per-repo project binding (references/project-binding.md). Audit
  existing UI with dx-ui-review.
---

# dx-ui

**Scope:** signed-in, task-heavy, data-dense apps. Not marketing or consumer landings.

**Spec:** Ant `docs/spec/*`. Start at Design workflow ([context-to-choices](references/context-to-choices.md)). Values/layout/spacing: [ant-design-deep](references/ant-design-deep.md), [spacing-hierarchy](references/spacing-hierarchy.md). Slugs: [ant-spec-index](references/ant-spec-index.md).

**Boundary:** design language and UX only. No UI kit, framework package, or repo layout. Map patterns in a per-product **project binding** skill.

**Hard mode — before layout or components:** (1) one P1–P7, (2) one primary user job, (3) spacing tier T0/T1/T2 per region. State job + P# + surface + density first. Read the matching ref before layout or copy.

## Read by task

| Task | Reference |
| ---- | --------- |
| Feature brief → choices | [context-to-choices](references/context-to-choices.md) |
| Pattern IDs (P1–P7) | [pattern-vocabulary](references/pattern-vocabulary.md) |
| Page recipes | [page-templates](references/page-templates.md) |
| Layout: shell, grid, regions, scroll | [layout-design](references/layout-design.md) |
| Tables and density | [data-tables-density](references/data-tables-density.md) |
| Search, filters, queue persistence | [search-and-filters](references/search-and-filters.md) |
| Multi-select and bulk | [selection-and-bulk-actions](references/selection-and-bulk-actions.md) |
| Export, import, print | [export-import-print](references/export-import-print.md) |
| Forms and validation UX | [forms-validation-ux](references/forms-validation-ux.md) |
| Wizards and long create | [multi-step-flows](references/multi-step-flows.md) |
| Shortcuts, command palette, drag reorder, inline edit, undo | [keyboard-and-power-use](references/keyboard-and-power-use.md) |
| Permissions hide/disable/read-only | [permissions-ux](references/permissions-ux.md) |
| Route vs overlay | [overlays-decision-tree](references/overlays-decision-tree.md) |
| Loading / empty / error | [feedback-states](references/feedback-states.md) — recovery `@fe-errors` |
| Toasts, banners, outcome messaging | [notifications-and-messaging](references/notifications-and-messaging.md) |
| Labels, errors, buttons | [microcopy-voice](references/microcopy-voice.md) |
| Locales and string expansion | [locale-and-content](references/locale-and-content.md) |
| WCAG enterprise floor | [accessibility-wcag](references/accessibility-wcag.md) |
| WCAG 2.2 criteria, widget ARIA/keyboard, live regions | [wcag-22-and-aria-patterns](references/wcag-22-and-aria-patterns.md) |
| Manual screen-reader check | [screen-reader-script](references/screen-reader-script.md) |
| Spacing and hierarchy | [spacing-hierarchy](references/spacing-hierarchy.md) |
| Color, type, icons | [visual-foundations](references/visual-foundations.md) |
| Color budget, contrast, states | [color-and-contrast](references/color-and-contrast.md) |
| App and admin navigation | [navigation-admin-ia](references/navigation-admin-ia.md) |
| Motion | [motion-feedback](references/motion-feedback.md) |
| Dashboards and charts | [dashboards-and-viz](references/dashboards-and-viz.md) |
| Comments, rails, activity | [collaboration-surfaces](references/collaboration-surfaces.md) |
| Design review scoring | [design-review-scorecard](references/design-review-scorecard.md) |
| Audit / refactor existing UI | `@dx-ui-review` |
| Active product binding | [project-binding](references/project-binding.md) |
| Binding template | [project-binding-template](references/project-binding-template.md) |
| Example binding (Mantine) | [project-binding-compliance-mantine](references/examples/project-binding-compliance-mantine.md) |
| Ant values → ship criteria | [principles-matrix](references/principles-matrix.md) |
| Ant Design values and layout | [ant-design-deep](references/ant-design-deep.md) |
| Ant global rules → local refs | [ant-global-rules-index](references/ant-global-rules-index.md) |
| Terminology | [design-language-glossary](references/design-language-glossary.md) |
| Ant doc URLs (quick list) | [design-systems-index](references/design-systems-index.md) |
| Full Ant `docs/spec/*` map | [ant-spec-index](references/ant-spec-index.md) |
| Ambiguous Ant decision only | [ant-design-comprehensive-guide](references/ant-design-comprehensive-guide.md) |

## Spacing tiers (Ant proximity)

Use before debating pixels. Extended steps and token map: [spacing-hierarchy](references/spacing-hierarchy.md).

| Tier | px | Use |
| ---- | -- | --- |
| T0 | 8 | Same visual unit |
| T1 | 16 | Related blocks |
| T2 | 24 | Sections |

## Design workflow

Do not open the full Ant playbook on every screen.

1. **Context → choices** — [context-to-choices](references/context-to-choices.md): job, P#, surface, density, filters. **P2:** pick sub-template **P2a–P2d** in [page-templates](references/page-templates.md). Then [pattern-vocabulary](references/pattern-vocabulary.md). Do not mix list + edit + decide on one screen.
2. **Layout** — [layout-design](references/layout-design.md) (shell, columns, scroll) + grid notes in [ant-design-deep](references/ant-design-deep.md).
3. **Surface** — [overlays-decision-tree](references/overlays-decision-tree.md).
4. **Find data** — [search-and-filters](references/search-and-filters.md). Skip heavy filters on a fixed work queue.
5. **Density** — one density per page. [data-tables-density](references/data-tables-density.md), [selection-and-bulk-actions](references/selection-and-bulk-actions.md).
6. **Forms** — essentials first. [forms-validation-ux](references/forms-validation-ux.md), [multi-step-flows](references/multi-step-flows.md).
7. **Permissions** — [permissions-ux](references/permissions-ux.md).
8. **States and messaging** — [feedback-states](references/feedback-states.md), [notifications-and-messaging](references/notifications-and-messaging.md).
9. **Visual and language** — space/border before elevation. [visual-foundations](references/visual-foundations.md), [color-and-contrast](references/color-and-contrast.md), [microcopy-voice](references/microcopy-voice.md), [locale-and-content](references/locale-and-content.md).
10. **Accessibility** — [accessibility-wcag](references/accessibility-wcag.md).
11. **Review** — [design-review-scorecard](references/design-review-scorecard.md). P2/P4: score rows 14–15. All screens: row 16 (color use).

Still ambiguous after those steps → [ant-design-comprehensive-guide](references/ant-design-comprehensive-guide.md) or [ant-spec-index](references/ant-spec-index.md).

### Ant references — which first

| Need | Open | Skip |
| ---- | ---- | ---- |
| Find the local ref for an Ant spec page | [ant-spec-index](references/ant-spec-index.md) (SSOT map) | design-systems-index, ant-global-rules-index (subsets of it) |
| Ship criteria from Ant's four values | [principles-matrix](references/principles-matrix.md) | — |
| Ant reasoning behind layout, proximity, navigation | [ant-design-deep](references/ant-design-deep.md) | — |
| A decision still ambiguous after the workflow | [ant-design-comprehensive-guide](references/ant-design-comprehensive-guide.md) (long; read one section) | Reading it end to end |

## Eight convergent principles

| # | Principle | Test |
| - | --------- | ---- |
| 1 | **Focus** | One primary job. Task completable without decorative noise |
| 2 | **Familiarity** | Same job, same pattern, across the product |
| 3 | **Trust** | Destructive acts confirmed. Errors recoverable |
| 4 | **Proximity** | Grouping from spacing, not boxes alone |
| 5 | **Progressive depth** | Default shows essentials. Advanced filters/fields behind disclosure |
| 6 | **Feedback** | Every action has a result state |
| 7 | **Accessibility** | Keyboard, labels, contrast, status not by color alone |
| 8 | **Restraint** | No hint/help that the task does not need. Drop chrome that does not serve the task. Space/border over shadow cards |

Ant values: [ant-design-deep](references/ant-design-deep.md), [principles-matrix](references/principles-matrix.md).

## Agent rules

- Floorplan from the brief via [context-to-choices](references/context-to-choices.md): job + P# + surface + density before any region or component.
- Ground each recommendation in a reference file from this skill.
- Same job → match an existing product pattern before a new layout.
- One density. One primary action per decision surface.
- Clean copy: no helper text, info icons, or placeholder-as-label unless the task fails without them ([microcopy-voice](references/microcopy-voice.md)).
- No business rules in UI without an approved product or domain spec.
- No component-library exports in this skill. Pattern names only ("data table", "primary button").

## Cross-skill and out of scope

`@dx-ui-review` audits existing screens. `@dx-tokens` owns the token system that implements these roles (source, naming, generate, lint, Storybook states). `@fe-forms`, `@fe-url-state`, `@fe-errors` implement form state, shareable list state, and error recovery. `@fe-components` implements Mantine wrappers, styling and theme consumption. This skill owns UX criteria, not component APIs, product policy, or marketing pages.

## Quick anti-patterns

| Avoid | See |
| ----- | --- |
| Marketing hero in the app shell | [page-templates](references/page-templates.md) |
| Primary entity only in a modal | [overlays-decision-tree](references/overlays-decision-tree.md) |
| List + edit + decide on one screen | [page-templates](references/page-templates.md) |
| Airy cards + dense table on one page | [spacing-hierarchy](references/spacing-hierarchy.md), [data-tables-density](references/data-tables-density.md) |
| Cards/shadows for grouping | [visual-foundations](references/visual-foundations.md) |
| Every filter/field visible by default | [forms-validation-ux](references/forms-validation-ux.md), [search-and-filters](references/search-and-filters.md) |
| Helper text / info icons on routine fields | [microcopy-voice](references/microcopy-voice.md) |
| Placeholder as label or standing help | [microcopy-voice](references/microcopy-voice.md), [forms-validation-ux](references/forms-validation-ux.md) |
| Uniform padding on all edges | [spacing-hierarchy](references/spacing-hierarchy.md) |
| Drag-only reorder; shortcut-only actions | [keyboard-and-power-use](references/keyboard-and-power-use.md) |
| Color-only status; placeholder-only labels | [microcopy-voice](references/microcopy-voice.md), [accessibility-wcag](references/accessibility-wcag.md) |
| Primary-colored text/fills under 4.5:1; decorative color | [color-and-contrast](references/color-and-contrast.md) |
| Ambiguous "Export" scope; import with no preview | [export-import-print](references/export-import-print.md) |
