# Orquium

Orquium is a backend-neutral, explicit data-oriented library for building
serious games and applications in PenguScript.

It is a library, not an engine. The application owns its loop, its scene state
and its data layout. Orquium supplies safe storage primitives, deterministic
frame contracts and neutral render/input/audio descriptions that backends such
as raylib can execute without leaking into gameplay code.

## Status

v1.0.0 release candidate. The pure core, headless host, kit and both backend
adapters are implemented and tested; four small runnable examples live in
`examples/`. The repository is not published to a registry without explicit
approval.

## Installation

Use the core package directly from a PenguScript package manifest pinned to a
release commit/tag, and commit your lock:

```sh
# from your application package
pengu add https://github.com/TuGatito/orquium --ref <v1.0.0-commit-or-tag>
pengu install
```

Inside this repository for development:

```sh
pengu install --frozen          # root core (no external deps)
cd packages/headless && pengu install --frozen
cd ../kit && pengu install --frozen
cd ../../adapters/raylib && pengu install --frozen
cd ../tesela && pengu install --frozen
```

Pure game logic should import only `orquium` (plus optional pure headless/kit
packages when wanted). Only backend entry points import `orquium-raylib` or
UI/backend adapters. See `docs/QUICKSTART.md` and the runnable examples in
`examples/`.


**v1.0.0 release candidate (F8 complete).** The pure core provides entity
identity, a generational registry, typed sparse-set component pools, command
queues and event logs, deterministic seeded randomness, app-held diagnostics,
deterministic fixed-step timing, 2D/3D math, neutral input snapshots and action
maps, UI input claims and gating, generational asset handles, ordered draw/audio
command contracts, 3D material tiers/capabilities/ordering and frame output.
The `examples/` package contains `hello_world.pengu`, `ui_counter.pengu`,
`platformer_2d.pengu` and `first_person_3d.pengu`; pure headless reference
fixtures used by tests live in `tests/support/reference/`. The
`orquium-raylib` adapter package in `adapters/raylib/` executes the neutral
contracts on a real window, 2D/3D renderer with basic-lit materials and lights,
asset loader, spatial audio with crossfade and an audio device. The pure
`orquium-tesela` bridge in `adapters/tesela/` provides InputSnapshot to
FrameInput translation, UiClaims extraction, Tesela render to DrawList
translation, a persistent UI layer with queued intents and pure data-backed
text metrics. The public pure `orquium-headless` package provides scripted
input, controlled time, asset event scripts, frame recording and run
comparison; `orquium-kit` provides common 2D components/systems and a
quick-start scene. A starter project template is intentionally deferred until
the library stabilizes. See `CHANGELOG.md`, `docs/AUDIT.md` and
`docs/KNOWN_LIMITATIONS.md`.

## Principles

- **Explicit over implicit.** Scenes are runes with named component pools and
  resources. Systems are direct functions called in a visible order. There is
  no runtime component registry, hidden lifecycle discovery or stored mutation
  callback.
- **Safe by construction.** The pure core uses no `unsafe`, `raw<T>`, `extern`
  or native bindings. Invalid use of stale entities, unbound owners and dead
  handles is reported through values instead of corrupting memory.
- **Backend-neutral.** Game logic produces data; adapters perform platform
  work. raylib can be replaced without rewriting simulation code.
- **PenguScript-native.** The design works with the current language: runes,
  omens, generics, explicit borrowing and deferred mutation, without language
  changes.
- **Deterministic and testable.** Fixed-step timing, seeded randomness, explicit
  command and event boundaries, and headless frame simulation are part of the
  contract.

## What Orquium is not

- Not a dynamic entity-component-system with `get<T>()`, runtime type
  registration or binary plugins.
- Not a scripted engine that owns `main` or invokes user callbacks through
  stored function values.
- Not a scene tree with inheritance or virtual dispatch.
- Not a serializer for runtime storage. Save data uses explicit versioned
  values.
