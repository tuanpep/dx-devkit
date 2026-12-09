# Large tables and large forms

Data-dense tables and long forms are the core screens. UX rules: `@dx-ui` [data-tables-density](../../dx-ui/references/data-tables-density.md), [selection-and-bulk-actions](../../dx-ui/references/selection-and-bulk-actions.md). Form structure: `@fe-forms`. Worked example: [large-table-10k-rows](examples/large-table-10k-rows.md).

Numbers below are **defaults**. Binding overrides them ([binding](../../fe-kit/references/repo-binding-template.md#performance-fe-performance)). Confirm with a profile before and after ([measurement-workflow](measurement-workflow.md)).

## 1. Decide: where rows live

| Question | Answer |
| -------- | ------ |
| Server paged? | Server sort and filter only. Rules: [list-conventions](../../fe-api-contract/references/list-conventions.md) |
| Fully loaded set within bound max (default ≤ 500 rows)? | Client sort/filter allowed, no virtualization needed |
| Page size | Default 25, allowlist 25/50/100. Above 100 per page, virtualize the body |
| Rows × visible columns per page above ~5k cells? | Virtualize rows (default trigger; tune in binding) |
| Need 10k+ rows on screen for compare/scan? | Virtualize rows and confirm the job: usually filter + server paging is the better answer |
| Wide grid (> ~30 columns)? | Virtualize columns too, or cut columns (density rule first) |

Never mix: client sort over a server-paged set misleads users.

## 2. Virtualization

Library is a binding choice. Facts below are for TanStack Virtual ([Virtualizer API](https://tanstack.com/virtual/latest/docs/api/virtualizer)).

| Concern | Rule |
| ------- | ---- |
| Scroll host | One fixed-height scroll region (not page scroll). `getScrollElement` returns it |
| Row key | `getItemKey` returns the row id. Default is the index, which breaks measured sizes and focus after sort/filter |
| Row height | Fixed height is cheapest. If dynamic, `estimateSize` returns the largest plausible size and rows use `measureElement` + `data-index` |
| Overscan | Default is 1. Raise (5–10) only if blank flashes show on fast scroll. Cost grows with it |
| Sticky header | Header outside the virtualized body, or `rangeExtractor` to always render it |
| Pinned columns | CSS `position: sticky` on cells. Keep pinned count small |
| Column virtualization | A second virtualizer (`horizontal: true`). Give each its own `indexAttribute` if both measure the same cell |
| Restore scroll | `takeSnapshot()` + `scrollOffset` back via `initialMeasurementsCache`/`initialOffset` |
| Print / export | Use data (server export or in-memory rows), never the DOM |
| Find-in-page | Browser find only sees rendered rows. Provide an in-table search; say so in the UI |

### Accessibility when rows are not in the DOM

Per [APG grid](https://www.w3.org/WAI/ARIA/apg/patterns/grid/): when rows or columns are absent from the DOM, set `aria-rowcount` / `aria-colcount` to the totals and `aria-rowindex` / `aria-colindex` to each rendered position.

| Rule | Detail |
| ---- | ------ |
| Totals | `aria-rowcount` = total rows (header included), `aria-rowindex` is 1-based per row |
| Roles | Use table/grid semantics ([data-tables-density](../../dx-ui/references/data-tables-density.md) accessibility; table vs grid: [wcag-22-and-aria-patterns](../../dx-ui/references/wcag-22-and-aria-patterns.md#grid-or-table)). Grid needs managed focus; plain table keeps all focusables in tab order |
| Focus retention | A focused row can unmount on scroll. Keep roving focus on the **id**, and force-render that index (`rangeExtractor`) while focused |
| Keyboard jumps | Ctrl+End in a grid may land on the last DOM row, not the last data row (APG note). Handle with `scrollToIndex` |
| Row actions | Keep the row action reachable by keyboard without scrolling hunts: focus then `scrollToIndex(i, { align: 'auto' })` |

## 3. Render cost

| Do | Don't |
| -- | ----- |
| Row key = stable id | Index key, or `Math.random()` |
| Column defs outside render (module const or `useMemo` keyed by locale/permissions) | Rebuild columns every render (resets table state, re-renders all cells) |
| Cells are pure: `memo` on row and cell components with primitive props | Inline objects/functions into memoized cells |
| Format values once (precomputed or cheap `Intl` formatter instance reused) | `new Intl.DateTimeFormat` per cell |
| One query per table | `useQuery`, `useContext(bigStore)` or per-row fetch inside cells |
| Row actions via one delegated handler with `data-id` or stable callback taking id | New closure per row per render |
| Expanded panel: lazy mount, one open at a time if heavy | Pre-render all detail panels hidden |
| Selection as id set | Selection flag stored on each row object |

### Selection at scale

| Case | Model |
| ---- | ----- |
| Page selection | `Set<id>` in state; each row reads `isSelected` through a selector so only changed rows re-render |
| Select all matching | Not a list of ids. Send `{ filter, excludedIds }` to the server; show count from `total`. UX and confirm rules: [selection-and-bulk-actions](../../dx-ui/references/selection-and-bulk-actions.md) |
| Filter or sort change | Clear or keep per binding rule; never keep ids the user cannot see without telling them |

## 4. Typing, filters, URL

| Pattern | Use |
| ------- | --- |
| Input state local, query state derived | Input updates instantly. Query param/request follows |
| `useDeferredValue(text)` for client-side filtering of a heavy list | React keeps typing responsive, re-renders list in the background. It does **not** reduce network requests ([React docs](https://react.dev/reference/react/useDeferredValue)) |
| Debounce (~300 ms) for server filter | Avoids a request per keystroke. Cancel superseded requests (query key change does this in TanStack Query) |
| URL writes | Debounce text params, `replace` not `push` while typing. Rules: `@fe-url-state` ([SKILL](../../fe-url-state/SKILL.md)) |
| Keep previous page while fetching | Query-library placeholder/keep-previous option: avoids empty flash and CLS. Placement: [server-state](../../fe-architecture/references/server-state.md) |
| Refetch storms | One list key per table. No refetch on every focus for heavy lists if binding sets `refetchOnWindowFocus: false` for them |

`useDeferredValue` helps only when the slow part is **render**. If the cost is a scan of 50k items on the main thread, move the work (server, worker, index), not the priority.

## 5. Large forms

Stack per `@fe-forms`: React Hook Form + Zod.

| Concern | Rule |
| ------- | ---- |
| Subscription scope | `useForm` in the parent only. Read values with `useWatch({ name })` and state with `useFormState` in the **leaf** that needs them. Top-level `watch()` or reading `formState` in the root re-renders the whole form per keystroke ([useForm tips](https://react-hook-form.com/docs/useform)) |
| `useWatch` | Pass `name`. No-name `useWatch()` watches the whole form. Use `compute` to derive a small value (RHF ≥ 7.61, see [useWatch](https://react-hook-form.com/docs/usewatch)) |
| Uncontrolled first | `register` for native inputs. `Controller`/`useController` only for custom components ([field-wrappers](../../fe-forms/references/field-wrappers.md)) |
| Field arrays | `key={field.id}` (never index). Totals in a small `useWatch` child. No stacked actions in one handler ([useFieldArray](https://react-hook-form.com/docs/usefieldarray)) |
| Many rows in a field array | Past ~50 rows, paginate/virtualize the editor or switch to a grid with draft rows. Each row mounts inputs |
| Sections | Mount a section when opened (accordion/tab/step). Values survive unmount by default (`shouldUnregister: false`), so unmounted fields keep values but are **not** validated by built-in validation. Validate unmounted sections via schema on submit ([multi-step-and-sections](../../fe-forms/references/multi-step-and-sections.md)) |
| `shouldUnregister: true` | Not with `useFieldArray` (unsupported per RHF docs) |
| Validation mode | `onTouched` or `onBlur`. `onChange` re-validates per keystroke and RHF warns of a significant performance hit. Resolver revalidates one field at a time |
| Schema cost | Build the Zod schema once at module level, not per render. Keep cross-field refinements off hot paths (run on submit or on blur of the dependent field) |
| Async validation | Debounce, cancel stale calls, run on blur by default. Never block typing |
| Long selects | Async search combobox with server filter, virtualized list when options > ~200 ([pickers-and-async-fields](../../fe-forms/references/pickers-and-async-fields.md)) |
| Loading data | Pass server data via `values` (set `resetOptions.keepDirtyValues` if background refetch can overwrite edits) |
| Heavy widgets | Rich text, map: in-page `lazy` per section |

## 6. Measure

| Signal | How | Budget (binding) |
| ------ | --- | ---------------- |
| INP: filter typing, sort click, row open, select all | DevTools Performance + web-vitals attribution ([optimize-inp](optimize-inp.md)) | p75 ≤ 200 ms |
| Time to interactive table | Mark route start → first rows rendered and scrollable ([spa-rum-and-transitions](spa-rum-and-transitions.md)) | Binding: e.g. ≤ 1.5 s warm, ≤ 3 s cold (default guess) |
| Render cost | React Profiler: commits per keystroke, rows re-rendered per action | Rows rendered per action ≤ visible rows + overscan |
| Long tasks | Performance panel: tasks > 50 ms during scroll/typing | None on scroll |
| Form keystroke | Profiler: components re-rendered per keystroke | Only the field and its dependents |

Test with the **real** row count and column set, 4× CPU throttle, not fixtures of 20 rows.

## Anti-patterns

| Avoid | Why | Prefer |
| ----- | --- | ------ |
| 5k–10k rows in the DOM | Layout + memory; INP on every action | Virtualize or server-page |
| Client sort over a server page | Misleading order | Server sort |
| Index as row key on a sortable table | State and focus stick to the wrong row | Row id |
| `watch()` in the root of a 100-field form | Whole form re-renders per key | `useWatch` in leaves |
| `mode: 'onChange'` plus a heavy resolver | Validation per keystroke on all dependents | `onTouched`/`onBlur` |
| Selected ids array of 50k | Slow `includes`, huge payload | `Set` + filter/exclusions |
| Print or export by scraping DOM | Only rendered rows | Data/server export |
| `memo` everywhere without profile | Cost with no gain | Profile first ([cwv-and-bundle](cwv-and-bundle.md)) |
