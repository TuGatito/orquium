# Orquium Test Matrix

This matrix defines required coverage and verification commands for each
package and phase. F0 fills the first sections with viability spikes; later
phases add the production test suites described in the rows.

## 1. Test categories

| Category | Purpose | Required for |
|---|---|---|
| Unit | Contract of one type or operation | Every public core module |
| Conformance | Documented normal behavior and edge boundaries | Every public contract |
| Adversarial | Invalid, stale, foreign, exhausted or contradictory inputs | Storage, flow, assets, UI, transitions |
| Integration (headless) | Scripted frame sequences, deterministic state and command snapshots | Frame, scenes, app modes, save/load |
| Adapter | Mapping, resource lifetime, capability behavior and smoke execution | Every adapter package |
| Benchmark | Reproducible performance measurements | Storage, flow, frame, scenes, kit |

Tests run without a window unless they explicitly belong to an adapter smoke
suite. A test program must be deterministic: seeded random sequences, scripted
input, synthetic time and no sleeps or wall-clock assertions.

## 2. Ownership by area

### Identity and registry

- **Unit:** create/destroy/is_alive; world checks; generation starts at 1;
  slot reuse changes generation; retirement at limit never wraps; counts.
- **Adversarial:** double destroy, foreign-world destroy, forged/old identity,
  destroying after retirement, unbound registry create/destroy, generation
  exhaustion across multiple slots.
- **Integration:** old identity cannot address a replacement entity after many
  cycles; scene spawn/despawn leaves valid registry counts.
- **Benchmark:** create/destroy cycles, retirement cost, live iteration.

### Component pool

- **Unit:** insert/get/replace/remove; multiple components per entity; swap-remove
  updates moved owner mapping; dense owner lookup; world ownership; unbound
  behavior; component type without default constructor.
- **Adversarial:** randomized operations compared against a reference map;
  stale slot mapping cleanup on new generation; removal of absent/old/foreign
  identities; duplicate insert; components remain inaccessible after despawn;
  traversal safety patterns.
- **Integration:** scene validator passes after command-driven spawns,
  despawns and swaps.
- **Benchmark:** insert/lookup/remove/clear at several sizes; dense traversal;
  component size effects.

### Queue and event log

- **Unit:** FIFO order; optional pop; length/clear/compaction; budget captures
  initial count; commands appended during drain wait for next drain.
- **Adversarial:** drain budget 0, budget larger than queue, commands appended
  during drain, stale command accounting, empty publish, repeated publish,
  visible isolation before and after publish, clear resets both buffers.
- **Integration:** event-driven gameplay loop with explicit publication
  boundaries and no duplicate visible event reads.
- **Benchmark:** enqueue/drain in steady state; peak and compaction behavior.

### Time, input and UI arbitration

- **Unit:** fixed clock accumulation, alpha range, time scale, pause, reset,
  maximum step clamp and discarded time; edge latching across zero-step frames;
  held state; focus loss; action mapping and dead zones; claim matching by
  region/clip/layer; modal override.
- **Adversarial:** huge frame delta, negative/zero/invalid settings rejected by
  API, focus loss with pressed keys, quick press/release between fixed steps,
  overlapping UI regions, resized layout with stale claims, panel hide releases
  capture, screen transition discards claims and intents.
- **Integration:** scripted frames with 0, 1 and many fixed steps; UI claim
  prevents game click; modal blocks gameplay; first-frame UI policy.
- **Benchmark:** input gate and action evaluation per frame; clock loop.

### Frame, scene, application and save/load

- **Unit:** system call order; command sync points; scene reset clears
  transient state; transition boundary resets clock and latches; app
  persistence; save envelope versioning and migration.
- **Conformance:** Pong reference replay (seed + scripted input) produces
  identical state and draw command snapshots; pause retains play state and
  skips simulation; menu/play/editor transitions.
- **Adversarial:** transition requested inside a fixed step stops remaining
  steps; stale commands after despawn; malformed save payload; unknown future
  version rejected; old save migrated; missing asset on load; entity stable
  identifiers remapped on load.
- **Integration:** full headless application frames with intents from UI,
  transitions, save and reload.
