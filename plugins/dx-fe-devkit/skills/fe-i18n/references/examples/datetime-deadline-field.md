# Example: "Response due" date on a case, with a due-date filter

Fictional repo. Goal: a case has a response deadline set as a calendar date. The organization's cut-off is 17:00 in its own zone. The list shows time left and filters by due date. Helper names are illustrative: follow the binding.

## Binding (filled)

| Field | Value |
| ----- | ----- |
| Date library | Luxon (wrapped in `shared/datetime/`) |
| Formatter | `shared/datetime/format.ts` (`formatDate`, `formatInstant`, `formatRelative`) |
| Display zone | user profile `timeZone` (IANA), fallback browser zone |
| Business zone | `org.timeZone` from `GET /org`, here `America/New_York` |
| Calendar-date type | `CalendarDate` = branded `YYYY-MM-DD` string |
| Gap/overlap policy | gap: move to next valid time. Overlap: earlier occurrence |
| Range | UI inclusive dates, wire half-open instants |
| Test `TZ` | `UTC`, `America/Los_Angeles`, `Asia/Ho_Chi_Minh` |

## 1. Wire contract

| Field | Kind | Wire |
| ----- | ---- | ---- |
| `responseDueDate` | calendar date | `"2026-03-08"` |
| `responseDueAt` | instant, server-derived (17:00 business zone) | `"2026-03-08T21:00:00Z"` |

Mar 8, 2026 is the US spring-forward day: 17:00 is EDT (UTC-4), so 21:00Z. A fixed `-05:00` would give 22:00Z, one hour wrong.

## 2. Form (`@fe-forms`)

The picker yields Y-M-D. No `Date`, no instant.

```typescript
// features/cases/forms/toPayload.ts
export const toPayload = (v: CaseFormValues) => ({
  responseDueDate: v.responseDueDate, // CalendarDate, already "YYYY-MM-DD"
});
```

Schema: `responseDueDate` is a calendar date, not before today **in the business zone** (`todayIn(org.timeZone)`), not the browser's today.

## 3. Display

```typescript
formatDate(c.responseDueDate)                          // "Mar 8, 2026" (zone-free, formatted as UTC)
formatInstant(c.responseDueAt, { zone: 'display' })    // "Mar 8, 2026, 5:00 PM" or with short zone
formatInstant(c.responseDueAt, { zone: 'display', showZone: displayZone !== org.timeZone })
formatRelative(c.responseDueAt)                        // "in 3 days" via Intl.RelativeTimeFormat
```

User in `Asia/Ho_Chi_Minh` sees the cut-off as `Mar 9, 2026, 4:00 AM GMT+7`. The zone is shown because it differs from the business zone. Column header: "Response due". Tooltip: absolute time in both zones.

## 4. Due-date filter

URL holds date-only values, so the link opens the same view anywhere:

```
?dueFrom=2026-03-01&dueTo=2026-03-31
```

The request mapper builds the half-open interval in the business zone:

```typescript
const from = startOfDay(dueFrom, org.timeZone);            // 2026-03-01T05:00:00Z (EST)
const to = startOfDay(addDays(dueTo, 1), org.timeZone);    // 2026-04-01T04:00:00Z (EDT)
listCases({ dueAtGte: toRfc3339(from), dueAtLt: toRfc3339(to) });
```

Never `dueTo + 'T23:59:59'`. Never add `24 * 3600 * 1000` to step a day: March has a 23-hour day in this zone.

## 5. Tests

| Case | Assert |
| ---- | ------ |
| Picker → payload | `"2026-03-08"` in all three `TZ` runs |
| Display | spring-forward date shows 5:00 PM business time. UTC and Ho Chi Minh users see their own wall time |
| Filter | `dueTo=2026-03-08` includes an item at `2026-03-09T03:59:00Z` and excludes `2026-03-09T04:00:00Z` |
| Relative | fake clock at `2026-03-05T12:00:00Z` gives "in 3 days" |
| Past-date rule | clock at 23:30 ET on Mar 8: Mar 8 is allowed, Mar 7 rejected, in every `TZ` run |

## Review checklist

- [ ] No `new Date('YYYY-MM-DD')`, no `toISOString()` on a calendar date
- [ ] Business zone read from config, never a literal offset
- [ ] Filter bounds half-open, computed in the business zone
- [ ] CI runs the `TZ` matrix and a DST-day case
