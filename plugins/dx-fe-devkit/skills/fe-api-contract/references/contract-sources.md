# Contract sources

The spec is the contract. Everything else (types, client, mocks) derives from it.

## Spec ownership

| Decision | Rule |
| -------- | ---- |
| Owner | Backend team owns content. FE owns the consuming pin and regenerate step. Name both in binding |
| Location | One of: backend repo URL at a pinned tag/commit, vendored copy in FE repo, or package published by backend. Pick one in binding |
| Version | Pin to an immutable ref (tag, commit, package version). Never point at a moving `main` or a live `/openapi.json` in CI |
| Spec version | Record the OpenAPI version (3.0 / 3.1). Generators differ in support, so check the tool's docs before upgrading |
| Auth to fetch | Spec fetch tokens live in CI secrets, not in the repo ([secrets-and-config](../../fe-security/references/secrets-and-config.md)) |

A vendored copy gives reviewable diffs and offline builds. A published package or pinned ref avoids copy drift. Do not mix both.

## Drift detection

| Check | Where | Fails when |
| ----- | ----- | ---------- |
| Regenerate + `git diff --exit-code` on generated dir | CI on every PR | Committed output differs from spec + generator version |
| Spec pin bump | PR that changes the pin | Reviewer sees generated diff in the same PR |
| Typecheck after regenerate | CI | A wrapper or mapper no longer matches the DTO |
| Optional: live-vs-pinned spec diff | Scheduled job | Backend deployed something the pin lacks. Notify, do not block PRs |

Pin the generator version exactly. A generator upgrade is its own PR with its own diff.

## Breaking-change handling

| Change in spec | Class | FE action |
| -------------- | ----- | --------- |
| New optional field, new endpoint, new enum value on output | Additive | Regenerate. Enum additions need an `unknown` branch ([boundary-validation](boundary-validation.md)) |
| Field removed or renamed, type narrowed or widened, new required request field | Breaking | Land behind the mapper: update `map*.ts` so `domain/` is unchanged where possible |
| Endpoint removed, path or method changed | Breaking | Coordinate release order with backend. Gate with `@fe-flags` if both versions must coexist |
| Enum value removed | Breaking | Keep reading old values until backend confirms no data holds them |

Deploy order for breaking changes: backend serves both shapes, FE ships, backend drops the old one. State this in the PR.

## No spec exists

| Step | Action |
| ---- | ------ |
| 1 | Hand-write DTO types in `api/types.ts`, named per [api-and-domain-types](../../fe-naming/references/api-and-domain-types.md) |
| 2 | Add a runtime schema for each response (full validation, see [boundary-validation](boundary-validation.md)) so wrong shapes fail loudly |
| 3 | Record the gap in binding (`Spec location: none`) and ask the backend team for a spec |
| 4 | When a spec arrives, generate types and delete the hand-written DTOs. Keep the runtime schemas until they are covered by generated ones |

## Anti-patterns

See [anti-patterns](anti-patterns.md).
