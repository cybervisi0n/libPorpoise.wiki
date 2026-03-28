# Gfx - GX API Matrix

Function-by-function tracking list for libPorpoise GX coverage.

Legend:
- Status: `Untriaged` / `Implemented` / `Partial` / `Stub` / `Missing`
- Check the box when status + notes are verified against behavior and tests.


## Geometry and Vertex
- [ ] `GXSetVtxDesc` - Status: Untriaged - Notes: 
- [ ] `GXSetVtxDescv` - Status: Untriaged - Notes: 
- [ ] `GXClearVtxDesc` - Status: Untriaged - Notes: 
- [ ] `GXSetVtxAttrFmt` - Status: Untriaged - Notes: 
- [ ] `GXSetVtxAttrFmtv` - Status: Untriaged - Notes: 
- [ ] `GXSetArray` - Status: Untriaged - Notes: 
- [ ] `GXBegin` - Status: Untriaged - Notes: 
- [ ] `GXEnd` - Status: Untriaged - Notes: 
- [ ] `GXMatrixIndex1u8` - Status: Untriaged - Notes: 
- [ ] `GXPosition[n][t]` - Status: Untriaged - Notes: 
- [ ] `GXNormal[n][t]` - Status: Untriaged - Notes: 
- [ ] `GXColor[n][t]` - Status: Untriaged - Notes: 
- [ ] `GXTexCoord[n][t]` - Status: Untriaged - Notes: 
- [ ] `GXSetLineWidth` - Status: Untriaged - Notes: 
- [ ] `GXSetPointSize` - Status: Untriaged - Notes: 
- [ ] `GXEnableTexOffsets` - Status: Untriaged - Notes: 
- [ ] `GXInvalidateVtxCache` - Status: Untriaged - Notes: 
- [ ] `GXGetVtxDesc` - Status: Untriaged - Notes: 
- [ ] `GXGetVtxDescv` - Status: Untriaged - Notes: 
- [ ] `GXGetVtxAttrFmt` - Status: Untriaged - Notes: 
- [ ] `GXGetVtxAttrFmtv` - Status: Untriaged - Notes: 
- [ ] `GXGetArray` - Status: Untriaged - Notes: 
- [ ] `GXGetLineWidth` - Status: Untriaged - Notes: 
- [ ] `GXGetPointSize` - Status: Untriaged - Notes: 

## Display List
- [ ] `GXBeginDisplayList` - Status: Untriaged - Notes: 
- [ ] `GXEndDisplayList` - Status: Untriaged - Notes: 
- [ ] `GXCallDisplayList` - Status: Untriaged - Notes: 

## Transformation and Matrix
- [ ] `GXSetProjection` - Status: Untriaged - Notes: 
- [ ] `GXProject` - Status: Untriaged - Notes: 
- [ ] `GXLoadPosMtxImm` - Status: Untriaged - Notes: 
- [ ] `GXLoadPosMtxIndx` - Status: Untriaged - Notes: 
- [ ] `GXLoadNrmMtxImm` - Status: Untriaged - Notes: 
- [ ] `GXLoadNrmMtxImm3x3` - Status: Untriaged - Notes: 
- [ ] `GXLoadNrmMtxIndx3x3` - Status: Untriaged - Notes: 
- [ ] `GXSetCurrentMtx` - Status: Untriaged - Notes: 
- [ ] `GXLoadTexMtxImm` - Status: Untriaged - Notes: 
- [ ] `GXLoadTexMtxIndx` - Status: Untriaged - Notes: 
- [ ] `GXSetViewport` - Status: Untriaged - Notes: 
- [ ] `GXSetViewportJitter` - Status: Untriaged - Notes: 
- [ ] `GXSetViewportv` - Status: Untriaged - Notes: 
- [ ] `GXGetProjectionv` - Status: Untriaged - Notes: 
- [ ] `GXGetViewportv` - Status: Untriaged - Notes: 

