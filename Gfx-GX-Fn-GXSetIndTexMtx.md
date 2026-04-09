# GXSetIndTexMtx

- Category: `Indirect Texturing`
- Matrix Status: `Implemented`
- Matrix Notes: Parity-checked matrix-slot decode, fixed-point coefficient quantization, and scale-exponent semantics against SDK `GXBump.c`.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Indirect/GXSetIndTexMtx.html`
- SDK source: `reference/gx/GXBump.c` (`GXSetIndTexMtx`, around lines 182+)
- Verified SDK behavior:
  - Accepts matrix ids from `GX_ITM_0..2`, `GX_ITM_S0..S2`, `GX_ITM_T0..T2`; invalid ids fall back to matrix slot 0.
  - Uses `CHECK_IN_BGN` guard (state update not allowed inside active begin).
  - Stores matrix coefficients in signed 11-bit fixed point (10 fractional bits).
  - Stores exponent as `(scale_exp + 17)` in 6 bits (effective exponent range `-17..46`).

## libPorpoise Implementation

- Runtime implementation area: `src/gx`
- Public API surface: `include/dolphin/gx`
- Current implementation:
  - `src/gx/pc_gx.c`: `GXSetIndTexMtx` now flushes pending begin state, mirrors SDK matrix-id decode/fallback-to-0 behavior, and quantizes matrix coefficients to signed 11-bit fixed-point equivalents before storing.
  - Scale exponent now mirrors SDK bit behavior via effective decoded exponent (`((scale+17)&0x3F)-17`).
  - Shader upload path applies matrix scale as `2^effective_exponent`.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: `void GXSetIndTexMtx(GXIndTexMtxID mtx_sel, f32 offset_mtx[2][3], s8 scale_exp)`
  - Porpoise: same call semantics (PC header uses `const void*` transport type under `TARGET_PC`).
- Behavioral parity:
  - SDK: fixed-point matrix quantization + encoded exponent behavior.
  - Porpoise: same behavior mirrored in runtime-state representation.
- Known divergence:
  - Invalid/null pointer handling is fail-soft return in PC runtime (SDK assumes valid pointer).

## Validation Checklist

- [x] GX demo coverage checked (indirect matrix path)
- [x] Pikmin usage path checked (TEV indirect matrix sampling/upload path)
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- Build sanity target after update: `pikmin_demo` (Win32 Debug).
