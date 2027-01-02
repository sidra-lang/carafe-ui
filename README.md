# Carafe UI

A fast, tiny, strongly-typed UI component library built on [`sidra-lang/carafe`](https://github.com/sidra-lang/carafe).

- **Agent-friendly**: Declarative, pipeable APIs with static types and deterministic layout & interaction state machines — predictable to compose and verify for both human engineers and AI coding agents, with no CSS cascade surprises or hidden runtime state.
- **Unified Web + Native**: One codebase renders identically across **Web** (WasmGC + WebGL2) and native **iOS**, **macOS** (Metal), and **Windows** (Direct3D 11) with shared layout, typography, charts, and 120Hz gesture physics.
- **Fast, fluid & tiny**: 120Hz GPU compositor animations (< 1 ms P95 frame time, zero Base repaints on drawer slides, progress transitions, and chart scrubbing), **~16 KB** raw (**~6 KB** Brotli) core package footprint (~215 KB Brotli for the entire interactive 35+ component & 174-icon gallery), and zero heavyweight dependencies.

## Modules

| Module | Purpose |
| --- | --- |
| `carafe_ui.theme` | Unified `Theme`, Obsidian Dark / Paper Light & WCAG AAA High Contrast presets, `reducedMotion` & `highContrast` signals, `ThemeScale` (`ScaleCompact` / `ScaleTouch`), `T.*` token lenses, and scoped overrides |
| `carafe_ui.icon` | 1.5px optical-stroke vector icons rendered directly into the GPU atlas, reactive size/stroke/ink, 174 built-in 24×24 icons + `allBuiltinIcons()` catalog |
| `carafe_ui.a11y` | Roving keyboard navigation (`rovingController`), focus-visible rings, and structured ARIA attributes (`ariaRole`, `ariaExpanded`, `ariaSelected`, `ariaChecked`, `ariaInvalid`, `ariaBusy`) |
| `carafe_ui.ui` | Pipeable core controls (`button`, `iconButton`, `textField`, `searchField`, `listRow`, `segmentedTabs`, `section`, `disclosure`, `emptyState`, `badge`, `kbd`, `asyncView`, `checkbox`, `toggle`, `stepperInt`, `stepperFloat`, `segmented`, `splitPane`, `card`, `divider`, `pressable`) |
| `carafe_ui.controls` | Form controls: `radioGroup` (roving keyboard nav, horizontal/vertical, disabled items), `slider` / `sliderInt` & `rangeSlider` |
| `carafe_ui.select` | Popover-backed `select`, searchable `combobox`, and multi-select Tag/Chip `multiCombobox` with live case-insensitive filtering and keyboard navigation |
| `carafe_ui.datetime` | Calendar-accurate `datePicker` (min/max bounds, today highlight, keyboard selection) and `timePicker` |
| `carafe_ui.feedback` | Flat feedback quartet: `progress` (linear + ring, determinate & indeterminate), `spinner` (`sm`/`md`/`lg`), `skeleton` (block/line/circle/`skeletonLines`), and `alert` / `banner` — compositor-isolated animations that automatically pause under `Theme.reducedMotion` |
| `carafe_ui.form` | Auto-derived `Choice` (`tabs`, `choicePicker`, `hmrChoice`), two-way `Form`, `formField` validation container, `passwordField`, and `otpInput` |
| `carafe_ui.markdown` | Flat minimalist CommonMark/GFM renderer backed by `sidra-lang/markdown.sdr`, scoped `MdStyle`, `MdHooks`, math & custom fenced block slots |
| `carafe_ui.syntax` | Multi-language syntax highlighter, `codeBlock` with line numbers, and `copyChip` |
| `carafe_ui.diff` | Unified diff viewer (`diffView`) with collapsible context |
| `carafe_ui.chart` | GPU DisplayList charts (`sparkline`, `barChart`, `hbarChart`, `lineChart`, `areaChart`, `donutChart`, `scatterChart`) with interactive hover/drag crosshair & tooltip |
| `carafe_ui.overlay` | Floating surfaces: `dialog` / `alertDialog`, `dropdownMenu` / `contextMenu` (submenus, checkbox/radio items, shortcuts), `tooltip`, `drawer` (left/right/bottom), and `themedToastHost` |
| `carafe_ui.data_table` | Virtualized `dataTable` with sticky header, column sorting, single/multi row selection, loading & empty states |
| `carafe_ui.tree_view` | Collapsible hierarchical `treeView` with full keyboard navigation (`ArrowUp`/`Down`/`Right`/`Left`/`Home`/`End`/`Enter`) |
| `carafe_ui.command_palette` | `Cmd+K` global `commandPalette` with live filtering, grouped actions, and keyboard shortcuts |
| `carafe_ui.structure` | `accordion` (`AccordionSingle`/`AccordionMultiple`), `collapsible`, `avatar` / `avatarGroup`, `tag` / `chip`, `breadcrumb`, and `pagination` |
| `carafe_ui.composer` & `carafe_ui.message_list` | Auto-growing chat `composer` and virtualized `messageListWithController` for streaming AI/chat interfaces |

## Usage

Add `carafe_ui` to `sidra.toml`:

```toml
[deps]
carafe_ui = { git = "github.com/sidra-lang/carafe-ui", rev = "<SHA>" }
```

Import from the umbrella module or individual submodules:

```sidra
use carafe_ui.{T, button, primary, sm, kbd, iconPlus, markdownView, intoView}
use carafe_ui.theme.{defaultThemeLight, provideThemeEnv}
use carafe_ui.chart.{barChart, ChartSeries, ToneGreen}

let save = button("New Issue", onCreate)
    |> primary |> sm |> btnIcon(iconPlus()) |> intoView
```

## Design Guide & Agent Skill

- **[`DESIGN_GUIDE.md`](./DESIGN_GUIDE.md)** — Canonical minimalist UI design standard for `carafe-ui` (visual baseline, information subtraction, concentric geometry, low-ink data, critically damped spring motion, 3-part error recovery, verified primitive mapping table, and 10-second pre-ship checklist).
- **[`skills/carafe-ui-design/SKILL.md`](./skills/carafe-ui-design/SKILL.md)** — Companion AI coding agent skill referencing `DESIGN_GUIDE.md` as the single source of truth.

## Interactive Gallery

An interactive component gallery lives in [`gallery/`](./gallery) showcasing every component, Light / Dark / High Contrast / Compact / Touch / Reduced Motion toggles, `Cmd+K` command palette, an interactive workspace demo, and a searchable 174-icon catalog.

- Live demo: `https://sidra-lang.github.io/carafe-ui/` (auto-deployed via [`.github/workflows/pages.yml`](./.github/workflows/pages.yml)).
- Local build:

```sh
cd gallery
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra build --target wasm-gc -o build/gallery.wasm
```

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify --timeout 15000
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc carafe_ui >/dev/null
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
MACOSX_DEPLOYMENT_TARGET=14.0 sidra build --target wasm-gc -o build/carafe_ui.wasm
```
