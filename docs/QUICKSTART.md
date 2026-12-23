# Quick Start

[← Documentation Hub](README.md) · [README](../README.md)

This guide walks you through installing Orquium, building a pure data-oriented
scene with `orquium-kit`, running a windowed application over
[`raylib-penguscript`](https://github.com/TuGatito/raylib-penguscript), and
testing the same logic without opening a window using `orquium-headless`.

---

## 1. Install Orquium

### Pure core project (`kind = "pengu"`)

```sh
pengu add https://github.com/TuGatito/orquium --ref 875e323
pengu install
pengu audit
```

### Windowed project with raylib bindings (`kind = "cpp"`)

Because raylib compiles native C/C++ sources, set `kind = "cpp"` in your
application's `pengu.toml` and pin both `orquium` and `raylib-penguscript`
(and optionally `tesela` for UI):

```toml
[package]
name = "my-orquium-app"
version = "0.1.0"
type = "bin"
kind = "cpp"
entry = "src/main.pengu"

[dependencies.orquium]
git = "https://github.com/TuGatito/orquium"
ref = "875e323"
subpath = "."

[dependencies.raylib]
git = "https://github.com/TuGatito/raylib-penguscript"
ref = "77547f8cb97845422b6913650b0f1ae64d692d95"
subpath = "."
```

```sh
pengu install
pengu audit
```

> [!NOTE]
> Gameplay modules should import only `orquium` (and optionally
> `orquium-kit`). Keep `orquium-raylib` and `orquium-tesela` confined to your
> entry point.

---

## 2. Build a pure scene

[`packages/kit/examples/quickstart_scene.pengu`](../packages/kit/examples/quickstart_scene.pengu)
defines the smallest complete Orquium scene—every pool, system call, and screen
rule stays visible with no hidden engine or runtime registry:

- `QuickstartScene`: owns an `EntityRegistry(1, 1000)`, explicit pools for
  `Transform2D`, `Velocity2D`, `SpriteRenderer`, and `VisualInterpolation2D`,
  a `FollowCamera2D`, a neutral `DrawList`, screen code, and elapsed frame count.
- `spawn_player`: creates a centered entity with transform, velocity, sprite,
  and interpolation state.
- `despawn_entity`: removes every component before destroying the identity.
- `step_scene`: toggles Menu/Play on Space (one-frame edge), captures previous
  transforms, applies directional input to velocity and moves only in Play,
  updates interpolation state, and tracks the player with the camera.
- `render_scene`: clears, opens the camera view, extracts interpolated sprites,
  closes the view, and sorts neutral draw commands.

Controls: **Space** toggles Menu/Play, **WASD / Arrows** move in Play, and
**Escape / window close** is handled by the backend host.

---

## 3. Run over raylib bindings

The repository includes four minimal executables in [`examples/`](../examples/).
All of them use `orquium` and `orquium-raylib` without ever importing `raylib`
directly:

```sh
cd examples
pengu install --frozen
pengu build hello_world.pengu
pengu build ui_counter.pengu
pengu build platformer_2d.pengu
pengu build first_person_3d.pengu
# With a display available:
DISPLAY=:0 pengu run hello_world.pengu
```

Here is the complete [`examples/hello_world.pengu`](../examples/hello_world.pengu)
entry point:

```pengu
invoke "orquium/src/lib" as orquium
invoke "../adapters/raylib/src/lib" as raylib_adapter

main = -> void
  window = raylib_adapter::open_raylib_window(960, 540, "Orquium Hello World")
  raylib_adapter::set_window_target_fps(window, 60)
  mut adapter_host = raylib_adapter::RaylibHost()
  mut assets = orquium::AssetTable()
  mut frame_output = orquium::FrameOutput()
  default_font = orquium::TextDrawCommand().font
  mut quit_requested: bool = false

  while not raylib_adapter::window_should_close(window) and not quit_requested
    frame_output.clear_frame()
    raw_input = raylib_adapter::capture_raylib_input(window)
    if raw_input.was_key_pressed(orquium::key_escape)
      frame_output.request_quit()

    frame_output.draw_commands.push_clear(orquium::Color(0.06, 0.09, 0.14, 1.0), -100, 0.0)
    frame_output.draw_commands.push_text(default_font, "Hello from Orquium", orquium::Vector2(300.0, 235.0), 32.0, orquium::Color(0.94, 0.96, 1.0, 1.0), 10, 0.0)
    frame_output.draw_commands.push_text(default_font, "Press Escape to quit", orquium::Vector2(360.0, 285.0), 18.0, orquium::Color(0.62, 0.72, 0.86, 1.0), 10, 0.0)
    frame_output.draw_commands.sort_commands()

    raylib_adapter::render_frame(mut adapter_host, window, assets, frame_output.draw_commands, mut frame_output.diagnostics)
    quit_requested = raylib_adapter::process_host_requests(window, frame_output.host_requests)
```

For full controls and what each example demonstrates (`ui_counter`,
`platformer_2d`, `first_person_3d`), see [`examples/README.md`](../examples/README.md).
For audio, asset loading, and 3D lighting/materials, see
[`adapters/raylib/README.md`](../adapters/raylib/README.md).

---

## 4. Test without a window (`orquium-headless`)

`orquium-headless` drives the exact same scene using scripted input and
deterministic fixed time:

```sh
cd packages/headless
pengu install --frozen
pengu test tests
```

[`packages/headless/tests/quickstart_headless.test.pengu`](../packages/headless/tests/quickstart_headless.test.pengu)
queues Space+D input, steps through `HeadlessHost`, and verifies movement,
held-key motion, screen toggle, neutral draw extraction, and frame recording—no
window or GPU required.

---

## 5. Core vs Kit vs Application

| Layer | Owns |
| :--- | :--- |
| **Core (`orquium`)** | Entity identity/pools, `FixedClock`, `InputSnapshot`/`InputGate`, math/transforms, `DrawList`, asset handles, `AssetTable`, `AudioFrame`, `FrameOutput`, and contracts |
| **Kit (`orquium-kit`)** | `Velocity2D`, `SpriteRenderer`, `SpriteAnimation`, `VisualInterpolation2D`, `Tween2D`, `FollowCamera2D`, `Collider2D`, and their explicit helper systems |
| **Application** | `main`, window/audio device lifecycle, scene storage, system call order, command application, screen transitions, and asset policy |

---

## 6. Start a new project

There is no project template generator yet (deferred until the library
stabilizes). Use the four flat examples in [`examples/`](../examples/) as
minimal references for manifests, backend entry points, scene ownership, and
the frame loop. In a downstream project, replace the relative adapter imports
(`../adapters/raylib/src/lib`, `../adapters/tesela/src/lib`) with your own
pinned adapter packages.