- **Benchmark:** scene with tens of thousands of entities; per-frame command,
  event and extraction cost.

### Backend-neutral contracts

- **Unit:** every typed draw/audio command accessor; invalid accessor returns
  none; ordering helpers and stable ties; asset state machine and generation
  checks; handle readiness; deferred release; audio limit data.
- **Adversarial:** stale handle, failed asset, released asset, completion for
  old generation, draw/audio command with non-ready handle, duplicate release,
  re-release, release during active frame, command after release.
- **Integration:** same neutral command stream recorded by headless host and
  consumed by adapter conformance tests; declare capabilities and verify
  unsupported commands are reported.
- **Benchmark:** command list append/order/clear; asset table lookups.

### raylib adapter

- **Unit:** input mapping, viewport/DPI mapping, draw/audio mapping, capability
  report, resource lookup and generation validation.
- **Adapter:** load success/failure/retry; texture/font/mesh/material/audio
  lifetime; deferred release after present; text metrics extraction; visual
  smoke with virtual display where available; manual smoke documented when no
  virtual display exists.
- **Adversarial:** draw with stale handle, asset completion after release,
  audio voice limit, missing file, resize during active frame, focus loss.
- **Performance:** smoke frame timing and command throughput report; no hard
  CI threshold unless documented.

### Tesela UI integration

- **Unit:** input snapshot translation; UI intents queue next frame; pointer,
  keyboard and text capture; claims from layout and clipping; modal overlay.
- **Conformance:** CRUD form and menu flow with headless layout; saved state
  round trip; HUD reflects current frame state.
- **Adversarial:** click-through prevented; modal blocks world; text field
  consumes input; focus loss releases; stale claim after layout change;
  disappearing widget releases next frame; action applied exactly once;
  transition clears old UI state.
- **Adapter:** real raylib/Tesela application smoke; real font metrics used;
  fallback metrics only explicit.
- **Benchmark:** layout/build and command translation with representative UI.

### 3D and audio spatialization (F6)

- **Unit:** vector/matrix/quaternion operations against reference values;
  camera projection; opaque/transparent ordering; material/lights capability
  validation.
- **Adversarial:** unsupported capability rejected or fallback reported;
  zero-scale transforms; invalid camera limits; voice limit and missing mesh.
- **Integration:** headless 3D command snapshots; raylib vertical slice; HUD
  and audio combined.

### Kit, headless and templates (F7)

- **Unit:** each kit component/system; headless scripted host; snapshot compare.
- **Integration:** quick-start example behavior under headless and raylib.
- **Adversarial:** kit does not bypass scene invariants or private pools.
- **Benchmark:** kit overlay cost compared with direct core usage.

## 3. F0 viability spikes (kept as regression evidence)

The following programs are the F0 evidence and must all pass:

| File | Covers | Verified findings |
|---|---|---|
| `tests/spikes/storage.test.pengu` | `EntityId` privacy, registry generations/retirement/foreign worlds, generic sparse-set pool, swap-remove, old-generation lookup, unbound behavior | Same-realm private access works; generic component types work without default constructors; map update needs remove+insert; typed-local inference workaround |
| `tests/spikes/flow.test.pengu` | FIFO queue behavior, event pending/visible publication, clear, optional reads | Generic `Queue<T>` and `EventLog<T>` compile and operate from runes; publish replaces visible and clears pending |
| `tests/spikes/scene.test.pengu` | Explicit scene pools, command omen and budget, stale commands, spawn/despawn cleanup, direct `mut scene` system, event publication | Systems are direct functions; mutable scene borrow works; omens are matchable in their own realm; match branch values need consistency |
| `tests/spikes/application.test.pengu` | Screens, nested scene field mutation, pause/resume retention, persistent app state, restart | Omen payloads are immutable; screen markers and explicit scene fields work; nested scene field can be passed as `mut` to a system; imported omen matching is not available to test realms |

Run all spikes with:

```sh
pengu test tests/spikes
```

Run one program with, for example:

```sh
pengu run tests/spikes/application.test.pengu
```

Check JavaScript syntax for each spike program with:

