# Gfx - GX API Matrix

Function-by-function tracking list for libPorpoise GX coverage.

Legend:
- Status: `Untriaged` / `Implemented` / `Partial` / `Stub` / `Missing`
- Check the box when status + notes are verified against behavior and tests.


## Geometry and Vertex
- [x] `GXSetVtxDesc` - Status: Implemented - Notes: SDK parity pass done: typed signature alignment and NRM/NBT mutual exclusion now match Dolphin `GXAttr.c`.
- [x] `GXSetVtxDescv` - Status: Implemented - Notes: SDK/manual parity pass done: iterates `{attr,type}` list to `GX_VA_NULL` and applies per-entry `GXSetVtxDesc` semantics.
- [x] `GXClearVtxDesc` - Status: Implemented - Notes: SDK parity pass done: clear now restores default `GX_VA_POS = GX_DIRECT` (instead of all NONE).
- [x] `GXSetVtxAttrFmt` - Status: Implemented - Notes: SDK parity pass done: typed signature, VAT-only attr handling, and NRM/NBT shared VAT semantics (type/frac sharing + count behavior).
- [x] `GXSetVtxAttrFmtv` - Status: Implemented - Notes: SDK parity pass done: typed `const GXVtxAttrFmtList*`, iterates to `GX_VA_NULL`, applies per-entry `GXSetVtxAttrFmt` semantics.
- [x] `GXSetArray` - Status: Implemented - Notes: SDK parity pass done: typed signature, `GX_VA_NBT -> GX_VA_NRM` aliasing, and attr-domain guard (`GX_VA_POS .. GX_LIGHT_ARRAY`).
- [x] `GXBegin` - Status: Implemented - Notes: SDK parity pass done: typed signature, explicit primitive/vtxfmt fail-soft guards, and documented max-count handling (`nverts==0 -> 65536`).
- [x] `GXEnd` - Status: Implemented - Notes: SDK/manual parity reviewed: typed API matches; PC backend finalizes pending vertex data by commit+flush on end.
- [x] `GXMatrixIndex1u8` - Status: Partial - Notes: SDK/manual parity reviewed for `1u8/1x8`; PN row-index mapping is implemented (`index/3`) and now updates pending vertex matrix index, but full texture-matrix-index attribute handling remains incomplete.
- [x] `GXPosition[n][t]` - Status: Implemented - Notes: SDK/manual parity reviewed: direct+indexed variants align with descriptor/VAT usage; integer direct/indexed paths apply POS `frac` inverse-quantization.
- [x] `GXNormal[n][t]` - Status: Partial - Notes: SDK/manual parity reviewed for direct+indexed NRM path (S8/S16 implied scaling verified). Added direct-NBT phase handling to retain primary normal; full NBT/NBT3 vector fidelity remains incomplete.
- [x] `GXColor[n][t]` - Status: Partial - Notes: SDK/manual parity reviewed: direct/indexed packed decode verified; color writes now route by descriptor/call-order across `CLR0/CLR1`, and shader path consumes per-vertex `color1` for channel1 sources.
- [x] `GXTexCoord[n][t]` - Status: Implemented - Notes: Verified descriptor-ordered TEX0..TEX7 routing for immediate direct/indexed family, per-attribute fixed-point scaling, and per-vertex phase reset.
- [x] `GXSetLineWidth` - Status: Partial - Notes: Width units corrected to GX 1/6-pixel semantics and state is tracked; textured line offset behavior is not rasterized.
- [x] `GXSetPointSize` - Status: Partial - Notes: Size units corrected to GX 1/6-pixel semantics and state is tracked; textured point offset behavior is not rasterized.
- [x] `GXEnableTexOffsets` - Status: Partial - Notes: Enable bits are stored per texcoord for line/point paths, but offset effect is not yet applied during primitive expansion/rasterization.
- [x] `GXInvalidateVtxCache` - Status: Implemented - Notes: Implemented as backend no-op (expected on modern GL path).
- [x] `GXGetVtxDesc` - Status: Implemented - Notes: Returns current descriptor type per attribute.
- [x] `GXGetVtxDescv` - Status: Implemented - Notes: Returns full descriptor snapshot in SDK order (`GX_VA_PNMTXIDX..GX_VA_TEX7`, then `GX_VA_NBT`) and terminates with `GX_VA_NULL`.
- [x] `GXGetVtxAttrFmt` - Status: Implemented - Notes: SDK parity pass done: NRM/NBT implied frac (`S8->6`, `S16->14`) and default fallback branch (`cnt=1`, `type=GX_U8`, `frac=0`).
- [x] `GXGetVtxAttrFmtv` - Status: Implemented - Notes: SDK parity pass done: iterates `GX_VA_POS .. GX_VA_TEX7` and appends `GX_VA_NULL`.
- [x] `GXGetArray` - Status: Implemented - Notes: Returns base/stride for SDK-style array attrs (`GX_VA_POS..GX_LIGHT_ARRAY`) with `GX_VA_NBT -> GX_VA_NRM` aliasing.
- [x] `GXGetLineWidth` - Status: Implemented - Notes: Returns tracked GX line width and texture-offset enum.
- [x] `GXGetPointSize` - Status: Implemented - Notes: Returns tracked GX point size and texture-offset enum.

## Display List
- [x] `GXBeginDisplayList` - Status: Implemented - Notes: Verified ACPC backend behavior against docs: recording mode start, nested-call guard, and 32-byte alignment/size validation for list buffer.
- [x] `GXEndDisplayList` - Status: Implemented - Notes: Verified docs behavior: returns padded 32-byte size with `GX_NOP` tail, returns `0` on overflow/error path, restores normal submission, and now explicitly flushes on end.
- [x] `GXCallDisplayList` - Status: Partial - Notes: Verified required 32-byte alignment/length checks and non-nested guard; execution path supports recorded custom ops plus a substantial raw-command decode path, but not the full hardware command space.

