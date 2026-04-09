# GXGetTlutObjAll

- Category: `Texture`
- Matrix Status: `Implemented`
- Matrix Notes: Implemented aggregate TLUT getter (`lut/fmt/n_entries`).
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Texture/GXGetTlutObjAll.html`
- SDK source: `reference/ACGC-PC-Port/src/static/dolphin/gx/GXTexture.c` (`GXGetTlutObjAll`)
- SDK behavior:
  - Returns all TLUT object fields: data pointer, format, and number of entries.
  - No state mutation; pure accessor.
  - SDK debug path asserts non-null TLUT object pointer, then writes all output pointers directly.

## libPorpoise Implementation

- Public API declaration: `include/dolphin/gx/GXGet.h`
- Runtime implementation: `src/gx/pc_gx_texture.c` (`GXGetTlutObjAll`)
- Behavior:
  - Returns TLUT data/format/entry-count from PC-side TLUT object storage.
  - No side effects.
  - Supports nullable output pointers (fills only pointers that are non-null).

## SDK vs Porpoise Diff

- Signature parity:
  - Manual documents `GXTlutObj*`; SDK source uses `const GXTlutObj*`.
  - Porpoise uses `GXTlutObj*`; call-site semantics are equivalent for reads.
- Behavioral parity:
  - SDK: aggregate TLUT getter (`data/fmt/n_entries`).
  - Porpoise: same aggregate fields.
- Known divergence:
  - SDK writes all output pointers unconditionally; Porpoise permits null output pointers and skips those writes.

## Validation Checklist

- [ ] GX demo coverage checked
- [ ] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- No runtime code change required in this pass.
