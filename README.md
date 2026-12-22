# Orquium

Orquium is a backend-neutral, explicit data-oriented library for building
serious games and applications in PenguScript.

It is a library, not an engine. The application owns its loop, its scene state
and its data layout. Orquium supplies safe storage primitives, deterministic
frame contracts and neutral render/input/audio descriptions that backends such
as raylib can execute without leaking into gameplay code.

## Status

F1 is implemented. The pure core provides production entity identities, a
generational registry, typed sparse-set component pools, a FIFO command queue
and a double-buffered event log, backed by unit, adversarial and benchmark
coverage. Frame, input, render and UI modules are added in later phases. See
`CHANGELOG.md`.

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
| `orquium-tesela` | pure PenguScript | Tesela UI input arbitration and render translation |

Only `orquium` lives in this repository. Adapters are separate packages and are
never imported by the core.

## Repository layout

```text
pengu.toml            Pure package manifest
pengu.lock            Verified dependency lock (empty dependency set in F0/F1)
src/lib.pengu         Public entry point (realm orquium)
src/storage.pengu     EntityId, EntityRegistry, Pool<T>
src/flow.pengu        Queue<T>, EventLog<T>
src/limits.pengu      Internal tuning constants
tests/                F1 unit, conformance and adversarial tests
tests/spikes/         F0 viability programs kept as regression evidence
docs/                 Contracts, language notes, decisions and test matrix
benchmarks/           Benchmark programs, results and reporting rules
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


## Verification

```sh
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests benchmarks
pengu doc --out /tmp/orquium-api
pengu audit
```

Individual test programs can be run directly, for example
`pengu run tests/storage_pool.test.pengu`. Run F1 benchmarks with
`pengu run benchmarks/storage_pool.pengu`,
`pengu run benchmarks/entity_registry.pengu` and
`pengu run benchmarks/flow.pengu`.

## Documentation

- [Design](docs/DESIGN.md) — data model, storage, scenes, communication and
  contracts.
- [Frame contract](docs/FRAME_CONTRACT.md) — ordered responsibilities for input,
  fixed steps, transitions, UI and presentation.
- [Language notes](docs/LANGUAGE_NOTES.md) — verified compiler behavior and
  workarounds that shape the design.
- [Architecture decisions](docs/ADR/README.md) — package organization and text
  measurement.
- [Test matrix](docs/TEST_MATRIX.md) — required coverage and verification
  commands.
- [Benchmarks](benchmarks/README.md) — measurement rules and reporting format.
- [Benchmark results](benchmarks/RESULTS.md) — F1 environment and recorded
  measurements.

## License

MIT. See `LICENSE`.