## Clipping and Culling
- [ ] `GXSetScissor` - Status: Untriaged - Notes: 
- [ ] `GXSetCullMode` - Status: Untriaged - Notes: 
- [ ] `GXSetClipMode` - Status: Untriaged - Notes: 
- [ ] `GXSetCoPlanar` - Status: Untriaged - Notes: 
- [ ] `GXSetScissorBoxOffset (HW2)` - Status: Untriaged - Notes: 
- [ ] `GXGetScissor` - Status: Untriaged - Notes: 
- [ ] `GXGetCullMode` - Status: Untriaged - Notes: 

## Lighting
- [ ] `GXInitLightAttn` - Status: Untriaged - Notes: 
- [ ] `GXInitLightAttnA` - Status: Untriaged - Notes: 
- [ ] `GXInitLightAttnK` - Status: Untriaged - Notes: 
- [ ] `GXInitLightSpot` - Status: Untriaged - Notes: 
- [ ] `GXInitLightDistAttn` - Status: Untriaged - Notes: 
- [ ] `GXInitLightShininess` - Status: Untriaged - Notes: 
- [ ] `GXInitLightPos` - Status: Untriaged - Notes: 
- [ ] `GXInitLightPosv` - Status: Untriaged - Notes: 
- [ ] `GXInitLightDir` - Status: Untriaged - Notes: 
- [ ] `GXInitLightDirv` - Status: Untriaged - Notes: 
- [ ] `GXInitSpecularDir` - Status: Untriaged - Notes: 
- [ ] `GXInitSpecularDirv` - Status: Untriaged - Notes: 
- [ ] `GXInitSpecularDirHA` - Status: Untriaged - Notes: 
- [ ] `GXInitSpecularDirHAv` - Status: Untriaged - Notes: 
- [ ] `GXInitLightColor` - Status: Untriaged - Notes: 
- [ ] `GXLoadLightObjImm` - Status: Untriaged - Notes: 
- [ ] `GXLoadLightObjIndx` - Status: Untriaged - Notes: 
- [ ] `GXSetChanAmbColor` - Status: Untriaged - Notes: 
- [ ] `GXSetChanMatColor` - Status: Untriaged - Notes: 
- [ ] `GXSetChanCtrl` - Status: Untriaged - Notes: 
- [ ] `GXSetNumChans` - Status: Untriaged - Notes: 
- [ ] `GXGetLightAttnA` - Status: Untriaged - Notes: 
- [ ] `GXGetLightAttnK` - Status: Untriaged - Notes: 
- [ ] `GXGetLightPos` - Status: Untriaged - Notes: 
- [ ] `GXGetLightPosv` - Status: Untriaged - Notes: 
- [ ] `GXGetLightDir` - Status: Untriaged - Notes: 
- [ ] `GXGetLightDirv` - Status: Untriaged - Notes: 
- [ ] `GXGetLightColor` - Status: Untriaged - Notes: 

## Texture Coordinate Generation
- [ ] `GXSetTexCoordGen` - Status: Untriaged - Notes: 
- [ ] `GXSetNumTexGens` - Status: Untriaged - Notes: 
- [ ] `GXSetTexCoordGen2 (HW2)` - Status: Untriaged - Notes: 
- [ ] `GXSetTexCoordScaleManually` - Status: Untriaged - Notes: 
- [ ] `GXSetTexCoordCylWrap` - Status: Untriaged - Notes: 

