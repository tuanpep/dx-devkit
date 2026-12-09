# Worked example: 10k-row case table

Illustrative numbers (not measured on a real repo). Replace with your own before/after. Rules: [large-tables-and-forms](../large-tables-and-forms.md).

## Context

| Item | Value |
| ---- | ----- |
| Screen | Case queue, 12 columns, status chips, row actions, bulk assign |
| Data | Up to 10,000 matching cases per filter; API is offset-paged ([list-conventions](../../../fe-api-contract/references/list-conventions.md)) |
| Symptom | Filter typing INP ~640 ms, select-all freezes ~1.2 s, 200-row pages scroll with jank |
| Stack | TanStack Query, TanStack Virtual, RHF filter form (binding choices) |

## Step 1 - classify

| Check | Result |
| ----- | ------ |
| Which interaction? | Filter typing (INP), checkbox click, select-all |
| Profile (4× CPU throttle) | Each keystroke re-renders 200 rows × 12 cells, columns rebuilt each render, filter form root uses `watch()` |

## Step 2 - decide where rows live

| Decision | Choice | Reason |
| -------- | ------ | ------ |
| Paging/sort/filter | Server | 10k > bound client max (500) |
| Page size | 50 (allowlist 25/50/100) | Users compare within a page; 200 was the cause of jank |
| Virtualize? | Yes at 100/page only | 50 × 12 = 600 cells is under the ~5k trigger. Keep plain DOM at 50 |
| Select all | `{ filter, excludedIds }` to server | Never hold 10k ids |

Virtualization was **not** adopted: paging fixed the root cause. Binding keeps virtualizer for the 100 page size and the audit view (1,000-row export preview).

## Step 3 - changes (smallest first)

| # | Change | Where |
| - | ------ | ----- |
| 1 | Column defs to module constant (permissions via `useMemo`) | `ui/columns.ts` |
| 2 | `memo` row and cell; stable row key = case id | `ui/CaseRow.tsx` |
| 3 | Selection: `Set<id>` store with per-row selector | `ui/useRowSelection.ts` |
| 4 | Select-all banner: "All 50 on this page / All 10,000 matching" with exclusions | `ui/BulkBar.tsx` ([selection-and-bulk-actions](../../../dx-ui/references/selection-and-bulk-actions.md)) |
| 5 | Filter form: root `useForm` only; `useWatch({ name })` in leaves | `ui/CaseFilters.tsx` |
| 6 | Text filter: input local, 300 ms debounce into URL with `replace` ([fe-url-state](../../../fe-url-state/SKILL.md)) | `ui/useCaseListSearch.ts` |
| 7 | Keep previous page while fetching | `data/useCaseList.ts` |

```tsx
// ui/CaseRow.tsx (shape only)
export const CaseRow = memo(function CaseRow({ id, row, onOpen }: Props) {
  const selected = useRowSelected(id); // selector: re-renders only when this id flips
  return <tr data-id={id} aria-selected={selected}>{/* pure cells */}</tr>;
});
```

## Step 4 - result (fill from your profile)

| Metric | Before | After |
| ------ | ------ | ----- |
| INP, filter typing (lab, 4× CPU) | ~640 ms | ~150 ms |
| Rows re-rendered per keystroke | 200 | 0 (list unchanged until debounce) |
| Rows re-rendered per checkbox | 200 | 1 |
| Select-all | ~1.2 s | < 50 ms (no id list) |
| Time to interactive table (warm) | ~2.8 s | ~1.4 s |

## Step 5 - gate

| Check | Pass when |
| ----- | --------- |
| [verify-matrix](../../../fe-kit/references/verify-matrix.md) large table | Budget/Lighthouse if configured + INP spot-check on filter and row open |
| Profiler | One commit per action; no full-list re-render |
| Keyboard | Arrow/tab path to row action works; focus kept after sort |
| Binding | Record page-size allowlist and virtualization trigger |
