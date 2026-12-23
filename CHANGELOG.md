# Changelog

All notable changes to Orquium are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Fixed

- `orquium-raylib` adds `open_raylib_window_auto(width, height, title)`, which opens the window at the Android native display size (via `Window(..., native_size = true)`) and at the requested size on desktop. This avoids the Android upscaling path where raylib does not transform scissor rectangles, so clipped UI text inside buttons is no longer cut off.
- `orquium-raylib` now loads fonts with the Latin-1 charset plus common typographic signs (ñ, accents, ¿, ¡, quotes, dash, ellipsis, euro) instead of raylib's ASCII-only default, so Spanish UI text renders correctly.
- Core input gating now keeps pointer buttons held during modal blocking suppressed until release, preventing a modal click from becoming gameplay held state or an orphaned release.
- Core timing and math reject non-finite configuration/deltas/scales and guard degenerate cameras, projections and look-at matrices. NaN depths have a total deterministic sort order, spatial attenuation handles invalid ranges, and integer RNG ranges use rejection sampling without losing wide spans.
- `orquium-headless` snapshots now hash circle outlines and draw sort-identity metadata, and record comparisons preserve the first earlier mismatch instead of overwriting it with a length difference.
- `orquium-kit` tween updates use modular phase arithmetic (no unbounded loop on huge deltas; non-finite deltas are ignored) and interpolation capture uses the actual current transform.
- `orquium-tesela` synthesizes touch pointer press/release edges and ignores clipped/invisible modal overlays when extracting claims.
- `orquium-raylib` deactivates finished one-shot sound voices, replaces stale fades for reused targets, starts master-bus fades from the current volume, clears voices/fades when releasing audio assets, validates compiled 3D shaders, restores render-target viewports after 3D views, aligns preflight 3D capability checks with the renderer, and ignores stale release events when freeing backend resources.
- Key, gamepad-button and gamepad-axis suppression now also spans modal and keyboard-capture boundaries; huge finite time scales discard excess instead of retaining it, 2D/3D math and spatial pan reject non-finite inputs, and kit extreme yoyo tweens remain finite and complete when their cycle overflows.
- `orquium-headless` hashes non-finite doubles into distinct categories, `orquium-tesela` sanitizes non-finite frame deltas for click timing, and raylib music fade-in starts from a stored zero-volume voice, uses render-target dimensions for implicit 3D aspect, and preflight rejects structurally misplaced 2D/3D commands and depth-clear markers.

### Changed

- Replaced the scattered README-style examples and adapter sample packages with one flat `examples/` Pengu package: `hello_world.pengu`, `ui_counter.pengu`, `platformer_2d.pengu` and `first_person_3d.pengu`. Each imports only Orquium plus the in-repository raylib/Tesela adapters and requires no external assets.
- Moved pure reference fixtures (`pong_scene`, `application`, `save_model`, `vertical_3d_scene`) to `tests/support/reference/` and updated tests/benchmarks imports.
- Updated README, guides, adapter READMEs and test matrix to document the flat examples and verification commands. The project template is deferred until the library stabilizes.

### Removed

- Old `examples/{application,crud,pong,vertical_3d}`, `adapters/raylib/examples/{pong,quickstart,vertical_3d}`, `adapters/tesela/examples/app`, their smoke programs/assets and `templates/game/`.

## [1.0.0] - 2026-12-22

### Added

