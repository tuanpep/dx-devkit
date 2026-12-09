# Mocks from contract

Mocks are a second consumer of the spec. If they drift, tests pass against a backend that does not exist. Handler mechanics: `@fe-testing` [msw](../../fe-testing/references/msw.md). Builders: [fixtures-and-data-builders](../../fe-testing/references/fixtures-and-data-builders.md).

## Where mock data comes from

| Source | Pros | Cons |
| ------ | ---- | ---- |
| Hand-written builders typed with generated DTOs | Readable, deterministic, compile fails on drift | Manual upkeep |
| Generator-produced handlers (e.g. Orval MSW + Faker output) | Always in sync with the spec | Random data hurts test determinism. Needs seed or override |
| Recorded real responses | Realistic | Stale, can hold PII. Do not commit raw recordings |

Default recommendation: typed builders for tests, optional generated handlers for dev demos. Use one source per repo to avoid two competing mock sets.

## Rules

- **Type the response.** A handler returns `buildCaseDto(...)` typed as the generated DTO. A spec change then breaks compile.
- **Same path builders and wire names as production** (`api/`). Handlers never invent their own paths.
- **Cover the contract, not just 200s.** One builder per documented error status (400/422 field errors, 403, 404, 409, 5xx) in the bound envelope ([errors-and-problem-details](errors-and-problem-details.md)).
- **List handlers honor params.** Implement `page`, `pageSize`, sort, and filters on a small in-memory dataset, so pagination tests are real ([list-conventions](list-conventions.md)).
- **Validate in tests.** Run mock responses through the boundary schema once in a contract test. A builder that fails its own schema is a bug.
- **Fixtures carry no PII.** Use synthetic values.

## Keeping in sync

| Trigger | Action |
| ------- | ------ |
| Spec pin bump | Regenerate. `tsc` flags builders and handlers. Fix them in the same PR |
| New endpoint | Add builder + default handler before the screen |
| Generated handlers | Regenerate with the same command as the client ([codegen](codegen.md)). Do not hand-edit them |
| `onUnhandledRequest: 'error'` | Keeps new calls without handlers from passing silently |

## Contract test (one per slice)

```typescript
it('case list mock satisfies the response schema', () => {
  expect(() => caseListSchema.parse(buildCaseListDto({ count: 3 }))).not.toThrow();
});
```

This ties the builder, schema, and DTO together. For consumer-driven contract tools (Pact and similar), this skill takes no position.
