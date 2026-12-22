# Known limitations (v1.0.0 line)

Orquium v1 is a library contract for explicit, safe, backend-neutral games
and applications. These limitations are deliberate part of the v1 scope or
toolchain constraints, not hidden behavior.

## Language and architecture

- No dynamic component registry, `get<T>()`, runtime type lookup, plugins or
  stored mutation callbacks. Scenes are explicit runes with typed pools.
- No heterogeneous scene stack; applications keep explicit screen/scene fields
  and a stored screen code/omen query.
- No automatic lifecycle hook discovery or virtual dispatch. Systems are direct
  functions called in a visible order.
- No const generics/allocator parameters in the language; core containers grow
  dynamically via standard vectors. Fixed-capacity/no-heap pools are future
  work and are not promised in v1.
- Function values cannot carry `mut` parameters; library drivers cannot invoke
  mutable user callbacks. Applications own their frame loop and `main`.
- Languages/toolchains without the language feature required by a future
  optimization cannot bypass safety: the pure core uses no `unsafe`, `raw<T>`
  or FFI.

## Core runtime

- Single-threaded core; synchronization/multithreading is outside v1.
- `Queue<T>` and `EventLog<T>` are growable value containers, not fixed-size
  lock-free queues. Their peak memory follows application behavior; compaction
  and explicit clear controls are documented in `DESIGN.md`/`AUDIT.md`.
- `DrawList`/`AudioFrame` are per-frame values; the application must clear or
  recreate `FrameOutput` each frame. There is no hidden clearing.
- `AssetTable` slot generations retire at 1,000,000 per slot and are never
  wrapped. Slots are reused only after host acknowledgment and old handles are
  permanently invalid.
- `UiClaims` are based on the previous frame's layout; newly opened/changed
  UI claims apply next frame unless the application supplies an explicit
  modal override for immediate blocking.
- Fixed-clock excess time is discarded (not accumulated) when the configured
  maximum steps per frame is reached; diagnostics count it.
- Save/load uses explicit versioned DTOs; runtime pools, entity IDs, asset
  handles, draw lists and audio commands are never serialized by the library.
- `pengu doc` in the pinned toolchain discards `--` comments from generated
  symbol pages; committed API output summarizes modules, while detailed
  contracts and doc comments live in source and guides.

## Kit

- AABB `collider_bounds` ignores rotation; circle radius uses uniform max
  scale; collision pair collection is O(n²) baseline intended for small/medium
  pools or application spatial partitioning.
- Sprite rendering uses centered destination rectangles and does not query
  texture dimensions; provide explicit size/source rectangles.
- Kit systems do not hide synchronization or command application; callers keep
  the explicit order.

## Adapters

- raylib is the only in-repository executable rendering/audio/window adapter.
  Other backends can be added behind the same neutral contracts and must
  declare their own capability values.
- raylib supports portable unlit/basic-lit materials, up to 4 lights per view,
  up to 256 instances, viewport override and render targets. It does not
  support material albedo textures, arbitrary custom shaders, shadows, clear
  depth markers or file-loaded meshes in the portable v1 contract; unsupported
  requests are rejected/skipped with diagnostics. Metallic/roughness fields are
  data hints, not full PBR.
- raylib asset loading is synchronous on the main thread in the provided
  adapter; asset requests/completions still follow the neutral deferred
  lifecycle so asynchronous hosts can be added later.
- Tesela integration targets the pinned Tesela version and provides pure input
  bridge/claims/render translation/persistent layer/text metrics. Immediate
  mode click visibility follows the documented one-frame declaration cycle;
  tests assert exact intent timing.
- Tesela font metrics are data-backed; missing font identifiers produce an
  empty layout unless explicit fallback is opted in.
- Native display/audio smokes require a display/audio environment (`DISPLAY=:0`
  in the reference setup); pure tests run without one.

## Measurement

- Recorded benchmark results are informational for the reference machine in
  `benchmarks/RESULTS.md`, not universal performance guarantees or pass/fail
  assertions.
- Snapshot frame digests in `orquium-headless` are deterministic comparison
  aids, not cryptographic hashes and not pixel/GPU/audio-mix equivalence proofs.

## Publication status

- v1.0.0 is a release candidate in the repository. No registry publication or
  tagged release is performed without explicit user approval.
