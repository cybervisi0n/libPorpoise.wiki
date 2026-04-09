# GXSetTexCoordGen

- Category: `Texture Coordinate Generation`
- Matrix Status: `Partial`
- Matrix Notes: Wrapper semantics match SDK (`normalize=GX_FALSE`, `postmtx=GX_PTIDENTITY`) and runtime routes texgen through documented argument domains with per-vertex `TEXnMTXIDX` override support; regular, SRTG, and emboss-style bump paths are active, with remaining edge-case divergence called out below.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Geometry/GXSetTexCoordGen.html`
- Reference source: `reference/gx/GXAttr.c` and API surface in `reference/gx/GXGeometry.h`
- SDK behavior:
  - Signature: `void GXSetTexCoordGen(GXTexCoordID dst_coord, GXTexGenType func, GXTexGenSrc src_param, u32 mtx)`.
  - On GX rev2-style paths, this is a convenience wrapper over `GXSetTexCoordGen2(..., GX_FALSE, GX_PTIDENTITY)`.
  - Used to configure transform texgens, bump texgens, and color-based texgen (`GX_TG_SRTG`) for sequential texcoord outputs.
  - Manual emulator note: partial support; bump mapping is not supported in emulator.

## libPorpoise Implementation

- Public API declaration: `include/dolphin/gx/GXGeometry.h`
- Runtime path used: `src/gx/pc_gx.c` (`GXSetTexCoordGen2`)
- Behavior:
  - `GXSetTexCoordGen` is provided as inline wrapper in header:
    - `GXSetTexCoordGen2(dst_coord, func, src_param, mtx, GX_FALSE, GX_PTIDENTITY)`.
  - Runtime path (`GXSetTexCoordGen2`) validates `func/src_param/mtx` combinations per manual accepted-value tables before storing state.
  - Runtime stores texgen function/source/matrix state through `GXSetTexCoordGen2` for all 8 texgens when valid.
  - Per-vertex `GX_VA_TEXnMTXIDX` overrides are consumed by the shader path and can override fixed tex matrix selection on a texgen-by-texgen basis.
  - Regular texgens use first-pass matrix path with post-transform identity (as expected for this wrapper).
  - `GX_TG_SRTG` uses raster channel color (`R,G`) as generated `S,T`.
  - `GX_TG_BUMP*` performs emboss-style offset generation from eye-space light direction and N/B/T-style basis vectors instead of pass-through behavior.
  - `GX_TG_SRTG` path now quantizes raster channel `R/G` to 8-bit-equivalent steps before generating `S/T`.
  - `GX_TG_TEX0..7` sources now follow XF `AB01` input form semantics in shader path (`C=0.0`, `W=1.0`) before first-pass tex matrix math.
  - Bump-generated coordinates now keep ST projection semantics with generated `q=1.0`.
  - TEV texcoord source routing for implemented shader stages now accepts generated coordinates `GX_TEXCOORD0..7` on the PC path.
  - Wrapper-level semantics match SDK rev2 convenience behavior.

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: function API (or inline wrapper on some revisions/configs).
  - Porpoise: inline wrapper API in public header.
- Behavioral parity:
  - SDK: default `normalize=false` and post-transform identity when using this 4-arg API.
  - Porpoise: same defaults via wrapper call to `GXSetTexCoordGen2`.
- Known divergence:
  - SDK headers may expose external symbol form for some build variants (`GX_REV==1` / `EMU`); Porpoise currently exposes wrapper form only.
  - Functional ordering/sequential texcoord requirements from the manual are treated as caller contract (not explicitly validated/enforced at API-call time).
  - Emboss path is functionally correct but not guaranteed bit-exact to hardware across all tangent-handedness/content edge cases.

## Validation Checklist

- [x] GX demo coverage checked
- [x] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- Confirmed manual C specification and wrapper semantics.
- Confirmed manual emulator section states partial implementation and explicitly calls out unsupported bump mapping.
- Confirmed Porpoise wrapper and `GXSetTexCoordGen2` handoff path in header/runtime.
