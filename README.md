# Orquium

Orquium is a backend-neutral, explicit data-oriented library for building
serious games and applications in PenguScript.

It is a library, not an engine. The application owns its loop, its scene state
and its data layout. Orquium supplies safe storage primitives, deterministic
frame contracts and neutral render/input/audio descriptions that backends such
as raylib can execute without leaking into gameplay code.

## Status

The project is in F0, the contract and language-viability phase. The package
skeleton, compile-time spikes and design documents are present; the production
core is implemented in the following phases. See `CHANGELOG.md`.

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
pengu.lock            Verified dependency lock (empty dependency set in F0)
src/                  Pure package entry point
tests/spikes/         Compile-time viability programs for F0
docs/                 Contracts, language notes, decisions and test matrix
benchmarks/           Reproducible benchmark conventions
```

## Verification

```sh
pengu check src/lib.pengu
pengu test tests/spikes
pengu fmt --check src tests
pengu doc --out /tmp/orquium-api
pengu audit
```

Individual spike programs can also be run directly, for example
`pengu run tests/spikes/application.test.pengu`.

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

## License

MIT. See `LICENSE`.
