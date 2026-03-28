# Gfx - GX API Matrix

Function-by-function tracking list for libPorpoise GX coverage.

Legend:
- Status: `Untriaged` / `Implemented` / `Partial` / `Stub` / `Missing`
- Check the box when status + notes are verified against behavior and tests.


## Geometry and Vertex
- [ ] `GXSetVtxDesc` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetVtxDescv` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXClearVtxDesc` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetVtxAttrFmt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetVtxAttrFmtv` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetArray` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXBegin` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXEnd` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXMatrixIndex1u8` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXPosition[n][t]` - Status: Untriaged - Notes: Family/subsystem item; manual triage required.
- [ ] `GXNormal[n][t]` - Status: Untriaged - Notes: Family/subsystem item; manual triage required.
- [ ] `GXColor[n][t]` - Status: Untriaged - Notes: Family/subsystem item; manual triage required.
- [ ] `GXTexCoord[n][t]` - Status: Untriaged - Notes: Family/subsystem item; manual triage required.
- [ ] `GXSetLineWidth` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetPointSize` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXEnableTexOffsets` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInvalidateVtxCache` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetVtxDesc` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetVtxDescv` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetVtxAttrFmt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetVtxAttrFmtv` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetArray` - Status: Missing - Notes: No symbol found for: GXGetArray (first-pass scan include/src).
- [ ] `GXGetLineWidth` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetPointSize` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Display List
- [ ] `GXBeginDisplayList` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXEndDisplayList` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXCallDisplayList` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Transformation and Matrix
- [ ] `GXSetProjection` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXProject` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadPosMtxImm` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadPosMtxIndx` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadNrmMtxImm` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadNrmMtxImm3x3` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadNrmMtxIndx3x3` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetCurrentMtx` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadTexMtxImm` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadTexMtxIndx` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetViewport` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetViewportJitter` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetViewportv` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetProjectionv` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetViewportv` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Clipping and Culling
- [ ] `GXSetScissor` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetCullMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetClipMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetCoPlanar` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetScissorBoxOffset (HW2)` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetScissor` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetCullMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Lighting
- [ ] `GXInitLightAttn` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitLightAttnA` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitLightAttnK` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitLightSpot` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitLightDistAttn` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitLightShininess` - Status: Missing - Notes: No symbol found for: GXInitLightShininess (first-pass scan include/src).
- [ ] `GXInitLightPos` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitLightPosv` - Status: Missing - Notes: No symbol found for: GXInitLightPosv (first-pass scan include/src).
- [ ] `GXInitLightDir` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitLightDirv` - Status: Missing - Notes: No symbol found for: GXInitLightDirv (first-pass scan include/src).
- [ ] `GXInitSpecularDir` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitSpecularDirv` - Status: Missing - Notes: No symbol found for: GXInitSpecularDirv (first-pass scan include/src).
- [ ] `GXInitSpecularDirHA` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitSpecularDirHAv` - Status: Missing - Notes: No symbol found for: GXInitSpecularDirHAv (first-pass scan include/src).
- [ ] `GXInitLightColor` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadLightObjImm` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadLightObjIndx` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetChanAmbColor` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetChanMatColor` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetChanCtrl` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetNumChans` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetLightAttnA` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetLightAttnK` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetLightPos` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetLightPosv` - Status: Missing - Notes: No symbol found for: GXGetLightPosv (first-pass scan include/src).
- [ ] `GXGetLightDir` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetLightDirv` - Status: Missing - Notes: No symbol found for: GXGetLightDirv (first-pass scan include/src).
- [ ] `GXGetLightColor` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Texture Coordinate Generation
- [ ] `GXSetTexCoordGen` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetNumTexGens` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTexCoordGen2 (HW2)` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTexCoordScaleManually` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTexCoordCylWrap` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Texture
- [ ] `GXInitTexObj` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitTexObjCI` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitTexObjLOD` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitTexObjUserData` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadTexObj` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitTlutObj` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadTlut` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitTexCacheRegion` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitTexPreLoadRegion` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitTlutRegion` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInvalidateTexRegion` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInvalidateTexAll` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTexRegionCallBack` - Status: Missing - Notes: No symbol found for: GXSetTexRegionCallBack (first-pass scan include/src).
- [ ] `GXSetTlutRegionCallBack` - Status: Missing - Notes: No symbol found for: GXSetTlutRegionCallBack (first-pass scan include/src).
- [ ] `GXPreLoadEntireTexture` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLoadTexObjPreLoaded` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTexObjData` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTexObjWidth` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTexObjHeight` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTexObjFmt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTexObjWrapS` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTexObjWrapT` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTexObjMipMap` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTexObjUserData` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTexObjAll` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTlutObjData` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTlutObjFmt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTlutObjNumEntries` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTlutObjAll` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetTexBufferSize` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Texture Environment
- [ ] `GXSetTevOp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevColorIn` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevAlphaIn` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevColorOp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevAlphaOp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevColor` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevColorS10` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevClampMode (HW1)` - Status: Missing - Notes: No symbol found for: GXSetTevClampMode (first-pass scan include/src).
- [ ] `GXSetAlphaCompare` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevKColorSel (HW2)` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevKAlphaSel (HW2)` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevKColor (HW2)` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevSwapMode (HW2)` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevSwapModeTable (HW2)` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevOrder` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetZTexture` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetNumTevStages` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Indirect Texturing
- [ ] `GXSetNumIndStages` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetIndTexOrder` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetIndTexCoordScale` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetIndTexMtx` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevIndWarp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevIndTile` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevIndBumpST` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevIndRepeat` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevIndBumpXYZ` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevIndirect` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTevDirect` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Pixel Processing
- [ ] `GXSetFog` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitFogAdjTable` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetFogRangeAdj` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetBlendMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetColorUpdate` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetAlphaUpdate` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetZMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetZCompLoc` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetPixelFmt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDither` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDstAlpha` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetFieldMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetFieldMask` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Frame Buffer

### Render Modes
- [ ] `GXAdjustForOverscan` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDispCopySrc` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDispCopyDst` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDispCopyFrame2Field` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDispCopyGamma` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDispCopyYScale` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTexCopySrc` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetTexCopyDst` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetCopyClear` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetCopyFilter` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetCopyClamp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXCopyDisp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXCopyTex` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXClearBoundingBox` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXReadBoundingBox` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## CPU Direct EFB Access
- [ ] `GXPokeAlphaMode` - Status: Missing - Notes: No symbol found for: GXPokeAlphaMode (first-pass scan include/src).
- [ ] `GXPokeAlphaRead` - Status: Missing - Notes: No symbol found for: GXPokeAlphaRead (first-pass scan include/src).
- [ ] `GXPokeAlphaUpdate` - Status: Missing - Notes: No symbol found for: GXPokeAlphaUpdate (first-pass scan include/src).
- [ ] `GXPokeBlendMode` - Status: Missing - Notes: No symbol found for: GXPokeBlendMode (first-pass scan include/src).
- [ ] `GXPokeColorUpdate` - Status: Missing - Notes: No symbol found for: GXPokeColorUpdate (first-pass scan include/src).
- [ ] `GXPokeDstAlpha` - Status: Missing - Notes: No symbol found for: GXPokeDstAlpha (first-pass scan include/src).
- [ ] `GXPokeDither` - Status: Missing - Notes: No symbol found for: GXPokeDither (first-pass scan include/src).
- [ ] `GXPokeZMode` - Status: Missing - Notes: No symbol found for: GXPokeZMode (first-pass scan include/src).
- [ ] `GXPokeARGB` - Status: Missing - Notes: No symbol found for: GXPokeARGB (first-pass scan include/src).
- [ ] `GXPeekARGB` - Status: Missing - Notes: No symbol found for: GXPeekARGB (first-pass scan include/src).
- [ ] `GXPokeZ` - Status: Missing - Notes: No symbol found for: GXPokeZ (first-pass scan include/src).
- [ ] `GXPeekZ` - Status: Missing - Notes: No symbol found for: GXPeekZ (first-pass scan include/src).
- [ ] `GXCompressZ16` - Status: Missing - Notes: No symbol found for: GXCompressZ16 (first-pass scan include/src).
- [ ] `GXDecompressZ16` - Status: Missing - Notes: No symbol found for: GXDecompressZ16 (first-pass scan include/src).

## Graphics FIFO
- [ ] `GXInitFifoBase` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitFifoPtrs` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXInitFifoLimits` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetCPUFifo` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetCPUFifo` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetGPFifo` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetGPFIfo` - Status: Missing - Notes: No symbol found for: GXGetGPFIfo (first-pass scan include/src).
- [ ] `GXSaveCPUFifo` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetFifoStatus` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetFifoPtrs` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetGPStatus` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXEnableBreakPt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDisableBreakPt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetBreakPtCallback` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGetCurrentGXThread` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetCurrentGXThread` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Graphics Pipeline Management
- [ ] `GXInit` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXAbortFrame` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDrawSync` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXReadDrawSync` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDrawSyncCallback` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDrawDone` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDrawDone` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXWaitDrawDone` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetDrawDoneCallback` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXFlush` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXPixModeSync` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexModeSync` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetVerifyLevel` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetVerifyCallback` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXRedirectWriteGatherPipe` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXRestoreWriteGatherPipe` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Performance Metrics
- [ ] `GXSetGPMetric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXReadGPMetric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXClearGPMetric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSetGP0Metric` - Status: Missing - Notes: No symbol found for: GXSetGP0Metric (first-pass scan include/src).
- [ ] `GXReadGP0Metric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXClearGP0Metric` - Status: Missing - Notes: No symbol found for: GXClearGP0Metric (first-pass scan include/src).
- [ ] `GXSetGP1Metric` - Status: Missing - Notes: No symbol found for: GXSetGP1Metric (first-pass scan include/src).
- [ ] `GXReadGP1Metric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXClearGP1Metric` - Status: Missing - Notes: No symbol found for: GXClearGP1Metric (first-pass scan include/src).
- [ ] `GXSetVCacheMetric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXReadVCacheMetric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXClearVCacheMetric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXReadMemMetric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXClearMemMetric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXReadPixMetric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXClearPixMetric` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Vertex Performance Calculator