## Transformation and Matrix
- [x] `GXSetProjection` - Status: Implemented - Notes: Verified doc layout semantics: only p0-p5 are consumed and reconstructed per `GX_PERSPECTIVE` / `GX_ORTHOGRAPHIC`.
- [x] `GXProject` - Status: Implemented - Notes: Verified modelview+projection+viewport projection math using `GXGetProjectionv` and `GXGetViewportv` parameter formats.
- [x] `GXLoadPosMtxImm` - Status: Implemented - Notes: Verified 3x4 row-major load into PN matrix slot; tightened to documented `GXPosNrmMtx` IDs.
- [x] `GXLoadPosMtxIndx` - Status: Implemented - Notes: Verified indexed 3x4 load from `GX_POS_MTX_ARRAY` with documented default stride behavior.
- [x] `GXLoadNrmMtxImm` - Status: Implemented - Notes: Verified 3x4 input path loads only upper-left 3x3 (translation ignored), with `GXPosNrmMtx` ID validation.
- [x] `GXLoadNrmMtxImm3x3` - Status: Implemented - Notes: Added missing API and verified direct 3x3 normal-matrix load path.
- [x] `GXLoadNrmMtxIndx3x3` - Status: Implemented - Notes: Verified indexed 3x3 load from `GX_NRM_MTX_ARRAY`; removed non-doc fallback from position-matrix array.
- [x] `GXSetCurrentMtx` - Status: Implemented - Notes: Verified current PN matrix selection with documented `GXPosNrmMtx` validation.
- [x] `GXLoadTexMtxImm` - Status: Partial - Notes: Verified first-pass texture matrix load and corrected `GX_MTX2x4` vs `GX_MTX3x4` size handling; HW2 post-transform (`GX_PTTEXMTX*`) path remains unimplemented.
- [x] `GXLoadTexMtxIndx` - Status: Partial - Notes: Verified indexed texture-matrix load from `GX_TEX_MTX_ARRAY`; default stride now respects 2x4 vs 3x4; HW2 post-transform path remains unimplemented.
- [x] `GXSetViewport` - Status: Implemented - Notes: Verified viewport/depth-range storage and GL viewport application in GX top-left coordinate convention.
- [x] `GXSetViewportJitter` - Status: Implemented - Notes: SDK parity pass done: applies documented jitter rule (`VI_FIELD_BELOW` shifts top by `-0.5f`) before normal viewport update.
- [x] `GXSetViewportv` - Status: Implemented - Notes: SDK parity pass done: direct `vp[0..5]` forward into `GXSetViewport(...)` with no `NULL` guard.
- [x] `GXGetProjectionv` - Status: Implemented - Notes: SDK parity pass done: verified projection vector layout (`type`, then p0-p5) and strict pointer contract (no fail-soft `NULL` return).
- [x] `GXGetViewportv` - Status: Implemented - Notes: SDK parity pass done: verified `vp[0..5]` layout/order and strict pointer contract (no fail-soft `NULL` return).

## Clipping and Culling
- [x] `GXSetScissor` - Status: Implemented - Notes: SDK parity pass done: top-left screen-space scissor mapping verified; pending vertices are flushed before scissor-state changes to preserve GX state ordering.
- [x] `GXSetCullMode` - Status: Implemented - Notes: SDK parity pass done: API-space cull behavior matches by combining CW front-face convention with direct GL cull-face mapping (equivalent to SDK FRONT/BACK translation).
- [x] `GXSetClipMode` - Status: Partial - Notes: SDK parity pass done for API domain/state tracking; backend intentionally keeps standard clipping and does not fully emulate GX clip-disable behavior.
- [x] `GXSetCoPlanar` - Status: Partial - Notes: SDK parity pass done for API/state behavior; backend uses polygon-offset approximation and does not fully emulate hardware reference-plane freeze semantics.
- [x] `GXSetScissorBoxOffset (HW2)` - Status: Partial - Notes: SDK parity pass done for even-offset quantization and state ordering (flush before offset apply); HW register packing/domain asserts remain approximate on PC backend.
- [x] `GXGetScissor` - Status: Implemented - Notes: SDK parity pass done: returns current screen-space scissor rectangle values and now follows strict output-pointer contract.
- [x] `GXGetCullMode` - Status: Implemented - Notes: SDK parity pass done: returns current API-space culling mode and now follows strict output-pointer contract.

## Lighting
- [x] `GXInitLightAttn` - Status: Implemented - Notes: SDK parity pass done: direct write-through of angular (`a0..a2`) and distance (`k0..k2`) attenuation coefficients in light object storage.
- [x] `GXInitLightAttnA` - Status: Implemented - Notes: SDK parity pass done: updates only angular attenuation coefficients (`a0..a2`) and preserves distance terms (`k0..k2`).
- [x] `GXInitLightAttnK` - Status: Implemented - Notes: SDK parity pass done: updates only distance attenuation coefficients (`k0..k2`) and preserves angular terms (`a0..a2`).
- [x] `GXInitLightSpot` - Status: Implemented - Notes: SDK parity pass done: invalid-cutoff fallback (`GX_SP_OFF`) and all `GX_SP_*` coefficient formulas match SDK behavior.
- [x] `GXInitLightDistAttn` - Status: Implemented - Notes: SDK parity pass done: invalid reference inputs force `GX_DA_OFF`, and all `GX_DA_*` distance-attenuation formulas match SDK behavior.
- [x] `GXInitLightShininess` - Status: Implemented - Notes: Official macro API; added SDK-compatible macro mapping to `GXInitLightAttn`.
- [x] `GXInitLightPos` - Status: Implemented - Notes: Verified light position vector write.
- [x] `GXInitLightPosv` - Status: Implemented - Notes: Official macro API; added SDK-compatible vector macro wrapper.
- [x] `GXInitLightDir` - Status: Implemented - Notes: Verified GX sign convention (stores negated direction for HW-facing vector).
- [x] `GXInitLightDirv` - Status: Implemented - Notes: Official macro API; added SDK-compatible vector macro wrapper.
- [x] `GXInitSpecularDir` - Status: Implemented - Notes: Verified half-vector setup and effectively-infinite light position behavior.
- [x] `GXInitSpecularDirv` - Status: Implemented - Notes: Official macro API; added SDK-compatible vector macro wrapper.
- [x] `GXInitSpecularDirHA` - Status: Implemented - Notes: Verified user-provided half-angle setup and infinite-position behavior.
- [x] `GXInitSpecularDirHAv` - Status: Implemented - Notes: Official macro API; added SDK-compatible dual-vector macro wrapper.
- [x] `GXInitLightColor` - Status: Implemented - Notes: Verified color storage/packing in light object.
- [x] `GXLoadLightObjImm` - Status: Implemented - Notes: Verified immediate light-object load into selected hardware light slot/state.
- [x] `GXLoadLightObjIndx` - Status: Partial - Notes: Added indexed load via `GXSetArray(GX_LIGHT_ARRAY, ...)` source; cache-coherency/hardware fetch semantics are approximated on PC.
- [x] `GXSetChanAmbColor` - Status: Implemented - Notes: Verified channel ambient color updates including packed `GX_COLOR0A0`/`GX_COLOR1A1` handling.
- [x] `GXSetChanMatColor` - Status: Implemented - Notes: Verified channel material color updates including packed `GX_COLOR0A0`/`GX_COLOR1A1` handling.
- [x] `GXSetChanCtrl` - Status: Implemented - Notes: Verified channel control state (enable/src/mask/diffuse/attenuation) update path.
- [x] `GXSetNumChans` - Status: Implemented - Notes: Verified SDK range (`0..2`) semantics and added fail-soft clamp for out-of-range values.
- [x] `GXGetLightAttnA` - Status: Implemented - Notes: Verified angular attenuation getter output.
- [x] `GXGetLightAttnK` - Status: Implemented - Notes: Verified distance attenuation getter reads `k0/k1/k2` from light object state.
- [x] `GXGetLightPos` - Status: Implemented - Notes: Verified light position getter returns `x/y/z` directly from light object state.
- [x] `GXGetLightPosv` - Status: Implemented - Notes: Verified macro-only API forwarding to `GXGetLightPos` with vector component pointers.
- [x] `GXGetLightDir` - Status: Implemented - Notes: Verified direction getter returns API-space direction (negated stored vector).
- [x] `GXGetLightDirv` - Status: Implemented - Notes: Verified macro-only API forwarding to `GXGetLightDir` with vector component pointers.
- [x] `GXGetLightColor` - Status: Implemented - Notes: Verified light color getter returns RGBA channels from light object state.

