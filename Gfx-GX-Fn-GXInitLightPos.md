# GXInitLightPos

- Category: `Lighting`
- Matrix Status: `Implemented`
- Matrix Notes: Verified light position vector write.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Lighting/GXInitLightPos.html`
- Reference source: `reference/gx/GXLight.c` (`GXInitLightPos`)
- SDK behavior:
  - Signature: `void GXInitLightPos(GXLightObj* lt_obj, f32 x, f32 y, f32 z)`.
  - Writes light-object position fields only (`lpos[0..2] = x,y,z`).
  - Does not load hardware registers; loading is done by `GXLoadLightObjImm/Indx`.

## libPorpoise Implementation

- Public API declaration: `include/dolphin/gx/GXLighting.h`
- Runtime implementation: `src/gx/pc_gx.c` (`GXInitLightPos`)
- Behavior:
  - Stores position directly into internal light object fields (`px/py/pz = x/y/z`).
  - Calls `pc_gx_lightobj_sanitize` before write to guard invalid/uninitialized light data on PC.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: typed `GXLightObj*`.
  - Porpoise: public header is typed `GXLightObj*`; runtime C definition uses `void*` ABI-equivalent pointer internally.
- Behavioral parity:
  - SDK: set light position in object memory only.
  - Porpoise: same position write semantics.
- Known divergence:
  - Porpoise performs a sanitize step (fail-soft defaulting) before position write; SDK path is a straight write with no sanitize helper.

## Validation Checklist

- [x] GX demo coverage checked
- [x] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- Manual confirms view-space expectation for light position and no direct register loads.
- Source parity checked against `reference/gx/GXLight.c` (`obj->lpos[0..2] = x/y/z`).
