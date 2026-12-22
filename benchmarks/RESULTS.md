# Benchmark Results

## F1 — Storage and flow baseline

**Environment**

- CPU: Intel(R) Xeon(R) CPU E5-2699 v3 @ 2.30GHz
- OS kernel: Linux 7.3.9-300.fc45.x86_64
- Compiler: PenguScript 0.4.0, pengu toolchain 0.1.0
- Native C++ compiler: g++ (GCC) 16.2.1 20261029 (Red Hat 16.2.1-3)
- Samples per metric: 5 after no separate warmup; each sample uses fresh
  containers and identity preparation outside timed regions
- Target: native C++

All values below are nanoseconds per operation from the summary lines printed
by the benchmark programs. Raw sample lines are produced by each program and
can be captured by redirecting its output. Results are informational for this
machine; benchmarks are not pass/fail thresholds.

### Component pool

Command:

```sh
pengu run benchmarks/storage_pool.pengu
```

| Operation | Size | Minimum ns/op | Mean ns/op |
|---|---:|---:|---:|
| insert | 1,000 | 2,997.749 | 3,031.819 |
| lookup | 1,000 | 1,021.071 | 1,029.243 |
| dense traversal | 1,000 | 1,052.271 | 1,076.247 |
| remove | 1,000 | 2,550.833 | 2,626.454 |
| insert | 10,000 | 3,110.594 | 3,778.811 |
| lookup | 10,000 | 757.177 | 1,069.348 |
| dense traversal | 10,000 | 924.149 | 1,138.052 |
| remove | 10,000 | 2,544.100 | 2,828.238 |
| insert | 100,000 | 3,744.591 | 3,838.524 |
| lookup | 100,000 | 999.265 | 1,026.716 |
| dense traversal | 100,000 | 1,035.482 | 1,069.945 |
| remove | 100,000 | 2,404.642 | 2,560.502 |

Per-operation times remain in the same order of magnitude across the three
sizes, consistent with expected O(1) sparse-set operations. Timings include
checked standard-library access, value copies and identity collection outside
timed insert. Checksum: `1665000`.

### Entity registry

Command:

```sh
pengu run benchmarks/entity_registry.pengu
```

| Operation | Size | Minimum ns/op | Mean ns/op |
|---|---:|---:|---:|
| create | 1,000 | 709.978 | 735.997 |
| destroy | 1,000 | 698.192 | 725.486 |
| reuse cycle (create + destroy) | 1,000 | 1,160.078 | 1,182.487 |
| create | 10,000 | 586.587 | 689.456 |
| destroy | 10,000 | 577.845 | 635.237 |
| reuse cycle (create + destroy) | 10,000 | 1,019.468 | 1,078.625 |
| create | 100,000 | 654.354 | 665.621 |
| destroy | 100,000 | 583.565 | 608.440 |
| reuse cycle (create + destroy) | 100,000 | 1,019.393 | 1,063.738 |

Create and destroy remain roughly constant across sizes. The create sample
includes pushing created identities into the collection used by the destroy
sample. Checksum: `1110000`.

### Queue and event log

Command:

```sh
pengu run benchmarks/flow.pengu
```

| Operation | Size | Minimum ns/op | Mean ns/op |
|---|---:|---:|---:|
| queue push | 1,000 | 23.022 | 24.509 |
| queue pop | 1,000 | 956.101 | 1,035.744 |
| queue steady push + pop | 1,000 | 619.636 | 640.615 |
| event emit | 1,000 | 23.812 | 27.526 |
| event publish | 1,000 | 0.608 | 3.898 |
| event visible read | 1,000 | 521.237 | 525.795 |
| queue push | 10,000 | 18.558 | 22.426 |
| queue pop | 10,000 | 774.657 | 986.232 |
| queue steady push + pop | 10,000 | 554.404 | 599.339 |
| event emit | 10,000 | 21.295 | 23.899 |
| event publish | 10,000 | 0.367 | 0.724 |
| event visible read | 10,000 | 374.525 | 475.228 |
| queue push | 100,000 | 18.101 | 20.028 |
| queue pop | 100,000 | 779.984 | 808.650 |
| queue steady push + pop | 100,000 | 462.397 | 488.990 |
| event emit | 100,000 | 17.156 | 20.078 |
| event publish | 100,000 | 0.285 | 0.733 |
| event visible read | 100,000 | 379.069 | 424.014 |

Queue push and emit are low-cost appends. Drain and visible reads include
checked indexed access and copying values into the checksum. Steady push + pop
remains bounded after automatic compaction. Event publish is very cheap in
these runs, consistent with vector-backed batch replacement; the result should
not be generalized to other element types or runtimes. Checksum:
`75751119000`.

## Recording future results

When a phase changes a measured path or adds a benchmark, append a dated
section with the environment header, exact commands, table of results and
checksum. Keep raw sample data in the captured output if further analysis is
needed.

## F2 — Frame primitives baseline

**Environment**