```sh
pengu check --target js tests/spikes/storage.test.pengu
pengu check --target js tests/spikes/flow.test.pengu
pengu check --target js tests/spikes/scene.test.pengu
pengu check --target js tests/spikes/application.test.pengu
```

## 3b. F1 production storage and flow tests (current)

All production tests invoke `src/lib` as the public `orquium` realm.

| File | Covers |
|---|---|
| `tests/storage_entity.test.pengu` | Unbound/invalid registry state, binding queries, creation, reuse, identity equality, generation limit retirement without wraparound, slot reporting, world isolation |
| `tests/storage_pool.test.pengu` | Unbound pool, insert/replace/get/remove, sparse-set swap-remove, dense owner access, clear, independent typed pools, world checks, stale-generation cleanup |
| `tests/flow_queue.test.pengu` | Empty behavior, FIFO order, reuse after empty, manual and automatic compaction, generic queue with user command omens |
| `tests/flow_event_log.test.pengu` | Pending/visible isolation, explicit publish, visible batch replacement, empty publish, non-consuming reads, clear controls, structured event values |
| `tests/adversarial_storage.test.pengu` | Cross-world isolation, seeded random registry lifecycle, pool compared against a reference map, retirement at generation limit one, stale identity checks |

Run the F1 suite with:

```sh
pengu test tests
```

Run a single F1 program with, for example:

```sh
pengu run tests/storage_pool.test.pengu
```

F1 benchmarks:

```sh
pengu run benchmarks/storage_pool.pengu
pengu run benchmarks/entity_registry.pengu
pengu run benchmarks/flow.pengu
```

Recorded F1 results and environment details are in `benchmarks/RESULTS.md`.

## 3c. F2 production tests (current)

F2 adds neutral frame contracts on top of F1 storage and flow. These programs
run headlessly and must pass with `pengu test tests`.

| File | Covers | Key assertions |
|---|---|---|
| `tests/math_geometry.test.pengu` | `Vector2/3`, `Rectangle`, `Color`, `Matrix4`, `Quaternion`, transforms, 2D/3D cameras | Reference arithmetic, clamping, rotation/translation composition, transposes, quaternion rotation, camera round trip and look-at view |
| `tests/time_clock.test.pengu` | `FixedClock`, `FrameTiming`, `StepTiming` | 0/1/many steps, accumulation alpha, max-step discard accounting, frame-delta clamp, pause, time scale, reset, invalid configuration rejection |
| `tests/input_snapshot.test.pengu` | Neutral input values and snapshot builders | Key/pointer/gamepad edges, held state vs edges, focus loss clearing, wheel/touch/text/metadata, held-state copy without edges |
| `tests/input_actions.test.pengu` | `ActionId`, `InputMap` | Keyboard/pointer/gamepad buttons, press/release edges, dead-zone remapping, sign/direction, largest binding selection, invalid binding checks, clear |
| `tests/input_gate.test.pengu` | `UiClaims`, `PointerClaim`, `InputGate` | Claimed click blocked for gameplay but present in UI input, clipping, modal override and modal claims, keyboard/text capture, edge/text/wheel/motion latching across zero-step frames, later-step held state, focus loss, pointer drag suppression, reset latches |
| `tests/asset_table.test.pengu` | Typed handles, `AssetTable` | All eight kinds, deduplicated loading, completion/failure, stale/double events, release while loading, acknowledgement, slot reuse generation, stale completion/ack rejection |
| `tests/render_contract.test.pengu` | `DrawList`, command accessors, ordering | 2D/3D payload accessors, no-payload markers, explicit layer/depth/entity/sequence ordering, stable ties, clear and sequence reset, blend mode queries |
| `tests/audio_contract.test.pengu` | `AudioFrame`, `FrameOutput` | All audio payloads and accessors, ordering, clear, host requests, asset request/release lists, diagnostics reset, capabilities retained |
| `tests/frame_order.test.pengu` | Frame-contract integration | 0/1/many fixed steps, edge delivery exactly once, pause retention, transition stopping remaining steps and clock reset, intent transition, UI claim click and next-frame intent, late asset completion, deferred release, focus-loss latches |

