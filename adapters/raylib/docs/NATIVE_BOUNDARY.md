# Native Boundary Policy

`orquium-raylib` is intentionally `kind = "cpp"`. Its native boundary is
audited and documented rather than hidden.

## Safe layer

- Window creation/destruction, frame guard, audio device and common 2D shape,
  sprite and text drawing use the safe wrappers from `raylib-penguscript`.
- Gameplay modules never import this adapter package and never see `unsafe`,
  `raw<T>`, `extern` or raylib types.
- The adapter's public entry points return neutral Orquium values or RAII
  wrapper handles from the pinned raylib package. No user code needs to open an
  `unsafe` block.

## Internal native layer

The following operations are isolated in adapter modules behind `unsafe`
blocks:

- `native/input_capture.pengu`: polling numeric keys, pointer buttons, wheel,
  touches, text characters and gamepad state.
- `src/render_support.pengu`: linear-to-sRGB channel conversion and raw raylib
  value construction.
- `native/render_host.pengu`: `BeginMode2D`/`EndMode2D`, scissor, render-target
  mode, blend mode and raw texture/text draw calls while a safe `FrameGuard` is
  active.
- `native/host_state.pengu` and `native/assets_host.pengu`: raw raylib resources
  owned by `RaylibHost` and validated/unloaded on release or destruction.
- `native/audio_host.pengu`: raw raylib audio playback, streaming update, volume,
  pitch, pan, fades and voice tracking.
- `native/window_host.pengu`: raw frame delta query.

The native calls are deterministic main-thread operations. No native callback,
global registry or thread escapes the adapter.

## Why some calls use raw bindings

Some safe wrapper methods on raylib handle runes collide by short type name
with Orquium's own `TextureHandle`, `FontHandle`, `SoundHandle` and
`MusicHandle` when imported across package realms. To keep the boundary
predictable, the adapter stores raw raylib resources in `RaylibHost` and owns
their lifetime explicitly, while still using the safe window/frame/audio-device
wrappers. This keeps the adapter simple to audit and prevents wrapper method
resolution from becoming part of the public contract.

## Extension rule

A new native feature is added only inside an adapter module, documented in
`CAPABILITIES.md`, validated against handles and budgets, and reported through
neutral diagnostics. Portable gameplay cannot depend on adapter-only behavior.

## F6 3D and spatial audio additions

- The 3D executor lives in `native/render_host.pengu` and uses raylib raw
  functions for `BeginMode3D`/`EndMode3D`, viewport and matrix overrides,
  depth/backface state toggles and shader uniform access. The embedded basic-lit
  GLSL source and its shader handle are adapter-owned in `RaylibHost`; games
  never supply raw shader code or backend handles.
- Shader/material wrapper calls are isolated in
  `native/raylib_wrapper_support.pengu` (a separate realm module) to avoid
  same-short-name rune collisions between the pure core and raylib safe
  wrappers. `native/assets_host.pengu` loads generated primitive meshes,
  default material slots and portable shader-profile descriptors. Mesh and
  material handles are stored in `RaylibHost` and released after presentation
  acknowledgement or host destruction.
- Spatial audio is computed adapter-side from neutral positions because raylib
  has no 3D listener API; `native/audio_host.pengu` applies the core neutral
  attenuation/pan helpers and implements music crossfade through the existing
  voice/fade tables. No unsafe access leaks into public adapter signatures.