- Not a promise of identical features on every backend. Adapters declare
  capabilities and unsupported features explicitly.

## Package layers

| Package | Kind | Responsibility |
|---|---|---|
| `orquium` | pure PenguScript | Core storage, flow, frame, input, render, asset, audio and UI contracts |
| `orquium-kit` | pure PenguScript | Optional components, systems and convenience helpers |
| `orquium-headless` | pure PenguScript | Scripted host for deterministic tests and automation |
| `orquium-raylib` | C++-backed PenguScript | Window, GPU, audio and asset loading through raylib |
| `orquium-tesela` | pure PenguScript | Tesela UI input bridge, claims extraction, render translation, persistent layer and text metrics |

The core package lives at the repository root and is always pure. Optional
pure packages live under `packages/headless/` (`orquium-headless`) and
`packages/kit/` (`orquium-kit`), each with its own manifest, lock and tests.
The raylib adapter lives in `adapters/raylib/` as its own `kind = "cpp"`
package with a pinned lock; the pure Tesela integration lives in
`adapters/tesela/` with its own lock. The four flat runnable examples live in
`examples/` and depend on the adapters by relative source import while pinning
core, raylib and Tesela in `examples/pengu.toml`. The core never imports
adapter or kit/headless code. Future adapters live in sibling directories or
repositories with the same boundary.

## Repository layout

```text
pengu.toml            Pure package manifest
pengu.lock            Verified dependency lock (empty dependency set in F0/F1)
src/lib.pengu         Public entry point (realm orquium)
src/storage.pengu     EntityId, EntityRegistry, Pool<T>
src/flow.pengu        Queue<T>, EventLog<T>
src/math.pengu        Vectors, matrix, quaternion, transforms and cameras
src/time.pengu        FixedClock, FrameTiming, StepTiming
src/ui.pengu          UiClaims, PointerClaim, CursorRequest
src/input.pengu       InputSnapshot, InputMap, InputGate and input codes
src/assets.pengu      Typed handles and AssetTable
src/draw.pengu        DrawList, DrawCommand and payloads
src/render3d.pengu    Material tiers/library, 3D capabilities and submission ordering
src/audio.pengu       AudioFrame, AudioCommand and payloads
src/frame.pengu       FrameOutput, HostRequest, HostCapabilities, diagnostics
src/rng.pengu         Deterministic seeded Rng
src/diagnostics.pengu App-held diagnostic counters
src/limits.pengu      Internal tuning constants
examples/             Flat runnable pengu project: hello world, UI counter, 2D platformer, first-person 3D
tests/                Production unit, conformance, adversarial and integration tests
tests/support/        Internal test-host helpers and pure reference fixtures
tests/spikes/         F0 viability programs kept as regression evidence
docs/                 Contracts, language notes, decisions and test matrix
benchmarks/           Benchmark programs, results and reporting rules
packages/headless/    Public pure simulated host, tests and API guides
packages/kit/         Public pure convenience components/systems, quick-start scene and benchmark
adapters/raylib/      C++-backed raylib host adapter and pure tests
adapters/tesela/      Pure Tesela bridge and tests
```

## Quick example

```pengu
invoke "orquium/src/lib" as orquium

rune Position
  x: double
  y: double

  constructor(x: double, y: double)
    @x = x
    @y = y

create_player = (mut scene_registry: orquium::EntityRegistry, mut positions: orquium::Pool<Position>) -> orquium::EntityId?
  entity_option = scene_registry.create()
  if entity_option.is_none()
    return none
  entity: orquium::EntityId = entity_option.value()
  if not positions.insert(entity, Position(0.0, 0.0))
    scene_registry.destroy(entity)
    return none
  entity
```

`Position` has no default constructor requirement. Entities are created only by
`EntityRegistry`; reading a component returns a copied optional value and
mutations are written back through the owning pool.

