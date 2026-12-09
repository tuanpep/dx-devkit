---
name: fe-i18n
description: >-
  React i18n: key structure, namespaces, ICU plurals, interpolation, RTL and
  logical CSS, locale verify CI, dates/numbers. Copy UX from dx-ui
  locale-and-content. Binding fe-i18n. Use for new strings, locales, RTL,
  plural rules, missing-key CI, or API code labels vs translations.
---

# FE i18n

Binding: [repo-binding](../fe-kit/references/repo-binding-template.md#i18n-fe-i18n) via `@fe-kit` [resolve-binding](../fe-kit/references/resolve-binding.md). Copy UX: [@dx-ui locale-and-content](../dx-ui/references/locale-and-content.md), [microcopy-voice](../dx-ui/references/microcopy-voice.md). Schema: [project-binding-schema](references/project-binding-schema.md).

## Principles

1. **No user-visible literals** in `ui/` — keys + binding `t()` / `useTranslation` ([key-workflow](references/key-workflow.md)).
2. **Stable keys** — semantic paths, not English sentences ([key-structure](references/key-structure.md)).
3. **No concat for plurals** — ICU or library plural rules ([plurals-and-icu](references/plurals-and-icu.md)).
4. **Locale formatters** for dates/numbers. No hand-rolled per-screen format ([interpolation-and-formatting](references/interpolation-and-formatting.md)).
5. **Three zones for time** — wire is UTC instant or date-only, display zone and business zone come from binding. Calendar dates never become instants ([datetime-and-timezones](references/datetime-and-timezones.md)).
6. **Verify in CI** — binding command. All shipped locales, or a documented WIP policy ([key-verify](references/key-verify.md)).

## Read by task

| Situation | Read |
| --------- | ---- |
| Add / rename keys | [key-workflow](references/key-workflow.md) + [key-structure](references/key-structure.md) |
| CI / missing keys / parity | [key-verify](references/key-verify.md) |
| Plural, select, gender | [plurals-and-icu](references/plurals-and-icu.md) |
| Variables, dates, currency | [interpolation-and-formatting](references/interpolation-and-formatting.md) |
| Dates, time zones, deadlines, date ranges, DST | [datetime-and-timezones](references/datetime-and-timezones.md), example [datetime-deadline-field](references/examples/datetime-deadline-field.md) |
| Arabic/Hebrew, mirroring | [rtl-and-layout](references/rtl-and-layout.md) |
| Namespace files, lazy load | [namespaces-and-loading](references/namespaces-and-loading.md) |
| Bootstrap, language switch | [provider-and-runtime](references/provider-and-runtime.md) |
| API codes vs display labels | [server-and-api-labels](references/server-and-api-labels.md) |
| Tests, RTL spot-check | [testing-i18n](references/testing-i18n.md) |
| Smells | [anti-patterns](references/anti-patterns.md) |
| Binding fields | [project-binding-schema](references/project-binding-schema.md) |

## Workflow

| Step | Action |
| ---- | ------ |
| 0 | dx-ui copy rules. Binding: library, glob, default locale, verify script, RTL list |
| 1 | Reuse `common.*` / module keys before new synonyms |
| 2 | Count in the message → ICU plural |
| 3 | Verify locally + [verify-matrix](../fe-kit/references/verify-matrix.md) |
| 4 | One non-default locale on each new table/form. RTL spot-check if layout is new |

## Cross-skill

| Topic | Skill |
| ----- | ----- |
| Key **path shape** | `@fe-naming` [i18n-keys](../fe-naming/references/i18n-keys.md). This skill owns workflow/ICU/verify |
| Form labels / errors | `@fe-forms` [i18n-and-accessibility](../fe-forms/references/i18n-and-accessibility.md) |
| Layout expansion | `@dx-ui` [locale-and-content](../dx-ui/references/locale-and-content.md) |
| Picker to payload, date fields | `@fe-forms` [pickers-and-async-fields](../fe-forms/references/pickers-and-async-fields.md). Zone model: [datetime-and-timezones](references/datetime-and-timezones.md) |
| Strings in tests | `@fe-testing` — real messages or binding test locale |

## Out of scope

TMS vendor workflow (Phrase, Lokalise), professional translation process, backend i18n, SEO hreflang marketing sites. TMS tokens live in env per security policy.

## External SSOT

| Topic | Link |
| ----- | ---- |
| react-i18next | https://react.i18next.com/ |
| ICU with i18next | https://www.i18next.com/how-to/using-icu-or-mf2 |
| ICU plurals | https://unicode-org.github.io/icu/userguide/format_parse/messages/ |
