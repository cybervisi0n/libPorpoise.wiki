# GXInitTexObjUserData

- Category: `Texture`
- Matrix Status: `Implemented`
- Matrix Notes: Verified against SDK docs/source; sets user-data pointer associated with `GXTexObj` and is retrievable via `GXGetTexObjUserData`.
- Matrix Link: [[Gfx-GX-API-Matrix]]

## Official SDK (Reference)

- Manual page: `reference/man/gfx/gx/Texture/GXInitTexObjUserData.html`
- SDK source: `reference/ACGC-PC-Port/src/static/dolphin/gx/GXTexture.c` (`GXInitTexObjUserData`)
- SDK behavior:
  - Signature: `void GXInitTexObjUserData(GXTexObj* obj, void* user_data)`.
  - Stores an application-defined pointer in the texture object.
  - Pointer is returned by `GXGetTexObjUserData`.

## libPorpoise Implementation

- Public API declaration: `include/dolphin/gx/GXTexture.h`
- Runtime implementation: `src/gx/pc_gx_texture.c`
- Behavior:
  - Uses SDK-style signature with `void* user_data`.
  - Stores user data in a per-`GXTexObj` side table (needed because PC `GXTexObj` storage differs from SDK internal layout).
  - `GXInitTexObj` clears existing user data for an object before reinit.
  - `GXGetTexObjUserData` returns the same pointer previously set.
  - Fail-soft null handling is used on PC (`obj == NULL` returns safely).

## SDK vs Porpoise Diff

- Signature parity:
  - SDK: `GXInitTexObjUserData(GXTexObj*, void*)`
  - Porpoise: same
- Behavioral parity:
  - SDK: stores user pointer in texture object and getter returns it.
  - Porpoise: stores/returns the user pointer with equivalent observable behavior.
- Known divergence:
  - Storage location differs internally (side-table vs SDK struct field), but API behavior is equivalent.
  - SDK asserts null object in debug; Porpoise fail-soft returns.

## Validation Checklist

- [ ] GX demo coverage checked
- [ ] Pikmin usage path checked
- [x] Matrix status updated if needed
- [x] Notes updated with concrete file/function references

## Working Notes

- This function is metadata-only and does not alter GL state directly.