Frame primitives are values used by the application loop:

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
  -- call systems with fixed_input and step.delta_seconds
  step_option = clock.next_step()
```

`InputGate` removes input claimed by UI before gameplay sees it and latches
edges until the first fixed step. See the frame contract and input guide for
ordering rules.


## Verification

```sh
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests benchmarks examples
pengu doc --out /tmp/orquium-api
pengu audit
```

Adapter verification:

```sh
cd adapters/raylib
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src native tests
pengu audit
```

Tesela integration verification:

```sh
cd adapters/tesela
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests
pengu audit
```

Runnable examples verification (a display is required only to run them, not to
build them):

```sh
cd examples
pengu install --frozen
pengu build hello_world.pengu
pengu build ui_counter.pengu
pengu build platformer_2d.pengu
pengu build first_person_3d.pengu
# with a display:
pengu run hello_world.pengu
```

Optional package verification:

```sh
cd packages/headless
pengu install --frozen
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests
pengu audit

cd ../kit
pengu install --frozen
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests examples benchmarks
pengu audit
```

Individual test programs can be run directly, for example
`pengu run tests/frame_order.test.pengu`. Benchmarks:

```sh
pengu run benchmarks/storage_pool.pengu
pengu run benchmarks/entity_registry.pengu
pengu run benchmarks/flow.pengu
pengu run benchmarks/frame_primitives.pengu
pengu run benchmarks/scene_loop.pengu
pengu run benchmarks/render_3d_sort.pengu
(cd packages/kit && pengu run benchmarks/kit_systems.pengu)
```

## Documentation

- [Design](docs/DESIGN.md) — data model, storage, scenes, communication and
  contracts.
- [Frame contract](docs/FRAME_CONTRACT.md) — ordered responsibilities for input,
  fixed steps, transitions, UI and presentation.
- [Input](docs/INPUT.md), [UI arbitration](docs/UI_ARBITRATION.md),
  [render](docs/RENDER_CONTRACT.md), [3D render](docs/RENDER_3D.md),
  [assets](docs/ASSETS.md), [audio](docs/AUDIO.md) and
  [capabilities](docs/CAPABILITIES.md) — neutral contract guides.
- [Scenes](docs/SCENES.md), [save](docs/SAVE.md) and
  [diagnostics](docs/DIAGNOSTICS.md) — F3 patterns and reference models.
- [Headless host](docs/HEADLESS.md), [kit](docs/KIT.md) and
  [quick start](docs/QUICKSTART.md) — F7 public packages, quick-start scene
  and raylib runner guide.
- [Final audit report](docs/AUDIT.md), [known limitations](docs/KNOWN_LIMITATIONS.md),
  [versioning and publication policy](docs/VERSIONING.md) and generated
  [API reference](docs/API.md) — F8 release-candidate review and limits.
- [Language notes](docs/LANGUAGE_NOTES.md) — verified compiler behavior and
  workarounds that shape the design.
- [Architecture decisions](docs/ADR/README.md) — package organization and text
  measurement.
- [Test matrix](docs/TEST_MATRIX.md) — required coverage and verification
  commands.
- [Benchmarks](benchmarks/README.md) — measurement rules and reporting format.
- [Benchmark results](benchmarks/RESULTS.md) — F1, F2 and F3 environment and
  recorded measurements.
- [raylib adapter](adapters/raylib/README.md), [capabilities](adapters/raylib/docs/CAPABILITIES.md),
  [assets](adapters/raylib/docs/ASSETS.md) and
  [native boundary](adapters/raylib/docs/NATIVE_BOUNDARY.md) — F4 host adapter,
  pure tests and the flat runnable examples.
- [UI integration](docs/UI.md) and [Tesela adapter](adapters/tesela/README.md) —
  F5 input bridge, claims lifecycle, render translation, text metrics and the
  `ui_counter.pengu` example.

## License

MIT. See `LICENSE`.