Test support for F2 lives in `tests/support/frame_test_host.pengu`: a
`FrameRecorder` that stores `FrameOutput` values, a `ScriptedInput` sequence
and a `focused_snapshot()` helper for tests. These are internal test helpers,
not production API.

### F2 benchmark commands

```sh
pengu run benchmarks/frame_primitives.pengu
```

Results are recorded in `benchmarks/RESULTS.md` under
`F2 — Frame primitives baseline`. The benchmark measures fixed clock frames,
input-gate begin/latch/fixed-step work, draw-list append and stable sort, and
asset lifecycle cycles.

## 3d. F3 production tests (current)

| Area | Test program | Coverage |
|---|---|---|
| RNG | `tests/rng.test.pengu` | Park-Miller reference vector, state/restore, zero/negative seeds, ranges, chance, forks, replay independence |
| Diagnostics | `tests/diagnostics.test.pengu` | Every counter, non-negative discarded time, queue high water, frame budget hit, reset |
| Scene invariants | `tests/scene_invariants.test.pengu` | Command budgets, stale identities, centralized despawn, slot reuse generation, validator corruption detection, system order/events/draw |
| Pong reference | `tests/reference_pong.test.pengu` | Deterministic replay snapshots, score/ball progression, seed divergence and bounds, snapshot queries |
| Application modes | `tests/app_modes.test.pengu` | Loading/Menu/Play/Pause/Editor, pause retaining play state, automatic pause stopping remaining steps, clock reset, intents, quit and persistent state |
| Save and CRUD | `tests/save_migration.test.pengu` | CRUD, validation, version-2 round trip, version-1 migration defaults, re-save, malformed/future/duplicate/invalid saves |

F3 benchmarks: `benchmarks/scene_loop.pengu` records large lifecycle spawn,
Pong fixed steps/extraction, queued command application and event publication.
Results are under `F3 — Scene, replay and save baseline` in
`benchmarks/RESULTS.md`.

## 3e. F4 raylib adapter tests (current)

The adapter package has its own manifests, lock and tests under
`adapters/raylib/`. Headless tests do not open a window or audio device:

| File | Covers |
|---|---|
| `adapters/raylib/tests/input_mapping.test.pengu` | Keyboard/pointer code preservation, face/d-pad/trigger gamepad mapping, unmapped buttons, axis codes and blend-mode numbers |
| `adapters/raylib/tests/render_support.test.pengu` | Linear-to-sRGB byte conversion and clamping, roundness normalization, DrawList preflight supported/skipped/unsupported counts including default font and stale handles |
| `adapters/raylib/tests/asset_lifecycle.test.pengu` | Supported kind validation, completion application, failure values, release/acknowledge, retry with new generation, stale completion rejection and stale release diagnostics |
| `adapters/raylib/tests/audio_and_host_contract.test.pengu` | Audio preflight for ready/loading handles, bus/pause and spatial classification, cursor/quit host request interpretation, declared capabilities |

Display/audio smoke is run manually with an available server and device:

```sh
cd adapters/raylib
pengu run examples/pong/smoke.pengu
```

It opens one raylib window and audio device, loads a real PNG texture, a WAV
sound and a missing texture (failure value), checks deferred release
acknowledgement, executes a sound play/stop command and runs three Pong frames.

Adapter commands:

```sh
cd adapters/raylib
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src native tests examples
pengu build examples/pong/main.pengu
pengu build examples/pong/smoke.pengu
pengu audit
```

## 3f. F5 Tesela integration tests (current)

The pure bridge package lives in `adapters/tesela/` and has its own manifest,
lock and test directory. All tests are headless:

