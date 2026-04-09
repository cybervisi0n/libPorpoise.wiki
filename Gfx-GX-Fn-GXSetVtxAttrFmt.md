# GXSetVtxAttrFmt

- Category: `Geometry and Vertex`
- Matrix Status: `Implemented`
- Matrix Notes: SDK parity pass done: VAT attr filtering, NRM/NBT shared semantics, and list/getter behavior now match Dolphin `GXAttr.c`.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `E:/GPT5/Porpoise_SDK/libPorpoise/reference/man/gfx/gx/Geometry/GXSetVtxAttrFmt.html`
- Related pages:
  - `E:/GPT5/Porpoise_SDK/libPorpoise/reference/man/gfx/gx/Geometry/GXSetVtxAttrFmtv.html`
  - `E:/GPT5/Porpoise_SDK/libPorpoise/reference/man/gfx/gx/Geometry/GXGetVtxAttrFmtv.html`
- SDK source parity check area: `E:/GPT5/ACGC-PC-Port-Debug-Stuff/src/static/dolphin/gx/GXAttr.c`
- Notes:
  - [x] SDK signature is typed: `void GXSetVtxAttrFmt(GXVtxFmt, GXAttr, GXCompCnt, GXCompType, u8)`.
  - [x] `GXSetVtxAttrFmtv` takes `const GXVtxAttrFmtList*` and iterates to `GX_VA_NULL`.
  - [x] VAT updates are only meaningful for `GX_VA_POS`, `GX_VA_NRM/GX_VA_NBT`, `GX_VA_CLR0-1`, `GX_VA_TEX0-7`.
  - [x] `GX_VA_NRM` and `GX_VA_NBT` share VAT type/frac storage (and effective count encoding).
  - [x] `GXGetVtxAttrFmtv` iterates attributes from `GX_VA_POS` to `< GX_VA_MAX_ATTR`, then appends `GX_VA_NULL`.

## libPorpoise Implementation

- Runtime implementation area: `E:/GPT5/Porpoise_SDK/libPorpoise/src/gx/pc_gx.c`
- Public API surface: `E:/GPT5/Porpoise_SDK/libPorpoise/include/dolphin/gx/GXGeometry.h`
- Notes:
  - [x] `GXSetVtxAttrFmt` now uses SDK-typed params (was generic `u32`).
  - [x] `GXSetVtxAttrFmtv` now uses `const GXVtxAttrFmtList*` and SDK-style list iteration.
  - [x] Non-VAT attrs (like matrix-array attrs) are no longer written into VAT slots.
  - [x] NRM/NBT now share type+frac storage semantics in the backend state.
  - [x] Color/normal `frac` handling matches SDK-visible behavior (`frac` effectively 0 for those paths).
  - [x] `GXGetVtxAttrFmt` default branch now mirrors SDK fallback (`GX_TEX_ST`, `GX_RGB565`, `0`).
  - [x] `GXGetVtxAttrFmtv` now enumerates full SDK attr range (`GX_VA_POS .. GX_VA_MAX_ATTR-1`) + terminator.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: `GXSetVtxAttrFmt(...), GXSetVtxAttrFmtv(..., const GXVtxAttrFmtList*)`
  - Porpoise: now matches SDK-typed signatures.
- Behavioral parity:
  - SDK: VAT updates only for geometry/color/tex attrs; NRM/NBT share VAT encoding; getter/list variants use SDK defaults/ranges.
  - Porpoise: now mirrors these semantics for set/list/get paths.
- Known divergence:
  - SDK uses assert-style guards (`CHECK_GXBEGIN`/`ASSERTMSGLINE`) whereas PC backend uses fail-soft early returns on invalid params.

## Validation Checklist

- [ ] GX demo coverage checked
- [ ] Pikmin usage path checked
- [x] Matrix status updated for this function family
- [x] Notes updated with concrete file/function references

## Working Notes

- Manual reminder: fixed-point `frac` for normal attributes is implied by type (`S8=6`, `S16=14`) and not carried as an explicit VAT fraction field.