## Texture
- [ ] `GXInitTexObj` - Status: Untriaged - Notes: 
- [ ] `GXInitTexObjCI` - Status: Untriaged - Notes: 
- [ ] `GXInitTexObjLOD` - Status: Untriaged - Notes: 
- [ ] `GXInitTexObjUserData` - Status: Untriaged - Notes: 
- [ ] `GXLoadTexObj` - Status: Untriaged - Notes: 
- [ ] `GXInitTlutObj` - Status: Untriaged - Notes: 
- [ ] `GXLoadTlut` - Status: Untriaged - Notes: 
- [ ] `GXInitTexCacheRegion` - Status: Untriaged - Notes: 
- [ ] `GXInitTexPreLoadRegion` - Status: Untriaged - Notes: 
- [ ] `GXInitTlutRegion` - Status: Untriaged - Notes: 
- [ ] `GXInvalidateTexRegion` - Status: Untriaged - Notes: 
- [ ] `GXInvalidateTexAll` - Status: Untriaged - Notes: 
- [ ] `GXSetTexRegionCallBack` - Status: Untriaged - Notes: 
- [ ] `GXSetTlutRegionCallBack` - Status: Untriaged - Notes: 
- [ ] `GXPreLoadEntireTexture` - Status: Untriaged - Notes: 
- [ ] `GXLoadTexObjPreLoaded` - Status: Untriaged - Notes: 
- [ ] `GXGetTexObjData` - Status: Untriaged - Notes: 
- [ ] `GXGetTexObjWidth` - Status: Untriaged - Notes: 
- [ ] `GXGetTexObjHeight` - Status: Untriaged - Notes: 
- [ ] `GXGetTexObjFmt` - Status: Untriaged - Notes: 
- [ ] `GXGetTexObjWrapS` - Status: Untriaged - Notes: 
- [ ] `GXGetTexObjWrapT` - Status: Untriaged - Notes: 
- [ ] `GXGetTexObjMipMap` - Status: Untriaged - Notes: 
- [ ] `GXGetTexObjUserData` - Status: Untriaged - Notes: 
- [ ] `GXGetTexObjAll` - Status: Untriaged - Notes: 
- [ ] `GXGetTlutObjData` - Status: Untriaged - Notes: 
- [ ] `GXGetTlutObjFmt` - Status: Untriaged - Notes: 
- [ ] `GXGetTlutObjNumEntries` - Status: Untriaged - Notes: 
- [ ] `GXGetTlutObjAll` - Status: Untriaged - Notes: 
- [ ] `GXGetTexBufferSize` - Status: Untriaged - Notes: 

## Texture Environment
- [ ] `GXSetTevOp` - Status: Untriaged - Notes: 
- [ ] `GXSetTevColorIn` - Status: Untriaged - Notes: 
- [ ] `GXSetTevAlphaIn` - Status: Untriaged - Notes: 
- [ ] `GXSetTevColorOp` - Status: Untriaged - Notes: 
- [ ] `GXSetTevAlphaOp` - Status: Untriaged - Notes: 
- [ ] `GXSetTevColor` - Status: Untriaged - Notes: 
- [ ] `GXSetTevColorS10` - Status: Untriaged - Notes: 
- [ ] `GXSetTevClampMode (HW1)` - Status: Untriaged - Notes: 
- [ ] `GXSetAlphaCompare` - Status: Untriaged - Notes: 
- [ ] `GXSetTevKColorSel (HW2)` - Status: Untriaged - Notes: 
- [ ] `GXSetTevKAlphaSel (HW2)` - Status: Untriaged - Notes: 
- [ ] `GXSetTevKColor (HW2)` - Status: Untriaged - Notes: 
- [ ] `GXSetTevSwapMode (HW2)` - Status: Untriaged - Notes: 
- [ ] `GXSetTevSwapModeTable (HW2)` - Status: Untriaged - Notes: 
- [ ] `GXSetTevOrder` - Status: Untriaged - Notes: 
- [ ] `GXSetZTexture` - Status: Untriaged - Notes: 
- [ ] `GXSetNumTevStages` - Status: Untriaged - Notes: 

