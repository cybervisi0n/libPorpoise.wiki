# GXLoadNrmMtxImm

- Category: `Transformation and Matrix`
- Matrix Status: `Implemented`
- Matrix Notes: Verified 3x4 input path loads only upper-left 3x3 (translation ignored), with `GXPosNrmMtx` ID validation.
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

- Docs checked against `reference/man/gfx/gx/Transform/GXLoadNrmMtxImm.html` and SDK source in `reference/gx/GXTransform.c`.
- Runtime checked in `src/gx/pc_gx.c`:
  - Accepts 3x4 input matrix and loads only the upper-left 3x3 into the normal matrix slot.
  - Ignores translation column (`mtx[][3]`), matching documented behavior.
  - Marks modelview state dirty so draws consume updated normal matrix.
  - Uses `GXPosNrmMtx`-style slot mapping/validation for destination `id`.
- Result: function-level parity is correct for 3x4-to-3x3 normal-matrix load semantics; no runtime code changes needed.
