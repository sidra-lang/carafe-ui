# Carafe UI Design Guide

The canonical design standard for applications built with `carafe-ui` (Linear / Things 3 / Apple Settings native restraint). It defines the visual baseline, information-architecture rules, geometry and motion craft, and the verified mapping to `carafe_ui` primitives.

Every API name and signature below is verified against `src/`.

---

## 1. Visual Baseline (Non-Negotiable)

- **Zero gradients.** Use flat, solid fills only. No background gradients, button gradients, text gradients, neon glows, or decorative rainbow covers.
- **Zero flat-surface shadows, minimal gray boxes.** Separate in-plane content with whitespace, 1px translucent hairlines (`T.lineSubtle` / `T.line`), and type scale/weight — never wrap every block in a gray card box. Never nest boxes inside boxes (inside dialogs, popovers, or composers, use `FieldPlain` or `FieldSubtle` instead of putting a bordered input inside a bordered panel).
- **Floating elevation only on Z-axis overlays.** Reserve soft diffuse shadows and crisp hairlines strictly for floating layers — dialogs, popovers, menus, drawers, floating pills, and toasts — via `ThemeFloating` (`themeFloatingSurface` / `themeFloatingPillSurface`). High-contrast presets automatically collapse floating shadows to `Nil` and thicken borders to `1.5px`.
- **Clean sans-serif body & 90% neutral canvas.** Keep ~90% of pixels in neutral light/obsidian tones (`T.canvas`, `T.surface`, `T.surfaceSubtle`, `T.ink*`). Reserve `T.primary` / `T.accent` for the single primary CTA or active state. Avoid cheap template tropes (e.g. gratuitous purple `iconSparkles()` accents, random tinted glass, or ALL-CAPS eyebrow spam).

## 2. Information Architecture & Subtraction

1. **Review, then cut ~30%.** Delete greeting banners, 3–4 column KPI card walls, redundant filter pills, and filler third-line subtitles. Use `section` / `sectionWithTrailing` and whitespace to organize screens.
2. **At most 1 solid primary CTA per screen.** Use `primary` once; demote sidebar and secondary actions to `subtle`, `ghost`, or `iconButton`.
3. **Never nest modals.** Keep secondary selection and multi-value picking inside a single dialog using inline `select`, `combobox`, or `multiCombobox` — never open a `dialog` on top of another `dialog`.
4. **Co-locate actions; kill detached Quick Actions boxes.** Place edit/copy/toggle/overflow controls directly on the owning field or row via `rowActions` or `sectionWithTrailing`.
5. **Lock sibling views to one width.** Wrap sibling tabs and route views in `pageShell(maxW, ...)` so switching views never causes horizontal layout jump.

## 3. Geometry, Alignment & Typography

- **Concentric border radii.** Nested rounded containers follow `r_inner = max(0, r_outer - pad)`. In `carafe_ui`, use the verified helper `concentricRadius(outerR, insetPad)` (which enforces a `2.0px` anti-aliasing floor: `max(2.0, outerR - insetPad)`). `T.panelInnerRadius` and `surfaceGroup` / `surfaceGroupCard` apply this automatically.
- **Eliminate middot (`·`) metadata strings.** Do not concatenate drifting strings like `2 beds · 64 m² · Floor 3`. Use `metaColumns([(val, minWidthPx), ...])` so columns align vertically across rows.
- **Tabular right-aligned numbers, no gratuitous pills.** Render counts, metrics, and table numbers with `tabularNums` (built into `countLabel`, `displayNumber`, `badgeTabular`, `metricStrip`, `inlineMetricBar`) and right-align numeric table columns via `colAlignRight`. Prefer borderless backgroundless `countLabel` over noisy gray pill badges.
- **Quiet interactive list rows.** Drop repeated `"View"` text buttons on every row. `listRow` defaults to `rowRoundedHover(true)` (inset `T.radiusSm` hover fill); opt into `rowChevron(true)` for navigation affordance and `rowActions(...)` for co-located controls.
- **Uniform single-row control heights and radii.** Controls sharing a row must share the active `ThemeMetrics` height ladder (`T.controlSmH` / `T.controlH` / `T.controlLgH`, `T.fieldH`, `T.tabH`) and radius (`T.radiusSm` / `T.radiusMd`). Never mix mismatched heights or arbitrary corner radii on one line.

## 4. Low-Ink Data & Honest State