- F8 v1.0.0 release candidate: final contract/purity/performance audit report (`docs/AUDIT.md`), known limitations (`docs/KNOWN_LIMITATIONS.md`), v1 versioning/compatibility/publication policy (`docs/VERSIONING.md`, ADR 0003), generated API reference (`docs/API.md`), adapter capability summary and full benchmark sweep archive.
- F8 final adversarial regression test `tests/final_adversarial.test.pengu` covering entity reuse/pool cleanup/stale commands, asset release during active frames with generation/release-ack validation, modal UI input claims and transition clock/latch reset.
- F8 full verification sweep: root/headless/kit/raylib/Tesela/reference-app tests, JS target syntax checks for pure targets, all display smokes, template check, all package audits and benchmarks archived in `benchmarks/RESULTS.md`.
- F8 coordinated package publication prep: root `orquium` and optional package manifests updated to version `1.0.0`, all core dependency pins/locks updated to the v1.0.0 core commit `875e323`, and example builds re-verified.
- F7 public pure `orquium-headless` package under `packages/headless/` with pinned core dependency/lock: `HeadlessHost` (deterministic clock, input gate, scripted input and recorder), `ScriptedInput`, `AssetEventScript`/`AssetCompletionEvent`, `FrameRecorder`, deterministic `FrameSnapshot` digests and `FrameComparison`, plus tests for scripted fixed-step edges, asset success/failure delivery, snapshots and run comparison.
- F7 optional pure `orquium-kit` package under `packages/kit/` with pinned core dependency/lock: `Velocity2D`/movement/directional input, `SpriteRenderer` and neutral draw extraction, `SpriteAnimation`, `VisualInterpolation2D` with explicit capture/update/sample workflow, `Tween2D` with easing/loop/yoyo, `FollowCamera2D` smoothing/bounds/shake, `Collider2D`/circle-box collision helpers and pair detection; all systems operate on explicit public pools and preserve visible order.
- F7 quick-start scene `packages/kit/examples/quickstart_scene.pengu` with spawn, input-driven movement, screen toggle, interpolation, draw extraction and centralized despawn; headless acceptance test in `packages/headless/tests/quickstart_headless.test.pengu` and an executable raylib example/smoke (later replaced by the flat `examples/` package).
- F7 documented project template with manifest, backend-neutral scene, centralized pool cleanup, queued commands, fixed-step frame loop and raylib backend main (removed in Unreleased; template deferred until the library stabilizes).
- F7 package guides `docs/HEADLESS.md`, `docs/KIT.md`, `docs/QUICKSTART.md`, package READMEs and raylib quick-start manual verification; kit overlay benchmark `packages/kit/benchmarks/kit_systems.pengu` comparing kit systems with direct core loops and recorded results.
- F6 portable 3D contract: `Transform3D.matrix()`, viewport-aware 3D views, DrawList sort-identity accessors, `MaterialTier`/`MaterialProperties`/`MaterialLibrary`, `Render3DCapabilities`, opaque/transparent pass classification, deterministic `Render3DSubmission` ordering, and `src/render3d.pengu` imported by the core entry point.
- F6 neutral audio extensions: `MusicCrossfadeCommand`/`AudioFrame.crossfade_music`, listener/spatial attenuation and stereo-pan helpers, and updated audio contract tests.
- F6 raylib 3D executor and asset support: generated primitive meshes, material slots, portable shader profile descriptors, embedded basic-lit GLSL shader, directional/point/spot lights up to four per view, instancing up to 256 transforms, viewport/matrix override, emissive/double-sided/depth-write flags, capability rejection diagnostics, spatial audio listener/attenuation/panning, music crossfades and updated host/render capabilities.
- F6 pure headless vertical 3D scene (later moved to `tests/support/reference/vertical_3d_scene.pengu`) and an executable raylib + Tesela HUD example (later replaced by `examples/first_person_3d.pengu`) with real mesh/shader/audio assets, controls, smoke test and manual verification checklist.
- F6 3D math, render-contract, ordering and audio tests; deterministic 3D submission-sort benchmark; documentation in `docs/RENDER_3D.md` and `docs/CAPABILITIES.md`, plus updated render/audio/design/language/test-matrix/adapter guides.
- F5 pure `orquium-tesela` package under `adapters/tesela/` with pinned `orquium` and Tesela dependencies and lock: InputSnapshot-to-FrameInput bridge, UiClaims extraction with clipped pointer regions/capture policy/modal detection, render-command translation to DrawList, persistent UI layer with queued intents/screen reset, and pure data-backed text metrics with explicit fallback policy.
- F5 data-backed text measurer closure and `extract_font_metrics` in the raylib adapter, extracting real glyph advances and vertical metrics from the loaded font; raylib smoke test verifies real loaded-font metrics.
- F5 executable raylib reference app with Menu, Play HUD and world-click scoring, Records CRUD form/list/modal/versioned JSON save, Settings, keyboard/pointer/resize navigation and display smoke script (later replaced by the flat `examples/` package).
- F5 adversarial UI tests for click arbitration, modal blocking, text capture, focus loss, stale claims after layout/UI disappearance and exactly-once intent timing; documentation in `docs/UI.md`, ADR 0002 resolution, adapter README and updated design/language/test-matrix notes.
- F4 `orquium-raylib` C++-backed adapter package under `adapters/raylib/` with pinned `orquium` and raylib dependencies and lock, window/audio-device lifecycle, input polling and neutral mapping, 2D render executor, asset loading/release lifecycle, audio executor with buses/fades/voice limit and host request processing.
- F4 raylib Pong example with real keyboard input, texture/sound assets, neutral draw extraction and audio feedback, plus a three-frame display/audio smoke test; pure adapter tests for input mapping, render support, asset lifecycle, audio preflight, host requests and capabilities.
- F4 adapter guides: `adapters/raylib/README.md`, `docs/CAPABILITIES.md`, `docs/ASSETS.md` and `docs/NATIVE_BOUNDARY.md`; core render/asset/audio/frame documents record the F4 implementation notes.
- F3 deterministic `Rng` with Park-Miller reference behavior, serializable state, ranges, chance, forks and explicit reseeding.
- F3 app-held `Diagnostics` counters for stale/processed commands, discarded fixed time, step-budget hits, queue high-water marks, asset errors, validation failures, transitions and published events.
- F3 pure reference examples: headless Pong scene with queued commands, events, systems, validator and deterministic replay; application screen state machine with Loading/Menu/Play/Pause/Editor, reset-on-transition clock and queued intents; CRUD save model with validation, versioned JSON encoding/decoding and version-1 migration.
- F3 guides `docs/SCENES.md`, `docs/SAVE.md` and `docs/DIAGNOSTICS.md`.
- F3 tests for RNG, diagnostics, scene invariants, reference Pong replay, application modes and save migration, plus `benchmarks/scene_loop.pengu` results.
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
