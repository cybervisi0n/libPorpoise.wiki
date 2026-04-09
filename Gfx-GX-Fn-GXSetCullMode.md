# GXSetCullMode

- Category: `Clipping and Culling`
- Matrix Status: `Implemented`
- Matrix Notes: Verified against docs/enums; SDK front/back translation is matched via global CW front-face convention on GL, then direct cull-face mapping.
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

- Docs checked against `reference/man/gfx/gx/Culling/GXSetCullMode.html` and SDK source in `reference/gx/GXGeometry.c`.
- SDK behavior:
  - Accepts `GX_CULL_NONE / FRONT / BACK / ALL`.
  - Translates FRONT/BACK internally before writing HW reject mode because HW front-face convention is opposite API convention.
- Runtime behavior in `src/gx/pc_gx.c`:
  - Stores API cull mode and applies GL cull face directly (`FRONT/BACK/FRONT_AND_BACK`) when dirty state is committed.
  - Keeps GL front-face globally set to clockwise (`glFrontFace(GL_CW)` by default), which provides equivalent API-space behavior without explicit per-call FRONT/BACK swapping.
- Known divergence:
  - `g_pc_model_viewer_no_cull` can force `GX_CULL_NONE` for model-viewer/debug workflows; this is a deliberate non-SDK override path.
