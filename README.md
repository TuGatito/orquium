<div align="center">

<h1>Orquium</h1>

<p>
  <strong>A backend-neutral, explicit data-oriented library for building serious games and applications in <a href="https://github.com/TuGatito/PenguScript">PenguScript</a>.</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/PenguScript-Pure%20Core-3b82f6?style=flat-square" alt="Pure PenguScript" />
  <img src="https://img.shields.io/badge/version-1.0.0--rc-22c55e?style=flat-square" alt="Version 1.0.0-rc" />
  <img src="https://img.shields.io/badge/unsafe-0-06b6d4?style=flat-square" alt="Zero unsafe" />
  <img src="https://img.shields.io/badge/backends-raylib%20%7C%20Tesela%20%7C%20Headless-6366f1?style=flat-square" alt="Backends" />
  <img src="https://img.shields.io/badge/license-MIT-94a3b8?style=flat-square" alt="MIT License" />
</p>

<p>
  <a href="#why-orquium">Why Orquium?</a> ·
  <a href="#package-layers">Packages</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#using-orquium-with-raylib">Raylib</a> ·
  <a href="#documentation">Docs</a> ·
  <a href="#verification">Verification</a>
</p>

</div>

---

Orquium is a **library, not an engine**. Your application owns its loop, scene state, and data layout. Orquium gives you safe generational storage primitives, deterministic fixed-step frame contracts, and neutral render/input/audio descriptions that backends such as [raylib-penguscript](https://github.com/TuGatito/raylib-penguscript) and [Tesela](https://github.com/TuGatito/tesela) execute without leaking platform types into your gameplay code.

> [!NOTE]
> **Status — `v1.0.0` release candidate.** The pure core, headless host, kit, and both backend adapters (`orquium-raylib` and `orquium-tesela`) are implemented and tested, with four runnable examples in [`examples/`](examples/). The package is not yet published to an external registry; pin it directly from GitHub.

## Table of Contents

- [Why Orquium?](#why-orquium)
- [What Orquium is not](#what-orquium-is-not)
- [Package layers](#package-layers)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Using Orquium with raylib](#using-orquium-with-raylib)
- [Using Orquium with Tesela UI](#using-orquium-with-tesela-ui)
- [Headless testing & kit](#headless-testing--kit)
- [Runnable examples](#runnable-examples)
- [Documentation](#documentation)
- [Project structure](#project-structure)
- [Verification & benchmarks](#verification--benchmarks)
- [License](#license)

---

## Why Orquium?

- **Explicit over implicit.** Scenes are runes with named component pools and resources. Systems are direct functions called in a visible order—no runtime component registry, hidden lifecycle discovery, or stored mutation callbacks.
- **Safe by construction.** The pure core (`kind = "pengu"`) contains zero `unsafe`, `raw<T>`, `extern`, or native bindings. Stale entities, unbound owners, and dead handles fail through values instead of corrupting memory.
- **Backend-neutral.** Game logic produces neutral data (`DrawList`, `AudioFrame`, `HostRequest`); adapters perform platform work. You can swap or test backends without rewriting simulation code.
- **PenguScript-native.** Built with runes, omens, generics, explicit borrowing, and deferred mutation—requiring no language extensions.
- **Deterministic and testable.** Fixed-step timing (`FixedClock`), seeded randomness (`Rng`), UI input gating (`InputGate`), explicit command/event boundaries, and a pure `orquium-headless` simulator make runs reproducible.

## What Orquium is not

- Not a dynamic ECS with `get<T>()`, runtime type registration, or binary plugins.
- Not a scripted engine that owns `main` or invokes user callbacks via stored function values.
- Not a scene tree with inheritance or virtual dispatch.
- Not a runtime storage serializer (save data uses explicit versioned values; see [`docs/SAVE.md`](docs/SAVE.md)).
- Not a promise of identical features on every backend—adapters declare capabilities and unsupported options explicitly.

---

## Package layers

| Package | Kind | Path | Responsibility |
| :--- | :--- | :--- | :--- |
| **`orquium`** | pure `pengu` | `.` (root) | Core storage, flow, frame, math, input, UI arbitration, render/3D, assets, audio, RNG, and diagnostics |
| **`orquium-kit`** | pure `pengu` | [`packages/kit/`](packages/kit/) | Optional 2D components, systems, interpolation, tweens, follow camera, and collisions |
| **`orquium-headless`** | pure `pengu` | [`packages/headless/`](packages/headless/) | Scripted simulated host for deterministic tests and frame comparison |
| **`orquium-raylib`** | `cpp` | [`adapters/raylib/`](adapters/raylib/) | Window, input capture, 2D/3D rendering (unlit + basic-lit), assets, and spatial audio via `raylib-penguscript` |
| **`orquium-tesela`** | pure `pengu` | [`adapters/tesela/`](adapters/tesela/) | Tesela UI input bridge, `UiClaims` extraction, render translation, persistent layer, and font metrics |

The core package never imports adapter, kit, or headless code. Keep gameplay modules pure (importing only `orquium` and optionally `orquium-kit`), and restrict backend imports (`orquium-raylib`, `orquium-tesela`) to your application entry point.

---

## Installation

### Pure core (`orquium`)

From your PenguScript application package, pin a release commit or tag and commit `pengu.lock`:

```sh
pengu add https://github.com/TuGatito/orquium --ref <v1.0.0-commit-or-tag>
pengu install
```

### With raylib bindings (`orquium-raylib` + `raylib-penguscript`)

If your application opens a real window, plays audio, or renders with raylib, set `kind = "cpp"` in your `pengu.toml` and pin the matching dependencies (matching [`examples/pengu.toml`](examples/pengu.toml)):

```toml
[package]
name = "my-game"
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

# Optional, if you use Tesela UI:
[dependencies.tesela]
git = "https://github.com/TuGatito/tesela"
ref = "651c927"
subpath = "."
```

Then install and verify the lock:

```sh
pengu install
pengu audit
```

> [!TIP]
> The repository's raylib and Tesela adapters live in [`adapters/raylib/`](adapters/raylib/) and [`adapters/tesela/`](adapters/tesela/). You can depend on them from your own pinned adapter packages or mirror how [`examples/`](examples/) imports them.

### Local development in this repository

```sh
pengu install --frozen                        # root core (no external deps)
cd packages/headless && pengu install --frozen
cd ../kit && pengu install --frozen
cd ../../adapters/raylib && pengu install --frozen
cd ../tesela && pengu install --frozen
```

---

## Quick start

### Entities and typed component pools

Entities are created only by `EntityRegistry`. Components live in explicit `Pool<T>` sparse sets with no default-constructor requirement:

```pengu
invoke "orquium/src/lib" as orquium

rune Position
  x: double
  y: double

  constructor(x: double, y: double)
    @x = x
    @y = y

create_player = (mut registry: orquium::EntityRegistry, mut positions: orquium::Pool<Position>) -> orquium::EntityId?
  entity_option = registry.create()
  if entity_option.is_none()
    return none
  entity: orquium::EntityId = entity_option.value()
  if not positions.insert(entity, Position(0.0, 0.0))
    registry.destroy(entity)
    return none
  entity
```

Reading a component returns a copied optional value, and mutations are written back through the owning pool.

### Deterministic fixed-step loop

`FixedClock`, `InputGate`, and `UiClaims` are plain values owned by your loop:

```pengu
mut clock = orquium::FixedClock()
mut gate = orquium::InputGate()
mut claims = orquium::UiClaims()

gate.begin_frame(raw_input, claims, false)
timing = clock.begin_frame(frame_delta_seconds)
mut step_option = clock.next_step()
while step_option.is_some()
  step: orquium::StepTiming = step_option.value()
  fixed_input = gate.fixed_step_input(step.step_index)
  -- Call your pure systems here with fixed_input and step.delta_seconds
  step_option = clock.next_step()
```

`InputGate` strips input claimed by UI before gameplay sees it and latches one-frame edges until the first fixed step. See [`docs/FRAME_CONTRACT.md`](docs/FRAME_CONTRACT.md) and [`docs/INPUT.md`](docs/INPUT.md) for the exact ordering rules.

---

## Using Orquium with raylib

Orquium integrates with [`raylib-penguscript`](https://github.com/TuGatito/raylib-penguscript) through [`adapters/raylib/`](adapters/raylib/). Your game code never imports `raylib` directly—only the entry point imports `orquium-raylib` to open the window, capture `InputSnapshot`, execute `DrawList`/`AudioFrame`, and apply `HostRequest`s.

### Minimal windowed app (`examples/hello_world.pengu`)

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
    frame_output.draw_commands.push_text(
      default_font,
      "Hello from Orquium",
      orquium::Vector2(300.0, 235.0),
      32.0,
      orquium::Color(0.94, 0.96, 1.0, 1.0),
      10,
      0.0
    )
    frame_output.draw_commands.push_text(
      default_font,
      "Press Escape to quit",
      orquium::Vector2(360.0, 285.0),
      18.0,
      orquium::Color(0.62, 0.72, 0.86, 1.0),
      10,
      0.0
    )
    frame_output.draw_commands.sort_commands()

    raylib_adapter::render_frame(mut adapter_host, window, assets, frame_output.draw_commands, mut frame_output.diagnostics)
    quit_requested = raylib_adapter::process_host_requests(window, frame_output.host_requests)
```

### Recommended per-frame order with raylib

1. `capture_raylib_input(window)` → raw neutral `InputSnapshot`.
2. `raylib_frame_delta_seconds()` → wall-clock delta for `FixedClock`.
3. Apply pending asset completions, UI intents, and scene transitions.
4. Call `gate.begin_frame(...)` and run fixed/variable simulation.
5. Build `DrawList` and append `AudioFrame` commands.
6. Flush asset loads with `process_asset_requests(...)` (applied on the next frame).
7. Execute audio with `execute_audio_frame(...)` and render with `render_frame(...)` (or `render_frame_with_materials(...)` for 3D views).
8. Apply `process_host_requests(...)` and release freed assets with `apply_asset_releases(...)`.

> [!NOTE]
> The `raylib` adapter keeps all native handles inside `RaylibHost` and uses the safe RAII wrappers from `raylib-penguscript` for windows, `FrameGuard`, and audio devices. Unsupported options or invalid assets are skipped and counted in `FrameDiagnostics`. See [`adapters/raylib/README.md`](adapters/raylib/README.md) and [`adapters/raylib/docs/NATIVE_BOUNDARY.md`](adapters/raylib/docs/NATIVE_BOUNDARY.md).

---

## Using Orquium with Tesela UI

[`adapters/tesela/`](adapters/tesela/) bridges Orquium and [Tesela](https://github.com/TuGatito/tesela) in pure PenguScript:

- Translates `InputSnapshot` → Tesela `FrameInput`.
- Extracts `UiClaims` from the finished UI tree so clicks/focus don't leak into gameplay.
- Translates Tesela `RenderCommand`s into Orquium `DrawList` entries.
- Manages persistent screen state (`TeselaUiLayer`), queued `UiIntent`s, and data-backed `FontMetrics`.

See [`adapters/tesela/README.md`](adapters/tesela/README.md), [`docs/UI.md`](docs/UI.md), and [`examples/ui_counter.pengu`](examples/ui_counter.pengu).

---

## Headless testing & kit

- **[`orquium-headless`](packages/headless/README.md)** — Run the exact same scene loop without a window using `HeadlessHost`, `ScriptedInput`, `AssetEventScript`, and `FrameRecorder` digests to compare runs deterministically.
- **[`orquium-kit`](packages/kit/README.md)** — Optional 2D helpers: `Velocity2D`, `SpriteRenderer`, `SpriteAnimation`, `VisualInterpolation2D`, `Tween2D`, `FollowCamera2D`, and `Collider2D`.

```pengu
mut host = headless::HeadlessHost(0.25, 4, 1.0)
host.queue_input(scripted_snapshot)
timing = host.begin_frame(0.25, claims, false)
step_option = host.next_step()
if step_option.is_some()
  step: orquium::StepTiming = step_option.value()
  step_input = host.fixed_step_input(step.step_index)
  quickstart::step_scene(mut scene, step_input, step.delta_seconds)
```

---

## Runnable examples

Four self-contained executables live in [`examples/`](examples/) with no external textures, models, fonts, or audio assets required:

| Example | Description | Controls |
| :--- | :--- | :--- |
| [`hello_world.pengu`](examples/hello_world.pengu) | Opens a raylib window, clears the background, draws text, and quits cleanly | `Escape` quits |
| [`ui_counter.pengu`](examples/ui_counter.pengu) | Tesela immediate-mode UI with `UiClaims`, queued intents, real font metrics, and render bridge | Click **Increment** / **Quit** or `Escape` |
| [`platformer_2d.pengu`](examples/platformer_2d.pengu) | Rectangle platformer using sparse-set pools, fixed-step input, and 2D drawing | `A`/`D` or arrows, `Space`/`W`/`Up` jump |
| [`first_person_3d.pengu`](examples/first_person_3d.pengu) | First-person camera and mouse look over procedural 3D primitives and basic-lit materials | `WASD` move, mouse look, `Escape` quits |

```sh
cd examples
pengu install --frozen
pengu build hello_world.pengu
pengu build ui_counter.pengu
pengu build platformer_2d.pengu
pengu build first_person_3d.pengu
# With a display available:
pengu run hello_world.pengu
```

---

## Documentation

Browse the full documentation index in **[docs/README.md](docs/README.md)**.

| Guide | Contents |
| :--- | :--- |
| **[docs/README.md](docs/README.md)** | Navigation hub, architecture diagram, and reading order |
| **[docs/QUICKSTART.md](docs/QUICKSTART.md)** | Complete walkthrough: pure scene, raylib runner, and headless test |
| **[docs/DESIGN.md](docs/DESIGN.md)** | Data model, storage, scenes, communication, and core contracts |
| **[docs/FRAME_CONTRACT.md](docs/FRAME_CONTRACT.md)** | Ordered stages for input, fixed steps, transitions, UI, and presentation |
| **[docs/API.md](docs/API.md)** | Generated API reference (via `pengu doc`) |
| **[adapters/raylib/README.md](adapters/raylib/README.md)** | Raylib host adapter, capabilities, assets, and native boundary |
| **[adapters/tesela/README.md](adapters/tesela/README.md)** | Tesela UI bridge, claims lifecycle, render translation, and text metrics |
| **[docs/HEADLESS.md](docs/HEADLESS.md)** & **[docs/KIT.md](docs/KIT.md)** | Simulated host and optional 2D convenience layer |
| **[docs/AUDIT.md](docs/AUDIT.md)** & **[docs/KNOWN_LIMITATIONS.md](docs/KNOWN_LIMITATIONS.md)** | Release-candidate audit report and current limitations |

---

## Project structure

```text
orquium/
├─ pengu.toml            Pure core package manifest (kind = "pengu")
├─ pengu.lock            Verified lock (zero external deps)
├─ src/                  Core realm: storage, flow, math, time, ui, input,
│                        assets, draw, render3d, audio, frame, rng, diagnostics
├─ packages/
│  ├─ headless/          orquium-headless: scripted host & frame recording
│  └─ kit/               orquium-kit: optional 2D components & quick-start scene
├─ adapters/
│  ├─ raylib/            orquium-raylib: window, input, 2D/3D render, assets, audio
│  └─ tesela/            orquium-tesela: input bridge, claims, render bridge, fonts
├─ examples/             hello_world, ui_counter, platformer_2d, first_person_3d
├─ tests/                Unit, conformance, adversarial, integration & spike tests
├─ benchmarks/           Performance programs and recorded RESULTS.md
└─ docs/                 Hub, quick start, contracts, ADRs, API.md & audit
```

---

## Verification & benchmarks

```sh
# Core
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests benchmarks examples
pengu doc --out /tmp/orquium-api
pengu audit

# Optional packages
(cd packages/headless && pengu install --frozen && pengu check src/lib.pengu && pengu test tests && pengu fmt --check src tests && pengu audit)
(cd packages/kit && pengu install --frozen && pengu check src/lib.pengu && pengu test tests && pengu fmt --check src tests examples benchmarks && pengu audit)

# Adapters
(cd adapters/raylib && pengu install --frozen && pengu check src/lib.pengu && pengu test tests && pengu fmt --check src native tests && pengu audit)
(cd adapters/tesela && pengu install --frozen && pengu check src/lib.pengu && pengu test tests && pengu fmt --check src tests && pengu audit)
```

Benchmarks:

```sh
pengu run benchmarks/storage_pool.pengu
pengu run benchmarks/entity_registry.pengu
pengu run benchmarks/flow.pengu
pengu run benchmarks/frame_primitives.pengu
pengu run benchmarks/scene_loop.pengu
pengu run benchmarks/render_3d_sort.pengu
(cd packages/kit && pengu run benchmarks/kit_systems.pengu)
```

See [`docs/TEST_MATRIX.md`](docs/TEST_MATRIX.md) and [`benchmarks/RESULTS.md`](benchmarks/RESULTS.md) for coverage and recorded measurements.

---

## License

MIT. See [`LICENSE`](LICENSE).
