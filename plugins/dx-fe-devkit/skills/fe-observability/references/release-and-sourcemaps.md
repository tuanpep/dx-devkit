# Release and source maps

| Rule | Detail |
| ---- | ------ |
| One release id | Same value in bundle env, uploaded maps, and SDK `release` |
| Upload in CI | Maps to error service; **do not** publish maps on public CDN |
| Symbolicate server-side | Never in the user’s browser |
| Wrong map = worse than none | Fail CI if upload skipped for production |

Chunk recovery after deploy: `@fe-errors` [chunk-recovery](../../fe-errors/references/chunk-recovery.md).
