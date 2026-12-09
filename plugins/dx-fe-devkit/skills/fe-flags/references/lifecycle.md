# Flag lifecycle

| Stage | Requirement |
| ----- | ----------- |
| Create | Owner, purpose, expiry or removal ticket, naming per binding |
| Ship | Default off in prod until ready; kill switch known |
| Stabilize | Flag default-on and unused → **remove** code + flag |
| Emergency | Kill switch; do not leave permanent dual code paths |

Flags gating a library upgrade or a UX redesign follow the same expiry rule: remove after stabilization (`@fe-upgrades` [rollout](../../fe-upgrades/references/upgrade-workflow.md#rollout-and-rollback), `@dx-ui-review` [redesign-migration](../../dx-ui-review/references/redesign-migration.md)).

Long-lived flags without owner are architecture debt—refuse new ones in review unless lifecycle fields exist.
