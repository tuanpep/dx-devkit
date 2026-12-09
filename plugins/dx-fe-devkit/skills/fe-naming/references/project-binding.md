# Project binding

Resolve naming rules from the **active repository**:

1. Resolve repo and module instructions and the monolith or split binding via [resolve-binding](../../fe-kit/references/resolve-binding.md); use its `fe-naming` section or split naming binding.
2. For unspecified rules, inspect neighboring files in the same feature layer.
3. Use [project-binding-schema.md](project-binding-schema.md) to identify missing repo facts; ask rather than invent mandatory policy.

Generic rules: [external-guides](external-guides.md). Paths: `fe-architecture` binding. Full template: [repo-binding-template](../../fe-kit/references/repo-binding-template.md).
