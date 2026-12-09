# Monorepo and Module Federation upgrades

Only when binding lists Nx and/or MF. Layout rules: `@fe-architecture` [nx-and-mf](../../fe-architecture/references/nx-and-mf.md).

## Nx

| Rule | Detail |
| ---- | ------ |
| Use the workspace migrator | `nx migrate latest` (or a target version), review `migrations.json`, run `nx migrate --run-migrations`, commit result. Binding records the command ([Nx: automate updating dependencies](https://nx.dev/docs/features/automate-updating-dependencies)) |
| Keep `@nx/*` and `nx` on one version | Bot groups them ([dependency-policy](dependency-policy.md#update-bot)) |
| Migrate in its own PR | Not combined with React, TS, or Vite bumps. Nx migrations may bump those. Review which |
| Affected gates | Run full `lint,test,build` on all projects once for a major. `nx affected` can hide config-wide breakage |
| Cache | Clear or confirm cache keys after toolchain bumps so stale results do not mask failures |

## Module Federation shared dependencies

Shared libraries (React, router, Query, UI lib, design tokens) must resolve to **one instance** at runtime.

| Concern | Rule |
| ------- | ---- |
| Singleton | `shared: { react: { singleton: true, requiredVersion: '<range>' } }` for libraries with global state (React, react-dom, router, Query client context). Fields per [MF `shared` config](https://module-federation.io/configure/shared.html) |
| Version skew | Do not assume the host provides the singleton. Record the selected provider and resolved version from the deployed runtime, not just `requiredVersion` or the lockfile |
| Two copies | Verify that host and remotes use the same runtime instance of each shared singleton. Exercise shared hooks/providers and the same `QueryClient` where the app is designed to share it |
| Align ranges | Same range string in every `module-federation` config, ideally from one shared constant |
| Root `package.json` | Shared versions aligned there ([nx-and-mf](../../fe-architecture/references/nx-and-mf.md)) |

## Upgrade order

Independent deployments are allowed only inside a proven compatibility window. A wider `requiredVersion` range is not proof of compatibility, singleton identity, or safe rollback.

| Step | Action |
| ---- | ------ |
| Plan | List every host/remote artifact combination users can reach during rollout and rollback, including cached assets and supported remote load orders. Include old host with new remotes and new host with old remotes wherever reachable |
| Prove | Run the actual builds together in a production-like environment. For each combination record the selected provider, resolved library version, shared instance identity, and passing cross-boundary smoke tests. A build, a range match, or a warning-free page alone is not enough |
| Deploy | Stage only the combinations that passed. Widen or narrow ranges only within that proven plan; narrow after no reachable combination needs the old range |
| Roll back | Restore only a tested artifact combination. A host-only rollback is allowed only if the rolled-back host with the still-deployed remotes passed the same runtime checks |

If mixed compatibility fails or is unverified, coordinate **both deployment and rollback** of the host and all affected remotes as one versioned set. Prevent mixed exposure (including cached assets), test the matched old and new sets, and record the artifact set and rollback owner in the PR.

## Checks

- Federated remote URLs and versions pinned per `@fe-security` [third-party-and-embeds](../../fe-security/references/third-party-and-embeds.md).
- Chunk-load failure recovery verified (`@fe-errors`) since host/remote hashes change.
- Bundle budget per remote (`@fe-performance`).
