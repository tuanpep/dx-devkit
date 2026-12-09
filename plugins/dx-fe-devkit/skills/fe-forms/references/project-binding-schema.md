# Project binding schema (`fe-forms`)

Repository file: section in `.cursor/skills/project-binding.md` or skill split path.

## Required fields

| Field | Content |
| ----- | ------- |
| **Form library** | e.g. React Hook Form, Ant Form + version |
| **Schema library** | e.g. Zod + resolver package |
| **Field wrapper components** | `ControlledField`, `FormField`, `Form.Item` bridge |
| **Validation error API shape** | `fieldErrors` map, RFC 9457, or custom shape |
| **`mapValidationErrors` path** | The one shared API-error → field mapper |

## Optional fields

| Field | Content |
| ----- | ------- |
| **Form action/footer component** | Sticky save pattern |
| **Debounce ms (search fields)** | e.g. `300` |
| **Calendar-date type** | Branded `YYYY-MM-DD` string, or library type. Required for forms with date fields |
| **Date/time wire policy** | Calendar dates date-only; instants RFC 3339 with `Z` or offset |
| **DST gap/overlap policy** | e.g. gap → next valid time; overlap → earlier occurrence |
| **Range filter inclusivity** | UI inclusive dates; wire half-open instants in the business zone |
| **Draft / save API** | Only if one exists. No fake draft otherwise |

## Example snippet

```markdown
## Forms (`fe-forms`)

| Field | Value |
| ----- | ----- |
| Form library | react-hook-form 7 |
| Schema library | Zod 3 + `@hookform/resolvers/zod` |
| Field wrappers | `libs/ui-forms/ControlledField.tsx` (Mantine inputs) |
| Error API shape | RFC 9457 + `errors[]` with `pointer` |
| Mapper | `libs/ui-forms/mapValidationErrors.ts` |
| Form footer | `FormActions` (sticky save + cancel) |
| Search debounce | 300 ms |
| Calendar date | `IsoDate` branded `YYYY-MM-DD` |
| Wire policy | Dates date-only; instants RFC 3339 with `Z` |
| DST | Gap → next valid time; overlap → earlier occurrence |
| Range filter | UI inclusive end date; wire `[start, nextDayStart)` in business zone |
| Draft API | none |
```