- CPU: Intel(R) Xeon(R) CPU E5-2699 v3 @ 2.30GHz
- OS kernel: Linux 7.3.9-300.fc45.x86_64
- Compiler: PenguScript 0.4.0, pengu toolchain 0.1.0
- Native C++ compiler: g++ (GCC) 16.2.1 20261029 (Red Hat 16.2.1-3)
- Samples per metric: 5, no separate warmup
- Target: native C++

Command:

```sh
pengu run benchmarks/frame_primitives.pengu
```

| Operation | Size | Minimum ns/op | Mean ns/op |
|---|---:|---:|---:|
| fixed clock frame (begin + consume step) | 10,000 frames | 884.321 | 887.093 |
| input gate frame (begin + latch + fixed step) | 2,000 frames | 47,547.644 | 47,709.304 |
| draw list push rectangle | 1,000 commands | 7,082.864 | 9,445.847 |
| draw list stable sort | 1,000 commands | 16,772.415 | 20,650.214 |
| draw list push rectangle | 5,000 commands | 7,594.723 | 8,003.035 |
| draw list stable sort | 5,000 commands | 25,220.313 | 25,999.810 |
| asset request/complete/release/acknowledge cycle | 1,000 cycles | 9,757.548 | 10,219.041 |

Checksum: `150000`.

The fixed clock measurement covers one planned step per frame. The input gate
measurement includes building the gated snapshot, latching edges, and producing
a first fixed-step snapshot each frame; it is dominated by snapshot/gamepad
copying and is expected to be revisited if frame budgets require it. Draw list
push includes constructing the command values; sort is measured separately and
uses the stable merge sort over explicit ordering keys. Asset lifecycle
includes request deduplication lookup, load completion, release queueing and
post-presentation acknowledgement. Results are informational for this machine,
not pass/fail thresholds.

## F3 — Scene, replay and save baseline

**Environment** (same machine as F2)

- CPU: Intel(R) Xeon(R) CPU E5-2699 v3 @ 2.30GHz
- OS kernel: Linux 7.3.9-300.fc45.x86_64
- Compiler: PenguScript 0.4.0, pengu toolchain 0.1.0
- Native C++ compiler: g++ (GCC) 16.2.1 20261029 (Red Hat 16.2.1-3)
- Samples per metric: 5, no separate warmup
- Target: native C++

Command:

```sh
pengu run benchmarks/scene_loop.pengu
```

| Operation | Size | Minimum ns/op | Mean ns/op |
|---|---:|---:|---:|
| scene entity spawn with two components | 10,000 entities | 6,010.702 | 6,483.339 |
| pong fixed step and extraction | 1,000 steps | 53,540.278 | 54,094.286 |
| pong queued command apply | 5,000 commands | 1,144.795 | 1,259.533 |
| pong event emit and publish | 5,000 events | 100.983 | 101.919 |

Checksum: `125090`.

The entity lifecycle metric times spawning 10,000 entities into a registry and
two sparse pools; teardown is validated through the checksum but excluded from
the spawn sample. The Pong step metric includes scene creation, command drain,
scripted input, movement, scoring, neutral draw extraction and event publish
for 1,000 fixed steps. Command application measures draining 5,000 valid
queued commands. Event measurement emits 5,000 events and publishes one batch.
Results are informational for this machine, not pass/fail thresholds.

## F6 — 3D submission ordering baseline

**Environment** (same machine as F2/F3)

- CPU: Intel(R) Xeon(R) CPU E5-2699 v3 @ 2.30GHz
- OS kernel: Linux 7.3.9-300.fc45.x86_64
- Compiler: PenguScript 0.4.0, pengu toolchain 0.1.0
- Native C++ compiler: g++ (GCC) 16.2.1 20261029 (Red Hat 16.2.1-3)
- Samples per metric: 5, no separate warmup
- Target: native C++

Command:

```sh
pengu run benchmarks/render_3d_sort.pengu
```

| Operation | Size | Minimum ns/op | Mean ns/op |
|---|---:|---:|---:|
| deterministic 3D submission sort | 1,000 submissions | 11,789.667 | 11,916.086 |
| deterministic 3D submission sort | 5,000 submissions | 16,730.530 | 17,013.525 |

Checksum: `29585`.

The workload builds a deterministic mix of 20% transparent and 80% opaque
submissions across three layers with varied depth before each sample, copies
the template and times only `sort_render_3d_submissions` with a two-material
`MaterialLibrary`. The stable merge sort separates opaque front-to-back and
transparent back-to-front passes then applies layer/depth/sequence tie-breaks.
Results are informational for this machine, not pass/fail thresholds.


## F7 — Kit overlay baseline

**Environment** (same machine as F2/F3/F6)

- CPU: Intel(R) Xeon(R) CPU E5-2699 v3 @ 2.30GHz
- OS kernel: Linux 7.3.9-300.fc45.x86_64
- Compiler: PenguScript 0.4.0, pengu toolchain 0.1.0
- Native C++ compiler: g++ (GCC) 16.2.1 20261029 (Red Hat 16.2.1-3)
- Samples per metric: 5, no separate warmup
- Target: native C++

Command:

```sh
cd packages/kit
pengu run benchmarks/kit_systems.pengu
```

