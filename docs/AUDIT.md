# Final F8 audit report — Orquium v1.0.0 candidate

Status: **release candidate ready for explicit publication approval**. This
report records the F8 contract, purity, test, performance, documentation and
adversarial review. Nothing is published to a package registry by this phase.

## 1. Public contract audit

Public core types were reviewed against [DESIGN.md](DESIGN.md) and
[FRAME_CONTRACT.md](FRAME_CONTRACT.md). Optional packages and adapters were
reviewed against the same neutral contracts.

| Area | Review result | Evidence |
|---|---|---|
| Entity identity / registry | Opaque `EntityId`; generations start at 1; slot retirement at the configured limit without wraparound; unbound registries are inert; foreign worlds rejected | `storage_entity`, `adversarial_storage`, `final_adversarial` |
| Component pools | Sparse-set O(1) lookup/insert/remove; swap-remove updates moved owner mapping; stale same-slot generations rejected/cleaned; no capacity hint claimed because `vector` lacks reserve | `storage_pool`, `adversarial_storage`, `scene_invariants` |
| Queue / EventLog | FIFO queue with auto-compaction and high-water diagnostics available; event publication is explicit, visible batch replaced, reads non-consuming; both bounded by caller-driven work and documented | `flow_queue`, `flow_event_log`, benchmarks |
| Time / frame | Non-positive clock configuration rejected; excess time discarded and counted; pause/scale/reset explicit; frame order fixed; transitions reset remaining steps | `time_clock`, `frame_order`, `app_modes`, `final_adversarial` |
| Input / UI claims | Edge latching first fixed step; focus loss clears stale input; modal/keyboard/pointer claims block gameplay; UI still sees raw input; previous-frame claim timing documented | `input_snapshot`, `input_actions`, `input_gate`, `frame_order`, Tesela adversarial tests |
| Math / cameras | Right-handed +Y up, camera looks -Z, radians, linear color; projection depth range documented; reference vectors tested | `math_geometry`, `math_3d` |
| Draw / render | Cross-realm commands use tagged wrappers/accessors; stable ordering by layer/depth/entity/sequence; 3D materials/capabilities/rejection declared honestly | `render_contract`, `render_3d_contract`, `vertical_3d`, raylib tests/smokes |
| Assets | Typed handles with generation codes; duplicate active requests deduplicated; stale completions/releases rejected; release marks non-ready immediately and queues host release; slot reuse changes generation; failed/loading/releasing states are explicit values | `asset_table`, `final_adversarial`, raylib asset tests |
| Audio | Neutral commands and crossfade list; listener/spatial helpers specified; core performs no device or mixing work; adapters enforce voice limits and bus volumes | `audio_contract`, raylib audio contract test |
| Headless / kit | Public pure packages with pinned locks; headless simulates input/time/assets/frames without window; kit systems take explicit pools only and never access private scene state | package tests and quickstart acceptance |
| Save / diagnostics | Save data uses explicit versioned DTOs/JSON, never runtime pools/handles; diagnostics are app-held counters with no globals/logging | `save_migration`, `diagnostics` |

No impossible state or high/medium severity contract defect remained open in
scope. Error paths consistently use `false`, `none`, optional values, explicit
state values or diagnostics counters as appropriate; no library API panics for
recoverable invalid input.

## 2. Purity, security and dependency audit

- Core production sources in `src/` contain no `unsafe`, `raw<...>`, `extern`
  or FFI declarations; only documentation comments mention those words.
- `pengu audit` passes for the root package and for every package/example with
  a lock: root (`0` external packages), headless (`1` — core), kit (`1` —
  core), raylib adapter (`2` — core + raylib), Tesela adapter (`2` — core +
  Tesela), reference app, 3D vertical example, quickstart and template.
- Pure packages (`orquium`, `orquium-headless`, `orquium-kit`,
  `orquium-tesela`) have `kind = "pengu"` and no native sources.
- Native/FFI code is confined to `adapters/raylib/native/` (and the raylib
  generated binding package), documented in
  `adapters/raylib/docs/NATIVE_BOUNDARY.md`; root audit skips `native/`
  directories, and adapter audit verifies its pinned locks.
- Dependency inventory and licenses:
  - `orquium` — MIT, no external dependencies.
  - `orquium-headless` — MIT, depends on pinned `orquium`.
  - `orquium-kit` — MIT, depends on pinned `orquium`.
  - `orquium-raylib` — MIT, depends on pinned `orquium` and
    `raylib-penguscript` (raylib wrapper project; raylib itself is zlib/libpng
    licensed upstream, see the pinned dependency repository for its notice).
  - `orquium-tesela` — MIT, depends on pinned `orquium` and `tesela` (MIT).
  - Templates/examples — MIT, pin the same upstream packages in their own
    manifests/locks.

