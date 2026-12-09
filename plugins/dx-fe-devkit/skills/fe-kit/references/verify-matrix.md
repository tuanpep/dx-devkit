# Verify matrix

All commands from binding — never invented.

| Change | Skill hint | Gates |
| ------ | ----------- | ----- |
| UI component | `fe-testing` | Lint + colocated spec if required |
| Theme, tokens, shared wrapper styling | `fe-components` | Typecheck + stylelint if bound; light/dark + forced-colors check |
| Visual / theme / layout change | `dx-ui-review`, `fe-testing` | Evidence tier per binding ([visual evidence](../../dx-ui-review/references/verification.md#visual-evidence)); VRT only if bound |
| Query / mutation | `fe-architecture` | Spec and/or MSW per binding |
| Form flow | `fe-forms` | Submit/pending behavior |
| URL-backed list, filter or tab | `fe-url-state` | Parse/serialize cases and navigation behavior via binding |
| i18n keys | `fe-i18n` | Binding verify script |
| Routes / lazy | `fe-architecture` | Build; chunk recovery smoke if `@fe-errors` bound |
| Auth / upload / HTML | `fe-security` | Checklist |
| Large table / page | `fe-performance` | Budget / Lighthouse if configured |
| Error boundary / transport mapper | `fe-errors` | Manual P7 / retry path |
| Telemetry / release stamp | `fe-observability` | Staging sample + maps upload if bound |
| Feature flag gate | `fe-flags` | On + off tests |

Optional: `npx react-doctor@latest --verbose --scope changed`
