# Project binding schema (`fe-testing`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Test runner command** | e.g. `nx run <app>:test` |
| **Single-file command** | Pattern for one spec, e.g. `--runTestsByPath` |
| **Test wrapper (`render`)** | Path to test-utils that mirrors app providers |
| **`jest-setup` / setupFiles** | Global setup paths |
| **MSW location** | Handlers path + browser worker flag |
| **MSW `onUnhandledRequest`** | `error` recommended in CI |

## Optional fields

| Field | Content |
| ----- | ------- |
| **E2E command** | Playwright / Cypress; omit if the repo has no E2E |
| **E2E base URL** | Staging vs local |
| **E2E auth setup** | `storageState` path, setup project |
| **jest-axe** | yes/no; violation allowlist |
| **Visual regression command** | Omit if not adopted. Then skip the four visual rows |
| **Visual baseline store** | Committed `*-snapshots/` or a service; CI container image |
| **Visual update command** | e.g. `--update-snapshots`, run in the CI container |
| **Visual threshold config** | `threshold`, `maxDiffPixels` / `maxDiffPixelRatio` |
| **Visual browser / project** | Browser + viewport set the baselines are taken in |
| **Colocated spec required** | Per verify-matrix / module AGENTS |
| **Coverage threshold** | If enforced |
| **Deterministic faker seed** | If fixtures use faker |

## Example snippet

```markdown
## Testing (`fe-testing`)

| Field | Value |
| ----- | ----- |
| Test command | `pnpm nx run admin:test` |
| Single file | `pnpm nx run admin:test --runTestsByPath <file>` |
| `render` helper | `libs/test-utils/render.tsx` |
| setupFiles | `apps/admin/jest-setup.ts` |
| MSW | `mocks/handlers.ts`; browser worker behind `VITE_MSW=1` |
| `onUnhandledRequest` | `error` |
| E2E | `pnpm playwright test`, base URL staging, `storageState` from `e2e/auth.setup.ts` |
| jest-axe | yes, allowlist in `test/axe-allowlist.ts` |
| Visual | `playwright test --project=visual`, baselines in `e2e/visual.spec.ts-snapshots/` |
| Visual update | same command + `--update-snapshots` in the CI container |
| Coverage | 80% lines on `domain/` |
```
