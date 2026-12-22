# Quick start

This guide shows the smallest complete Orquium game loop built with
`orquium-kit`. The scene stays readable because every pool, system call and
screen rule is visible. No hidden engine or runtime registry is involved.

## Pure scene

`packages/kit/examples/quickstart_scene.pengu` defines:

- `QuickstartScene` with an `EntityRegistry(1, 1000)`, explicit pools for core
  `Transform2D`, `Velocity2D`, `SpriteRenderer` and `VisualInterpolation2D`,
  a `FollowCamera2D`, neutral `DrawList`, screen code and elapsed frame count.
- `spawn_player` creating a centered entity with transform, velocity, sprite
  and interpolation state.
- `despawn_entity` removing every component before destroying the identity.
- `step_scene`: Space switches menu/play (one-frame edge), capture previous
  transforms, apply directional input to velocity and move only in play,
  update interpolation current, follow the player with the camera.
- `render_scene`: clear, camera view, interpolated sprite extraction, end view,
  sort neutral commands.

The three visible input/screen rules are: Space toggles Menu/Play, WASD or
arrows move in Play, and Escape/window close is handled by the host backend.

## Run the flat examples over raylib

The repository ships four minimal executables in `examples/`, all importing
only Orquium plus the adapter sources (never raylib directly):

```sh
cd examples
pengu install --frozen
pengu build hello_world.pengu
pengu build ui_counter.pengu
pengu build platformer_2d.pengu
pengu build first_person_3d.pengu
DISPLAY=:0 pengu run hello_world.pengu
```

Controls: Escape quits `hello_world.pengu`; `ui_counter.pengu` increments with
a Tesela button; `platformer_2d.pengu` moves with A/D or Left/Right and jumps
with Space/W/Up; `first_person_3d.pengu` moves with WASD and looks with the
mouse. No external textures, models, fonts or audio files are needed. See
`examples/README.md` for details.

## Test without a window

The headless package drives the same scene through scripted input and fixed
time:

```sh
cd packages/headless
pengu install --frozen
pengu test tests
```

`packages/headless/tests/quickstart_headless.test.pengu` queues Space+D input,
runs fixed steps from `HeadlessHost`, checks movement, held-key motion, screen
toggle, neutral draw extraction and frame recording without opening a window.

## What is kit and what is core

- **Core contract:** entity identity/pools, `FixedClock`, `InputSnapshot`/
  `InputGate`, math/transforms, `DrawList`, asset handles, `AssetTable`,
  `AudioFrame`, `FrameOutput`, frame/transition/input ordering and backend
  adapters.
- **Kit comfort:** `Velocity2D`, `SpriteRenderer`, `SpriteAnimation`,
  `VisualInterpolation2D`, `Tween2D`, `FollowCamera2D`, `Collider2D` and their
  explicit systems/helpers. Kit runs on public core values only; it never
  accesses private user scene fields or enforces invisible ordering.
- **Application ownership:** `main`, backend window/device lifecycle, scene
  storage, system call order, command application, screen transitions and
  asset policy remain in your game.

## Start a new project

There is no runtime generator or project template yet; a separate template
project is intentionally deferred until the library stabilizes. Use the four
flat examples in `examples/` as minimal references for manifests, backend
entry points, scene ownership and the frame loop. The package manifest in
`examples/pengu.toml` shows how to pin `orquium`, `raylib` and `tesela` while
importing the in-repository adapters; a downstream project should replace
those relative adapter imports with its own pinned adapter packages.