## Indirect Texturing
- [ ] `GXSetNumIndStages` - Status: Untriaged - Notes: 
- [ ] `GXSetIndTexOrder` - Status: Untriaged - Notes: 
- [ ] `GXSetIndTexCoordScale` - Status: Untriaged - Notes: 
- [ ] `GXSetIndTexMtx` - Status: Untriaged - Notes: 
- [ ] `GXSetTevIndWarp` - Status: Untriaged - Notes: 
- [ ] `GXSetTevIndTile` - Status: Untriaged - Notes: 
- [ ] `GXSetTevIndBumpST` - Status: Untriaged - Notes: 
- [ ] `GXSetTevIndRepeat` - Status: Untriaged - Notes: 
- [ ] `GXSetTevIndBumpXYZ` - Status: Untriaged - Notes: 
- [ ] `GXSetTevIndirect` - Status: Untriaged - Notes: 
- [ ] `GXSetTevDirect` - Status: Untriaged - Notes: 

## Pixel Processing
- [ ] `GXSetFog` - Status: Untriaged - Notes: 
- [ ] `GXInitFogAdjTable` - Status: Untriaged - Notes: 
- [ ] `GXSetFogRangeAdj` - Status: Untriaged - Notes: 
- [ ] `GXSetBlendMode` - Status: Untriaged - Notes: 
- [ ] `GXSetColorUpdate` - Status: Untriaged - Notes: 
- [ ] `GXSetAlphaUpdate` - Status: Untriaged - Notes: 
- [ ] `GXSetZMode` - Status: Untriaged - Notes: 
- [ ] `GXSetZCompLoc` - Status: Untriaged - Notes: 
- [ ] `GXSetPixelFmt` - Status: Untriaged - Notes: 
- [ ] `GXSetDither` - Status: Untriaged - Notes: 
- [ ] `GXSetDstAlpha` - Status: Untriaged - Notes: 
- [ ] `GXSetFieldMode` - Status: Untriaged - Notes: 
- [ ] `GXSetFieldMask` - Status: Untriaged - Notes: 

## Frame Buffer

### Render Modes
- [ ] `GXAdjustForOverscan` - Status: Untriaged - Notes: 
- [ ] `GXSetDispCopySrc` - Status: Untriaged - Notes: 
- [ ] `GXSetDispCopyDst` - Status: Untriaged - Notes: 
- [ ] `GXSetDispCopyFrame2Field` - Status: Untriaged - Notes: 
- [ ] `GXSetDispCopyGamma` - Status: Untriaged - Notes: 
- [ ] `GXSetDispCopyYScale` - Status: Untriaged - Notes: 
- [ ] `GXSetTexCopySrc` - Status: Untriaged - Notes: 
- [ ] `GXSetTexCopyDst` - Status: Untriaged - Notes: 
- [ ] `GXSetCopyClear` - Status: Untriaged - Notes: 
- [ ] `GXSetCopyFilter` - Status: Untriaged - Notes: 
- [ ] `GXSetCopyClamp` - Status: Untriaged - Notes: 
- [ ] `GXCopyDisp` - Status: Untriaged - Notes: 
- [ ] `GXCopyTex` - Status: Untriaged - Notes: 
- [ ] `GXClearBoundingBox` - Status: Untriaged - Notes: 
- [ ] `GXReadBoundingBox` - Status: Untriaged - Notes: 

## CPU Direct EFB Access
- [ ] `GXPokeAlphaMode` - Status: Untriaged - Notes: 
- [ ] `GXPokeAlphaRead` - Status: Untriaged - Notes: 
- [ ] `GXPokeAlphaUpdate` - Status: Untriaged - Notes: 
- [ ] `GXPokeBlendMode` - Status: Untriaged - Notes: 
- [ ] `GXPokeColorUpdate` - Status: Untriaged - Notes: 
- [ ] `GXPokeDstAlpha` - Status: Untriaged - Notes: 
- [ ] `GXPokeDither` - Status: Untriaged - Notes: 
- [ ] `GXPokeZMode` - Status: Untriaged - Notes: 
- [ ] `GXPokeARGB` - Status: Untriaged - Notes: 
- [ ] `GXPeekARGB` - Status: Untriaged - Notes: 
- [ ] `GXPokeZ` - Status: Untriaged - Notes: 
- [ ] `GXPeekZ` - Status: Untriaged - Notes: 
- [ ] `GXCompressZ16` - Status: Untriaged - Notes: 
- [ ] `GXDecompressZ16` - Status: Untriaged - Notes: 

