# Skill trigger evaluation drafts

Each `triggers/<skill>.json` is a draft set of 16 realistic prompts: eight that should load the skill and eight that should not. The JSON array contains only `query` and boolean `should_trigger` fields. Negatives encode ownership boundaries, so update them whenever a boundary moves.

**Human sign-off is required before running:** check every label and prompt against the current skill description, task table, and cross-skill boundaries. Ambiguous or incorrect examples can drive the optimizer toward worse descriptions.

From the skill-creator directory, with the `claude` CLI available, run the optimizer using paths resolved to this repository (replace the placeholders; use absolute paths if the repository is elsewhere):

```sh
python -m scripts.run_loop --eval-set evals/triggers/<skill>.json --skill-path plugins/dx-fe-devkit/skills/<skill> --model <model-id> --max-iterations 5 --verbose
```

| Skill | Near-miss siblings represented in negatives |
| --- | --- |
| dx-tokens | dx-ui, dx-ui-review, fe-mantine, fe-naming, fe-i18n |
| dx-ui | dx-ui-review, dx-tokens, fe-forms, fe-mantine, fe-i18n |
| dx-ui-review | dx-ui, dx-tokens, fe-architecture, fe-security, fe-performance |
| fe-api-contract | fe-architecture, fe-data-sync, fe-url-state, fe-forms, fe-testing, fe-errors |
| fe-architecture | fe-data-sync, fe-api-contract, fe-naming, fe-upgrades, fe-performance, dx-ui |
| fe-data-sync | fe-architecture, fe-api-contract, fe-url-state, fe-session, fe-errors, fe-testing |
| fe-errors | fe-observability, fe-session, fe-forms, fe-data-sync, dx-ui, fe-api-contract |
| fe-flags | dx-ui, fe-security, fe-upgrades, fe-testing |
| fe-forms | dx-ui, fe-testing, fe-api-contract, fe-security, fe-session, fe-url-state, fe-i18n |
| fe-i18n | dx-ui, fe-naming, dx-tokens, fe-forms, fe-mantine, fe-url-state |
| fe-kit | fe-architecture, fe-testing, fe-performance, fe-upgrades, fe-forms |
| fe-mantine | dx-tokens, dx-ui, fe-forms, fe-upgrades, dx-ui-review, fe-testing |
| fe-naming | fe-i18n, fe-architecture, fe-testing, dx-tokens, fe-api-contract |
| fe-observability | fe-performance, fe-errors, fe-security, dx-ui-review, fe-data-sync |
| fe-performance | fe-observability, fe-architecture, fe-errors, dx-ui, fe-upgrades |
| fe-security | fe-session, fe-forms, fe-observability, dx-ui |
| fe-session | fe-security, fe-errors, fe-forms, fe-data-sync, fe-observability |
| fe-testing | fe-data-sync, fe-naming, fe-forms, fe-api-contract, fe-performance, fe-upgrades |
| fe-upgrades | fe-architecture, fe-mantine, fe-performance, fe-flags, fe-observability |
| fe-url-state | fe-api-contract, fe-security, dx-ui, fe-session, fe-architecture, fe-data-sync |