## 3. Complete test suite and target checks

All commands were executed on the reference Linux environment after F8 changes:

| Suite | Result |
|---|---|
| Root `pengu test tests` | 28 pass / 0 fail |
| `packages/headless` tests | 2 pass / 0 fail |
| `packages/kit` tests | 2 pass / 0 fail |
| `adapters/raylib` pure tests | 4 pass / 0 fail |
| `adapters/tesela` pure tests | 5 pass / 0 fail |
| Tesela reference app model test | 1 pass / 0 fail |
| JS target syntax checks | root 28/28, headless 2/2, kit 2/2 passed |
| raylib Pong display/audio smoke | passed |
| raylib quick-start display smoke | passed |
| raylib + Tesela vertical 3D display smoke | passed |
| Tesela reference app display smoke | passed |
| Template `pengu check src/main.pengu` | passed |

Native target is the primary validated target. JavaScript target checks cover
the pure core tests and pure optional package tests; native adapters/window
smoke are intentionally native C++ only and are not claimed for JavaScript.

## 4. Performance and memory review

All benchmark programs were rerun in F8; fresh measurements and checksums are
archived in [benchmarks/RESULTS.md](../benchmarks/RESULTS.md) (F8 section).
The suite covers component pool operations at 1k/10k/100k, registry
lifecycle/reuse, queue/event operations at three sizes, fixed clock/input
gate/draw list/asset lifecycle, scene loop/Pong commands/events, 3D submission
sorting and kit overlay cost.

Memory growth review:

- `Queue<T>` clears when emptied and compacts consumed prefixes at the
  documented threshold; compaction is amortized and preserves FIFO order.
- `EventLog<T>` holds pending + visible batches; size is bounded by the
  application's per-frame emitted events/publication policy and can be cleared
  explicitly (`clear_visible`, `clear`).
- `FrameOutput.clear_frame()` clears draw commands, audio commands, asset
  request/release vectors, host requests and diagnostics; applications must
  call it or construct a new output each frame.
- `DrawList`/`AudioFrame` are value lists with no hidden global cache;
  capacity is reused by the backing vector and grows with the peak submitted
  commands. The application controls peak size per frame.
- `AssetTable` records reuse freed slots; each slot has a finite generation
  limit (1,000,000) and retires rather than wrapping. Retired slots are not
  reused, so the record vector is bounded by peak concurrently requested
  unique assets + retired slots.
- `UiClaims` regions, touched keys/gamepad edges and scripted input/frame
  recorders grow only with caller-provided data; recorders expose `clear`.
- No hiding global state, logging or hidden queues exist in the pure core.

Detailed limits and intentional non-goals are listed in
[KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md).

## 5. Documentation and API review

- Public core APIs have module headers and `--` doc comments; `pengu doc`
  generates the committed API reference at [API.md](API.md). Current PenguScript
  tooling discards `--` comments from its AST doc generator, so generated
  symbol pages summarize modules while detailed descriptions remain in source
  comments and guides; this limitation is recorded in `LANGUAGE_NOTES.md`.
- Guides cover scenes/commands/events, input, frame contract, UI arbitration,
  rendering/3D, assets, audio, save, diagnostics, headless host, kit, quick
  start, capabilities and test matrix.
- README includes the problem statement, installation/package layers,
  architecture, quickstart, verification, documentation and known limits.
- ADR index and capability matrix are updated for v1.0.0; version policy and
  compatibility/migration criteria are in
  [VERSIONING.md](VERSIONING.md) and [ADR 0003](ADR/0003-v1-versioning.md).

## 6. Adversarial review outcomes

Added `tests/final_adversarial.test.pengu` covering:

1. Entity reuse after complete pool cleanup: stale old-generation despawn
   command is counted as stale and cannot remove/kill a reused slot's new
   components.
2. Asset release during an active frame: extracted draw/audio commands remain
   neutral values, release makes the asset non-ready immediately, late
   completions/double release/wrong-handle acknowledgment are rejected,
   acknowledged slots get a new generation, old handles cannot read new state.
3. UI/modal input claims + transition: claimed pointer/keyboard is blocked
   from gameplay while raw UI input remains available; clock reset at a
   transition discards pending fixed steps and counters; reset latches remove
   stale held input.

Existing coverage remains green for layout/UI claim changes, modal overlays,
asset release lifecycle, scene transitions with pending queues, voice limits
and resource cleanup. No open high/medium severity issues were found.
