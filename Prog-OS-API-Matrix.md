# Prog - OS API Matrix

Function-by-function tracking list for libPorpoise OS coverage.

Legend:
- Status: `Untriaged` / `Implemented` / `Partial` / `Stub` / `Missing`
- Check the box when status + notes are verified against behavior and tests.


## Address Conversion

- [ ] `OSPhysicalToCached` - Status: Untriaged - Notes: 
- [ ] `OSPhysicalToUncached` - Status: Untriaged - Notes: 
- [ ] `OSCachedToPhysical` - Status: Untriaged - Notes: 
- [ ] `OSUncachedToPhysical` - Status: Untriaged - Notes: 
- [ ] `OSCachedToUncached` - Status: Untriaged - Notes: 
- [ ] `OSUncachedToCached` - Status: Untriaged - Notes: 
- [ ] `OSRoundUp32B` - Status: Untriaged - Notes: 
- [ ] `OSRoundDown32B` - Status: Untriaged - Notes: 

## Alarm

- [ ] `OSInitAlarm` - Status: Untriaged - Notes: 
- [ ] `OSSetAlarm` - Status: Untriaged - Notes: 
- [ ] `OSSetPeriodicAlarm` - Status: Untriaged - Notes: 
- [ ] `OSCancelAlarm` - Status: Untriaged - Notes: 

## Arena

- [ ] `OSAllocFromArenaHi` - Status: Untriaged - Notes: 
- [ ] `OSAllocFromArenaLo` - Status: Untriaged - Notes: 
- [ ] `OSGetArenaHi` - Status: Untriaged - Notes: 
- [ ] `OSGetArenaLo` - Status: Untriaged - Notes: 
- [ ] `OSSetArenaHi` - Status: Untriaged - Notes: 
- [ ] `OSSetArenaLo` - Status: Untriaged - Notes: 

## Cache

- [ ] `DCFlushRange` - Status: Untriaged - Notes: 
- [ ] `DCFlushRangeNoSync` - Status: Untriaged - Notes: 
- [ ] `DCFreeze` - Status: Untriaged - Notes: 
- [ ] `DCInvalidateRange` - Status: Untriaged - Notes: 
- [ ] `DCStoreRange` - Status: Untriaged - Notes: 
- [ ] `DCStoreRangeNoSync` - Status: Untriaged - Notes: 
- [ ] `DCTouchRange` - Status: Untriaged - Notes: 
- [ ] `DCUnfreeze` - Status: Untriaged - Notes: 
- [ ] `DCZeroRange` - Status: Untriaged - Notes: 
- [ ] `ICFreeze` - Status: Untriaged - Notes: 
- [ ] `ICInvalidateRange` - Status: Untriaged - Notes: 
- [ ] `ICUnfreeze` - Status: Untriaged - Notes: 
- [ ] `LCDisable` - Status: Untriaged - Notes: 
- [ ] `LCEnable` - Status: Untriaged - Notes: 
- [ ] `LCGetBase` - Status: Untriaged - Notes: 
- [ ] `LCFlushQueue` - Status: Untriaged - Notes: 
- [ ] `LCLoadBlocks` - Status: Untriaged - Notes: 
- [ ] `LCLoadData` - Status: Untriaged - Notes: 
- [ ] `LCQueueLength` - Status: Untriaged - Notes: 
- [ ] `LCQueueWait` - Status: Untriaged - Notes: 
- [ ] `LCStoreBlocks` - Status: Untriaged - Notes: 
- [ ] `LCStoreData` - Status: Untriaged - Notes: 

## Error

- [ ] `ASSERT` - Status: Untriaged - Notes: 
- [ ] `ASSERTMSG` - Status: Untriaged - Notes: 
- [ ] `OSHalt` - Status: Untriaged - Notes: 
- [ ] `OSReport` - Status: Untriaged - Notes: 
- [ ] `OSSetErrorHandler` - Status: Untriaged - Notes: 

## FastCast

- [ ] `OSf32tos16` - Status: Untriaged - Notes: 
- [ ] `OSf32tos8` - Status: Untriaged - Notes: 
- [ ] `OSf32tou16` - Status: Untriaged - Notes: 
- [ ] `OSf32tou8` - Status: Untriaged - Notes: 
- [ ] `OSInitFastCast` - Status: Untriaged - Notes: 
- [ ] `OSs16tof32` - Status: Untriaged - Notes: 
- [ ] `OSs8tof32` - Status: Untriaged - Notes: 
- [ ] `OSu16tof32` - Status: Untriaged - Notes: 
- [ ] `OSu8tof32` - Status: Untriaged - Notes: 

## Idle Function

- [ ] `OSGetIdleFunction` - Status: Untriaged - Notes: 
- [ ] `OSSetIdleFunction` - Status: Untriaged - Notes: 

## Initialization

- [ ] `OSGetConsoleType` - Status: Untriaged - Notes: 
- [ ] `OSInit` - Status: Untriaged - Notes: 
- [ ] `OSGetPhysicalMemSize` - Status: Untriaged - Notes: 
- [ ] `OSGetConsoleSimulatedMemSize` - Status: Untriaged - Notes: 

## Interrupt

- [ ] `OSDisableInterrupts` - Status: Untriaged - Notes: 
- [ ] `OSEnableInterrupts` - Status: Untriaged - Notes: 
- [ ] `OSRestoreInterrupts` - Status: Untriaged - Notes: 