- **Compress stat cards into hairline bars and micro-charts.** Replace walls of individual KPI cards with a single-container `metricStrip`, horizontal `segmentedBar` (replaces heavy donut/pie charts for capacity/breakdown), `inlineMetricBar` (tabular number + `2.5px` micro-bar), or quiet axis-free `dotMatrixChart` / `sparkline`.
- **Honest status indicators.** Never place live green dots (`badgeDot` with `badgeSuccess`) on future, scheduled, or static items. Keep neutral toasts dot-free (`ToastNeutral` renders zero indicator dot in `toastViewStyled`).
- **Restrained empty and loading states.**
  - Disable/dim empty submit actions: `composer` dims its send button automatically when the draft is empty (or `composerSendDisabled` is true); use `disabled` / `dialogPrimaryDisabled` on forms and dialogs.
  - Suppress fast loading flashes (`< 200ms`): gate spinners and skeletons with `delayedBool(isLoading, 200)` (`asyncView` ships with a `100ms` anti-flash `delayedBool` default).
  - Lock button width during loading: `button` uses `loading(fn)` to fade content to `opacity(0.0)` inside a `stack` under a centered spinner so button width never jumps.

## 5. Micro-Interactions, Error Recovery & Motion

- **Critically damped springs (zero overshoot).** Use `carafe.anim.motionSpring(0.22–0.26, 0.0)` (`bounce = 0.0` is critically damped) for disclosures, drawers, tab indicators, and icon rotations (`rotatingChevron` uses `motionSpring(0.22, 0.0)` and `disclosure` uses `motionSpring(0.24, 0.0)`). Avoid abrupt `easeOut` for spatial state changes. Interruptions preserve C¹ velocity continuity automatically in `carafe.anim`. Always respect `reducedMotion()` / `themeReducedMotion()`.
- **No "Saved" toasts for toggles or checkboxes.** `toggle`, `toggleOn`, and `checkbox` provide immediate visual feedback; never emit a confirmation toast. Reserve toasts for meaningful async outcomes and destructive actions using `showUndoToast(ctrl, msg, onUndo)` (`ToastNeutral`, 5000ms, inline `Undo`).
- **Delayed validation + 3-part error recovery.** Validate on blur or submit (`formFieldValidateOnBlur` / `formFieldSubmitted`) rather than flashing red on the first keystroke. On error, present all three parts:
  1. Soft 1px red border on the offending control (via `selectInvalid` / `comboboxInvalid` / `multiComboboxInvalid` or `T.dangerBorder` + `ariaInvalid`),
  2. Inline explanation surface (`T.dangerSoft` fill + `T.dangerBorder` hairline stating cause and fix — built into `inlineError` and `formField` with recovery action),
  3. In-place recovery button (`formFieldRecoveryAction("Change card", onFix)` or `inlineError`'s action callback).

## 6. Verified `carafe-ui` Primitive Mapping

| Design Rule | Verified `carafe_ui` Primitive(s) | Module |
| --- | --- | --- |
| Neutral flat palette, no gradients | `T.*`, `defaultThemeLight()`, `defaultThemeDark()`, `themeIndigo(dark)`, `defaultThemeLightHighContrast()`, `defaultThemeDarkHighContrast()` | `carafe_ui.theme` |
| Responsive density & hit targets | `ThemeScale` (`ScaleCompact` / `ScaleTouch`), `themeScaleForSizeClass`, `themeScaleForWidth`, `withThemeScale` | `carafe_ui.theme` |
| Global visual strategy overrides | `withTabStyle` (`TabUnderline` / `TabPill` / `TabBoxed` / `TabGhostPill`), `withRowStyle` (`RowHairline` / `RowNone` / `RowInset`), `withFieldStyle` (`FieldPlain` / `FieldSubtle` / `FieldOutlined` / `FieldUnderline`), `withButtonBorder` | `carafe_ui.theme` |
| Floating-layer elevation only | `ThemeFloating`, `withFloating`, `installCarafeThemeBridge()`, `themeFloatingSurface`, `themeFloatingPillSurface`, `floatingPillShadows` | `carafe_ui.theme`, `carafe_ui.overlay` |
| Concentric corner radii | `concentricRadius(outerR, insetPad)` (verified `max(2.0, outerR - insetPad)`), `T.panelInnerRadius`, `surfaceGroup` + `surfaceGroupCard`, `segmented` | `carafe_ui.theme`, `carafe_ui.ui` |
| Single primary CTA per screen | `button` + `primary` (once); demote others to `subtle`, `ghost`, `iconButton` | `carafe_ui.ui` |
| Anti-box-in-box inputs | `textField` / `searchField` + `fieldStyle(FieldPlain)` or `fieldStyle(FieldSubtle)` inside bordered panels | `carafe_ui.ui` |
| Cross-page width lock | `pageShell(maxW, body)` | `carafe_ui.ui` |
| Quiet section structure | `section`, `sectionDyn`, `sectionWithTrailing`, `sectionDivider`, `divider` | `carafe_ui.ui` |
| Navigation & density-reactive sidebar | `navGroupHeader`, `navItem`, `navIcon`, `navBadge`, `navActive` | `carafe_ui.ui` |
| No nested modals (inline pickers) | `select`, `combobox`, `multiCombobox` inside a single `dialog` / `drawer` | `carafe_ui.select`, `carafe_ui.overlay` |
| Co-located row actions & hover | `listRow` + `rowActions`, `rowChevron(true)`, `rowRoundedHover(true)`, `rowDivider`, `rowSelected` | `carafe_ui.ui` |
| No middot (`·`) metadata strings | `metaColumns(List (String, Float))` | `carafe_ui.ui` |
| Tabular numbers & quiet counts | `countLabel`, `displayNumber`, `badgeTabular`, `colAlignRight` | `carafe_ui.ui`, `carafe_ui.data_table` |
| Low-ink data compression | `metricStrip` (`metricStripItem`, `metricStripDetail`, `metricStripProgress`), `segmentedBar` (`segmentItem`, `segmentPermilleInt`), `inlineMetricBar`, `dotMatrixChart`, `sparkline` | `carafe_ui.structure`, `carafe_ui.chart` |
| Honest neutral / undo toasts | `themedToastHost`, `defaultToastView`, `toastViewStyled`, `showUndoToast`, `showUndoToastWith` (`ToastNeutral` renders zero dot) | `carafe_ui.overlay` |
| Empty-input disable & anti-flash loading | `composer` (`composerSendDisabled`, `composerSending`), `disabled` / `dialogPrimaryDisabled`, `loading` / `dialogPrimaryLoading` (width-locked), `delayedBool(src, 200)`, `asyncView` (`100ms` default) | `carafe_ui.composer`, `carafe_ui.ui`, `carafe_ui.overlay` |
| Critically damped spring motion | `motionSpring(0.22–0.26, 0.0)`, `springSnappy()`, `crossfadeReveal`, `collapsibleReveal`, `rotatingChevron`, `disclosure`, `accordion`, `themeReducedMotion()` / `withReducedMotion` | `carafe.anim`, `carafe.motion`, `carafe_ui.structure`, `carafe_ui.ui`, `carafe_ui.theme` |
| Delayed validation & 3-part error recovery | `formField`, `formFieldValidateOnBlur`, `formFieldSubmitted`, `formFieldShowErrorWhen`, `formFieldErrorDyn`, `formFieldRecoveryAction`, `inlineError`, `alert` / `banner` | `carafe_ui.form`, `carafe_ui.ui`, `carafe_ui.feedback` |
| Global search / quick jump | `commandPalette`, `commandItem` | `carafe_ui.command_palette` |

## 7. Quick Implementation Snippet

```sidra
use carafe.dsl.col
use carafe.view.{fillW, gap}
use carafe_ui.{
  pageShell, sectionWithTrailing, metricStrip, metricStripItem, metricStripProgress,
  listRow, metaColumns, rowActions, rowChevron, trailing, rowPress,
  button, primary, ghost, sm, btnIcon,
  iconButton, iconPlus, iconCopy, ariaLabelOf, intoView
}

let overview = pageShell(920.0, () ->
  sectionWithTrailing("Cycles", () -> intoView(button("New cycle", onCreate) |> primary |> sm |> btnIcon(iconPlus())), () ->
    col([
      metricStrip([
        metricStripItem("Completion", "68%") |> metricStripProgress(0.68),
        metricStripItem("Open", "14"),
        metricStripItem("Blocked", "2"),
      ]),
      listRow("Release 2.4")
        |> rowActions(() -> intoView(iconButton(iconCopy(), onCopy) |> ghost |> sm |> ariaLabelOf("Copy link")))
        |> trailing(() -> metaColumns([("24 issues", 76.0), ("Fri", 40.0)]))
        |> rowChevron(true)
        |> rowPress(onOpen)
        |> intoView,
    ]) |> fillW |> gap(16.0)
  )
)
```

## 8. 10-Second Pre-Ship Checklist

1. Any gradients, heavy flat shadows, gratuitous `iconSparkles()`, or bordered box-inside-box?
2. More than **1** solid `primary` CTA visible on the screen?
3. Any nested `dialog`, wall of KPI cards, or detached Quick Actions panel?
4. Any middot (`·`) metadata strings left instead of `metaColumns`? Numbers using `tabularNums` / `colAlignRight`?
5. Are nested corners concentric (`concentricRadius`) and sibling views locked to one `pageShell` width?
6. Any fake-live green dots on future items or neutral toasts?
7. Do toggles/checkboxes fire zero "Saved" toasts? Are destructive actions using `showUndoToast`?
8. Is empty submit disabled, fast loading suppressed via `delayedBool`, and button width locked via `loading`?
9. Do spatial transitions use critically damped `motionSpring(0.22–0.26, 0.0)` and honor `reducedMotion`?
10. Do form errors wait for blur/submit (`formFieldValidateOnBlur`) and provide cause + fix + recovery (`formFieldRecoveryAction` / `inlineError`)?