## Procedural Models
- [ ] `GXDrawCube` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDrawCylinder` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDrawDodeca` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDrawIcosahedron` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDrawOctahedron` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDrawSphere` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDrawSphere1` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDrawTorus` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Structures
- [ ] `GXColor` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXColorS10` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXFifoObj` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLightObj` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXRenderModeObj` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexObj` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexRegion` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTlutObj` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTlutRegion` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXVtxAttrFmtList` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXVtxDescList` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXFogAdjTable` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Enumerated Types
- [ ] `GXAlphaOp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXAlphaReadMode` - Status: Missing - Notes: No symbol found for: GXAlphaReadMode (first-pass scan include/src).
- [ ] `GXAnisotropy` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXAttnFn` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXAttr` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXAttrType` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXBlendFactor` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXBlendMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXBool` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXChannelID` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXCITexFmt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXClipMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXColorSrc` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXCompare` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXCompCnt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXCompType` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXCopyMode` - Status: Missing - Notes: No symbol found for: GXCopyMode (first-pass scan include/src).
- [ ] `GXCullMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDiffuseFn` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXDistAttnFn` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXFBClamp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXFogType` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXGamma` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXIndTexAlphaSel` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXIndTexBiasSel` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXIndTexFormat` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXIndTexMtxID` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXIndTexScale` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXIndTexStageID` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXIndTexWrap` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLightID` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXLogicOp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXPerf0` - Status: Missing - Notes: No symbol found for: GXPerf0 (first-pass scan include/src).
- [ ] `GXPerf1` - Status: Missing - Notes: No symbol found for: GXPerf1 (first-pass scan include/src).
- [ ] `GXPixelFmt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXPosNrmMtx` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXPrimitive` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXProjectionType` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXPTTexMtx` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXSpotFn` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevAlphaArg` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevBias` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevClampMode` - Status: Missing - Notes: No symbol found for: GXTevClampMode (first-pass scan include/src).
- [ ] `GXTevColorArg` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevColorChan` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevKAlphaSel` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevKColorID` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevKColorSel` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevOp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevRegID` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevScale` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevStageID` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTevSwapSel` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexCacheSize` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexCoordID` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexFilter` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexFmt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexGenSrc` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexGenType` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexMapID` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexMtx` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexMtxType` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexOffset` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTexWrapMode` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTlut` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTlutFmt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXTlutSize` - Status: Missing - Notes: No symbol found for: GXTlutSize (first-pass scan include/src).
- [ ] `GXVCachePerf` - Status: Missing - Notes: No symbol found for: GXVCachePerf (first-pass scan include/src).
- [ ] `GXVerifyLevel` - Status: Missing - Notes: No symbol found for: GXVerifyLevel (first-pass scan include/src).
- [ ] `GXVtxFmt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXZFmt16` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `GXZTexOp` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Color Format
- [ ] `GXPackedRGB565` - Status: Missing - Notes: No symbol found for: GXPackedRGB565 (first-pass scan include/src).
- [ ] `GXPackedRGB5A3` - Status: Missing - Notes: No symbol found for: GXPackedRGB5A3 (first-pass scan include/src).
- [ ] `GXPackedRGBA4` - Status: Missing - Notes: No symbol found for: GXPackedRGBA4 (first-pass scan include/src).