## Graphics FIFO
- [ ] `GXInitFifoBase` - Status: Untriaged - Notes: 
- [ ] `GXInitFifoPtrs` - Status: Untriaged - Notes: 
- [ ] `GXInitFifoLimits` - Status: Untriaged - Notes: 
- [ ] `GXSetCPUFifo` - Status: Untriaged - Notes: 
- [ ] `GXGetCPUFifo` - Status: Untriaged - Notes: 
- [ ] `GXSetGPFifo` - Status: Untriaged - Notes: 
- [ ] `GXGetGPFIfo` - Status: Untriaged - Notes: 
- [ ] `GXSaveCPUFifo` - Status: Untriaged - Notes: 
- [ ] `GXGetFifoStatus` - Status: Untriaged - Notes: 
- [ ] `GXGetFifoPtrs` - Status: Untriaged - Notes: 
- [ ] `GXGetGPStatus` - Status: Untriaged - Notes: 
- [ ] `GXEnableBreakPt` - Status: Untriaged - Notes: 
- [ ] `GXDisableBreakPt` - Status: Untriaged - Notes: 
- [ ] `GXSetBreakPtCallback` - Status: Untriaged - Notes: 
- [ ] `GXGetCurrentGXThread` - Status: Untriaged - Notes: 
- [ ] `GXSetCurrentGXThread` - Status: Untriaged - Notes: 

## Graphics Pipeline Management
- [ ] `GXInit` - Status: Untriaged - Notes: 
- [ ] `GXAbortFrame` - Status: Untriaged - Notes: 
- [ ] `GXSetDrawSync` - Status: Untriaged - Notes: 
- [ ] `GXReadDrawSync` - Status: Untriaged - Notes: 
- [ ] `GXSetDrawSyncCallback` - Status: Untriaged - Notes: 
- [ ] `GXDrawDone` - Status: Untriaged - Notes: 
- [ ] `GXSetDrawDone` - Status: Untriaged - Notes: 
- [ ] `GXWaitDrawDone` - Status: Untriaged - Notes: 
- [ ] `GXSetDrawDoneCallback` - Status: Untriaged - Notes: 
- [ ] `GXFlush` - Status: Untriaged - Notes: 
- [ ] `GXPixModeSync` - Status: Untriaged - Notes: 
- [ ] `GXTexModeSync` - Status: Untriaged - Notes: 
- [ ] `GXSetVerifyLevel` - Status: Untriaged - Notes: 
- [ ] `GXSetVerifyCallback` - Status: Untriaged - Notes: 
- [ ] `GXRedirectWriteGatherPipe` - Status: Untriaged - Notes: 
- [ ] `GXRestoreWriteGatherPipe` - Status: Untriaged - Notes: 

## Performance Metrics
- [ ] `GXSetGPMetric` - Status: Untriaged - Notes: 
- [ ] `GXReadGPMetric` - Status: Untriaged - Notes: 
- [ ] `GXClearGPMetric` - Status: Untriaged - Notes: 
- [ ] `GXSetGP0Metric` - Status: Untriaged - Notes: 
- [ ] `GXReadGP0Metric` - Status: Untriaged - Notes: 
- [ ] `GXClearGP0Metric` - Status: Untriaged - Notes: 
- [ ] `GXSetGP1Metric` - Status: Untriaged - Notes: 
- [ ] `GXReadGP1Metric` - Status: Untriaged - Notes: 
- [ ] `GXClearGP1Metric` - Status: Untriaged - Notes: 
- [ ] `GXSetVCacheMetric` - Status: Untriaged - Notes: 
- [ ] `GXReadVCacheMetric` - Status: Untriaged - Notes: 
- [ ] `GXClearVCacheMetric` - Status: Untriaged - Notes: 
- [ ] `GXReadMemMetric` - Status: Untriaged - Notes: 
- [ ] `GXClearMemMetric` - Status: Untriaged - Notes: 
- [ ] `GXReadPixMetric` - Status: Untriaged - Notes: 
- [ ] `GXClearPixMetric` - Status: Untriaged - Notes: 