| Operation | Size | Minimum ns/op | Mean ns/op |
|---|---:|---:|---:|
| kit `move_with_velocity` | 500 entities | 2,857.060 | 2,899.766 |
| direct core movement loop | 500 entities | 2,788.198 | 2,904.157 |
| kit `extract_sprite_draws` | 500 sprites | 12,274.034 | 12,562.548 |
| direct core sprite extraction loop | 500 sprites | 11,597.942 | 11,899.082 |

Checksum: `10000`.

The movement comparison times the explicit `move_with_velocity` system against
an inlined loop doing the same pool copy-out/compute/write-back work; the
sprite comparison times kit extraction plus destination computation against
the equivalent direct `DrawList.push_sprite` loop. Measured kit means stay
close to the direct baselines (about 0.2% for movement and 5.6% for sprites on
this run), with no hidden allocation or scene access introduced by the kit.
Results are informational for this machine, not pass/fail thresholds.


## F8 — Release-candidate full benchmark sweep

**Environment** (same reference machine as F2/F3/F6/F7)

- CPU: Intel(R) Xeon(R) CPU E5-2699 v3 @ 2.30GHz
- OS kernel: Linux 7.3.9-300.fc45.x86_64
- Compiler: PenguScript 0.4.0, pengu toolchain 0.1.0
- Native C++ compiler: g++ (GCC) 16.2.1 20261029 (Red Hat 16.2.1-3)
- Samples per metric: 5, no separate warmup
- Target: native C++

Commands:

```sh
pengu run benchmarks/storage_pool.pengu
pengu run benchmarks/entity_registry.pengu
pengu run benchmarks/flow.pengu
pengu run benchmarks/frame_primitives.pengu
pengu run benchmarks/scene_loop.pengu
pengu run benchmarks/render_3d_sort.pengu
(cd packages/kit && pengu run benchmarks/kit_systems.pengu)
```

Selected summary rows (minimum / mean ns per operation; full raw samples are
emitted by each benchmark command above):

| Area | Operation | Size | Minimum | Mean |
|---|---|---:|---:|---:|
| Pool | insert | 1,000 | 3,143.503 | 3,225.175 |
| Pool | insert | 10,000 | 3,436.783 | 3,964.166 |
| Pool | insert | 100,000 | 4,166.767 | 4,315.649 |
| Pool | lookup | 100,000 | 1,118.138 | 1,129.849 |
| Pool | dense traversal | 100,000 | 1,151.981 | 1,182.746 |
| Pool | remove | 100,000 | 2,878.893 | 2,975.340 |
| Registry | create | 100,000 | 761.761 | 847.778 |
| Registry | destroy | 100,000 | 706.217 | 802.757 |
| Registry | reuse cycle | 100,000 | 1,253.824 | 1,345.521 |
| Queue | push | 100,000 | 23.479 | 27.178 |
| Queue | pop | 100,000 | 892.893 | 959.748 |
| Queue | steady push/pop | 100,000 | 524.440 | 589.153 |
| EventLog | emit | 100,000 | 21.911 | 24.885 |
| EventLog | publish | 100,000 | 0.339 | 0.894 |
| EventLog | visible read | 100,000 | 433.934 | 470.205 |
| Frame | fixed clock | 10,000 | 777.436 | 816.444 |
| Frame | input gate | 2,000 | 42,053.009 | 48,754.912 |
| Frame | draw list push | 1,000 | 8,991.405 | 9,362.445 |
| Frame | draw list sort | 1,000 | 19,556.866 | 21,697.489 |
| Frame | draw list push | 5,000 | 9,332.626 | 9,739.675 |
| Frame | draw list sort | 5,000 | 30,217.315 | 31,974.614 |
| Frame | asset lifecycle cycle | 1,000 | 11,837.559 | 11,957.691 |
| Scene | spawn with two components | 10,000 | 7,257.869 | 8,290.772 |
| Scene | Pong fixed step/extraction | 1,000 | 64,290.539 | 71,303.636 |
| Scene | Pong queued command apply | 5,000 | 1,436.547 | 1,463.860 |
| Scene | Pong event emit/publish | 5,000 | 118.538 | 130.529 |
| 3D | submission sort | 1,000 | 11,986.308 | 14,156.807 |
| 3D | submission sort | 5,000 | 16,919.786 | 17,029.951 |
| Kit | `move_with_velocity` | 500 | 2,841.060 | 2,946.260 |
| Kit | direct core move | 500 | 2,860.286 | 2,957.378 |
| Kit | `extract_sprite_draws` | 500 | 12,000.012 | 12,254.400 |
| Kit | direct core sprite extract | 500 | 11,876.030 | 11,963.728 |

Checksums in run order: `storage_pool_checksum 1665000`,
`entity_registry_checksum 1110000`, `flow_checksum 75751119000`,
`frame_checksum 150000`, `scene_checksum 125090`,
`render_3d_sort_checksum 29585`, `kit_checksum 10000`.

Results vary between runs due to machine load; these are informational
measurements for this reference environment, not pass/fail thresholds. F8 did
not change container algorithms or public data layouts; no avoidable unbounded
growth or hidden allocation path was identified in the review documented in
`docs/AUDIT.md`.
