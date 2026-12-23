# Headless host (`orquium-headless`)

`orquium-headless` is a pure package for deterministic application tests and
automation without a window, renderer or audio device. It is optional: the
core `FrameOutput`, `InputSnapshot`, `FixedClock` and `AssetTable` contracts do
not depend on it.

Package: `packages/headless/` (`kind = "pengu"`, realm `orquium_headless`).

## Model

The headless host is a simulated host, not an engine. It owns:

- a deterministic `FixedClock` (fixed step, maximum steps, frame delta clamp);
- an `InputGate` for UI claims and fixed-step edge latching;
- `HeadlessHost` with a `ScriptedInput` track and a `FrameRecorder`;
- `AssetEventScript` for explicit success/failure delivery to `AssetTable`;
- deterministic `FrameSnapshot` values and `FrameComparison` for recording two
  runs and finding the first differing frame.

The application still owns its loop, scenes, systems and frame order. There
are no stored callbacks: `HeadlessHost` never invokes user systems itself.

## Frame loop

```pengu
invoke "../src/lib" as headless
invoke "orquium/src/lib" as orquium

mut headless_host = headless::HeadlessHost(0.125, 4, 1.0)
mut first_snapshot = headless::focused_snapshot(640, 360)
first_snapshot.set_key(orquium::key_space, true)
headless_host.queue_input(first_snapshot)
claims = orquium::UiClaims()

timing = headless_host.begin_frame(0.25, claims, false)
mut step_option = headless_host.next_step()
while step_option.is_some()
  step: orquium::StepTiming = step_option.value()
  input = headless_host.fixed_step_input(step.step_index)
  -- call the application's explicit systems
  step_option = headless_host.next_step()
```

`begin_frame` consumes the next scripted snapshot or falls back to a focused
snapshot with the configured viewport. `begin_frame_with_snapshot` accepts an
explicit raw snapshot. `pause_clock`, `resume_clock`, `reset_clock`,
`completed_steps` and `discarded_seconds` expose controlled clock state.

## Scripted assets

```pengu
texture = assets.request_texture("player").value()
requests = assets.take_requests()
mut events = headless::AssetEventScript()
for request in requests
  events.stage_success(request) -- or stage_failure(request, "reason")
applied = events.apply_all(mut assets)
```

The host does not invent completion timing: the test chooses the frame and
order in which events are delivered, then checks loading/ready/failed states,
release acknowledgment and stale event counters.

## Recording and comparisons

`FrameRecorder` stores copied `FrameOutput` values. `HeadlessHost` records via
`record_frame`, exposes `recorded_frame_count`, `recorded_frame_at` and
`clear_recorded_frames`. `make_snapshot` / `host_snapshot_at` /
`recorder_snapshot_at` project each frame to `FrameSnapshot`:

- counts of draw/audio/asset/host items and diagnostics;
- deterministic bounded digests of draw commands and ordering keys, audio
  commands, asset requests/releases and host requests;
- an overall frame digest.

Digests use a small prime modulus and fixed-point scaling, so C++ and
JavaScript builds compare consistently. NaN, +Inf and -Inf are hashed as
distinct categories rather than collapsing to zero. They are test aids, not
cryptographic hashes.

`compare_hosts(first, second)` and `compare_recorders(first, second)` return a
`FrameComparison` with `matches`, `first_mismatch_index` (or -1), mismatch flag,
frame counts and combined digests. Identical input scripts and system code
produce matching recordings; changing one draw command, diagnostic, asset
event or frame count produces a deterministic mismatch.

## Acceptance test

`packages/headless/tests/quickstart_headless.test.pengu` drives the kit
quick-start scene through scripted input and controlled fixed time without a
window. Run:

```sh
cd packages/headless
pengu install --frozen
pengu test tests
```

`packages/headless/tests/headless_host.test.pengu` covers scripted input,
latched fixed-step edges, asset success/failure scripts, snapshots, mismatch
indices and standalone recorder comparison.

## Limits

- No renderer or audio device is executed; outputs are recorded neutral
  commands and diagnostics.
- Snapshot digests cover the neutral frame contract fields; they do not claim
  pixel, GPU, font-raster or audio-mix equivalence.
- The host does not own UI layout or intent handling; the application tests
  those through its own pure UI bridge and explicit frame order.
