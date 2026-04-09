# GXGetVtxDesc

- Category: `Geometry and Vertex`
- Matrix Status: `Implemented`
- Matrix Notes: Returns current descriptor type per attribute.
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

- Docs checked against `reference/man/gfx/gx/Geometry/GXGetVtxDesc.html`:
  - Signature matches: `void GXGetVtxDesc(GXAttr attr, GXAttrType* type)`.
  - Behavior: returns current descriptor type for a single attribute in active vertex descriptor state.
- Runtime checked in `src/gx/pc_gx.c`:
  - Null-safe output pointer guard (`if (!type) return;`).
  - Returns `g_gx.vtx_desc[attr]` for valid attributes.
  - Out-of-range attributes return `GX_NONE` (safe PC-side fallback).
