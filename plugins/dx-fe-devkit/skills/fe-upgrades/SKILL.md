---
name: fe-upgrades
description: >-
  Dependency and major-version upgrades for enterprise React SPAs: React,
  router, TanStack Query, UI library, TypeScript, build tool, Nx, Module
  Federation. One major per PR, official guide first, codemods, future flags,
  lockfile policy, rollback. Binding fe-upgrades. Use for bumping versions,
  update-bot PRs, peer-dependency conflicts, overrides, deprecations, or Node
  engine changes.
---

# FE upgrades (dependencies and majors)

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#upgrades-fe-upgrades) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). Schema: [project-binding-schema](references/project-binding-schema.md).

## Principles

1. **Read before bump** — installed versions from lockfile, official guide for the exact from→to pair. Never upgrade from memory ([upgrade-workflow](references/upgrade-workflow.md)).
2. **One major per PR** — no feature work, no second major, no unrelated refactor in the same PR ([upgrade-workflow](references/upgrade-workflow.md#slicing)).
3. **Prepare on the old version** — latest minor of the current major, deprecation warnings fixed, future flags on, characterization tests green, then bump ([upgrade-workflow](references/upgrade-workflow.md)).
4. **Lockfile is the contract** — committed, frozen in CI, one package manager. `overrides` need a removal ticket ([dependency-policy](references/dependency-policy.md)).
5. **Prove federation compatibility** — verify runtime version and singleton identity for reachable rollout and rollback combinations, or coordinate both deploy and rollback ([monorepo-and-mf](references/monorepo-and-mf.md)).
6. **Every upgrade has a rollback** — revert PR or flag, stated before merge ([upgrade-workflow](references/upgrade-workflow.md#rollout-and-rollback)).

## Read by task

| Situation | Read |
| --------- | ---- |
| Plan or run any major bump | [upgrade-workflow](references/upgrade-workflow.md) |
| Bot config, pinning, overrides, peers, Node engine | [dependency-policy](references/dependency-policy.md) |
| Library-specific risks (React, router, Query, UI, TS, build, tests) | [major-upgrade-playbooks](references/major-upgrade-playbooks.md) |
| Nx migrate, Module Federation shared deps, host vs remote order | [monorepo-and-mf](references/monorepo-and-mf.md) |
| Filled binding | [project-binding-schema](references/project-binding-schema.md) |
| Worked example (Query v4 → v5, Nx app) | [tanstack-query-v4-to-v5](references/examples/tanstack-query-v4-to-v5.md) |
| Footguns | [anti-patterns](references/anti-patterns.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | Binding: package manager, bot, Node range, upgrade order, rollback owner |
| 1 | Inventory: current vs target, peers, deprecations, dependents |
| 2 | Fetch the official from→to guide at the pinned versions (Context7 or vendor docs) |
| 3 | Prepare on the old major: latest minor, future flags, characterization tests |
| 4 | Bump + codemods, then manual fixes, in separate commits |
| 5 | Run binding gates from [verify matrix](../fe-kit/references/verify-matrix.md#verify-matrix) |
| 6 | PR per repository Git policy / `AGENTS.md`. Link ADR if the choice is new ([decision-records](../fe-architecture/references/decision-records.md)) |
| 7 | Rollout (flag or staged), watch errors and budgets, remove temporary `overrides` and shims |

## Practice

Start with the lockfile, the exact vendor guide, and a passing characterization test for the affected journey. Keep the bump separate from feature work. Record the same test after the bump, changes to bundle size or warnings, and the exact artifacts and owner for rollback. For federation, attach the runtime checks or the coordinated release plan.

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Characterization tests, MSW | `@fe-testing` |
| Mantine major bumps | `@fe-mantine` |
| Behavior-change rollout, kill switch | `@fe-flags` [lifecycle](../fe-flags/references/lifecycle.md) |
| Bundle size after bump | `@fe-performance` [bundle-budgets](../fe-performance/references/bundle-budgets.md) |
| Nx and MF layout | `@fe-architecture` [nx-and-mf](../fe-architecture/references/nx-and-mf.md) |
| Remote trust, pinned versions | `@fe-security` [third-party-and-embeds](../fe-security/references/third-party-and-embeds.md) |
| Branch, PR size, agent git limits | Repository Git policy / `AGENTS.md` |

## Out of scope

Backend or runtime image upgrades, app feature work, choosing a replacement library (ADR instead), reproducing vendor migration guides, security incident response.

## External references

- [React 19 upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)
- [React versions](https://react.dev/versions)
- [React Router future flags](https://reactrouter.com/upgrading/future)
- [TanStack Query v5 migration](https://tanstack.com/query/latest/docs/framework/react/guides/migrating-to-v5)
- [Node.js releases](https://nodejs.org/en/about/previous-releases)
