# GXMatrixIndex1u8

- Category: `Geometry and Vertex`
- Matrix Status: `Partial`
- Matrix Notes: SDK/manual parity reviewed for `GXMatrixIndex1u8/GXMatrixIndex1x8`; PN index path is implemented (`index row -> slot`) with in-flight vertex update, but full texture-matrix-index attribute handling is still incomplete.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `E:/GPT5/Porpoise_SDK/libPorpoise/reference/man/gfx/gx/Geometry/GXMatrixIndex.html`
- Related pages:
  - `E:/GPT5/Porpoise_SDK/libPorpoise/reference/man/gfx/gx/Geometry/GXBegin.html`
  - `E:/GPT5/Porpoise_SDK/libPorpoise/reference/man/gfx/gx/Geometry/GXSetVtxDesc.html`
- SDK source parity check area: `E:/GPT5/ACGC-PC-Port-Debug-Stuff/src/static/dolphin/gx`
- Notes:
  - [x] Signature/prototypes are `void GXMatrixIndex1u8(u8 index)` and `void GXMatrixIndex1x8(u8 index)`.
  - [x] Manual states both forms are identical and index is always unsigned 8-bit.
  - [x] Manual states function is valid only between `GXBegin/GXEnd` and requires matrix-index attrs enabled via `GXSetVtxDesc`.
  - [x] Manual defines `index` as first row of matrix memory.

## libPorpoise Implementation

- Runtime implementation area: `E:/GPT5/Porpoise_SDK/libPorpoise/src/gx/pc_gx.c`
- Public API surface: `E:/GPT5/Porpoise_SDK/libPorpoise/include/dolphin/gx/GXVert.h`
- Notes:
  - [x] API signature matches SDK forms (`1u8` + `1x8` alias).
  - [x] Runtime maps row index to internal PN matrix slot by `index / 3`.
  - [x] Updated to also patch the currently pending vertex matrix index when one is in-flight.
  - [x] Runtime remains limited to 10 internal PN matrix slots.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: `GXMatrixIndex1u8` and `GXMatrixIndex1x8` with `u8 index`
  - Porpoise: matching signatures and alias behavior
- Behavioral parity:
  - SDK: writes matrix index attribute byte into GX vertex stream.
  - Porpoise: converts row index to PN slot and stores per-vertex PN matrix index for shader path.
- Known divergence:
  - PC path currently models PN matrix index only; texture matrix index attribute streams are not fully emulated.
  - SDK debug library validates strict between-`GXBegin/GXEnd` attribute ordering; PC backend currently fails soft.

## Validation Checklist

- [ ] GX demo coverage checked
- [ ] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- Runtime implementation location: `GXMatrixIndex1x8` / `GXMatrixIndex1u8` in `E:/GPT5/Porpoise_SDK/libPorpoise/src/gx/pc_gx.c`.
