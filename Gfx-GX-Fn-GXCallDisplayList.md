# GXCallDisplayList

- Category: `Display List`
- Matrix Status: `Partial`
- Matrix Notes: Verified required 32-byte alignment/length checks and non-nested guard; execution path supports recorded custom ops plus a substantial raw-command decode path, but not the full hardware command space.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual root: `reference/rvlsdk/man/en_US/gx`
- Primary SDK source area: `demos/PikminDemo/src/gx` (GC-style Dolphin GX source)
- Notes:
  - [ ] Confirm official signature/prototype
  - [ ] Confirm documented side effects (register/state updates)
  - [ ] Confirm special behavior and edge cases from manual

## libPorpoise Implementation

- Runtime implementation area: `src/gx`
- Public API surface: `include/dolphin/gx`
- Notes:
  - [ ] Confirm API signature matches SDK
  - [ ] Confirm state writes match SDK semantics
  - [ ] Confirm backend behavior in PC renderer path

## SDK vs Porpoise Diff

- Signature parity:
  - SDK:
  - Porpoise:
- Behavioral parity:
  - SDK:
  - Porpoise:
- Known divergence:
  - 

## Validation Checklist

- [ ] GX demo coverage checked
- [ ] Pikmin usage path checked
- [ ] Matrix status updated if needed
- [ ] Notes updated with concrete file/function references

## Working Notes

- Docs checked against `reference/man/gfx/gx/DisplayList/GXCallDisplayList.html` and SDK source in `reference/gx/GXDisplayList.c`.
- Runtime checked in `src/gx/pc_gx.c`:
  - Enforces non-nested behavior (`g_pc_gx_dl.active` guard).
  - Enforces SDK-required alignment/size constraints:
    - `list` pointer must be 32-byte aligned and non-null.
    - `nbytes` must be non-zero and 32-byte aligned.
  - Flushes pending CPU-side primitive state before DL execution (`pc_gx_commit_pending_and_flush()`).
  - Executes recorded commands via:
    - custom-op fast path (`pc_gx_dl_try_execute_custom`)
    - raw command decode fallback (`pc_gx_dl_execute_raw`).
- Result: remains `Partial`, consistent with manual emulator limitations (not full hardware command-space coverage).
