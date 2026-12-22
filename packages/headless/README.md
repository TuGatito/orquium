# orquium-headless

Pure simulated host package for deterministic Orquium application tests. It
never opens a window or audio device.

```sh
cd packages/headless
pengu install --frozen
pengu check src/lib.pengu
pengu test tests
pengu audit
```

Public surface (realm `orquium_headless`):

- `HeadlessHost`: owns a deterministic `FixedClock`, `InputGate`, scripted input
  track and frame recorder. Methods: `begin_frame`, `begin_frame_with_snapshot`,
  `next_step`, `fixed_step_input`, `variable_input`/`gameplay_input`,
  `ui_input`, `pause_clock`, `resume_clock`, `reset_clock`, `record_frame`,
  `recorded_frame_count`, `recorded_frame_at`, comparisons via top-level
  `compare_hosts`.
- `ScriptedInput`: ordered snapshots consumed one per frame, with fallback
  focused snapshot and explicit reset.
- `AssetEventScript` and `AssetCompletionEvent`: stage success/failure events
  from `AssetTable.take_requests()` and deliver them explicitly with
  `apply_next` or `apply_all`.
- `FrameRecorder`, `FrameSnapshot`, `FrameComparison`, `make_snapshot`,
  `recorder_snapshot_at`, `host_snapshot_at`, `compare_recorders`,
  `compare_hosts`.

The host never invokes user systems or callbacks. Tests and applications keep
their loop explicit:

```pengu
mut headless_host = headless::HeadlessHost(0.25, 4, 1.0)
headless_host.queue_input(scripted_snapshot)
timing = headless_host.begin_frame(0.25, claims, false)
step_option = headless_host.next_step()
if step_option.is_some()
  step: orquium::StepTiming = step_option.value()
  step_input = headless_host.fixed_step_input(step.step_index)
  quickstart::step_scene(mut scene, step_input, step.delta_seconds)
```

Frame snapshots are deterministic bounded integer digests of the observable
neutral frame data: draw commands and ordering keys, audio commands, asset
requests/releases, host requests and diagnostics. They are comparison aids,
not cryptographic hashes.
