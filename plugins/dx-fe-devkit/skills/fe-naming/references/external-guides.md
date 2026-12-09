# External guides and debates

Task hub: [SKILL.md](../SKILL.md). Repo-specific: [project-binding](project-binding.md). Kit scope is React + TypeScript; other languages follow their own repo guides.

## Authoritative external sources

| Source | Scope | URL |
|--------|--------|-----|
| Google TypeScript | TS/TSX identifiers, no Hungarian notation | https://google.github.io/styleguide/tsguide.html |
| Airbnb JavaScript | Base JS style | https://github.com/airbnb/javascript |
| Airbnb React | Component filename PascalCase, hooks camelCase | https://github.com/airbnb/javascript/blob/master/react/README.md |
| Clean Code Ch. 2 | Meaningful names (language-agnostic) | Robert C. Martin, *Clean Code* |

## Debates (pick one per repo)

| Topic | Option A | Option B |
|-------|----------|----------|
| React component files | `PascalCase.tsx` | `kebab-case.tsx` |
| Enum members | SCREAMING_SNAKE | PascalCase |
| Private fields | plain camelCase | `_field` |

In the active repo, resolve via [project-binding](project-binding.md) and folder neighbors.

## REST / JSON

- Query/body fields follow the backend contract and shared generated types — not local renames ([api-and-domain-types](api-and-domain-types.md)).
- Path segments often kebab-case or plural nouns per API spec.

## Linters

Prefer fixing toward the repo ESLint config when skill text and linter disagree.

- TS: `@typescript-eslint/naming-convention`, `react/jsx-pascal-case`
