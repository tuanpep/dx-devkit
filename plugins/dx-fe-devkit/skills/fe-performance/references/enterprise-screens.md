# Enterprise screens (tables, charts, editors)

UX rules: `@dx-ui`. Structure: `@fe-architecture`.

## Data tables

Rows, virtualization, selection, filter typing: [large-tables-and-forms](large-tables-and-forms.md). Only the extra rule here:

| Concern | Performance approach |
| ------- | -------------------- |
| Column resize | Throttle drag updates |

Layout: [data-tables-density](../../dx-ui/references/data-tables-density.md).

## Dashboards

- One `lazy` boundary per heavy widget (chart/map).
- Stagger below-fold widget data fetch after first paint (`requestIdleCallback` or intersection).
- Shared chart library loaded once per dashboard chunk, not per widget file statically from shell.

## Forms (create/edit)

- Heavy pickers (map, rich text): in-page lazy + modal skeleton ([fe-forms](../../fe-forms/SKILL.md)).
- Large forms (subscriptions, field arrays, validation mode): [large-tables-and-forms](large-tables-and-forms.md#5-large-forms).

## Module Federation

Coarse remote per product; **internal** route lazy for savings ([code-splitting](../../fe-architecture/references/code-splitting.md)). Avoid per-feature MF exposes unless deploy isolation requires it.

## Verification triggers

From [verify-matrix](../../fe-kit/references/verify-matrix.md): **Large table / page** → budget / Lighthouse if configured + manual INP spot-check on filter and row open.