## Texture Coordinate Generation
- [x] `GXSetTexCoordGen` - Status: Partial - Notes: Verified 4-arg SDK wrapper semantics (`GX_FALSE` + `GX_PTIDENTITY` via `GXSetTexCoordGen2`), accepted-domain validation, per-vertex `TEXnMTXIDX` override path, and active SRTG/emboss texgen behavior; remaining gaps are non-bit-exact emboss edge cases and unenforced manual ordering constraints.
- [ ] `GXSetNumTexGens` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [x] `GXSetTexCoordGen2 (HW2)` - Status: Partial - Notes: Implemented normalize/postmtx handling for regular texgens (shader plumb-through, 8-texgen uniform upload, and documented MTX2x4 fast-path normalize suppression), plus active SRTG/emboss paths; remaining gaps are non-bit-exact emboss edge cases, partial `Qt'` special-case fidelity, and unenforced manual ordering constraints.
- [ ] `GXSetTexCoordScaleManually` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTexCoordCylWrap` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Texture
- [x] `GXInitTexObj` - Status: Implemented - Notes: Verified against docs signature/behavior; initializes image pointer, dimensions/format, wrap and mip flags on both backends.
- [x] `GXInitTexObjCI` - Status: Implemented - Notes: Verified CI initialization path and TLUT name wiring for indexed formats.
- [x] `GXInitTexObjLOD` - Status: Partial - Notes: LOD/filter state is stored, but behavior matches docs emulator caveat: some parameters (lod bias/clamp/edge/aniso) are not fully effective.
- [x] `GXInitTexObjUserData` - Status: Implemented - Notes: Added missing API symbol and storage path; attaches user pointer to texture object (getter tracked separately).
- [x] `GXLoadTexObj` - Status: Partial - Notes: Verified object-to-texmap load path; backend behavior is functional but still has approximation limits (format/LOD details differ from HW in edge cases).
- [x] `GXInitTlutObj` - Status: Implemented - Notes: Verified TLUT object initialization (pointer/format/entry-count path).
- [x] `GXLoadTlut` - Status: Implemented - Notes: Verified TLUT load/state binding by TLUT ID.
- [x] `GXInitTexCacheRegion` - Status: Partial - Notes: Added region initialization/state storage; TMEM cache semantics are approximated on PC backend.
- [x] `GXInitTexPreLoadRegion` - Status: Partial - Notes: Added missing API symbol and region state initialization; preload/TMEM behavior remains emulated/approximate.
- [x] `GXInitTlutRegion` - Status: Partial - Notes: Region initialization implemented with stored metadata; consistent with docs emulator note that TMEM-location semantics are only partially represented.
- [x] `GXInvalidateTexRegion` - Status: Stub - Notes: Present on both backends; currently no-op/incomplete behavior (docs emulator note says not fully correct).
- [x] `GXInvalidateTexAll` - Status: Implemented - Notes: Present and intentionally no-op on PC backend (no real TMEM cache to invalidate).
- [x] `GXSetTexRegionCallBack` - Status: Partial - Notes: Added compatibility alias + callback registration/return-old behavior; `NULL` restores default callback and callback is invoked from `GXLoadTexObj`, but TMEM region policy is approximated on PC backend.
- [x] `GXSetTlutRegionCallBack` - Status: Partial - Notes: Implemented callback registration/return-old behavior with default fallback; callback is invoked from TLUT/CI load paths, while TMEM region semantics remain approximate.
- [x] `GXPreLoadEntireTexture` - Status: Partial - Notes: Implemented API with PC approximation (ensures texture upload); true TMEM preloading is not emulated.
- [x] `GXLoadTexObjPreLoaded` - Status: Partial - Notes: Implemented API and explicit-region load path with callback bypass behavior; underlying preload semantics remain approximated.
- [x] `GXGetTexObjData` - Status: Implemented - Notes: Getter returns texture image pointer from object state.
- [x] `GXGetTexObjWidth` - Status: Implemented - Notes: Getter returns texture width from object state.
- [x] `GXGetTexObjHeight` - Status: Implemented - Notes: Getter returns texture height from object state.
- [x] `GXGetTexObjFmt` - Status: Implemented - Notes: Getter returns texture format.
- [x] `GXGetTexObjWrapS` - Status: Implemented - Notes: Getter returns S wrap mode.
- [x] `GXGetTexObjWrapT` - Status: Implemented - Notes: Getter returns T wrap mode.
- [x] `GXGetTexObjMipMap` - Status: Implemented - Notes: Getter returns mipmap enable flag.
- [x] `GXGetTexObjUserData` - Status: Implemented - Notes: Implemented user-data retrieval for pointers set via `GXInitTexObjUserData`.
- [x] `GXGetTexObjAll` - Status: Implemented - Notes: Implemented full texture-object aggregate getter (`data/size/format/wrap/mipmap`).
- [x] `GXGetTlutObjData` - Status: Implemented - Notes: Getter returns TLUT data pointer.
- [x] `GXGetTlutObjFmt` - Status: Implemented - Notes: Getter returns TLUT format.
- [x] `GXGetTlutObjNumEntries` - Status: Implemented - Notes: Getter returns TLUT entry count.
- [x] `GXGetTlutObjAll` - Status: Implemented - Notes: Implemented aggregate TLUT getter (`lut/fmt/n_entries`).
- [x] `GXGetTexBufferSize` - Status: Implemented - Notes: Implemented size calculator following GX tile/block sizing rules (including mip chain accumulation).

## Texture Environment
- [x] `GXSetTevOp` - Status: Implemented - Notes: Implemented helper wiring for `MODULATE/DECAL/BLEND/REPLACE/PASSCLR`; stage 0 uses raster color/alpha and later stages use `CPREV/APREV` per GX docs.
- [x] `GXSetTevColorIn` - Status: Implemented - Notes: Implemented with typed TEV color args and per-stage state updates.
- [x] `GXSetTevAlphaIn` - Status: Implemented - Notes: Implemented with typed TEV alpha args and per-stage state updates.
- [x] `GXSetTevColorOp` - Status: Implemented - Notes: Implemented add/sub/compare op state, bias, scale, clamp-enable, and output register selection.
- [x] `GXSetTevAlphaOp` - Status: Implemented - Notes: Implemented alpha combiner op/bias/scale/clamp-enable/output configuration.
- [x] `GXSetTevColor` - Status: Implemented - Notes: Implemented typed register-color upload (`GXColor`) for TEV color registers.
- [x] `GXSetTevColorS10` - Status: Implemented - Notes: Implemented signed color register upload path (`GXColorS10`) with normalized storage in backend state.
- [x] `GXSetTevClampMode (HW1)` - Status: Partial - Notes: API/symbol implemented and tracked per stage; HW1 nonlinear clamp modes are not fully emulated on HW2-style backend.
- [x] `GXSetAlphaCompare` - Status: Implemented - Notes: Implemented dual compare + logical combine state (`comp0/ref0 op comp1/ref1`).
- [x] `GXSetTevKColorSel (HW2)` - Status: Implemented - Notes: Implemented per-stage K-color selector state.
- [x] `GXSetTevKAlphaSel (HW2)` - Status: Implemented - Notes: Implemented per-stage K-alpha selector state.
- [x] `GXSetTevKColor (HW2)` - Status: Implemented - Notes: Implemented typed konst-color register upload (`GXColor`).
- [x] `GXSetTevSwapMode (HW2)` - Status: Implemented - Notes: Implemented per-stage raster/texture swap selector state.
- [x] `GXSetTevSwapModeTable (HW2)` - Status: Implemented - Notes: Implemented swap-table channel routing for all four swap tables.
- [x] `GXSetTevOrder` - Status: Implemented - Notes: Implemented stage texture-coordinate/map/channel routing, including `GX_*_NULL` paths used by SDK demos.
- [x] `GXSetZTexture` - Status: Partial - Notes: Implemented z-texture op/fmt/bias state and shader hook-up; format-specific hardware behavior is approximated.
- [x] `GXSetNumTevStages` - Status: Partial - Notes: Implemented with GX API clamping and backend stage count update; current PC backend caps active stages to `PC_GX_MAX_TEV_STAGES` (4), not full hardware 16.

## Indirect Texturing
- [x] `GXSetNumIndStages` - Status: Implemented - Notes: Implemented with range clamp to 0..4 indirect stages.
- [x] `GXSetIndTexOrder` - Status: Implemented - Notes: Implemented indirect-stage mapping to texcoord/texmap selectors.
- [x] `GXSetIndTexCoordScale` - Status: Implemented - Notes: Implemented per-indirect-stage S/T scale selector programming.
- [x] `GXSetIndTexMtx` - Status: Implemented - Notes: Implemented matrix-slot decode (`ITM_0..2`, `ITM_S*`, `ITM_T*`) and 2x3 matrix + scale upload.
- [x] `GXSetTevIndWarp` - Status: Implemented - Notes: Implemented convenience wrapper over `GXSetTevIndirect` (signed-offset and replace/wrap mapping per docs).
- [x] `GXSetTevIndTile` - Status: Partial - Notes: Implemented helper path (tile-size wrap decode, implicit matrix setup, indirect config); unsupported tile sizes currently fall back to `GX_ITW_OFF`.
- [x] `GXSetTevIndBumpST` - Status: Implemented - Notes: Implemented 3-stage EMBM helper sequence (`S*`, `T*`, then feedback stage).
- [x] `GXSetTevIndRepeat` - Status: Implemented - Notes: Implemented feedback helper via `addPrev=TRUE` + wrap0 direct path.
- [x] `GXSetTevIndBumpXYZ` - Status: Implemented - Notes: Implemented EMBM `dX/dY/dZ` helper as signed warp (`GX_ITB_STU`).
- [x] `GXSetTevIndirect` - Status: Partial - Notes: Full API/state wiring implemented; final HW-accurate behavior remains approximated by the PC shader backend.
- [x] `GXSetTevDirect` - Status: Implemented - Notes: Implemented convenience “disable indirect for stage” setup (`ITM_OFF`, wrap off, no feedback/LOD mods).

## Pixel Processing
- [x] `GXSetFog` - Status: Implemented - Notes: Implemented typed fog state programming (type/start/end/near/far/color) and shader uniform upload path.
- [x] `GXInitFogAdjTable` - Status: Partial - Notes: API implemented, but backend currently uses simplified/no-op fog adjustment table behavior rather than full hardware projection-derived table.
- [x] `GXSetFogRangeAdj` - Status: Partial - Notes: API/state path implemented; range-adjust effect is currently approximated/not fully emulated on PC backend.
- [x] `GXSetBlendMode` - Status: Implemented - Notes: Implemented blend mode/factors/op state tracking with GL blend-state application.
- [x] `GXSetColorUpdate` - Status: Implemented - Notes: Implemented EFB color write mask control via GL color mask state.
- [x] `GXSetAlphaUpdate` - Status: Implemented - Notes: Implemented EFB alpha write mask control via GL color mask alpha channel state.
- [x] `GXSetZMode` - Status: Implemented - Notes: Implemented depth compare enable/function and depth write enable mapping to GL depth state.
- [x] `GXSetZCompLoc` - Status: Partial - Notes: API implemented and tracked (`before_tex`), but compare-before/after-texture hardware nuance is not fully emulated.
- [x] `GXSetPixelFmt` - Status: Partial - Notes: API implemented and tracked (`pix_fmt`/`z_fmt`), but PC backend currently renders to a fixed GL framebuffer format.
- [x] `GXSetDither` - Status: Implemented - Notes: Implemented dither enable/disable state and GL dither toggling.
- [x] `GXSetDstAlpha` - Status: Partial - Notes: API/state implemented (enable/value tracked); full EFB constant destination-alpha semantics are not fully emulated.
- [x] `GXSetFieldMode` - Status: Partial - Notes: API/state implemented and tracked (`field_mode`/`half_aspect_ratio`); field-render specific behavior is not fully emulated on PC.
- [x] `GXSetFieldMask` - Status: Partial - Notes: API/state implemented and tracked (odd/even field masks); field-mask raster behavior is not fully emulated on PC.

## Frame Buffer

### Render Modes
- [x] `GXAdjustForOverscan` - Status: Implemented - Notes: Implemented docs-style overscan reduction for fb/efb/xfb/vi sizes and origin offsets, including SF interlace handling.
- [x] `GXSetDispCopySrc` - Status: Implemented - Notes: Implemented source rectangle state used by `GXCopyDisp`.
- [x] `GXSetDispCopyDst` - Status: Implemented - Notes: Implemented destination XFB dimensions used by `GXCopyDisp` output packing.
- [x] `GXSetDispCopyFrame2Field` - Status: Implemented - Notes: Implemented `GXCopyMode` state (`PROGRESSIVE/INTLC_EVEN/INTLC_ODD`) and applied during display-copy sampling.
- [x] `GXSetDispCopyGamma` - Status: Partial - Notes: Implemented gamma state and applied on `GXCopyDisp` RGB565 packing path; hardware-exact EFB/XFB gamma pipeline behavior is approximated.
- [x] `GXSetDispCopyYScale` - Status: Partial - Notes: Implemented yscale register packing + returned XFB-line count via `GXGetNumXfbLines`-style math; exact hardware quantization nuances are approximated.
- [x] `GXSetTexCopySrc` - Status: Implemented - Notes: Implemented texture-copy source rectangle state.
- [x] `GXSetTexCopyDst` - Status: Partial - Notes: Implemented destination size/format/mipmap state; backend behavior is split between software texture packing and PC enhancement capture paths.
- [x] `GXSetCopyClear` - Status: Implemented - Notes: Implemented copy clear color/depth state used by `GXCopyDisp`/`GXCopyTex` clear operations.
- [x] `GXSetCopyFilter` - Status: Partial - Notes: Implemented API/state capture for AA sample pattern + vertical filter; filtering effect is approximated in PC backend.
- [x] `GXSetCopyClamp` - Status: Partial - Notes: Implemented clamp mode state with practical handling in copy paths; full hardware clamp semantics are approximated.
- [x] `GXCopyDisp` - Status: Partial - Notes: Implemented display-copy readback/packing path (including frame2field + gamma state usage); behavior is emulated from GL framebuffer readback.
- [x] `GXCopyTex` - Status: Partial - Notes: Implemented EFB-to-texture copy with broad format support and clear option; format/layout behavior is emulated/approximated on PC.
- [x] `GXClearBoundingBox` - Status: Partial - Notes: Implemented API and state reset; bounding box is emulated, not hardware rasterized.
- [x] `GXReadBoundingBox` - Status: Partial - Notes: Implemented API readback from emulated bounding-box state; values are approximation-based on draw coverage.

## CPU Direct EFB Access
- [x] `GXPokeAlphaMode` - Status: Implemented - Notes: Implemented CPU-EFB alpha-compare state (`func` + `threshold`) and applied in `GXPokeARGB`.
- [x] `GXPokeAlphaRead` - Status: Implemented - Notes: Implemented alpha-read mode state (`GX_READ_00`, `GX_READ_FF`, `GX_READ_NONE`) and applied in `GXPeekARGB` for no-alpha pixel formats.
- [x] `GXPokeAlphaUpdate` - Status: Implemented - Notes: Implemented CPU-EFB alpha write-mask state and applied in `GXPokeARGB`.
- [x] `GXPokeBlendMode` - Status: Partial - Notes: Implemented mode/factor/op state and software blend path for `GXPokeARGB`; behavior is emulated, not hardware-identical.
- [x] `GXPokeColorUpdate` - Status: Implemented - Notes: Implemented CPU-EFB color write-mask state and applied in `GXPokeARGB`.
- [x] `GXPokeDstAlpha` - Status: Implemented - Notes: Implemented constant destination-alpha state and applied on CPU color pokes.
- [x] `GXPokeDither` - Status: Partial - Notes: Implemented poke-dither state with RGB565 quantization approximation for CPU color poke writes.
- [x] `GXPokeZMode` - Status: Implemented - Notes: Implemented CPU-EFB depth compare/update state and applied in `GXPokeZ`.
- [x] `GXPokeARGB` - Status: Partial - Notes: Implemented CPU direct EFB color poke path via per-pixel read/modify/write emulation (alpha test, blend, masks, dst alpha).
- [x] `GXPeekARGB` - Status: Partial - Notes: Implemented CPU EFB color readback via GL readback with alpha-read-mode handling for no-alpha formats.
- [x] `GXPokeZ` - Status: Partial - Notes: Implemented CPU direct EFB depth poke with compare/update control; uses emulated per-pixel GL depth write.
- [x] `GXPeekZ` - Status: Partial - Notes: Implemented CPU EFB depth readback and 16-bit compression path selection when EFB format is Z16.
- [x] `GXCompressZ16` - Status: Implemented - Notes: Implemented docs/SDK-style 24-bit to 16-bit Z compression for `GX_ZC_LINEAR/NEAR/MID/FAR`.
- [x] `GXDecompressZ16` - Status: Implemented - Notes: Implemented docs/SDK-style 16-bit to 24-bit Z decompression for `GX_ZC_LINEAR/NEAR/MID/FAR`.

## Graphics FIFO
- [x] `GXInitFifoBase` - Status: Implemented - Notes: Implemented FIFO base/size init, pointer reset, and SDK-style default watermark initialization.
- [x] `GXInitFifoPtrs` - Status: Implemented - Notes: Implemented read/write pointer initialization (defaults to base when null).
- [x] `GXInitFifoLimits` - Status: Implemented - Notes: Implemented high/low watermark state programming.
- [x] `GXSetCPUFifo` - Status: Implemented - Notes: Implemented CPU FIFO attachment state.
- [x] `GXGetCPUFifo` - Status: Implemented - Notes: Implemented current CPU FIFO getter.
- [x] `GXSetGPFifo` - Status: Implemented - Notes: Implemented GP FIFO attachment state.
- [x] `GXGetGPFIfo` - Status: Partial - Notes: Added compatibility alias for typo-cased symbol; official SDK API name is `GXGetGPFifo`.
- [x] `GXSaveCPUFifo` - Status: Partial - Notes: Implemented flush + CPU FIFO state snapshot; hardware register-level save semantics are approximated.
- [x] `GXGetFifoStatus` - Status: Partial - Notes: Implemented count/overhi/underlow/cpu_write/gp_read/fifowrap using emulated FIFO state.
- [x] `GXGetFifoPtrs` - Status: Implemented - Notes: Implemented read/write pointer getters from current FIFO object.
- [x] `GXGetGPStatus` - Status: Partial - Notes: Implemented status reporting (watermarks/idle/breakpoint) from emulated GP/FIFO state.
- [x] `GXEnableBreakPt` - Status: Partial - Notes: Implemented breakpoint address tracking and callback trigger in emulated FIFO path.
- [x] `GXDisableBreakPt` - Status: Implemented - Notes: Implemented breakpoint disable/reset state.
- [x] `GXSetBreakPtCallback` - Status: Implemented - Notes: Implemented callback registration with previous callback return.
- [x] `GXGetCurrentGXThread` - Status: Implemented - Notes: Implemented getter for tracked current GX thread.
- [x] `GXSetCurrentGXThread` - Status: Implemented - Notes: Implemented set-to-calling-thread behavior with previous thread return.

## Graphics Pipeline Management
- [x] `GXInit` - Status: Implemented - Notes: Verified header/API coverage for pipeline-management callbacks and sync state; PC backend initializes draw-sync/draw-done/verify defaults.
- [x] `GXAbortFrame` - Status: Partial - Notes: Verified it aborts current in-flight immediate submission state; full hardware GP reset/FIFO scrub behavior is not emulated.
- [x] `GXSetDrawSync` - Status: Partial - Notes: Verified token is stored and flushed; callback is delivered on PC backend, but interrupt-driven end-of-pipe timing is approximated.
- [x] `GXReadDrawSync` - Status: Implemented - Notes: Verified returns latest draw-sync token value per emulator-style semantics.
- [x] `GXSetDrawSyncCallback` - Status: Implemented - Notes: Verified callback registration API and previous-callback return behavior.
- [x] `GXDrawDone` - Status: Implemented - Notes: Verified composed sync path (`SetDrawDone` + `WaitDrawDone`) with backend flush/finish.
- [x] `GXSetDrawDone` - Status: Partial - Notes: Verified draw-done marker/pending state setup and command flush; hardware interrupt behavior is approximated.
- [x] `GXWaitDrawDone` - Status: Implemented - Notes: Verified wait path drains pending draw-done with `glFinish` and then fires registered callback once.
- [x] `GXSetDrawDoneCallback` - Status: Implemented - Notes: Verified callback registration + return-old semantics.
- [x] `GXFlush` - Status: Implemented - Notes: Verified pending primitive commit + GL flush path.
- [x] `GXPixModeSync` - Status: Partial - Notes: Verified explicit pipeline sync point exists (`glFinish` barrier); hardware command-stream sync semantics are approximated.
- [x] `GXTexModeSync` - Status: Partial - Notes: Verified explicit texture-pipeline sync barrier behavior on PC backend (`glFinish` approximation).
- [x] `GXSetVerifyLevel` - Status: Partial - Notes: Verified verify level enum/type and state storage are implemented; full GX debug warning generation is not yet wired.
- [x] `GXSetVerifyCallback` - Status: Partial - Notes: Verified callback registration/return-old behavior; warning callback dispatch depends on future verify warning emitters.
- [x] `GXRedirectWriteGatherPipe` - Status: Partial - Notes: Verified API/state surface and sync points; hardware write-gather port remap semantics are emulated as lightweight state only.
- [x] `GXRestoreWriteGatherPipe` - Status: Partial - Notes: Verified restore/sync API path; hardware write-gather flush/rebind behavior is approximated on PC.

## Performance Metrics
- [x] `GXSetGPMetric` - Status: Implemented - Notes: Added SDK-compatible API + metric selector state (`GXPerf0`/`GXPerf1`) and counter reset behavior.
- [x] `GXReadGPMetric` - Status: Partial - Notes: API implemented and returns emulated GP counters; hardware perf registers are not available on PC backend.
- [x] `GXClearGPMetric` - Status: Implemented - Notes: Added counter clear/reset behavior.
- [x] `GXSetGP0Metric` - Status: Implemented - Notes: Added SDK-compatible convenience macro wrapper to `GXSetGPMetric(perf0, GX_PERF1_NONE)`.
- [x] `GXReadGP0Metric` - Status: Partial - Notes: API implemented and returns emulated counter-0 value.
- [x] `GXClearGP0Metric` - Status: Implemented - Notes: Added SDK-compatible convenience macro wrapper to `GXClearGPMetric()`.
- [x] `GXSetGP1Metric` - Status: Implemented - Notes: Added SDK-compatible convenience macro wrapper to `GXSetGPMetric(GX_PERF0_NONE, perf1)`.
- [x] `GXReadGP1Metric` - Status: Partial - Notes: API implemented and returns emulated counter-1 value.
- [x] `GXClearGP1Metric` - Status: Implemented - Notes: Added SDK-compatible convenience macro wrapper to `GXClearGPMetric()`.
- [x] `GXSetVCacheMetric` - Status: Implemented - Notes: Added vertex-cache metric selector state (`GXVCachePerf`) and API surface.
- [x] `GXReadVCacheMetric` - Status: Partial - Notes: API implemented and returns emulated counters (`check/miss/stall`), currently zeroed on PC backend.
- [x] `GXClearVCacheMetric` - Status: Implemented - Notes: Added vertex-cache metric counter clear path.
- [x] `GXReadMemMetric` - Status: Partial - Notes: Added API surface for all ten memory counters with emulated values.
- [x] `GXClearMemMetric` - Status: Implemented - Notes: Added memory counter clear/reset behavior.
- [x] `GXReadPixMetric` - Status: Partial - Notes: Added API surface for six pixel counters with emulated values.
- [x] `GXClearPixMetric` - Status: Implemented - Notes: Added pixel counter clear/reset behavior.

## Vertex Performance Calculator

## Procedural Models
- [x] `GXDrawCube` - Status: Implemented - Notes: Verified against SDK source/docs; normalized cube (edge length `2/sqrt(3)`), saves/restores VCD+VAT state, optional NBT/TEX0 generation matches Nintendo path.
- [x] `GXDrawCylinder` - Status: Implemented - Notes: Verified unit cylinder generation (`r=1`, `h=2`) with side strip + cap fans and VCD/VAT state save/restore behavior.
- [x] `GXDrawDodeca` - Status: Implemented - Notes: Verified fixed dodecahedron vertex/polygon tables and flat-shaded face normals (triangle-fan per pentagon) with state preservation.
- [x] `GXDrawIcosahedron` - Status: Implemented - Notes: Verified SDK icosahedron tables + smooth normal emission through shared subdivision helper.
- [x] `GXDrawOctahedron` - Status: Implemented - Notes: Verified SDK octahedron table path through subdivision helper at depth 0 with state preservation.
- [x] `GXDrawSphere` - Status: Implemented - Notes: Verified latitude/longitude strip sphere and optional TEX0 generation path per docs.
- [x] `GXDrawSphere1` - Status: Implemented - Notes: Verified recursive icosahedron subdivision sphere (`depth` levels) and state save/restore semantics.
- [x] `GXDrawTorus` - Status: Implemented - Notes: Updated to SDK-compatible triangle-strip formulation/sign conventions (position, normal, optional TEX0), preserving VCD/VAT save/restore behavior.

## Structures
- [x] `GXColor` - Status: Implemented - Notes: Verified 1:1 RGBA `u8` layout in public header.
- [x] `GXColorS10` - Status: Implemented - Notes: Verified 1:1 signed TEV color layout (`s16 r/g/b/a`).
- [x] `GXFifoObj` - Status: Partial - Notes: Public API exposes opaque handle type (forward declaration) and concrete storage is private in backend (`pc_gx.c`); differs from SDK placeholder-style public struct layout.
- [x] `GXLightObj` - Status: Implemented - Notes: Verified 16-word opaque light object storage (`u32[16]`) matching SDK-style abstraction.
- [x] `GXRenderModeObj` - Status: Implemented - Notes: Verified field order/shape (VI mode, FB/EFB/XFB sizes, AA sample pattern, vfilter) against Dolphin headers.
- [x] `GXTexObj` - Status: Partial - Notes: API/behavior implemented; PC build uses extended backing storage (`u32[22]`) instead of hardware-sized object (`u32[8]`).
- [x] `GXTexRegion` - Status: Partial - Notes: API/behavior implemented; PC build uses extended region backing (`u32[8]`) for cache/preload bookkeeping vs hardware-sized region (`u32[4]`).
- [x] `GXTlutObj` - Status: Partial - Notes: API/behavior implemented; PC build uses `u32[4]` backing while hardware docs describe `u32[3]`.
- [x] `GXTlutRegion` - Status: Implemented - Notes: Verified 4-word region object layout (`u32[4]`) in public header.
- [x] `GXVtxAttrFmtList` - Status: Implemented - Notes: Verified attribute format tuple layout (`attr/cnt/type/frac`) matches SDK signatures.
- [x] `GXVtxDescList` - Status: Implemented - Notes: Verified descriptor pair layout (`attr/type`) matches SDK signatures.
- [x] `GXFogAdjTable` - Status: Implemented - Notes: Verified fog adjustment table layout (`u16 r[10]`) in public header.

## Enumerated Types
- [x] `GXAlphaOp` - Status: Implemented - Notes: Verified enum + constants (`GX_AOP_*`) in `GXEnum.h`, matching Dolphin reference ordering.
- [x] `GXAlphaReadMode` - Status: Implemented - Notes: Verified enum exists with expected values (`GX_READ_00=0`, `GX_READ_FF=1`, `GX_READ_NONE=2`).
- [x] `GXAnisotropy` - Status: Implemented - Notes: Verified enum + constants (`GX_ANISO_1/2/4`) in `GXEnum.h`.
- [x] `GXAttnFn` - Status: Implemented - Notes: Verified enum + constants (`GX_AF_SPEC/SPOT/NONE`) in `GXEnum.h`.
- [x] `GXAttr` - Status: Implemented - Notes: Verified vertex attribute enum set (`GX_VA_*`) and sentinel (`GX_VA_NULL=0xFF`).
- [x] `GXAttrType` - Status: Implemented - Notes: Verified enum constants (`GX_NONE`, `GX_DIRECT`, `GX_INDEX8`, `GX_INDEX16`).
- [x] `GXBlendFactor` - Status: Implemented - Notes: Verified blend-factor enum + compatibility aliases (`GX_BL_DSTCOL`, etc.).
- [x] `GXBlendMode` - Status: Implemented - Notes: Verified blend-mode enum (`GX_BM_*`) in `GXEnum.h`.
- [x] `GXBool` - Status: Implemented - Notes: Verified platform typedef (`bool` on `TARGET_PC`, `u8` otherwise) and `GX_TRUE/GX_FALSE`.
- [x] `GXChannelID` - Status: Implemented - Notes: Verified channel-id enum (`GX_COLOR0..GX_COLOR_NULL`) in `GXEnum.h`.
- [x] `GXCITexFmt` - Status: Implemented - Notes: Verified CI texture-format enum (`GX_TF_C4/C8/C14X2`).
- [x] `GXClipMode` - Status: Implemented - Notes: Verified clip-mode enum (`GX_CLIP_ENABLE`, `GX_CLIP_DISABLE`) in `GXEnum.h`.
- [x] `GXColorSrc` - Status: Implemented - Notes: Verified enum (`GX_SRC_REG`, `GX_SRC_VTX`) in `GXEnum.h`.
- [x] `GXCompare` - Status: Implemented - Notes: Verified compare-function enum (`GX_NEVER..GX_ALWAYS`) in `GXEnum.h`.
- [x] `GXCompCnt` - Status: Implemented - Notes: Verified component-count enum values for POS/NRM/CLR/TEX paths.
- [x] `GXCompType` - Status: Implemented - Notes: Verified component-type enum values (numeric + packed color formats).
- [x] `GXCopyMode` - Status: Implemented - Notes: Verified enum exists (`GX_COPY_PROGRESSIVE`, `GX_COPY_INTLC_EVEN`, `GX_COPY_INTLC_ODD`) with SDK-compatible values.
- [x] `GXCullMode` - Status: Implemented - Notes: Verified enum set (`GX_CULL_NONE/FRONT/BACK/ALL`) in `GXEnum.h`, matching Dolphin reference.
- [x] `GXDiffuseFn` - Status: Implemented - Notes: Verified enum set (`GX_DF_NONE/SIGN/CLAMP`) in `GXEnum.h`.
- [x] `GXDistAttnFn` - Status: Implemented - Notes: Verified enum set (`GX_DA_OFF/GENTLE/MEDIUM/STEEP`) in `GXEnum.h`.
- [x] `GXFBClamp` - Status: Implemented - Notes: Verified framebuffer clamp flags (`GX_CLAMP_TOP=1`, `GX_CLAMP_BOTTOM=2`) in `GXEnum.h`.
- [x] `GXFogType` - Status: Implemented - Notes: Verified full fog type enum (perspective/ortho variants + aliases) in `GXEnum.h`.
- [x] `GXGamma` - Status: Implemented - Notes: Verified gamma enum (`GX_GM_1_0`, `GX_GM_1_7`, `GX_GM_2_2`) in `GXEnum.h`.
- [x] `GXIndTexAlphaSel` - Status: Implemented - Notes: Verified indirect alpha select enum (`GX_ITBA_*`) in `GXEnum.h`.
- [x] `GXIndTexBiasSel` - Status: Implemented - Notes: Verified indirect bias select enum (`GX_ITB_*`) in `GXEnum.h`.
- [x] `GXIndTexFormat` - Status: Implemented - Notes: Verified indirect texture format enum (`GX_ITF_*`) in `GXEnum.h`.
- [x] `GXIndTexMtxID` - Status: Implemented - Notes: Verified indirect matrix id enum (`GX_ITM_*`) in `GXEnum.h`.
- [x] `GXIndTexScale` - Status: Implemented - Notes: Verified indirect scale enum (`GX_ITS_*`) in `GXEnum.h`.
- [x] `GXIndTexStageID` - Status: Implemented - Notes: Verified indirect stage id enum (`GX_INDTEXSTAGE0..3`) in `GXEnum.h`.
- [x] `GXIndTexWrap` - Status: Implemented - Notes: Verified indirect wrap enum (`GX_ITW_*`) in `GXEnum.h`.
- [x] `GXLightID` - Status: Implemented - Notes: Verified light bitmask enum (`GX_LIGHT0..GX_LIGHT7`, `GX_LIGHT_NULL`) in `GXEnum.h`.
- [x] `GXLogicOp` - Status: Implemented - Notes: Verified full logic-op enum (`GX_LO_*`) in `GXEnum.h`.
- [x] `GXPerf0` - Status: Implemented - Notes: Verified perf counter-0 selector enum exists in `GXEnum.h` (including `GX_PERF0_NONE`).
- [x] `GXPerf1` - Status: Implemented - Notes: Verified perf counter-1 selector enum exists in `GXEnum.h` (including `GX_PERF1_NONE`).
- [x] `GXPixelFmt` - Status: Implemented - Notes: Verified pixel format enum (`GX_PF_*`) in `GXEnum.h`.
- [x] `GXPosNrmMtx` - Status: Implemented - Notes: Verified position/normal matrix register enum (`GX_PNMTX0..9`) in `GXEnum.h`.
- [x] `GXPrimitive` - Status: Implemented - Notes: Verified primitive command enum with SDK opcode values (`0x80..0xB8`) in `GXEnum.h`.
- [x] `GXProjectionType` - Status: Implemented - Notes: Verified projection enum (`GX_PERSPECTIVE`, `GX_ORTHOGRAPHIC`) in `GXEnum.h`.
- [x] `GXPTTexMtx` - Status: Implemented - Notes: Verified post-transform texture matrix enum (`GX_PTTEXMTX*`, `GX_PTIDENTITY`) in `GXEnum.h`.
- [x] `GXSpotFn` - Status: Implemented - Notes: Verified spotlight function enum (`GX_SP_*`) in `GXEnum.h`.
- [x] `GXTevAlphaArg` - Status: Implemented - Notes: Verified TEV alpha argument enum (`GX_CA_*`) in `GXEnum.h`.
- [x] `GXTevBias` - Status: Implemented - Notes: Verified TEV bias enum (`GX_TB_*`) in `GXEnum.h`.
- [x] `GXTevClampMode` - Status: Implemented - Notes: Verified TEV clamp mode enum (`GX_TC_LINEAR/LE/GE/EQ`) in `GXEnum.h`.
- [x] `GXTevColorArg` - Status: Implemented - Notes: Verified TEV color argument enum (`GX_CC_*`) in `GXEnum.h`.
- [x] `GXTevColorChan` - Status: Implemented - Notes: Verified TEV swap-channel enum (`GX_CH_RED/GREEN/BLUE/ALPHA`) in `GXEnum.h`.
- [x] `GXTevKAlphaSel` - Status: Implemented - Notes: Verified TEV konst alpha selector enum (`GX_TEV_KASEL_*`) in `GXEnum.h`.
- [x] `GXTevKColorID` - Status: Implemented - Notes: Verified konst color register id enum (`GX_KCOLOR0..3`) in `GXEnum.h`.
- [x] `GXTevKColorSel` - Status: Implemented - Notes: Verified TEV konst color selector enum (`GX_TEV_KCSEL_*`) in `GXEnum.h`.
- [x] `GXTevMode` - Status: Implemented - Notes: Verified TEV convenience mode enum (`GX_MODULATE`, `GX_DECAL`, `GX_BLEND`, `GX_REPLACE`, `GX_PASSCLR`).
- [x] `GXTevOp` - Status: Implemented - Notes: Verified TEV operation enum (`GX_TEV_ADD/SUB` and compare ops) in `GXEnum.h`.
- [x] `GXTevRegID` - Status: Implemented - Notes: Verified TEV register-id enum (`GX_TEVPREV`, `GX_TEVREG0..2`) in `GXEnum.h`.
- [x] `GXTevScale` - Status: Implemented - Notes: Verified TEV scale enum (`GX_CS_SCALE_*`, `GX_CS_DIVIDE_2`) in `GXEnum.h`.
- [x] `GXTevStageID` - Status: Implemented - Notes: Verified TEV stage enum (`GX_TEVSTAGE0..15`) in `GXEnum.h`.
- [x] `GXTevSwapSel` - Status: Implemented - Notes: Verified TEV swap selector enum (`GX_TEV_SWAP0..3`) in `GXEnum.h`.
- [x] `GXTexCacheSize` - Status: Implemented - Notes: Verified texture cache size enum (`GX_TEXCACHE_*`) in `GXEnum.h`.
- [x] `GXTexCoordID` - Status: Implemented - Notes: Verified texture coordinate id enum (`GX_TEXCOORD0..7`, `GX_TEXCOORD_NULL`) in `GXEnum.h`.
- [x] `GXTexFilter` - Status: Implemented - Notes: Verified texture filter enum (`GX_NEAR`, `GX_LINEAR`, mip variants) in `GXEnum.h`.
- [x] `GXTexFmt` - Status: Implemented - Notes: Verified base/copy/depth texture format enum (`GX_TF_*`, `GX_CTF_*`) in `GXEnum.h`.
- [x] `GXTexGenSrc` - Status: Implemented - Notes: Verified texture generation source enum (`GX_TG_*`) in `GXEnum.h`.
- [x] `GXTexGenType` - Status: Implemented - Notes: Verified texture generation type enum (`GX_TG_MTX*`, bump, SRTG) in `GXEnum.h`.
- [x] `GXTexMapID` - Status: Implemented - Notes: Verified texture map id enum (`GX_TEXMAP0..7`, `GX_TEXMAP_NULL`, `GX_TEX_DISABLE`) in `GXEnum.h`.
- [x] `GXTexMtx` - Status: Implemented - Notes: Verified texture matrix enum (`GX_TEXMTX0..9`, `GX_IDENTITY`) in `GXEnum.h`.
- [x] `GXTexMtxType` - Status: Implemented - Notes: Verified texture matrix type enum (`GX_MTX3x4`, `GX_MTX2x4`) in `GXEnum.h`.
- [x] `GXTexOffset` - Status: Implemented - Notes: Verified texcoord offset enum (`GX_TO_*`) in `GXEnum.h`.
- [x] `GXTexWrapMode` - Status: Implemented - Notes: Verified texture wrap enum (`GX_CLAMP`, `GX_REPEAT`, `GX_MIRROR`) in `GXEnum.h`.
- [x] `GXTlut` - Status: Implemented - Notes: Verified TLUT name/id enum (`GX_TLUT0..15`, `GX_BIGTLUT0..3`) in `GXEnum.h`.
- [x] `GXTlutFmt` - Status: Implemented - Notes: Verified TLUT format enum (`GX_TL_IA8`, `GX_TL_RGB565`, `GX_TL_RGB5A3`) in `GXEnum.h`.
- [x] `GXTlutSize` - Status: Implemented - Notes: Added/verified SDK-compatible TLUT size enum (`GX_TLUT_16..GX_TLUT_16K`) in `GXEnum.h`.
- [x] `GXVCachePerf` - Status: Implemented - Notes: Verified vertex-cache perf selector enum (`GX_VC_*`) in `GXEnum.h`.
- [x] `GXVerifyLevel` - Status: Implemented - Notes: Verified verify-level enum (`GX_WARN_NONE/SEVERE/MEDIUM/ALL`) in `GXEnum.h`.
- [x] `GXVtxFmt` - Status: Implemented - Notes: Verified vertex-format enum (`GX_VTXFMT0..7`) in `GXEnum.h`.
- [x] `GXZFmt16` - Status: Implemented - Notes: Verified 16-bit Z compression enum (`GX_ZC_LINEAR/NEAR/MID/FAR`) in `GXEnum.h`.
- [x] `GXZTexOp` - Status: Implemented - Notes: Verified Z-texture operation enum (`GX_ZT_DISABLE/ADD/REPLACE`) in `GXEnum.h`.

## Color Format
- [x] `GXPackedRGB565` - Status: Implemented - Notes: Added SDK-compatible macro in `GXVert.h` (packs 8-bit RGB into 16-bit RGB565).
- [x] `GXPackedRGB5A3` - Status: Implemented - Notes: Added SDK-compatible macro in `GXVert.h` (switches RGB555 vs RGBA3443 path by alpha threshold).
- [x] `GXPackedRGBA4` - Status: Implemented - Notes: Added SDK-compatible macro in `GXVert.h` (packs 8-bit RGBA into 16-bit RGBA4).
