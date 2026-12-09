# Anti-patterns

| Anti-pattern | Why it hurts | Instead |
| ------------ | ------------ | ------- |
| Editing generated files | Next regenerate erases the fix, and reviewers cannot tell | Change spec, generator config, or the `api/` wrapper ([codegen](codegen.md)) |
| Generated DTO types imported in `ui/` or `domain/` | Every spec change ripples through components | Hand-written domain types, mapped in `api/` |
| `as CaseDto` cast on `await res.json()` | Types lie, wrong shapes reach the UI | Typed client or schema parse ([boundary-validation](boundary-validation.md)) |
| Spec pinned to a moving branch or live URL | Builds change with no code change | Pin an immutable ref ([contract-sources](contract-sources.md)) |
| No regenerate-and-diff in CI | Committed output silently drifts from spec | Drift gate on every PR |
| Closed enum on output data | New backend status crashes the table | `unknown` fallback branch |
| Validating everything with no budget, or nothing at all | Slow lists, or blind trust | Binding scope: critical in prod, full in tests |
| Showing schema errors or `detail` to users | Leaks internals, bad UX | `ApiError.messageKey` via `@fe-errors` ([errors-and-problem-details](errors-and-problem-details.md)) |
| Parsing RFC 9457 `detail` text for logic | RFC says not to | Use `type` and extension members |
| Sorting or filtering one page client-side on a server-paged table | Misleading results | Server sort/filter ([list-conventions](list-conventions.md)) |
| Sending empty filter params (`status=`) | Backend treats as a real filter | Omit empty |
| Wire names (`sort_by`, `offset`) in `ui/` or URL | Backend change breaks links | Domain names in `ui`/URL, wire in `api/` |
| Filter change keeps old `page` | Lands on a missing page | Reset to 1 |
| Treating zero rows the same with and without filters | Wrong CTA | Empty vs filtered empty |
| Mock bodies typed `any` or hand-shaped | Tests pass against nothing real | Typed builders ([mocks-from-contract](mocks-from-contract.md)) |
| Recorded production responses committed as fixtures | PII leak, stale | Synthetic builders |
| Retrying a request after a contract (schema) failure | Same payload fails again | Report, show generic error |
| Spec fetch tokens in repo or client bundle | Secret exposure | CI secrets ([secrets-and-config](../../fe-security/references/secrets-and-config.md)) |