| File | Covers |
|---|---|
| `adapters/tesela/tests/text_measurement.test.pengu` | Synthetic font advances, line height/baseline, wrapping, multiline, ellipsis/max-lines, missing-font empty layout, explicit fallback and closure-backed Tesela `TextMeasurer` |
| `adapters/tesela/tests/input_bridge.test.pengu` | Pointer/buttons/wheel/text/focus loss, double-click timing reset, keyboard modifiers/navigation, gamepad navigation |
| `adapters/tesela/tests/claims_arbitration.test.pengu` | Clipped pointer claims, capture policy and focus, modal blocking with raw UI input, text character consumption, UI disappearance one-frame expiry, focus release |
| `adapters/tesela/tests/render_bridge.test.pengu` | Render command translation for rectangles/borders/lines/text, opacity, scissor clip changes, image cover/stretch and skipped custom commands |
| `adapters/tesela/tests/layer_and_intents.test.pengu` | Frame build lifecycle, press/release click arbitration, intent queued once at next frame, same-frame HUD state, focus-loss capture release, screen reset discards transients |

Reference application executable and display smoke:

```sh
cd adapters/tesela/examples/app
pengu install --frozen
pengu build src/main.pengu
pengu build src/smoke.pengu
DISPLAY=:0 pengu run src/smoke.pengu
```

The raylib adapter smoke now also asserts that `extract_font_metrics` extracts
real design units and glyph advances from the loaded default font.

`adapters/tesela/examples/app/tests/reference_app_model.test.pengu` is a
headless model test covering CRUD selection/update/create/delete intents,
modal open/close/confirm, empty-name validation, versioned JSON save
round-trip, play screen request, fixed play simulation and score update,
theme toggle and quit intent. Run it with `pengu test tests` from
`adapters/tesela/examples/app`.

Adapter commands:

```sh
cd adapters/tesela
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests examples
pengu audit
```

## 3g. F6 3D render and audio tests (current)

Root pure tests:

| File | Covers |
|---|---|
| `tests/math_3d.test.pengu` | Vector3 math, quaternion rotation, transform composition, model matrix, Camera3D view/projection and orthographic corners |
| `tests/render_3d_contract.test.pengu` | Material tiers/library/properties, capability masks/limits, opaque/transparent ordering and stable tie-breaks, viewport payload, 3D asset lifecycle |
| `tests/audio_contract.test.pengu` | All audio commands including crossfade, listener/spatial payloads, neutral attenuation/pan contract |
| `tests/vertical_3d.test.pengu` | Pure orbit camera/state, vertical scene draw extraction counts, deterministic 3D ordering, listener/spatial audio and capability rejections |

Root benchmark: `pengu run benchmarks/render_3d_sort.pengu` records deterministic
submission sort for 1,000 and 5,000 submissions (see `benchmarks/RESULTS.md`).

Raylib adapter pure tests (4 files) now cover 3D preflight capability matching
and rejection, mesh/material/shader asset lifecycle, spatial/crossfade audio
preflight and declared `HostCapabilities`/`Render3DCapabilities`.

Raylib vertical example smoke:

```sh
cd adapters/raylib/examples/vertical_3d
pengu install --frozen
pengu build src/main.pengu
pengu build src/smoke.pengu
DISPLAY=:0 pengu run src/smoke.pengu
```

The smoke loads generated meshes, material slots, `profile:basic_lit`, the
torch sound and Tesela HUD, runs six frames and asserts zero skipped draw/audio
commands, spatial commands and ready assets. Manual verification steps are in
`adapters/raylib/examples/vertical_3d/README.md`.

## 3h. F7 headless, kit and quick-start tests (current)

Headless package tests (`packages/headless/tests/`):

| File | Covers |
|---|---|
| `headless_host.test.pengu` | Scripted input and fixed-step edge latching, controlled frame timing, asset success/failure script application and stale queue behavior, frame recording snapshots, digests and run comparison/mismatch indices |
| `quickstart_headless.test.pengu` | Acceptance: kit quick-start scene runs without a window using scripted input, fixed steps, held movement, screen toggle, neutral draw extraction/recording |

Kit package tests (`packages/kit/tests/`):

| File | Covers |
|---|---|
| `kit_components.test.pengu` | Velocity movement/normalized directional input, sprite extraction/destination/layer/entity ordering, animation loop/stop/source rectangle, interpolation and tween loop/yoyo, camera smoothing/bounds/shake, box/circle collision and pair collection |
| `quickstart.test.pengu` | Quick-start scene spawn, menu/play input gating, movement, draw commands, screen toggle and centralized pool/registry cleanup |

