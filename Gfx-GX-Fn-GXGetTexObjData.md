# GXGetTexObjData

- Category: `Texture`
- Matrix Status: `Implemented`
- Matrix Notes: Getter returns texture image pointer from object state.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Texture/GXGetTexObjData.html`
- SDK source: `reference/ACGC-PC-Port/src/static/dolphin/gx/GXTexture.c` (`GXGetTexObjData`)
- SDK behavior:
  - Returns base image pointer encoded in texture object state (`image3` field).
  - No state mutation; pure accessor.
  - SDK debug path asserts non-null object pointer.

## libPorpoise Implementation

- Public API declaration: `include/dolphin/gx/GXTexture.h`
- Runtime implementation: `src/gx/pc_gx_texture.c` (`GXGetTexObjData`)
- Behavior:
  - Reads and returns image pointer from PC texture-object storage via `texobj_get_image_ptr(...)`.
  - No side effects.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK source uses `const GXTexObj*`.
  - Porpoise header uses `GXTexObj*` (non-const), but call semantics are equivalent.
- Behavioral parity:
  - SDK: returns texture image base pointer from object.
  - Porpoise: same.
- Known divergence:
  - SDK uses assert diagnostics for null pointer; Porpoise getter follows existing fail-soft/undefined-pointer-convention used across several low-level accessors.

## Validation Checklist

- [ ] GX demo coverage checked
- [ ] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- No runtime changes were required in this pass.
