# ADR 0001: Package Organization

- **Date:** 2026-12-22
- **Status:** Accepted
- **Phases affected:** F0–F8

## Context

Orquium must remain backend-neutral, pure and safe for serious games and
applications. The main backend is raylib through the C++-backed
`raylib-penguscript` package; SDL and other backends may follow. UI integration
uses Tesela, which is a pure PenguScript package with its own font-measurement
constraint and platform adapters.

The core needs no platform code, but adapters necessarily use native bindings
and may require C++ compilation. Mixing native adapter modules into the core
would weaken the pure-library guarantee, couple dependency versions and make
audits of unsafe code harder. A single package cannot be both a pure
PenguScript library and a set of C++-backed adapters without hiding the
boundary from users.

The language also cannot store heterogeneous scenes or run callbacks with
mutable captures, so the core must stay a library of explicit values and
direct calls rather than an engine runtime that owns the loop.

## Decision

1. **`orquium` is the pure core package in this repository.**
   - `kind = "pengu"`, `type = "lib"`, entry `src/lib.pengu`, realm `orquium`.
   - It imports only the standard library and its own modules.
   - It contains no `unsafe`, `raw<T>`, `extern`, native sources or backend
     types.
   - It owns storage, flow, time, input, math, render/audio/asset contracts, UI
     claims, random generation and diagnostics.

2. **Adapters are separate packages with their own manifests.**
   - `orquium-raylib` is `kind = "cpp"` and depends on `orquium` and
     `raylib-penguscript`.
   - `orquium-tesela` is pure and depends on `orquium` and Tesela.
   - Future backends (including SDL) follow the same pattern.
   - Adapter packages live outside the core source tree, either as separate
     repositories or as sibling packages with their own `pengu.toml` and lock
     files. They are never imported by `src/` of `orquium`.
   - Native-binding use is confined to the adapter boundary and documented in
     its own README and capability matrix.

3. **Optional pure layers are separate packages too.**
   - `orquium-headless` is a pure scripted host for deterministic tests and
     replay.
   - `orquium-kit` is pure convenience code composed from the core.
   - Neither is required to use the core; applications opt in explicitly.

4. **Game code depends on the core and neutral contracts, not on adapters.**
   - A game's simulation and scene modules import `orquium` (and optionally
     `orquium-kit`).
   - Only the backend entry point imports an adapter package.
   - Changing backend replaces the backend entry point and the adapter
     dependency, not the game's scenes, systems or data types.

5. **Cross-package testing uses neutral conformance tests.**
   - Core tests run natively and, where supported, as JavaScript checks of test
     programs.
   - Adapters consume the same neutral command/input/asset contract tests used
     by the headless host.
   - Backend-specific smoke tests live in the adapter package.

## Alternatives considered

- **One package with native and pure modules.** Rejected because it makes the
  core impure as soon as an adapter dependency is present, complicates the
  pure-library audit and forces backend toolchains on users who only want
  tests or headless simulation.
- **A native core with language shims.** Rejected because it loses the pure
  PenguScript library constraint, introduces unsafe code into user-visible
  foundations and couples the core to C++.
- **An engine runtime that owns the loop and loads plugins.** Rejected because
  PenguScript cannot safely express the required dynamic dispatch, mutable
  callback storage or heterogeneous scene stack, and it contradicts the
  library-first design.

## Consequences

- The core remains auditable as pure PenguScript and can be tested headlessly.
- Adapters have independent release cadence and pinned dependency versions;
  they must track core contract changes.
- The application has one explicit backend entry point. It must select an
  adapter at build time rather than swapping backends at runtime by name.
- Capability differences are handled with declared capability data and
  documented fallbacks, not hidden in the core.
- A future backend can be added without changing core storage or scene
  semantics.