## Memory Allocation

- [ ] `OSAddToHeap` - Status: Untriaged - Notes: 
- [ ] `OSAlloc` - Status: Untriaged - Notes: 
- [ ] `OSAllocFixed` - Status: Untriaged - Notes: 
- [ ] `OSAllocFromHeap` - Status: Untriaged - Notes: 
- [ ] `OSCheckHeap` - Status: Untriaged - Notes: 
- [ ] `OSCreateHeap` - Status: Untriaged - Notes: 
- [ ] `OSDestroyHeap` - Status: Untriaged - Notes: 
- [ ] `OSDumpHeap` - Status: Untriaged - Notes: 
- [ ] `OSFree` - Status: Untriaged - Notes: 
- [ ] `OSFreeToHeap` - Status: Untriaged - Notes: 
- [ ] `OSInitAlloc` - Status: Untriaged - Notes: 
- [ ] `OSSetCurrentHeap` - Status: Untriaged - Notes: 

## Reset Button

- [ ] `OSGetResetSwitchState` - Status: Untriaged - Notes: 
- [ ] `OSSetResetCallback` - Status: Untriaged - Notes: 

## Stack

- [ ] `OSGetStackPointer` - Status: Untriaged - Notes: 
- [ ] `OSSwitchFiber` - Status: Untriaged - Notes: 
- [ ] `OSSwitchStack` - Status: Untriaged - Notes: 

## Stopwatch

- [ ] `OSInitStopwatch` - Status: Untriaged - Notes: 
- [ ] `OSStartStopwatch` - Status: Untriaged - Notes: 
- [ ] `OSStopStopwatch` - Status: Untriaged - Notes: 
- [ ] `OSCheckStopwatch` - Status: Untriaged - Notes: 
- [ ] `OSResetStopwatch` - Status: Untriaged - Notes: 
- [ ] `OSDumpStopwatch` - Status: Untriaged - Notes: 

## Synchronization

- [ ] `PPCSync` - Status: Untriaged - Notes: 

## Time

- [ ] `OSGetTime` - Status: Untriaged - Notes: 
- [ ] `OSGetTick` - Status: Untriaged - Notes: 
- [ ] `OSTicksToCycles` - Status: Untriaged - Notes: 
- [ ] `OSTicksToSeconds` - Status: Untriaged - Notes: 
- [ ] `OSTicksToMilliseconds` - Status: Untriaged - Notes: 
- [ ] `OSTicksToMicroseconds` - Status: Untriaged - Notes: 
- [ ] `OSTicksToNanoseconds` - Status: Untriaged - Notes: 
- [ ] `OSSecondsToTicks` - Status: Untriaged - Notes: 
- [ ] `OSMillisecondsToTicks` - Status: Untriaged - Notes: 
- [ ] `OSMicrosecondsToTicks` - Status: Untriaged - Notes: 
- [ ] `OSNanosecondsToTicks` - Status: Untriaged - Notes: 

## Thread

- [ ] `OSCancelThread` - Status: Untriaged - Notes: 
- [ ] `OSCheckActiveThreads` - Status: Untriaged - Notes: 
- [ ] `OSCreateThread` - Status: Untriaged - Notes: 
- [ ] `OSDetachThread` - Status: Untriaged - Notes: 
- [ ] `OSDisableScheduler` - Status: Untriaged - Notes: 
- [ ] `OSEnableScheduler` - Status: Untriaged - Notes: 
- [ ] `OSExitThread` - Status: Untriaged - Notes: 
- [ ] `OSGetCurrentThread` - Status: Untriaged - Notes: 
- [ ] `OSGetThreadPriority` - Status: Untriaged - Notes: 
- [ ] `OSInitThreadQueue` - Status: Untriaged - Notes: 
- [ ] `OSIsThreadSuspended` - Status: Untriaged - Notes: 
- [ ] `OSIsThreadTerminated` - Status: Untriaged - Notes: 
- [ ] `OSJoinThread` - Status: Untriaged - Notes: 
- [ ] `OSResumeThread` - Status: Untriaged - Notes: 
- [ ] `OSSetThreadPriority` - Status: Untriaged - Notes: 
- [ ] `OSSleepThread` - Status: Untriaged - Notes: 
- [ ] `OSSuspendThread` - Status: Untriaged - Notes: 
- [ ] `OSWakeupThread` - Status: Untriaged - Notes: 
- [ ] `OSYieldThread` - Status: Untriaged - Notes: 

## Thread Synchronization

- [ ] `OSInitCond` - Status: Untriaged - Notes: 
- [ ] `OSInitMessageQueue` - Status: Untriaged - Notes: 
- [ ] `OSInitMutex` - Status: Untriaged - Notes: 
- [ ] `OSJamMessage` - Status: Untriaged - Notes: 
- [ ] `OSLockMutex` - Status: Untriaged - Notes: 
- [ ] `OSReceiveMessage` - Status: Untriaged - Notes: 
- [ ] `OSSendMessage` - Status: Untriaged - Notes: 
- [ ] `OSSignalCond` - Status: Untriaged - Notes: 
- [ ] `OSTryLockMutex` - Status: Untriaged - Notes: 
- [ ] `OSUnlockMutex` - Status: Untriaged - Notes: 
- [ ] `OSWaitCond` - Status: Untriaged - Notes: 
