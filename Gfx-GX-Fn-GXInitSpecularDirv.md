# GXInitSpecularDirv

- Category: `Lighting`
- Matrix Status: `Implemented`
- Matrix Notes: Official macro API; added SDK-compatible vector macro wrapper.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Lighting/GXInitSpecularDirv.html`
- Reference header: `reference/gx/GXLighting.h`
- SDK behavior:
  - Macro API, not a standalone function:
    - `#define GXInitSpecularDirv(lo, vec) (GXInitSpecularDir((lo), *(f32*)(vec), *((f32*)(vec)+1), *((f32*)(vec)+2)))`
  - Accepts `f32[3]` or struct with first three contiguous `f32` members.
  - Forwards to specular-light setup path; no direct hardware register load.

## libPorpoise Implementation

- Public API header: `include/dolphin/gx/GXLighting.h`
- Implementation style:
  - Macro-only wrapper matching SDK pointer arithmetic and call form.
  - Forwards directly to `GXInitSpecularDir`, inheriting its half-angle and infinite-position setup behavior.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: macro `(lo, vec)` wrapper.
  - Porpoise: same macro form.
- Behavioral parity:
  - SDK: reads 3 contiguous `f32` values and calls `GXInitSpecularDir`.
  - Porpoise: same.
- Known divergence:
  - None identified for this macro.

## Validation Checklist

- [x] GX demo coverage checked
- [x] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- Verified macro definition and usage intent in `reference/man/gfx/gx/Lighting/GXInitSpecularDirv.html`.
- Verified header parity between `reference/gx/GXLighting.h` and `include/dolphin/gx/GXLighting.h`.
