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

## Run over raylib

The executable example lives at
`adapters/raylib/examples/quickstart/`:

```sh
cd adapters/raylib/examples/quickstart
pengu install --frozen
pengu build src/main.pengu
DISPLAY=:0 pengu run src/main.pengu
# bounded display smoke:
DISPLAY=:0 pengu run src/smoke.pengu
```

Controls: A/D or Left/Right and W/S or Up/Down move in Play, Space toggles
Menu/Play, Escape closes. The smoke test loads `assets/player.png` through
`AssetTable`, runs four frames and asserts the texture is ready, neutral draw
commands are produced and zero supported commands are skipped.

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

Copy `templates/game/` or use it as a structural reference. See
[templates/game/README.md](../templates/game/README.md) for the package
manifest, backend main, scene, centralized cleanup, commands and frame loop.
There is no runtime generator: copying the directory and updating the pinned
dependency/adapter path is intentional and inspectable.
