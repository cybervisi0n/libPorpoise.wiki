# GXInitSpecularDirHA

- Category: `Lighting`
- Matrix Status: `Implemented`
- Matrix Notes: Verified user-provided half-angle setup and infinite-position behavior.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Lighting/GXInitSpecularDirHA.html`
- Reference source: `reference/gx/GXLight.c` (`GXInitSpecularDirHA`)
- SDK behavior:
  - Signature: `void GXInitSpecularDirHA(GXLightObj* lt_obj, f32 nx, f32 ny, f32 nz, f32 hx, f32 hy, f32 hz)`.
  - Writes user-provided half-angle directly to direction fields (`ldir = h`), without normalization.
  - Sets light position to effectively infinite distance along `-n`:
    - `lpos = (nx, ny, nz) * -1.0e18`.
  - Intended for specular-light setup paths (`GX_AF_SPEC` use case).

## libPorpoise Implementation

- Public API declaration: `include/dolphin/gx/GXLighting.h`
- Runtime implementation: `src/gx/pc_gx.c` (`GXInitSpecularDirHA`)
- Behavior:
  - Stores `hx/hy/hz` directly to internal direction fields (`nx/ny/nz`) like SDK.
  - Uses identical infinite-position constant/sign (`-1.0e18f * n`).
  - Writes light-object state only; hardware register load remains `GXLoadLightObjImm/Indx`.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: typed `GXLightObj*`.
  - Porpoise: typed in public header; runtime definition uses internal `void*` ABI-equivalent pointer.
- Behavioral parity:
  - SDK: direct half-angle write + infinite-position setup.
  - Porpoise: same.
- Known divergence:
  - Porpoise calls `pc_gx_lightobj_sanitize` before writes; SDK reference path is direct field assignment.

## Validation Checklist

- [x] GX demo coverage checked
- [x] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- Verified behavior and notes against `reference/man/gfx/gx/Lighting/GXInitSpecularDirHA.html`.
- Verified concrete field writes against `reference/gx/GXLight.c` (`obj->ldir = h`, `obj->lpos = -BIG_NUMBER * n`).
