# GXGetVtxAttrFmtv

- Category: `Geometry and Vertex`
- Matrix Status: `Implemented`
- Matrix Notes: Returns SDK-ordered VAT list for `GX_VA_POS..GX_VA_TEX7` and appends `GX_VA_NULL` terminator.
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

- Docs checked against `reference/man/gfx/gx/Geometry/GXGetVtxAttrFmtv.html` and SDK source in `reference/gx/GXAttr.c`.
- Runtime parity updates in `src/gx/pc_gx.c`:
  - Iteration range now matches SDK: `GX_VA_POS .. GX_VA_TEX7` only.
  - Appends `GX_VA_NULL` terminator after the fixed range.
  - Uses `GXGetVtxAttrFmt` for each entry to keep shared parity logic.
