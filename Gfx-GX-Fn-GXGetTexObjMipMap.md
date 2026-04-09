# GXGetTexObjMipMap

- Category: `Texture`
- Matrix Status: `Implemented`
- Matrix Notes: Getter returns mipmap enable flag.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Texture/GXGetTexObjMipMap.html`
- SDK source: `reference/ACGC-PC-Port/src/static/dolphin/gx/GXTexture.c` (`GXGetTexObjMipMap`)
- SDK behavior:
  - Returns mipmap-enabled state from texture object flags.
  - No state mutation; pure accessor.
  - SDK debug path asserts non-null texture object pointer.

## libPorpoise Implementation

- Public API declaration: `include/dolphin/gx/GXGet.h`
- Runtime implementation: `src/gx/pc_gx_texture.c` (`GXGetTexObjMipMap`)
- Behavior:
  - Returns non-zero state from `TEXOBJ_MIPMAP` in PC texture object storage.
  - No side effects.

## SDK vs Porpoise Diff

- Signature parity:
  - Manual documents `GXTexObj*`; SDK source uses `const GXTexObj*`.
  - Porpoise uses `GXTexObj*`; call-site semantics are equivalent for reads.
- Behavioral parity:
  - SDK: returns mipmap enable flag from object.
  - Porpoise: returns mipmap enable flag from object.
- Known divergence:
  - SDK has explicit debug assert on null pointer; Porpoise follows existing low-level getter convention (no assert in this accessor path).

## Validation Checklist

- [ ] GX demo coverage checked
- [ ] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- No runtime code change required in this pass.
