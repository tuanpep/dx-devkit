# Optimize INP (interactions)

INP reflects a visit's longest qualifying interaction latency, sometimes excluding outliers; evaluate the p75 across visits. Admin apps: filters, row actions, tabs, drawers, combobox search.

## Handler discipline

| Do | Don't |
| -- | ----- |
| Keep click/submit handlers short; async I/O after first paint | Sync 50ms+ work in `onClick` (parse, sort 10k rows, analytics batch) |
| `startTransition` for expensive tree updates (React 18+) | `setState` whole table dataset on each keypress without debounce |
| Debounce search inputs (module convention) | Hit API on every character when binding says debounced |
| Defer noncritical telemetry to a later task or idle time, with a bounded fallback where delivery matters | Heavy `queueMicrotask` work: microtasks run before the browser can paint |

## Rendering

- **Virtualize** when row count exceeds binding threshold (often 100+ DOM rows) - [large-tables-and-forms](large-tables-and-forms.md), [data-tables-density](../../dx-ui/references/data-tables-density.md). Filter typing and row actions on big tables: [large-tables-and-forms](large-tables-and-forms.md#4-typing-filters-url).
- Split **controlled filter state** from full dataset — filter in worker or server when possible.
- Opening modals/drawers: lazy-load heavy children; show shell immediately.

## React Query

- Optimistic updates only when mutation is fast; avoid refetching entire list synchronously on success. Rules and rollback: `@fe-data-sync` [optimistic-updates](../../fe-data-sync/references/optimistic-updates.md).
- Use a skeleton or binding-approved placeholder policy for filter changes; do not show stale rows as matching new filters. Avoid blocking the whole page on `isFetching` ([server-state](../../fe-architecture/references/server-state.md)).

## Profiling loop

1. Reproduce interaction with CPU throttle.
2. Performance panel: find long task starting at event.
3. Fix **largest contributor** once (import cost vs render vs handler).
4. Re-test same interaction.

Optional: `npx react-doctor@latest scan <url>` for render attribution ([fe-kit external-catalog](../../fe-kit/references/external-catalog.md)).

## Memoization

Use `memo` / `useMemo` when profiling shows:

- Stable props but expensive child re-renders (wide tables), or
- Referential instability breaking virtualization.

Not a default for every leaf component.
