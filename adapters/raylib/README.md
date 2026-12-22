# orquium-raylib

`orquium-raylib` is the C++-backed raylib host adapter for the pure
[Orquium](../../README.md) core. It turns neutral `InputSnapshot`, `UiClaims`,
`DrawList`, `AssetTable`, `AudioFrame` and `FrameOutput` values into a real
window, renderer, asset loader and audio device without allowing raylib types
into gameplay scenes or systems.

The package is `kind = "cpp"` and depends on pinned commits of `orquium` and
`raylib-penguscript`. The lock file is versioned. Game code depends on
`orquium`; only the backend entry point imports `orquium-raylib` and the raylib
window type.

## Native boundary

- Public application and game code uses safe Orquium values and the adapter's
  top-level functions. It never writes `unsafe`, `raw<T>` or `extern`.
- Window opening, frame guard, audio device and most 2D primitives use the
  safe wrappers from `raylib-penguscript`.
- Input polling, buffer state transitions (2D camera, scissor, render target,
  blend mode), raw resource lifetime and audio calls live in this adapter's
  source modules behind `unsafe` blocks. See
  [docs/NATIVE_BOUNDARY.md](docs/NATIVE_BOUNDARY.md).
- raylib handles are stored only in `RaylibHost` and are never exposed in
  public contracts. Game commands carry generational Orquium handles that are
  validated against the authoritative `AssetTable` before use.
- Unsupported 3D commands and invalid assets are skipped with
  `FrameDiagnostics` counters instead of causing panics or mutating gameplay
  state.

## Installation

From a backend application package:

```sh
pengu add https://github.com/TuGatito/orquium --ref ab90583
pengu add https://github.com/TuGatito/raylib-penguscript --ref 77547f8cb97845422b6913650b0f1ae64d692d95
```

The application package must be `kind = "cpp"` because raylib compiles native
sources. Gameplay modules stay pure and import only `orquium`.

For local development in this repository:

```sh
cd adapters/raylib
pengu install --frozen
```

## Minimal backend entry point

```pengu
invoke "orquium/src/lib" as orquium
invoke "orquium-raylib/src/lib" as raylib_adapter

main = -> void
  window = raylib_adapter::open_raylib_window(640, 360, "My game")
  device = raylib_adapter::open_raylib_audio_device()
  mut adapter_host = raylib_adapter::RaylibHost()
  -- run the pure Orquium frame functions, then:
  -- adapter::execute_audio_frame(...)
  -- adapter::render_frame(...)
  -- adapter::process_host_requests(...)
```

## Frame integration

Recommended per-frame order (matching `docs/FRAME_CONTRACT.md`):

1. `capture_raylib_input(window)` produces the raw neutral `InputSnapshot`.
2. `raylib_frame_delta_seconds()` supplies wall-clock delta to `FixedClock`.
3. Apply pending asset completions, intents and transitions in pure code.
4. Feed `InputGate.begin_frame(...)` and run fixed/variable simulation.
5. Extract the `DrawList` and append audio commands.
6. Flush asset load requests with `process_asset_requests(...)`. Raylib loads
   synchronously on the main thread; completions are values applied to
   `AssetTable.complete_load` on the next frame's stage 2.
7. Execute audio commands with
   `execute_audio_frame(...)` and draw commands with `render_frame(...)`.
   `render_frame` opens a `FrameGuard`, executes commands in order and presents
   when the frame closes.
8. Apply host requests with `process_host_requests(...)`. A quit request is
   returned as a boolean so the entry loop can stop cooperatively; cursor
   visibility/capture requests are applied through the window wrapper.
9. After presentation, acknowledge queued releases with
   `apply_asset_releases(...)`.

## Running Pong and the smoke test

From `adapters/raylib`:

```sh
pengu run examples/pong/main.pengu
```

Controls: `W`/`S` move the left paddle and arrow Up/Down move the right
paddle. `Esc` closes the window. The example requests the texture
`examples/pong/assets/ball.png` and the sound `examples/pong/assets/beep.wav`,
renders the core Pong scene's `DrawList`, draws the score with the host default
font and plays the sound command when a point is scored.

A three-frame window/audio smoke test verifies real asset loading, one missing
asset failure value, deferred release acknowledgement and audio execution:

```sh
pengu run examples/pong/smoke.pengu
```

It needs an available display and audio device. The smoke test builds a native
window only for the duration of those checks and exits with status 0 while
printing `raylib adapter smoke finished`.

## Verification

```sh
cd adapters/raylib
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src native tests examples
pengu build examples/pong/main.pengu
pengu build examples/pong/smoke.pengu
pengu audit
```

The pure tests cover input mapping, color/geometry conversion, draw preflight
validation, asset lifecycle including retry and stale generations, audio
preflight, host request interpretation and declared capabilities. Display smoke
is separate because headless CI may have no X11/Wayland server or audio device.

## Known limitations in F4

- 3D render execution, meshes, materials and shaders are declared by the core
  contract but skipped by this adapter with diagnostics; light execution is
  deferred to F6.
- Asset requests supported in F4: texture, font, sound, music and render target.
  Other kinds return failed completions. Loading is main-thread and
  stage-based, not a background worker.
- Font loading uses the `RaylibHost.font_loading_size` configuration (32 pixels
  by default). Text drawing uses zero extra letter spacing and raylib's
  top-left text anchor. `measure_text` is available for F5 font metrics.
- Render-target dimensions come from `RaylibHost` configuration (320×180 by
  default), not from the asset key.
- Audio supports sound/music play, stop, pause, volume, pitch, pan, linear
  fades, looping and bus volumes. One raylib sound resource is used per loaded
  sound, so retriggering the same sound restarts that sound rather than
  creating aliases; maximum voices rejects new sound plays with a diagnostic.
  Spatial sounds are skipped and listener updates are ignored because spatial
  audio is declared unsupported.
- Cursor visibility/capture and cooperative quit use the neutral host request
  contract. Fullscreen and window resizing are adapter-specific functions
  (`toggle_raylib_fullscreen`, `resize_raylib_window`) pending a future core
  host-request extension.
- See [docs/CAPABILITIES.md](docs/CAPABILITIES.md) and
  [docs/ASSETS.md](docs/ASSETS.md) for the capability table and adapter asset
  lifecycle.
