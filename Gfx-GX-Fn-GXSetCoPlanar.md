# GXSetCoPlanar

- Category: `Clipping and Culling`
- Matrix Status: `Partial`
- Matrix Notes: Verified SDK intent and emulator guidance; backend uses `glPolygonOffset` + `GL_POLYGON_OFFSET_FILL` approximation, so true GX reference-plane freeze semantics remain partial.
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

- Docs checked against `reference/man/gfx/gx/Culling/GXSetCoPlanar.html` and SDK source in `reference/gx/GXGeometry.c`.
- SDK behavior:
  - Enables/disables coplanar (decal) mode by toggling the `ZFREEZE` bit in GEN mode.
  - Semantics are based on freezing Z slopes from a just-rendered reference triangle.
- Runtime behavior in `src/gx/pc_gx.c`:
  - Flushes pending geometry before state change.
  - Tracks enable state and approximates with `GL_POLYGON_OFFSET_FILL` plus fixed offset values.
- Known divergence:
  - Does not replicate hardware reference-plane slope freezing exactly; approximation is practical but not bit-accurate.