Optional package and example commands:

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
pengu run benchmarks/kit_systems.pengu

cd ../../adapters/raylib/examples/quickstart
pengu install --frozen
pengu build src/main.pengu
pengu build src/smoke.pengu
DISPLAY=:0 pengu run src/smoke.pengu

cd ../../../../templates/game
pengu install --frozen
pengu check src/main.pengu
pengu fmt --check src
```

## 3i. F8 final adversarial and release-candidate verification (current)

| File / check | Covers |
|---|---|
| `tests/final_adversarial.test.pengu` | Entity reuse cleanup/stale despawn commands; asset release during active frame, late completion/double release/stale ack/new generation; modal/UI claims and transition clock/latch reset |
| Full suite | Root 28 tests, headless 2, kit 2, raylib 4, Tesela 5, reference app 1, JS target checks (28 root + 2 headless + 2 kit), all display smokes, template compile/format/audit |
| Benchmarks | Fresh F8 measurements for pools, registry, queue/events, frames, scene/Pong, 3D sort and kit overlay archived in `benchmarks/RESULTS.md` |
| Audits/docs | All package audits, `pengu doc` API reference `docs/API.md`, contract/purity/limits/versioning reports |

F8 release-candidate commands:

```sh
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests benchmarks examples
pengu doc --out docs/API.md --force
pengu audit

cd packages/headless && pengu check src/lib.pengu && pengu test tests && pengu fmt --check src tests && pengu audit
cd ../kit && pengu check src/lib.pengu && pengu test tests && pengu fmt --check src tests examples benchmarks && pengu audit

cd ../../adapters/raylib && pengu check src/lib.pengu && pengu test tests && pengu fmt --check src native tests examples && pengu audit
cd ../tesela && pengu check src/lib.pengu && pengu test tests && pengu fmt --check src tests examples && pengu audit
cd examples/app && pengu test tests && pengu build src/main.pengu && pengu build src/smoke.pengu

cd ../../../../adapters/raylib/examples/quickstart && pengu check src/main.pengu && pengu build src/main.pengu && pengu build src/smoke.pengu
cd ../vertical_3d && pengu check src/main.pengu && pengu build src/main.pengu && pengu build src/smoke.pengu
cd ../../../../templates/game && pengu check src/main.pengu && pengu fmt --check src
```

With a display/audio device, run the Pong, quickstart, vertical 3D and Tesela
reference app smokes. Pure target JS syntax checks are run per pure test file
with `pengu check --target js <file>`; native adapters/window smoke remain
native C++ only by design.

## 4. Required commands at each phase gate

```sh
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests benchmarks examples
pengu doc --out /tmp/orquium-api
pengu audit
```

The adapter packages have additional gates:

```sh
cd adapters/raylib
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src native tests examples
pengu audit

cd ../tesela
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests examples
pengu audit
```

When production tests are added, `pengu test` runs all discovered
`*.test.pengu` programs. Adapter packages and optional pure packages run their
own commands in their own directories, with pinned dependency versions and the
same neutral contract tests. The documented project template is checked and
formatted; the quick-start raylib example has a bounded display smoke.

## 5. Rules for adding tests

1. Every public function has at least one unit assertion for success and one
   for invalid input where invalid input is representable.
2. Every state machine (asset table, generation queue, clock, UI claims)
   includes transition tests for stale or out-of-order events.
3. Every invariant in [DESIGN.md](DESIGN.md) has either a direct test or a
   validator assertion exercised at a boundary.
4. Randomized tests use a fixed seed and include a failing seed in the test
   name or log when they find a bug; after fixing, keep the seed as a
   regression case.
5. Do not weaken assertions to accommodate compiler workarounds. Fix the API
   shape or document the limitation in `LANGUAGE_NOTES.md`.
6. Negative compile-time tests (borrow violations, private construction) are
   recorded with the expected diagnostic once a harness supports them; until
   then they are documented in the language notes and verified manually.
7. A benchmark never replaces a correctness test and never uses wall-clock
   assertions as a pass condition.
