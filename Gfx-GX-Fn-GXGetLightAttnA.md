# GXGetLightAttnA

- Category: `Lighting`
- Matrix Status: `Implemented`
- Matrix Notes: Verified angular attenuation getter reads `a0/a1/a2` from light object state.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Lighting/GXGetLightAttnA.html`
- Reference source: `reference/gx/GXLight.c` (`GXGetLightAttnA`)
- SDK behavior:
  - Signature: `void GXGetLightAttnA(const GXLightObj* lt_obj, f32* a0, f32* a1, f32* a2)`.
  - Reads angular attenuation coefficients (`a[0..2]`) from the provided light object.
  - Getter only; no GX/XF register writes.
  - SDK debug path validates input assumptions, then writes all three outputs.

## libPorpoise Implementation

- Public API declaration: `include/dolphin/gx/GXGet.h`
- Runtime implementation: `src/gx/pc_gx.c` (`GXGetLightAttnA`)
- Behavior:
  - Casts light object to internal layout and returns `a0/a1/a2`.
  - Performs per-output null checks (`a0/a1/a2`) before writing.
  - Does not mutate GX renderer state.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: `const GXLightObj*` input.
  - Porpoise header: `GXLightObj*` input (non-const), but behavior is read-only.
- Behavioral parity:
  - SDK: returns angular attenuation coefficients from light object storage.
  - Porpoise: same coefficient mapping (`a0/a1/a2`).
- Known divergence:
  - SDK-style code assumes non-null outputs; Porpoise fail-soft allows null output pointers (skips those writes).
  - SDK debug path asserts on invalid inputs; Porpoise does not assert in this getter path.

## Validation Checklist

- [x] GX demo coverage checked
- [x] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- Reference implementation writes all three outputs directly from `obj->a[0..2]`.
- Porpoise mapping is direct and consistent with light-object layout used by the corresponding init/load paths.
