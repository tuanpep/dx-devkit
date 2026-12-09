# Dates, times & time zones

Off-by-one days, DST shifts and wrong deadlines pass review and corrupt data silently. Decide the model once in binding. Display strings: [interpolation-and-formatting](interpolation-and-formatting.md). Library (date-fns, Day.js, Luxon, Temporal polyfill) is a binding choice. Rules below hold for all.

## Three zones

| Zone | Meaning | Rule |
| ---- | ------- | ---- |
| **Wire** | What crosses the API and URL | Instant: RFC 3339 with `Z` or offset. Calendar date: `YYYY-MM-DD`. Never a zone-less date-time |
| **Display** | Zone the user reads times in | Binding picks: user profile zone, or browser zone (`Intl.DateTimeFormat().resolvedOptions().timeZone`). One source for the whole app |
| **Business** | Zone of the organization or rule ("due end of day", "cut-off 17:00") | IANA id from config or API, never a fixed offset. Deadline math uses it, not the browser zone |

Display and business zones often differ. Never assume they match.

## Value kinds

| Kind | Example | Wire / URL | `domain/` type |
| ---- | ------- | ---------- | -------------- |
| Instant | `createdAt`, audit time | `2026-03-08T14:30:00Z` | ISO string, or `Date` / library instant per binding |
| Calendar date | birthday, due date, invoice date | `2026-03-08` | Branded `CalendarDate` string, not `Date` |
| Local time | opening hour | `09:00` | `LocalTime` string + the zone it applies in |
| Duration | SLA, timeout | ISO 8601 `PT36H` or integer ms (pick one) | number or library duration |
| Recurring | "every Monday 09:00" | rule + local time + zone id | rule object, expanded server-side |

A calendar date has no zone. Do not turn it into an instant to move it. Store the instant only when the time of day matters.

## Pitfalls

| Bug | Why | Fix |
| --- | --- | --- |
| `new Date('2026-03-01')` shows Feb 28 | Date-only ISO strings parse as UTC midnight, then render in local zone (behind UTC) ([MDN Date.parse](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/parse)) | Parse calendar dates as `CalendarDate` strings. Format with `timeZone: 'UTC'` if a `Date` is unavoidable |
| `new Date('2026-03-01T00:00:00')` differs by machine | Date-time without offset parses as local time (same MDN page) | Always send and parse an offset or `Z` |
| Picker returns local midnight | Local midnight serialized as UTC is a different day for other zones | Take Y-M-D from the picker. Build instants only with an explicit zone |
| `toISOString()` for a calendar date | UTC conversion can shift the day | Format Y-M-D from local fields, or use the date library's date-only formatter |
| DST gap or overlap | 02:30 may not exist (spring) or occur twice (autumn) | Build zoned times with a zone-aware API. Define the policy for gaps and overlaps in binding. Never add `24 * 3600 * 1000` for "tomorrow" |
| End of day as `23:59:59` | Drops the last second, breaks on 23/25 h days | Half-open: `[start, nextDayStart)` |
| Comparing formatted strings | Locale and zone dependent | Compare instants, or `CalendarDate` strings (lexicographic order is safe for `YYYY-MM-DD`) |
| Hand-rolled `+07:00` offsets | Offsets change with DST and law | Store IANA ids (`Asia/Ho_Chi_Minh`) |

## Formatting

- One formatter module (binding path). Screens never call `toLocaleString` or format strings directly.
- Use `Intl.DateTimeFormat` with an explicit `timeZone`, never the implicit one. `formatToParts()` helps when layout needs the pieces ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)).
- Calendar dates format in `UTC` so the zone cannot shift them.
- Relative time: `Intl.RelativeTimeFormat` ([MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/RelativeTimeFormat)). Follow Ant buckets for feeds ([data-format](https://ant.design/docs/spec/data-format)). Absolute time in a tooltip.
- Show the zone abbreviation (`timeZoneName: 'short'`) when display zone ≠ business zone, or for cross-zone teams. Otherwise omit it.
- Table columns: header or column tooltip states the zone when it is not obvious ("Due (ET)"). Density rules: [dx-ui data-tables-density](../../dx-ui/references/data-tables-density.md).
- Empty value: `--`.

## Filters & ranges

| Filter | Wire | URL |
| ------ | ---- | --- |
| Calendar-date range (due date) | `from=2026-03-01&to=2026-03-31` inclusive dates, if API documents it | same, date-only |
| Instant range (created between) | half-open `[from, to)` as RFC 3339, bounds computed in the business zone: start of first day, start of the day after the last | store the picked dates in the URL, convert at the API call |

- The URL holds what the user picked (date-only), so links open the same view in any zone. Zone-bound conversion happens in the request mapper.
- The user sees an inclusive end date. The wire sends an exclusive next-day start. Document inclusive vs exclusive in API binding ([list-conventions](../../fe-api-contract/references/list-conventions.md)).

## Where each rule lives

| Concern | Owner |
| ------- | ----- |
| Parse and normalize API values | `@fe-api-contract` [boundary-validation](../../fe-api-contract/references/boundary-validation.md) |
| Picker value to payload | `@fe-forms` [pickers-and-async-fields](../../fe-forms/references/pickers-and-async-fields.md) |
| Date params in the query string | `@fe-url-state` [parse-and-validate](../../fe-url-state/references/parse-and-validate.md) |
| Formatter, zone policy, tests | this skill |

## Temporal

`Temporal` has `Instant`, `ZonedDateTime`, `PlainDate`, `PlainTime` that match the kinds above. TC39 lists it as finished, in ES2027 ([finished-proposals](https://github.com/tc39/proposals/blob/main/finished-proposals.md)). MDN marks it limited availability, not Baseline ([MDN Temporal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal)). Per-browser support: check at adoption time. Use a polyfill or a library until binding says otherwise. Keep the model above whatever the library.

## Testing

| Practice | Detail |
| -------- | ------ |
| Fixed `TZ` in CI | Set `TZ` for the test process. The default must not be the dev machine zone |
| Matrix | UTC plus one negative (`America/Los_Angeles`) and one positive (`Asia/Ho_Chi_Minh` or `Pacific/Auckland`) offset |
| Fake clock | Fake system time, never `Date.now()` against the real clock ([testing-i18n](testing-i18n.md)) |
| Boundaries | Spring-forward day, autumn-fall-back day, month end, year end, leap day, `00:00` and `23:59` picks |
| Round trip | picker → payload → mapper → display shows the same calendar date in every zone of the matrix |

## Binding fields

Add to the i18n and forms sections of the repo binding: date library, formatter path, display zone source, business zone source, calendar-date type, DST gap/overlap policy, range inclusivity, test `TZ` list. See [repo-binding-template](../../fe-kit/references/repo-binding-template.md).

Worked example: [datetime-deadline-field](examples/datetime-deadline-field.md).
