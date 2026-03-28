# Prog - OS

## Scope

Core OS services used by libPorpoise and demos: threads, alarms, message queues, heaps, timing, panic/report.

## API Coverage

- Implemented: primary runtime primitives required by demos and Pikmin boot path
- Partial: edge-case semantics and timing parity in some thread/alarm paths
- Missing: document as discovered

## Behavior Notes

- Heap auto-init behavior exists for PC startup convenience.
- Shutdown/reset path is wired for desktop process exit.

## Known Issues

- [ ] Verify parity for message queue corner cases under heavy async load.

## Validation

- Demos tested: multiple GX demos (runtime stable)
- Pikmin impact: boot + load-thread flow active
- Last verified commit: `6879cd0`

## Next Work

1. Add targeted OS primitive regression tests.
2. Document differences from strict SDK semantics where intentional.