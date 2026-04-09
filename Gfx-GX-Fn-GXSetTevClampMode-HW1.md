# GXSetTevClampMode (HW1)

- Category: `Texture Environment`
- Matrix Status: `Implemented`
- Matrix Notes: Implemented as HW1-compatible shader-path emulation (linear + GE/LE/EQ clamp modes) while retaining fail-soft API behavior.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Tev/GXSetTevClampMode.html`
- SDK source reference: `reference/ACGC-PC-Port/src/static/dolphin/gx/GXTev.c`
- SDK behavior:
  - Marked as HW1-only in official docs (special clamp modes removed on HW2).
  - Clamp mode is shared for TEV color+alpha; per-op `clamp` flags from `GXSetTevColorOp`/`GXSetTevAlphaOp` select normal vs inverted outputs for compare modes.
  - Mode semantics:
    - `GX_TC_LINEAR`: clamp to signed-10 range when clamp disabled, or `0..255` when clamp enabled.
    - `GX_TC_GE / GX_TC_LE / GX_TC_EQ`: output 0/255 compare-style results, inverted when clamp is enabled.

## libPorpoise Implementation

- Public API declaration: `include/dolphin/gx/GXTev.h`
- Runtime implementation: `src/gx/pc_gx.c` (`GXSetTevClampMode`)
- Shader implementation: `src/gx/shaders/default.frag` (`applyTevClampModeRGB`, `applyTevClampModeA`, `writeToReg`)
- Behavior:
  - Stores per-stage clamp mode in GX state (`tev_stages[stage].clamp_mode`).
  - Uploads per-stage clamp mode to shader (`u_tev_clamp_mode[stage]`).
  - Applies clamp mode at TEV register writeout, using per-op color/alpha clamp enables from `u_tev_out`.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK docs list HW1-only function; Porpoise exposes same API for compatibility.
- Behavioral parity:
  - Clamp mode semantics (`LINEAR/GE/LE/EQ`) are now emulated in shader writeout path per stage.
- Known divergence:
  - SDK HW2 path can reject/unavailable this API; Porpoise intentionally accepts it (fail-soft compatibility) and emulates behavior in PC backend.

## Validation Checklist

- [ ] GX demo coverage checked
- [ ] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- Runtime + shader path updated in this pass; build verified (`build_pikmin_win32`, Debug).
