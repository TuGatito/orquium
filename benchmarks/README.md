# Benchmarks

Benchmarks measure the core's explicit data structures and frame work so
performance regressions are visible without turning the project into a
micro-optimization exercise. F0 defines the format; benchmark programs are
added starting in F1.

## Rules

1. A benchmark is a standalone PenguScript program or a script that runs one,
   with a fixed seed, fixed data sizes and deterministic work. It must not
   depend on windowing, audio devices or network access.
2. Each benchmark warms up the code path, runs multiple samples and reports
   raw sample times plus a summary (minimum and mean). Reports include the
   command, compiler version, CPU model, operating system and build target.
3. Timings are measurements, not correctness assertions. A benchmark fails
   only on runtime errors or missing output.
4. Results are recorded in `benchmarks/RESULTS.md` with the environment header
   when a phase adds or changes a measured path. Do not commit invented or
   extrapolated numbers.
5. Compare against the previous recorded result and the F1/F3 baseline. A
   regression must be explained or fixed before the phase closes.
6. Avoid measuring one operation in a tight loop in a way the optimizer can
   delete. Consume results through a checksum or observable summary so work is
   retained.
7. Report memory where the runtime exposes it (for example vector capacity and
   peak queue length through diagnostics). Do not claim allocation counts that
   were not measured.

## Initial benchmark set

| Area | Program | Workload | Reported metrics |
|---|---|---|---|
| Component pool | `storage_pool.pengu` (F1) | Insert, lookup, remove and dense traversal for sizes 1k, 10k and 100k | Minimum and mean nanoseconds per operation |
| Entity registry | `entity_registry.pengu` (F1) | Create, destroy and slot reuse cycles | Minimum and mean nanoseconds per operation |
| Queue and event log | `flow.pengu` (F1) | Queue push, drain, steady push/pop and event emit/publish/read | Minimum and mean nanoseconds per operation |
| Fixed clock, input gate and assets | F2 (`benchmarks/frame_primitives.pengu`) | Clock frames, gate begin/latch/fixed-step, asset request/complete/release/acknowledge cycles | Time per frame/cycle |
| Scene loop | `scene_loop.pengu` (F3) | Large lifecycle spawn, Pong fixed steps/extraction, queued command apply and event publish | Minimum and mean nanoseconds per operation |
| Draw list | F2 (`benchmarks/frame_primitives.pengu`) | Append rectangles, stable sort 1k/5k commands | Time per command |
| 3D submission sort | `render_3d_sort.pengu` (F6) | Deterministic opaque/transparent submission sort for 1k and 5k commands | Minimum and mean nanoseconds per submission |
| Kit overlay | `packages/kit/benchmarks/kit_systems.pengu` (F7) | Movement and sprite extraction of 500 entities through kit systems vs equivalent direct core loops | Minimum and mean nanoseconds per operation |

Adapter benchmarks are reported in their own packages because they depend on
GPU, windowing and native toolchains. Core benchmark results remain comparable
across adapters.

## Suggested layout

```text
benchmarks/
  README.md          this file
  RESULTS.md         recorded measurements by phase and environment
  storage_pool.pengu       F1 pool benchmark
  entity_registry.pengu    F1 registry benchmark
  flow.pengu               F1 queue and event log benchmark
  frame_primitives.pengu   F2 clock, input, draw and asset benchmark
  scene_loop.pengu         F3 scene, Pong replay, command and event benchmark
  render_3d_sort.pengu     F6 deterministic 3D submission ordering benchmark
  support/                 shared measurement reporting helper
  ../packages/kit/benchmarks/kit_systems.pengu  F7 kit vs direct core overlay benchmark
```

Run current benchmarks with:

```sh
pengu run benchmarks/storage_pool.pengu
pengu run benchmarks/entity_registry.pengu
pengu run benchmarks/flow.pengu
pengu run benchmarks/frame_primitives.pengu
pengu run benchmarks/scene_loop.pengu
pengu run benchmarks/render_3d_sort.pengu
(cd packages/kit && pengu run benchmarks/kit_systems.pengu)
```

A benchmark program imports core modules through the package and prints
stable, machine-readable sample and summary lines. Each program ends with a
checksum so timed work is consumed rather than optimized away.

## Baseline policy

- F1 establishes the storage and flow baseline; results are in
  `benchmarks/RESULTS.md`.
- F2 adds clock, input, assets and draw-list baselines.
- F3 adds scene-loop baselines on the reference machine.
- F6 adds deterministic 3D submission sorting baselines.
- F7 adds kit-overlay baselines comparing kit systems with direct core loops.
- F8 archives a fresh full-suite sweep and cross-references previous baselines in `RESULTS.md`.
- Each phase gate records new results before the changelog and commit.
- Benchmark baselines are informational unless a phase explicitly defines a
  target (for example O(1) amortized behavior, which is verified by scaling
  ratios and correctness tests).
