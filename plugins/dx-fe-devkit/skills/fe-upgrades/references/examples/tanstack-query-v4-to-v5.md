# Example: TanStack Query v4 → v5 in an Nx app

Illustrative. Names, counts, and commands are placeholders. Real ones come from binding. API facts from the [v5 migration guide](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5).

## Context

Nx workspace, app `admin`, React 18.2, TypeScript 5.x, Query `4.44`. Binding: pnpm, Renovate, gates `nx run admin:lint|test|build`, `tsc -b`.

## 1. Inventory

| Check | Result |
| ----- | ------ |
| Installed | `@tanstack/react-query` 4.44, `@tanstack/react-query-devtools` 4.x |
| Min requirements for v5 | React ≥ 18 ✔, TypeScript ≥ 4.7 ✔ (guide) |
| Dependents | `libs/shared/data-access` re-exports `useQuery` wrappers. Two other libs import it |
| Usage grep | ~140 `useQuery(` with array-first signature, 6 `useInfiniteQuery`, 22 `onSuccess/onError` on queries, 9 `cacheTime`, 14 `isLoading`, 3 `keepPreviousData`, 0 SSR hydration |
| Persisted cache | `localStorage` persister → bump persist `buster` |
| Federation | None |

## 2. Prepare (on v4, PR 1: tests + cleanup)

- Add characterization tests for the three screens using `keepPreviousData` and the infinite list (MSW). `@fe-testing`.
- Move 22 query callbacks to effects or mutation callbacks (v5 removes them on queries).
- Commit message per binding. No version bump yet.

## 3. Bump (PR 2)

| Commit | Content |
| ------ | ------- |
| 1 `chore(deps)` | `pnpm add @tanstack/react-query@5 @tanstack/react-query-devtools@5`. Lockfile regenerated |
| 2 `refactor: codemod` | `jscodeshift` remove-overloads transform from the package (guide), `--parser=tsx`. Prettier. Log reviewed: 4 files flagged for manual fix |
| 3 `fix: v5 api` | Manual list below |

Manual fixes (guide):

| Change | Where |
| ------ | ----- |
| `cacheTime` → `gcTime` | `QueryClient` defaults + 8 hooks |
| `isLoading` → `isPending` (initial load) | 14 spots. Review each: new `isLoading` = `isPending && isFetching` |
| `keepPreviousData: true` → `placeholderData: keepPreviousData` | 3 hooks. `isPreviousData` → `isPlaceholderData` |
| `initialPageParam` on infinite queries | 6 hooks |
| `refetchInterval` callback signature | 2 hooks use `(query) =>` |
| `useErrorBoundary` → `throwOnError` | `QueryClient` defaults |
| `Hydrate` → `HydrationBoundary` | none (no SSR) |
| `status: 'loading'` strings | 5 tests and 2 components |
| Persister `buster` | bumped to avoid old-shape cache |

## 4. Verify

| Gate | Result |
| ---- | ------ |
| `nx run-many -t lint,test,build -p admin,data-access` | green |
| `tsc -b` | 11 type errors fixed (error default type now `Error`) |
| Characterization tests from PR 1 | green on v4 and v5 |
| Bundle budget | −3 KB gzip, within budget |
| Manual smoke | list filters, infinite scroll, mutation + invalidate, logout clears cache |

## 5. Rollout and rollback

- No flag: behavior intended identical. Deploy to staging, watch error rate and query failures one release cycle (`@fe-observability`).
- Rollback: revert PR 2 + restore persist `buster`. PR 1 stays (valid on v4).
- Follow-up PR 3: remove temporary adapters, delete migration TODOs.

## PR slicing summary

| PR | Content | Size |
| -- | ------- | ---- |
| 1 | Tests + callback cleanup on v4 | small |
| 2 | Bump + codemod + manual fixes (one concern: Query v5) | medium. Commits separate mechanical from manual |
| 3 | Cleanup | small |
