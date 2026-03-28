# Prog - OS API Matrix

Function-by-function tracking list for libPorpoise OS coverage.

Legend:
- Status: `Untriaged` / `Implemented` / `Partial` / `Stub` / `Missing`
- Check the box when status + notes are verified against behavior and tests.


## Address Conversion

- [ ] `OSPhysicalToCached` - Status: Implemented - Notes: Macro implemented in `include/dolphin/os/OSUtil.h` (address base conversion).
- [ ] `OSPhysicalToUncached` - Status: Implemented - Notes: Macro implemented in `include/dolphin/os/OSUtil.h` (address base conversion).
- [ ] `OSCachedToPhysical` - Status: Implemented - Notes: Macro implemented in `include/dolphin/os/OSUtil.h` (address base conversion).
- [ ] `OSUncachedToPhysical` - Status: Implemented - Notes: Macro implemented in `include/dolphin/os/OSUtil.h` (address base conversion).
- [ ] `OSCachedToUncached` - Status: Implemented - Notes: Macro implemented in `include/dolphin/os/OSUtil.h` (address base conversion).
- [ ] `OSUncachedToCached` - Status: Implemented - Notes: Macro implemented in `include/dolphin/os/OSUtil.h` (address base conversion).
- [ ] `OSRoundUp32B` - Status: Implemented - Notes: Macro implemented in `include/dolphin/os/OSUtil.h`.
- [ ] `OSRoundDown32B` - Status: Implemented - Notes: Macro implemented in `include/dolphin/os/OSUtil.h`.

## Alarm

- [ ] `OSInitAlarm` - Status: Implemented - Notes: Explicitly initializes alarm backend (`InitAlarmSystem`) in `src/os/OSAlarm.c`.
- [ ] `OSSetAlarm` - Status: Implemented - Notes: One-shot scheduling via sorted queue; now safely re-arms existing alarm object by dequeuing before insert.
- [ ] `OSSetPeriodicAlarm` - Status: Implemented - Notes: Periodic schedule/reschedule works and now safely re-arms existing alarm object.
- [ ] `OSCancelAlarm` - Status: Implemented - Notes: Queue removal path hardened via shared locked remove helper with queue-membership validation.

## Arena

- [ ] `OSAllocFromArenaHi` - Status: Implemented - Notes: Implemented in `src/os/OS.c`; alignment-aware high-end bump allocator using `uintptr_t` math, returns `NULL` on unset arena or out-of-space.
- [ ] `OSAllocFromArenaLo` - Status: Implemented - Notes: Implemented in `src/os/OS.c`; alignment-aware low-end bump allocator using `uintptr_t` math, returns `NULL` on unset arena or out-of-space.
- [ ] `OSGetArenaHi` - Status: Implemented - Notes: Implemented in `src/os/OS.c` (returns current default arena high pointer).
- [ ] `OSGetArenaLo` - Status: Implemented - Notes: Implemented in `src/os/OS.c` (returns current default arena low pointer).
- [ ] `OSSetArenaHi` - Status: Implemented - Notes: Implemented in `src/os/OS.c` (sets default arena high pointer).
- [ ] `OSSetArenaLo` - Status: Implemented - Notes: Implemented in `src/os/OS.c` (sets default arena low pointer).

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

- [ ] `OSf32tos16` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSf32tos8` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSf32tou16` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSf32tou8` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSInitFastCast` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSs16tof32` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSs8tof32` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSu16tof32` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSu8tof32` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).

## Idle Function

- [ ] `OSGetIdleFunction` - Status: Untriaged - Notes: 
- [ ] `OSSetIdleFunction` - Status: Untriaged - Notes: 

## Initialization

- [ ] `OSGetConsoleType` - Status: Untriaged - Notes: 
- [ ] `OSInit` - Status: Untriaged - Notes: 
- [ ] `OSGetPhysicalMemSize` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSGetConsoleSimulatedMemSize` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).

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

- [ ] `OSInitStopwatch` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSStartStopwatch` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSStopStopwatch` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSCheckStopwatch` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSResetStopwatch` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
- [ ] `OSDumpStopwatch` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).

## Synchronization

- [ ] `PPCSync` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).

## Time

- [ ] `OSGetTime` - Status: Untriaged - Notes: 
- [ ] `OSGetTick` - Status: Untriaged - Notes: 
- [ ] `OSTicksToCycles` - Status: Missing - Notes: No symbol found in src/os + include/dolphin/os (first-pass scan).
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

