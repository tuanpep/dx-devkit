# Project binding schema (`fe-upgrades`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Package manager** | `npm` \| `pnpm` \| `yarn` + version (`packageManager` field) |
| **Install command in CI** | Frozen form, e.g. `pnpm install --frozen-lockfile` |
| **Update bot** | `renovate` \| `dependabot` \| `none` + config path |
| **Grouping rules** | What is batched, what is separate (majors always separate) |
| **Node range** | `engines.node`, `.nvmrc` path, CI matrix |
| **Core pins** | Libraries kept exact (React, router, Query, UI lib, TS, build tool) |
| **Upgrade verify gates** | Commands from [verify-matrix](../../fe-kit/references/verify-matrix.md#verify-matrix) plus bundle/E2E smoke |
| **Rollback owner** | Who decides to revert + how (revert PR, flag) |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Overrides register** | Path or section listing each override: reason, owner, removal ticket |
| **Auto-merge scope** | e.g. dev-tooling patch/minor only |
| **Audit threshold / SLA** | e.g. high+ fixed in 7 days |
| **License policy** | Allowed list + check command |
| **Codemod commands** | Per library, pinned |
| **Monorepo migrator** | e.g. `nx migrate` + review checklist |
| **MF shared config source** | File that owns `requiredVersion` ranges |
| **Upgrade ADR location** | Defaults to the architecture ADR path ([decision-records](../../fe-architecture/references/decision-records.md)) |

## Example snippet

```markdown
## Upgrades (`fe-upgrades`)

| Field | Value |
| ----- | ----- |
| Package manager | pnpm 10 (`packageManager` set) |
| CI install | `pnpm install --frozen-lockfile` |
| Update bot | Renovate, `renovate.json` |
| Grouping | patch+minor weekly one PR. `react*`, `@tanstack/*`, `@nx/*` grouped. Majors separate, manual merge |
| Node | 24 (`.nvmrc`, CI matrix 24) |
| Core pins | exact: react, react-dom, react-router, @tanstack/react-query, typescript, vite |
| Gates | `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build`, bundle budget job |
| Overrides register | `docs/dependency-overrides.md` |
| Monorepo migrator | `nx migrate`, own PR |
| MF shared ranges | `libs/mf-shared/shared-config.ts` |
| Rollback owner | Tech lead. Revert PR + prior flag value |
```