## Vertex Performance Calculator

## Procedural Models
- [ ] `GXDrawCube` - Status: Untriaged - Notes: 
- [ ] `GXDrawCylinder` - Status: Untriaged - Notes: 
- [ ] `GXDrawDodeca` - Status: Untriaged - Notes: 
- [ ] `GXDrawIcosahedron` - Status: Untriaged - Notes: 
- [ ] `GXDrawOctahedron` - Status: Untriaged - Notes: 
- [ ] `GXDrawSphere` - Status: Untriaged - Notes: 
- [ ] `GXDrawSphere1` - Status: Untriaged - Notes: 
- [ ] `GXDrawTorus` - Status: Untriaged - Notes: 

## Structures
- [ ] `GXColor` - Status: Untriaged - Notes: 
- [ ] `GXColorS10` - Status: Untriaged - Notes: 
- [ ] `GXFifoObj` - Status: Untriaged - Notes: 
- [ ] `GXLightObj` - Status: Untriaged - Notes: 
- [ ] `GXRenderModeObj` - Status: Untriaged - Notes: 
- [ ] `GXTexObj` - Status: Untriaged - Notes: 
- [ ] `GXTexRegion` - Status: Untriaged - Notes: 
- [ ] `GXTlutObj` - Status: Untriaged - Notes: 
- [ ] `GXTlutRegion` - Status: Untriaged - Notes: 
- [ ] `GXVtxAttrFmtList` - Status: Untriaged - Notes: 
- [ ] `GXVtxDescList` - Status: Untriaged - Notes: 
- [ ] `GXFogAdjTable` - Status: Untriaged - Notes: 

