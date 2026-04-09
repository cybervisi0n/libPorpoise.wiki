# GXSetScissorBoxOffset (HW2)

- Category: `Clipping and Culling`
- Matrix Status: `Partial`
- Matrix Notes: Offset is applied to viewport/scissor, quantized to even pixels per docs, and state-change ordering now flushes pending geometry before applying new offsets.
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

- Docs checked against `reference/man/gfx/gx/Culling/GXSetScissorBoxOffset.html` and SDK source in `reference/gx/GXTransform.c`.
- SDK behavior:
  - Accepts signed offsets, converts into hardware 2x2 region coordinates (effectively half-resolution fields).
  - Offset semantics require even pixel granularity.
- Runtime behavior in `src/gx/pc_gx.c`:
  - Enforces even offsets via bit-clear (`& ~1`), stores offset, and reapplies viewport/scissor transforms.
  - Added `pc_gx_flush_if_begin_complete()` before offset change to preserve draw/state ordering parity.
- Known divergence:
  - Hardware register packing/domain assertions are not emulated bit-for-bit; backend applies practical screen-space offset transform.
