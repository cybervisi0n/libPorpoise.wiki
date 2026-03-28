# Gfx - MTX API Matrix

Function-by-function tracking list for libPorpoise MTX/Vec coverage.

Legend:
- Status: `Untriaged` / `Implemented` / `Partial` / `Stub` / `Missing`
- Check the box when status + notes are verified against behavior and tests.


## General
- [ ] `MTXConcat` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXCopy` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXIdentity` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXInverse` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXMultVec` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXMultVecSR` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXMultVecArray` - Status: Missing - Notes: No symbol found for: MTXMultVecArray (first-pass scan include/src).
- [ ] `MTXMultVecArraySR` - Status: Missing - Notes: No symbol found for: MTXMultVecArraySR (first-pass scan include/src).
- [ ] `MTXRowCol` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXTranspose` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Model
- [ ] `MTXQuat` - Status: Missing - Notes: No symbol found for: MTXQuat (first-pass scan include/src).
- [ ] `MTXRotAxisDeg` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXRotAxisRad` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXRotDeg` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXRotRad` - Status: Missing - Notes: No symbol found for: MTXRotRad (first-pass scan include/src).
- [ ] `MTXRotTrig` - Status: Missing - Notes: No symbol found for: MTXRotTrig (first-pass scan include/src).
- [ ] `MTXScale` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXTrans` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## View
- [ ] `MTXLookAt` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Projection
- [ ] `MTXFrustum` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXOrtho` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXPerspective` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Stack
- [ ] `MTXAllocStack` - Status: Missing - Notes: No symbol found for: MTXAllocStack (first-pass scan include/src).
- [ ] `MTXFreeStack` - Status: Missing - Notes: No symbol found for: MTXFreeStack (first-pass scan include/src).
- [ ] `MTXGetStackPtr` - Status: Missing - Notes: No symbol found for: MTXGetStackPtr (first-pass scan include/src).
- [ ] `MTXInitStack` - Status: Missing - Notes: No symbol found for: MTXInitStack (first-pass scan include/src).
- [ ] `MTXPop` - Status: Missing - Notes: No symbol found for: MTXPop (first-pass scan include/src).
- [ ] `MTXPush` - Status: Missing - Notes: No symbol found for: MTXPush (first-pass scan include/src).
- [ ] `MTXPushFwd` - Status: Missing - Notes: No symbol found for: MTXPushFwd (first-pass scan include/src).
- [ ] `MTXPushInv` - Status: Missing - Notes: No symbol found for: MTXPushInv (first-pass scan include/src).
- [ ] `MTXPushInvXpose` - Status: Missing - Notes: No symbol found for: MTXPushInvXpose (first-pass scan include/src).

## Vector
- [ ] `VECAdd` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `VECCrossProduct` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `VECDistance` - Status: Missing - Notes: No symbol found for: VECDistance (first-pass scan include/src).
- [ ] `VECDotProduct` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `VECHalfAngle` - Status: Missing - Notes: No symbol found for: VECHalfAngle (first-pass scan include/src).
- [ ] `VECMag` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `VECNormalize` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `VECReflect` - Status: Missing - Notes: No symbol found for: VECReflect (first-pass scan include/src).
- [ ] `VECScale` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `VECSquareDistance` - Status: Missing - Notes: No symbol found for: VECSquareDistance (first-pass scan include/src).
- [ ] `VECSquareMag` - Status: Missing - Notes: No symbol found for: VECSquareMag (first-pass scan include/src).
- [ ] `VECSubtract` - Status: Missing - Notes: No symbol found for: VECSubtract (first-pass scan include/src).

## Texture Projection
- [ ] `MTXLightFrustum` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXLightOrtho` - Status: Missing - Notes: No symbol found for: MTXLightOrtho (first-pass scan include/src).
- [ ] `MTXLightPerspective` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Paired Single Operations
- [ ] `PSMTXConcat` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `PSMTXMultVecArray` - Status: Missing - Notes: No symbol found for: PSMTXMultVecArray (first-pass scan include/src).
- [ ] `PSMTXReorder` - Status: Missing - Notes: No symbol found for: PSMTXReorder (first-pass scan include/src).
- [ ] `PSMTXROMultVecArray` - Status: Missing - Notes: No symbol found for: PSMTXROMultVecArray (first-pass scan include/src).

## Unit Conversion
- [ ] `MTXDegToRad` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MTXRadToDeg` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).

## Structures
- [ ] `Mtx,MtxPtr` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `Mtx44,Mtx44Ptr` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `MtxStack,MtxStackPtr` - Status: Missing - Notes: No symbol found for: MtxStack, MtxStackPtr (first-pass scan include/src).
- [ ] `Point3d,Point3dPtr` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `Quaternion,QuaternionPtr` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `ROMtx, ROMtxPtr` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
- [ ] `Vec,VecPtr` - Status: Implemented - Notes: Symbol found in include/src (first-pass scan).