## Enumerated Types
- [ ] `GXAlphaOp` - Status: Untriaged - Notes: 
- [ ] `GXAlphaReadMode` - Status: Untriaged - Notes: 
- [ ] `GXAnisotropy` - Status: Untriaged - Notes: 
- [ ] `GXAttnFn` - Status: Untriaged - Notes: 
- [ ] `GXAttr` - Status: Untriaged - Notes: 
- [ ] `GXAttrType` - Status: Untriaged - Notes: 
- [ ] `GXBlendFactor` - Status: Untriaged - Notes: 
- [ ] `GXBlendMode` - Status: Untriaged - Notes: 
- [ ] `GXBool` - Status: Untriaged - Notes: 
- [ ] `GXChannelID` - Status: Untriaged - Notes: 
- [ ] `GXCITexFmt` - Status: Untriaged - Notes: 
- [ ] `GXClipMode` - Status: Untriaged - Notes: 
- [ ] `GXColorSrc` - Status: Untriaged - Notes: 
- [ ] `GXCompare` - Status: Untriaged - Notes: 
- [ ] `GXCompCnt` - Status: Untriaged - Notes: 
- [ ] `GXCompType` - Status: Untriaged - Notes: 
- [ ] `GXCopyMode` - Status: Untriaged - Notes: 
- [ ] `GXCullMode` - Status: Untriaged - Notes: 
- [ ] `GXDiffuseFn` - Status: Untriaged - Notes: 
- [ ] `GXDistAttnFn` - Status: Untriaged - Notes: 
- [ ] `GXFBClamp` - Status: Untriaged - Notes: 
- [ ] `GXFogType` - Status: Untriaged - Notes: 
- [ ] `GXGamma` - Status: Untriaged - Notes: 
- [ ] `GXIndTexAlphaSel` - Status: Untriaged - Notes: 
- [ ] `GXIndTexBiasSel` - Status: Untriaged - Notes: 
- [ ] `GXIndTexFormat` - Status: Untriaged - Notes: 
- [ ] `GXIndTexMtxID` - Status: Untriaged - Notes: 
- [ ] `GXIndTexScale` - Status: Untriaged - Notes: 
- [ ] `GXIndTexStageID` - Status: Untriaged - Notes: 
- [ ] `GXIndTexWrap` - Status: Untriaged - Notes: 
- [ ] `GXLightID` - Status: Untriaged - Notes: 
- [ ] `GXLogicOp` - Status: Untriaged - Notes: 
- [ ] `GXPerf0` - Status: Untriaged - Notes: 
- [ ] `GXPerf1` - Status: Untriaged - Notes: 
- [ ] `GXPixelFmt` - Status: Untriaged - Notes: 
- [ ] `GXPosNrmMtx` - Status: Untriaged - Notes: 
- [ ] `GXPrimitive` - Status: Untriaged - Notes: 
- [ ] `GXProjectionType` - Status: Untriaged - Notes: 
- [ ] `GXPTTexMtx` - Status: Untriaged - Notes: 
- [ ] `GXSpotFn` - Status: Untriaged - Notes: 
- [ ] `GXTevAlphaArg` - Status: Untriaged - Notes: 
- [ ] `GXTevBias` - Status: Untriaged - Notes: 
- [ ] `GXTevClampMode` - Status: Untriaged - Notes: 
- [ ] `GXTevColorArg` - Status: Untriaged - Notes: 
- [ ] `GXTevColorChan` - Status: Untriaged - Notes: 
- [ ] `GXTevKAlphaSel` - Status: Untriaged - Notes: 
- [ ] `GXTevKColorID` - Status: Untriaged - Notes: 
- [ ] `GXTevKColorSel` - Status: Untriaged - Notes: 
- [ ] `GXTevMode` - Status: Untriaged - Notes: 
- [ ] `GXTevOp` - Status: Untriaged - Notes: 
- [ ] `GXTevRegID` - Status: Untriaged - Notes: 
- [ ] `GXTevScale` - Status: Untriaged - Notes: 
- [ ] `GXTevStageID` - Status: Untriaged - Notes: 
- [ ] `GXTevSwapSel` - Status: Untriaged - Notes: 
- [ ] `GXTexCacheSize` - Status: Untriaged - Notes: 
- [ ] `GXTexCoordID` - Status: Untriaged - Notes: 
- [ ] `GXTexFilter` - Status: Untriaged - Notes: 
- [ ] `GXTexFmt` - Status: Untriaged - Notes: 
- [ ] `GXTexGenSrc` - Status: Untriaged - Notes: 
- [ ] `GXTexGenType` - Status: Untriaged - Notes: 
- [ ] `GXTexMapID` - Status: Untriaged - Notes: 
- [ ] `GXTexMtx` - Status: Untriaged - Notes: 
- [ ] `GXTexMtxType` - Status: Untriaged - Notes: 
- [ ] `GXTexOffset` - Status: Untriaged - Notes: 
- [ ] `GXTexWrapMode` - Status: Untriaged - Notes: 
- [ ] `GXTlut` - Status: Untriaged - Notes: 
- [ ] `GXTlutFmt` - Status: Untriaged - Notes: 
- [ ] `GXTlutSize` - Status: Untriaged - Notes: 
- [ ] `GXVCachePerf` - Status: Untriaged - Notes: 
- [ ] `GXVerifyLevel` - Status: Untriaged - Notes: 
- [ ] `GXVtxFmt` - Status: Untriaged - Notes: 
- [ ] `GXZFmt16` - Status: Untriaged - Notes: 
- [ ] `GXZTexOp` - Status: Untriaged - Notes: 

## Color Format
- [ ] `GXPackedRGB565` - Status: Untriaged - Notes: 
- [ ] `GXPackedRGB5A3` - Status: Untriaged - Notes: 
- [ ] `GXPackedRGBA4` - Status: Untriaged - Notes: 
