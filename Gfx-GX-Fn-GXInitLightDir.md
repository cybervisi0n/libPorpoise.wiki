# GXInitLightDir

- Category: `Lighting`
- Matrix Status: `Implemented`
- Matrix Notes: Verified GX sign convention (stores negated direction for HW-facing vector).
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Lighting/GXInitLightDir.html`
- Reference source: `reference/gx/GXLight.c` (`GXInitLightDir`)
- SDK behavior:
  - Signature: `void GXInitLightDir(GXLightObj* lt_obj, f32 nx, f32 ny, f32 nz)`.
  - API direction is specified from light to object.
  - Stored hardware-facing direction is negated (`ldir = -n`).
  - Writes only the light object; does not load hardware registers.

## libPorpoise Implementation

- Public API declaration: `include/dolphin/gx/GXLighting.h`
- Runtime implementation: `src/gx/pc_gx.c` (`GXInitLightDir`)
- Behavior:
  - Stores negated input direction (`nx/ny/nz -> -nx/-ny/-nz`) exactly like SDK reference.
  - Getter path (`GXGetLightDir`) returns API-space direction by negating stored values.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: typed `GXLightObj*`.
  - Porpoise: typed in public header; runtime definition uses `void*` internal ABI-equivalent pointer.
- Behavioral parity:
  - SDK: negate and store direction in light object.
  - Porpoise: same negate-and-store semantics.
- Known divergence:
  - Porpoise performs `pc_gx_lightobj_sanitize` before storing, while SDK reference does direct field write.

## Validation Checklist

- [x] GX demo coverage checked
- [x] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- Verified manual semantics and sign convention in `reference/man/gfx/gx/Lighting/GXInitLightDir.html`.
- Verified reference code comments and implementation in `reference/gx/GXLight.c` (`obj->ldir[i] = -n[i]`).
