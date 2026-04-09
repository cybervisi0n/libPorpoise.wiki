# GXEnd

- Category: `Geometry and Vertex`
- Matrix Status: `Implemented`
- Matrix Notes: SDK/manual parity reviewed: API/signature correct; PC backend commits pending vertex + flushes batch on end.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `E:/GPT5/Porpoise_SDK/libPorpoise/reference/man/gfx/gx/Geometry/GXEnd.html`
- Related page: `E:/GPT5/Porpoise_SDK/libPorpoise/reference/man/gfx/gx/Geometry/GXBegin.html`
- SDK source parity check area: `E:/GPT5/ACGC-PC-Port-Debug-Stuff/src/static/dolphin/gx`
- Notes:
  - [x] Signature/prototype is `void GXEnd(void)`.
  - [x] Manual notes release GX libraries inline this as a null function.
  - [x] Manual notes debug GX may use it for begin/end misuse checks.
  - [x] Every `GXBegin` requires a corresponding `GXEnd`.

## libPorpoise Implementation

- Runtime implementation area: `E:/GPT5/Porpoise_SDK/libPorpoise/src/gx/pc_gx.c`
- Public API surface: `E:/GPT5/Porpoise_SDK/libPorpoise/include/dolphin/gx/GXVert.h`
- Notes:
  - [x] API signature matches SDK (`void GXEnd(void)`).
  - [x] Runtime implementation delegates to `pc_gx_commit_pending_and_flush()`.
  - [x] Helper no-ops cleanly when not inside `GXBegin`, and commits+flushes when active.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: `void GXEnd(void)`
  - Porpoise: `void GXEnd(void)` (matching)
- Behavioral parity:
  - SDK manual: often null inline in non-debug lib, debug lib may validate misuse.
  - Porpoise: explicit end-of-batch commit+flush to guarantee rendering backend receives finalized primitive data.
- Known divergence:
  - PC backend performs real runtime work at `GXEnd` (flush), whereas retail SDK commonly inlines a no-op.

## Validation Checklist

- [ ] GX demo coverage checked
- [ ] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- Runtime function location: `GXEnd` in `E:/GPT5/Porpoise_SDK/libPorpoise/src/gx/pc_gx.c`.
