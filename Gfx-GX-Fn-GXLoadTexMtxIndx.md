# GXLoadTexMtxIndx

- Category: `Transformation and Matrix`
- Matrix Status: `Partial`
- Matrix Notes: Verified indexed texture-matrix load from `GX_TEX_MTX_ARRAY`; default stride now respects 2x4 vs 3x4; HW2 post-transform path remains unimplemented.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual root: `reference/rvlsdk/man/en_US/gx`
- Primary SDK source area: `demos/PikminDemo/src/gx` (GC-style Dolphin GX source)
- Notes:
  - [ ] Confirm official signature/prototype
  - [ ] Confirm documented side effects (register/state updates)
  - [ ] Confirm special behavior and edge cases from manual

## libPorpoise Implementation

- Runtime implementation area: `src/gx`
- Public API surface: `include/dolphin/gx`
- Notes:
  - [ ] Confirm API signature matches SDK
  - [ ] Confirm state writes match SDK semantics
  - [ ] Confirm backend behavior in PC renderer path

## SDK vs Porpoise Diff

- Signature parity:
  - SDK:
  - Porpoise:
- Behavioral parity:
  - SDK:
  - Porpoise:
- Known divergence:
  - 

## Validation Checklist

- [ ] GX demo coverage checked
- [ ] Pikmin usage path checked
- [ ] Matrix status updated if needed
- [ ] Notes updated with concrete file/function references

## Working Notes

- Docs checked against `reference/man/gfx/gx/Transform/GXLoadTexMtxIndx.html` and SDK source in `reference/gx/GXTransform.c`.
- Runtime checked in `src/gx/pc_gx.c`:
  - Sources matrix data from `GX_TEX_MTX_ARRAY` using `mtxIndx * stride`.
  - Uses documented size-dependent default stride when array stride is zero:
    - `GX_MTX2x4` -> `8 * sizeof(f32)`
    - `GX_MTX3x4` -> `12 * sizeof(f32)`
  - Forwards to `GXLoadTexMtxImm` for destination install (`id`, `type` semantics shared there).
  - Safe no-op when texture-matrix array base is not configured.
- Known divergence (keeps status `Partial`):
  - HW2 post-transform texture matrix ID path (`GX_PTTEXMTX*`) is still not fully implemented in regular runtime texgen flow.
