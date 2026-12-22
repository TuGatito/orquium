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
   raw sample times plus a summary (minimum and median). Reports include the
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

| Area | Program (phase) | Workload | Reported metrics |
|---|---|---|---|
| Component pool | F1 | Insert, lookup, replace, remove and dense traversal for sizes 1k, 10k and 100k | Nanoseconds per operation, total time |
| Entity registry | F1 | Create/destroy cycles, slot reuse and retirement checks | Operations per second, retirement cost |
| Queue and event log | F1 | Steady enqueue/drain and publish cycles | Time per item, peak length |
| Fixed clock and input | F2 | Frame loop with 0, 1 and 4 steps; action queries | Time per frame, gated queries |
| Asset table | F2 | Request, complete, lookup, release and stale checks | Time per event |
| Scene loop | F3 | Pong-scale and large scene (tens of thousands of entities) update and draw extraction | Frame time, per-system time |
| Draw list | F2 | Append, sort and clear 1k/10k commands | Time per command |
| Kit overlay | F7 | Same workload through core and through kit | Relative time |

Adapter benchmarks are reported in their own packages because they depend on
GPU, windowing and native toolchains. Core benchmark results remain comparable
across adapters.

## Suggested layout

```text
benchmarks/
  README.md          this file
  RESULTS.md         recorded measurements by phase and environment
  <area>.pengu       standalone benchmark programs added by phases
```

A benchmark program imports core modules through the package and prints a
stable, machine-readable summary. Example command once programs exist:

```sh
pengu run benchmarks/storage.pengu
```

## Baseline policy

- F1 establishes the storage and flow baseline.
- F2 adds clock, input, assets and draw-list baselines.
- F3 adds scene-loop baselines on the reference machine.
- Each phase gate records new results before the changelog and commit.
- Benchmark baselines are informational unless a phase explicitly defines a
  target (for example O(1) amortized behavior, which is verified by scaling
  ratios and correctness tests).
