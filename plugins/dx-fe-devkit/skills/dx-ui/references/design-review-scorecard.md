# Design review scorecard (hard mode)

Score each applicable dimension **0–2** before approving UI work. **Minimum ship: 2 on trust, accessibility, feedback; none at 0.** Use **—** for genuinely inapplicable dimensions and **unverified** when evidence is missing; an unverified applicable dimension is not a passing score. Record the missing check and do not claim the ship gate passed.

For **P2** screens, also score row **14** (required). For **P4** screens, also score row **15** (required). Row **16** applies to all screens. Use **—** in the output table when a conditional row does not apply.

| # | Dimension | 0 | 1 | 2 |
| - | --------- | - | - | - |
| 1 | **Template fit** | No recognizable P1–P7; or P4 used for master–detail triage | Right family but wrong job mix (list+edit+decide on one route) | Correct P1–P7 + same job matches sibling elsewhere |
| 2 | **Navigation loop** | List resets on back | Partial state | Queue persistence per product spec |
| 3 | **Overlay choice** | Wrong surface (modal home) | Debatably ok | Matches [overlays-decision-tree](overlays-decision-tree.md) |
| 4 | **Table density** | Page scrolls sideways | Scroll ok, columns chaotic | Bounded scroll + priority columns |
| 5 | **Feedback states** | Spinner only | Partial empty/error | All states per [feedback-states](feedback-states.md) |
| 6 | **Microcopy** | Generic errors; hint spam | Mostly imperative; some redundant help | reason+fix; labels visible; **no unnecessary hints** |
| 7 | **Trust / server** | Client workflow fiction | Minor risk | Server truth only |
| 8 | **Spacing hierarchy** | Uniform padding | Minor issues | Proximity clear |
| 9 | **Accessibility** | Keyboard broken | Minor gaps | WCAG checklist pass |
| 10 | **Search / filters** | No summary; list resets | Partial | [search-and-filters](search-and-filters.md) |
| 11 | **Permissions** | Client fiction / mystery meat disabled | Partial | [permissions-ux](permissions-ux.md) |
| 12 | **Messaging channel** | Wrong surface for outcome | Mixed | [notifications-and-messaging](notifications-and-messaging.md) |
| 13 | **Scope** | Undocumented new product surface | — | In approved ticket + domain spec |
| 14 | **Detail sub-template (P2 only)** | Tabs/cards on P2a-eligible content; approval without workflow surface | Sub-template ok but over-separation (cards where dividers suffice) | P2a–P2d matches job per [page-templates](page-templates.md) § P2 + [context-to-choices](context-to-choices.md) §3 |
| 15 | **Workbench layout (P4 only)** | Full embedded list as home; module sprawl | 5–9 modules but weak frequency ordering | Hub per [page-templates](page-templates.md) § P4; per-module empty/error |
| 16 | **Color use (all screens)** | Decorative color; two primaries; status by color only; essential text below 4.5:1 | Budget mostly kept, minor drift (raw hex, off-role hue) | Per [color-and-contrast](color-and-contrast.md); all colors from theme roles |

Contrast failures and color-only status also count under row 9, so the ship gate still blocks.

## Template fit quick checks (before scoring row 1)

| Pattern | Ask |
| ------- | --- |
| P2 | Named P2a–P2d? Approval → **P2b**? Simple read → **P2a** not default tabs? |
| P4 | Home/landing, not sustained list+detail? ≤9 modules? |
| P5 | Field-count band and single save mode per [page-templates](page-templates.md) § P5? |

**Power interaction (fold into rows 7, 9, 12):** if the screen has shortcuts, drag reorder, inline edit or undo, run the checklist in [keyboard-and-power-use](keyboard-and-power-use.md). Drag with no keyboard alternative or a shortcut-only action → row 9 scores 0 (keyboard broken); drag with keys but no single-pointer (button/menu) alternative → caps row 9 at 1 (2.5.7). Undo on an irreversible act → caps row 7 at 1. Confirm dialog plus undo toast for the same low-risk act → caps row 12 at 1.

## Evidence

- Visual check of changed screens in development environment.
- Reference file that drove the layout decision.
- Manual keyboard steps performed.

## Output format (agent)

```markdown
## Design review — [screen]

| Dimension | Score | Note |
|-----------|-------|------|
| ... | 2 | ... |

**Blockers:** ...
**References used:** ...
```

Track remediation in the product’s issue tracker—not informal TODO lists in repository comments unless that is team policy.
