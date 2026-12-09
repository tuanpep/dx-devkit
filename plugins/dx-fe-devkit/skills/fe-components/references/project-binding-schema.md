# Project binding schema (`fe-components`)

Repository file: section in `.cursor/skills/project-binding.md` or split path `.cursor/skills/fe-components/references/project-binding.md` ([resolve-binding](../../fe-kit/references/resolve-binding.md)). Mantine version and form stack stay in the [Mantine section](../../fe-kit/references/repo-binding-template.md#mantine-fe-mantine).

## Required fields

| Field | Content |
| ----- | ------- |
| **Theme file** | Path of the single `createTheme` owner, e.g. `src/theme/theme.ts` |
| **Provider** | Path + scope: app root, or scoped provider (MF remote, `cssVariablesSelector`). Scoped: `getRootElement` target (scope element, or note that resolver `light`/`dark` maps are unused) |
| **Wrappers dir** | Where shared wrappers live; follows `@fe-architecture` module `ui/<role>/` |
| **Token map** | dx-ui roles and T0/T1/T2 → Mantine keys / CSS vars (table or file path) |
| **Custom var prefix** | e.g. `--app-*` |
| **Color schemes shipped** | `light` \| `dark` \| both; `defaultColorScheme`; toggle location |
| **Verify commands** | typecheck, lint, stylelint — real commands only. Visual/screenshot: reference the [Testing](../../fe-kit/references/repo-binding-template.md#testing-fe-testing) workbench + visual regression fields, do not duplicate |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Global classes** | `withGlobalClasses` on/off (off disables `hiddenFrom`, `visibleFrom`, `lightHidden`, `darkHidden`) |
| **CSS layer** | `styles.layer.css` vs unlayered `styles.css`; why |
| **PostCSS** | `postcss-preset-mantine` present; breakpoint vars source |
| **Token generator** | Script + input file when tokens are generated |
| **Theme defaults list** | Components with `Component.extend` defaults |
| **Color scheme manager** | Local storage vs profile API |
| **Forced-colors / contrast check** | Manual step or tool |
| **Portal target** | Class/selector for scoped portals |

## Example snippet

```markdown
## Components and theme (`fe-components`)

| Field | Value |
| ----- | ----- |
| Theme file | `apps/admin/src/theme/theme.ts` |
| Provider | `apps/admin/src/theme/AppMantineProvider.tsx` (app root) |
| Wrappers dir | `modules/<product>/ui/<role>/` |
| Token map | `apps/admin/src/theme/tokens.md` — T0 `xs`, T1 `md`, T2 `lg` |
| Custom var prefix | `--app-*` via `cssVariablesResolver` |
| Color schemes shipped | light + dark, default `auto`, toggle in user menu |
| Global classes | on |
| CSS layer | `@mantine/core/styles.layer.css` |
| Verify commands | `pnpm typecheck`, `pnpm lint`, `pnpm stylelint` |
```

Values are illustrative. A fuller filled example: [project-binding-compliance-mantine](../../dx-ui/references/examples/project-binding-compliance-mantine.md).
