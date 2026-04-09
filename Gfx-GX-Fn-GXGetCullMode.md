# GXGetCullMode

- Category: `Clipping and Culling`
- Matrix Status: `Implemented`
- Matrix Notes: Verified getter returns current API-space culling mode and now follows SDK-style strict output-pointer contract.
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

- Docs checked against `reference/man/gfx/gx/Culling/GXGetCullMode.html` and SDK source in `reference/gx/GXGeometry.c`.
- SDK behavior:
  - Requires valid output pointer (`mode`) and reports current API-facing cull mode.
  - Internally translates hardware reject-enum back to API enum when reading.
- Runtime parity update in `src/gx/pc_gx.c`:
  - Removed fail-soft null guard from `GXGetCullMode` to match strict SDK pointer contract.
  - Returns tracked API-space cull mode directly (runtime stores API mode when set).
