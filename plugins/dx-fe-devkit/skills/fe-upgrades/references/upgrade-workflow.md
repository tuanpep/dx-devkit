# Upgrade workflow

Applies to any major bump. Commands come from binding, never invented.

## 1. Inventory

| Check | Source |
| ----- | ------ |
| Installed vs target version | Lockfile, `package.json` (not memory) |
| Who depends on it | `npm ls <pkg>` / `pnpm why <pkg>` / `yarn why <pkg>` per binding |
| Peer ranges of dependents | Each dependent's `peerDependencies`. A blocker library gets its own upgrade first |
| Deprecation warnings | Console in dev + test run, lint rules |
| Engine constraints | Target's minimum Node/TypeScript/React ([dependency-policy](dependency-policy.md#node-and-engines)) |
| Usage count | Grep the removed or renamed APIs from the guide. Size the PR before starting |

## 2. Read the guide

- Fetch the official guide for the exact from→to pair. Docs must match the target major ([stack-profiles](../../fe-kit/references/stack-profiles.md#version-discipline)).
- Write the breaking-change list that applies to this repo. Skip the rest.
- No guide found: say so, treat the bump as high risk, ask.

## 3. Prepare on the old version

1. Move to the latest minor of the **current** major. Vendors ship deprecation warnings there (React published 18.3 for this purpose, [guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)).
2. Enable opt-in/future flags when the library has them (React Router: [future flags](https://reactrouter.com/upgrading/future)). One flag per commit.
3. Fix every deprecation warning.
4. Characterization tests green on the old version for the surfaces at risk (routing, queries, forms, tables). Add missing ones first, see `@fe-testing`.

## 4. Bump

| Order | Step |
| ----- | ---- |
| 1 | Bump the package and its direct companions (types, plugins, devtools) in one commit |
| 2 | Codemods in their own commit (official ones: `npx codemod`, `jscodeshift`, vendor CLI). Run formatter. Read the diff and the codemod log |
| 3 | Manual fixes in a third commit |
| 4 | Lockfile regenerated with the bound package manager only. No hand edits |

Codemods are best-effort. Review output and logs, they list the cases they skipped ([TanStack Query v5 codemod note](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5)).

## Slicing

| Rule | Detail |
| ---- | ------ |
| One major per PR | Coupled majors (React + `@types/react`, router + its dev package) count as one |
| Prep PRs first | Flags, deprecation fixes, added tests land on the old version and merge alone |
| Mechanical vs manual | Separate commits so review of the codemod diff is skim-only |
| Large usage count | Split by module/slice with the old and new API both working, if the library allows it. Otherwise one PR, behind a rollback plan |
| No drive-bys | No feature, rename, or style change in the PR |

## Verify

Binding gates from [verify-matrix](../../fe-kit/references/verify-matrix.md#verify-matrix): lint, typecheck, unit/integration tests, build, E2E smoke. Plus:

- Bundle diff vs budget (`@fe-performance`).
- Dev console clean of new warnings.
- Error rate and chunk-load failures watched after deploy (`@fe-observability`).

## Rollout and rollback

| Case | Plan |
| ---- | ---- |
| No user-visible behavior change | Merge to trunk, normal deploy, revert PR is the rollback |
| Behavior can differ (routing, cache, date, rendering) | Staged rollout or flag with kill switch ([fe-flags lifecycle](../../fe-flags/references/lifecycle.md)). Remove flag after stabilization |
| Module Federation | Host and remotes deploy order in [monorepo-and-mf](monorepo-and-mf.md) |
| Rollback | Name the revert commit/PR and the lockfile state to restore. Check no data migration (persisted cache shape, storage keys) blocks reverting |

Persisted client state (localStorage, persisted query cache) can break on revert. Version the persist key when a bump changes shapes.
