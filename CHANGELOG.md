# Changelog

All notable changes to Orquium are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- F2 neutral frame contracts: deterministic `FixedClock`, 2D/3D math values and cameras, `InputSnapshot`/`InputMap`/`InputGate`, neutral `UiClaims`, typed generational asset handles and `AssetTable`, ordered `DrawList`/`DrawCommand`, `AudioFrame`/`AudioCommand`, and `FrameOutput`/host requests/capabilities/diagnostics.
- F2 2D draw command catalog, declared 3D command contract, explicit stable ordering by layer/depth/entity/sequence, UI click-through prevention, pointer drag suppression, cross-frame input edge latching and deferred asset release lifecycle.
- F2 tests for math, fixed clock, input snapshots, actions, input gating and UI claims, draw/audio contracts, asset lifecycle and frame ordering; internal headless frame test support under `tests/support/`.
- F2 frame-primitives benchmark and recorded results in `benchmarks/RESULTS.md`, plus guides `docs/INPUT.md`, `docs/UI_ARBITRATION.md`, `docs/RENDER_CONTRACT.md`, `docs/ASSETS.md` and `docs/AUDIO.md`.
- F2 documentation updates to design, frame contract, test matrix, README and language notes for code-generation, default-construction, conversion and collection findings.
- F1 storage primitives in `src/storage.pengu`: opaque `EntityId`, O(1)
  generational `EntityRegistry` with permanent slot retirement, and typed
  sparse-set `Pool<T>` with swap-remove, generation/world validation and stale
  slot cleanup.
- F1 flow primitives in `src/flow.pengu`: amortized O(1) FIFO `Queue<T>` with
  bounded prefix compaction and double-buffered `EventLog<T>` with explicit
  publication and clear controls.
- F1 unit, conformance and adversarial tests under `tests/`, including seeded
  reference-model comparisons and generation retirement coverage.
- F1 reproducible benchmarks for pools, entity registry and flow primitives,
  with recorded environment and results in `benchmarks/RESULTS.md`.
- F1 documentation updates: public surface and lifetime details in
  `docs/DESIGN.md`, production coverage in `docs/TEST_MATRIX.md`, README
  quick-start and language notes for 32-bit `int`, map imports and branch
  typing.
- F0 pure package skeleton for `orquium` (`kind = "pengu"`) with package
  metadata, a verified empty dependency lock and a documented public realm
  entry point.
- Compile-time viability spikes for entity identity privacy, generic sparse
  pools, command/event flow, explicit scene/system mutation, and application
  mode composition without mutable omen payloads.
- Core contracts: `docs/DESIGN.md` and `docs/FRAME_CONTRACT.md`.
- Language findings and compiler workarounds in `docs/LANGUAGE_NOTES.md`.
- Architecture decision records for package organization and UI text
  measurement in `docs/ADR/`.
- F0 test matrix and reproducible benchmark format in `docs/TEST_MATRIX.md`
  and `benchmarks/README.md`.
