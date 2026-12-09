# Project binding schema (`fe-i18n`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Library** | e.g. react-i18next, react-intl + version |
| **Default / fallback locale** | Usually `en` |
| **Locale file glob** | e.g. `locales/<lng>/*.json` |
| **Namespace pattern** | Per module vs per feature |
| **verify command** | CI key parity / literals lint |
| **Shipped locales list** | Locales that must pass parity |
| **Date/number formatter** | Path of the one formatter module. Screens never format directly |
| **Display zone source** | User profile zone or browser zone |
| **Business zone source** | Org config or API field holding an IANA id |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Source locale for verify** | Baseline for parity; defaults to the default locale |
| **Plural mode** | i18next suffix vs `i18next-icu` |
| **WIP locale policy** | Names the locale, permitted lag and fallback |
| **RTL locales** | `ar`, `he`, … |
| **Direction helper path** | Updates `html[dir]`; needed when RTL locales ship |
| **Date library** | date-fns, Day.js, Luxon, Temporal polyfill; shared wrapper |
| **Show zone abbreviation** | When display ≠ business zone, always, or never |
| **Test `TZ` matrix** | e.g. `UTC`, `America/Los_Angeles`, `Asia/Ho_Chi_Minh` |
| **Language persistence** | localStorage / profile API |

## Example snippet

```markdown
## i18n (`fe-i18n`)

| Field | Value |
| ----- | ----- |
| Library | react-i18next 15 + `i18next-icu` |
| Default locale | `en` |
| Locale glob | `apps/admin/src/locales/<lng>/<module>.json` |
| Namespaces | One per module |
| Verify | `pnpm i18n:verify` (parity + literal lint) |
| Shipped locales | `en`, `vi`, `ar` |
| RTL | `ar`; `libs/i18n/direction.ts` |
| Formatter | `libs/i18n/format.ts` (date-fns wrapper) |
| Display zone | User profile `timeZone` |
| Business zone | `org.timeZone` (IANA) from `/api/org` |
| Test TZ | `UTC`, `America/Los_Angeles`, `Asia/Ho_Chi_Minh` |
```
