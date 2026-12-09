# API errors → UI

Map in `data/` or `domain/` — never raw HTTP text in `ui/`. UX patterns: [dx-ui feedback-states](../../dx-ui/references/feedback-states.md). Channel selection, boundaries, correlation: `@fe-errors` [api-to-ux](../../fe-errors/references/api-to-ux.md).

Normalize the bound error envelope or Problem Details shape before passing a typed error to the feature. Keep field mapping with `@fe-forms`; let `@fe-errors` own the surface, retry eligibility and stale-cache behavior. A status code alone is not permission to retry a mutation. Envelope and RFC 9457 normalization: `@fe-api-contract` [errors-and-problem-details](../../fe-api-contract/references/errors-and-problem-details.md).
