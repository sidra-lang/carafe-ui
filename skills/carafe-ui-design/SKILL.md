---
name: carafe-ui-design
description: High-end minimalist UI design discipline for apps built with carafe-ui (Linear / Things 3 / Apple Settings aesthetic). Use when designing, building, refactoring, or reviewing any carafe-ui screen, component, form, chart, or overlay.
---

# `carafe-ui` Design Skill

Authoritative single source of truth: **[`../../DESIGN_GUIDE.md`](../../DESIGN_GUIDE.md)**. Read it in full before designing or reviewing a non-trivial screen. Do not duplicate its primitive table elsewhere.

## Workflow

1. **Bootstrap theme & overlays once**: Call `installCarafeThemeBridge()` and wrap the app in `provideTheme` / `provideThemeEnv` with `defaultThemeLight()` or `defaultThemeDark()` (or `themeIndigo(dark)`). Honor `ThemeScale` (`ScaleCompact` / `ScaleTouch`) and `reducedMotion`.
2. **Subtract first**: Cut ~30% of chrome before writing code — no greeting banners, no 3–4 column KPI card walls, no filler subtitles, no detached Quick Actions cards.
3. **Compose with verified primitives**:
   - Structure & width lock: `pageShell`, `section` / `sectionWithTrailing`, `surfaceGroup` + `surfaceGroupCard` (uses `concentricRadius`).
   - Controls & hierarchy: at most **1** `primary` button per screen; demote the rest to `subtle` / `ghost` / `iconButton`. Inside bordered panels, use `fieldStyle(FieldPlain)` or `fieldStyle(FieldSubtle)`.
   - Rows & data: `listRow` with `rowRoundedHover(true)`, `rowChevron(true)`, `rowActions(...)`, and `metaColumns(...)` (zero `·` concatenation). Prefer `countLabel`, `metricStrip`, `segmentedBar`, `inlineMetricBar`, and `dotMatrixChart` over heavy cards or pie walls.
   - Pickers & overlays: never nest `dialog` inside `dialog`; use inline `select`, `combobox`, or `multiCombobox`. Keep `themeFloatingSurface` / `themeFloatingPillSurface` strictly on Z-axis overlays.
   - State, feedback & motion: disable empty submits (`composer` / `disabled`), guard spinners/skeletons with `delayedBool(src, 200)` (or `asyncView`), lock button width via `loading`, use `motionSpring(0.22–0.26, 0.0)` / `rotatingChevron` / `disclosure`, never toast toggles/checkboxes, use `showUndoToast` for destructive actions, and use `formFieldValidateOnBlur` + `formFieldRecoveryAction` / `inlineError` for 3-part error recovery.
4. **Run the 10-second pre-ship checklist** in [`DESIGN_GUIDE.md` §8](../../DESIGN_GUIDE.md) before finishing.

## Hard Reject Rules (Review Checklist)

- Reject gradients, flat-surface shadows, or bordered boxes nested inside bordered boxes.
- Reject `> 1` solid `primary` CTA per screen or nested modals.
- Reject middot (`·`) metadata concatenation, non-tabular numeric columns, or repeated `"View"` row buttons.
- Reject green status dots on future/scheduled items or neutral toasts.
- Reject `"Saved"` toasts on toggles/checkboxes and immediate keystroke validation errors.
