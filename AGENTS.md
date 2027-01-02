# AGENTS.md — `carafe-ui` Conventions

`carafe-ui` (`sidra.toml` package name `carafe_ui`) is the standalone pure-Sidra L6 component library extracted from `sidra-lang/carafe`.

## Architecture & Invariants

1. **100% Pure Sidra, Zero Host FFI**:
   - All modules live under `src/` and depend only on `std`, `carafe` (L0–L5), and `markdown`.
   - Zero platform host code (`host/`) belongs in this repository.
2. **Strict Effect & Layer Discipline**:
   - Keep `[lints] effect-l3 = "deny"` and `effect-accidental-l3 = "deny"` enabled in `sidra.toml`.
   - Keep the legacy `kit.sdr` out of this package — all controls use the pipeable `carafe_ui.ui` API built on L1 DSL (`View / {Build, Env}`), `T.*` token lenses, and `carafe.motion.crossfadeReveal`.
   - Dependencies flow strictly upward (`theme` -> `icon` -> `ui` -> `form`; `theme` -> `markdown`/`chart`; `theme` + `icon` -> `overlay`). Never duplicate `carafe` core layout, gesture, overlay, or physics logic here.
3. **Visual Identity & Sidra Style**:
   - Canonical design rules and the verified primitive mapping live in [`DESIGN_GUIDE.md`](./DESIGN_GUIDE.md) (companion agent skill: [`skills/carafe-ui-design/SKILL.md`](./skills/carafe-ui-design/SKILL.md)). Update `DESIGN_GUIDE.md` whenever exported API names or design tokens change.
   - Zero gradients; zero shadows on flat content. Reserve soft diffuse shadows and translucent hairlines for floating surfaces (tooltips, menus, popovers, dialogs).
   - No `Mk*` constructor prefixes; use `cell`/`@`/`<-`.
4. **macOS Deployment Target**:
   - Always pass `MACOSX_DEPLOYMENT_TARGET=14.0` for native macOS builds and tests.

## Verification Commands

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify --timeout 15000
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc carafe_ui >/dev/null
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
MACOSX_DEPLOYMENT_TARGET=14.0 sidra build --target wasm-gc -o build/carafe_ui.wasm
```

## 纯 Sidra 工程铁律

- **纯 Sidra 铁律**：本仓库业务逻辑一律用纯 Sidra（`.sdr`）编写，只允许最小平台宿主胶水（如系统/Web/Metal/Audio API 桥接）；严禁绕道用 TS/JS/Swift/Python 等写业务逻辑。若 Sidra 语言或标准库对目标平台支持不足，优先补齐 Sidra 自身能力而非在下游绕道。
- **Verify 规范**：可判定不变量优先用 `sidra verify`（`verified def`）覆盖并接入热路径单一事实来源；严禁手写脱离生产迁移函数的独立纸面 `*_protocol.sdr` 模型。
