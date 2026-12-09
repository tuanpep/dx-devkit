# Project binding schema (`dx-tokens`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path. Template: [repo-binding-template](../../fe-kit/references/repo-binding-template.md#design-tokens-dx-tokens).

## Required fields

| Field | Content |
| ----- | ------- |
| **Token source** | `ant-seed` \| `dtcg-json` \| `design-tool-export` \| `theme-object` + file path |
| **Generate command** | One command, e.g. `yarn tokens:generate`. CI uses the same |
| **Generated output paths** | CSS variables file, TS theme object. Marked do-not-edit |
| **Consumption API** | Provider and hooks: e.g. `ConfigProvider` + `theme.useToken`, `MantineProvider` + CSS variables |
| **Token names** | Semantic names the project uses for each `@dx-ui` role ([token-layers](token-layers.md)) |
| **Spacing tier map** | T0/T1/T2 → token or theme key |
| **Contrast overrides** | Darker primary/link, hover/pressed pins, text-role remap, placeholder, status text steps, dark verification ([color-and-contrast](../../dx-ui/references/color-and-contrast.md)). Recorded once here |
| **Raw-value lint** | Rule name/command and scope paths ([governance-and-audit](governance-and-audit.md)) |
| **Approver roles** | Who approves value changes, new tokens, renames |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Modes** | light, dark, compact; how switched |
| **Brands / tenants** | List, seed overrides, switch mechanism |
| **Pipeline tool** | Style Dictionary version, custom script path |
| **Contrast record location** | PR template, `docs/`, or generated report |
| **Lint exceptions** | Entries: path, reason, owner |
| **Deprecation window** | e.g. one minor release |
| **Storybook** | yes/no, build command, theme matrix, a11y addon, visual service |
| **Drift job** | Schedule and report destination |

## Example snippet

```markdown
## Design tokens (`dx-tokens`)

| Field | Value |
| ----- | ----- |
| Source | `ant-seed` — `tokens/seed.ts` |
| Generate | `yarn tokens:generate` → `ui/theme/generated/` |
| Consume | Mantine provider + CSS variables (`.app-root`) |
| Roles | text: `colorText`, `colorTextSecondary`; surface: `colorBgContainer` |
| Spacing | T0 `xs`, T1 `md`, T2 `lg` |
| Contrast | primary `#0958D9`; hover pinned `#003EB3`; placeholder → secondary step; pairs in `docs/contrast-record.md` |
| Lint | `stylelint color-no-hex` + ESLint rule on `src/features/**` |
| Approvers | design owner + FE lead |
| Storybook | yes — `yarn storybook:build`, light+dark |
```

(Values in the snippet are illustrative.)
