# Orquium Frame Contract

This document defines the ordered responsibilities of one application frame and
the boundaries that systems, UI integrations, hosts and tests rely on. The
application owns the loop and calls the systems; Orquium supplies neutral data
and the ordering rules below.

See [DESIGN.md](DESIGN.md) for the types referenced here.

## 1. Actors

- **Host** — polls platform input and events, updates resources, presents
  output and reports asset completions. It can be a backend adapter or the
  headless simulator.
- **Core** — stateless helpers and value types: clock arithmetic, input
  snapshot and gate, asset table, draw list, audio frame, UI claims and
  diagnostics.
- **Application** — user-defined rune holding persistent state, explicit
  scenes, active screen and pending intents or transition requests.
- **UI layer** — optional integration (for example Tesela) that consumes the
  UI input snapshot, produces draw commands, and returns next-frame claims and
  intents.
- **Systems** — direct functions invoked by the application in a visible order.

A host never calls gameplay systems directly. Systems never call host drawing
or platform APIs; they append neutral values to draw/audio lists or return
data to the application.

## 2. Clock inputs

Each frame provides:

- **frame delta** — elapsed wall-clock time since the previous frame, supplied
  by the host;
- **fixed step** — the configured simulation interval;
- **maximum steps per frame** — the upper bound on simulation steps in one
  frame;
- **maximum frame delta** — optional clamp applied before accumulating;
- **time scale** — a finite non-negative multiplier (zero pauses accumulation;
  NaN and infinities are rejected or treated as zero deltas).

The fixed clock keeps:

- an accumulator of unconsumed simulation time;
- a count of executed steps;
- the current interpolation alpha in `[0, 1)`;
- a count of discarded excess time when the maximum is reached.

If the clamped frame delta would allow more than the maximum steps, only the
maximum steps run and the excess time is discarded rather than carried
forward. A diagnostic counter records discarded time. Changing screen resets
the accumulator and step timing state for the new screen; persistent
application timers are explicit application fields.

## 3. Frame order

Every frame follows these stages in order. Stages may be implemented as methods
or functions, but their observable ordering is fixed.

### Stage 1 — Host poll and asset/host events

The host samples input once and produces:

- the current raw `InputSnapshot` (including edges observed since the previous
  poll, pointer state, focus, viewport and text input);
- host events such as resize, focus gain/loss, quit request, device changes,
  window/DPI changes and asset load/completion/failure notifications.

The raw snapshot is not yet gated for UI. Asset completions carry handles,
generations and success/failure data. Host events are applied in stage 2, not
inside gameplay systems.

### Stage 2 — Asset state and pending application intents

1. Update the asset table with completions, failures and releases reported by
   the host. Ignore events for stale generations and count them in diagnostics.
2. Apply pending application intents produced in the previous frame (for
   example UI actions: start play, save, open settings, resume, quit).
3. If an applied intent requests a screen transition, perform the transition
   **before simulation** using the transition rules in section 6. This avoids
   wasting a fixed step on a screen that is already being left.

Intents are validated values. An invalid intent (stale UI target, unavailable
action, dead reference) is ignored with a diagnostic; it does not partially
mutate application state.

### Stage 3 — Finalize input and arbitrate UI claims

1. Combine the raw snapshot with input state carried across frames: edge
   latches for fixed steps, held state and focus transitions.
2. Compute the gameplay input gate using the previous frame's `UiClaims` for
   the active screen plus any explicit modal override supplied by the
   application for this frame. If a transition was already applied in stage 2,
   the old screen's claims were discarded and only the new screen's
   application-level policy and modal override apply.
3. Produce:
   - the **gameplay snapshot** containing only unclaimed input, with edges
     available to the next fixed step;
   - the **UI snapshot** for the active screen's UI layer, containing the
     input that UI is entitled to process. When no transition occurs later in
     the frame, this is the snapshot used in stage 7.

Rules:

- The pointer click that belongs to UI is removed from the gameplay snapshot
  before any fixed step runs. Click-through is therefore prevented.
- Claims are based on the previous frame's layout. Layout changes and
  newly opened modals are fully reflected in claims on the following frame;
  an application modal override is the mechanism for immediately blocking
  gameplay when the application already knows a modal must own input.
- Focus loss clears held states and discards stale edge latches. Input
  received while the application is unfocused does not become a gameplay edge
  when focus returns.
- Edge latches are consumed by the first fixed step. If no fixed step runs in
  this frame, press/release edges remain latched until the first step of a
  later frame. Both edges of a tap that starts and ends between steps must be
  observed by that first step.
- Held state always reflects the latest gated snapshot.

### Stage 4 — Fixed-step simulation loop

1. Accumulate the clamped frame delta into the fixed clock (scaled by time
   scale).
2. While the accumulator contains at least one step and the executed step
   count is below the maximum:
   - compute the fixed delta and step metadata;
   - run one fixed step for the active screen:
     1. read the gameplay snapshot and latched edge semantics (edges only in
        the first step; held state every step);
     2. run the screen's systems in their explicit order;
     3. drain scene command queues at the synchronization points chosen by the
        application, respecting each drain budget;
     4. publish and/or read scene events at explicit boundaries;
     5. check whether a system or command requested a screen transition;
   - if a transition was requested, stop the fixed loop immediately, discard
     the remaining accumulator for the old screen, and continue to stage 6
     transition handling;
   - otherwise consume one step and continue while time remains.
3. If the maximum step count is reached while time remains, discard the excess
   and record it in diagnostics.

The application decides the internal system order. Recommended ordering within
a step is described in the design. The contract guarantees that no structural
change happens during system traversal except through scene helpers called at
explicit synchronization points, and that a transition request stops further
simulation of the old screen in the same frame.

If the active screen uses no fixed simulation, this stage may run no steps.
Input latches still follow the rules above so the first future fixed step
receives the edges.

### Stage 5 — Variable update

The application runs variable-rate work after fixed steps:

- compute interpolation alpha for visual transforms when a fixed simulation is
  active;
- update cameras, animations, menus, editors, loading progress, UI state and
  other presentation or non-authoritative logic;
- handle screens that do not use fixed simulation;
- perform application logic that is not part of deterministic fixed gameplay.

Rules:

- Variable update must not make authoritative gameplay decisions that belong
  in fixed steps if deterministic replay is required.
- Variable update may request a transition; it is applied in stage 6.
- Input edges consumed by stage 4 are not presented again to variable code as
  fresh edges unless the application explicitly passes a separate UI snapshot.
  Menu/editor screens that run only variable logic receive the input snapshot
  designated by the application for their mode.

### Stage 6 — Apply screen transitions at the frame boundary

If the application has a pending valid transition from stage 2, stage 4 or
stage 5:

1. validate the transition against the current screen and application state;
2. leave or clean the old screen: clear its transient command queues, event
   logs, draw lists and UI state; discard old screen `UiClaims` and pending UI
   intents that target the old screen;
3. preserve persistent application state and explicitly retained scene data;
4. reset the fixed clock accumulator, step-in-progress state and input edge
   latches for the new screen;
5. select or initialize the new screen's state and explicit scenes;
6. record the new active screen and stage the transition diagnostics;
7. if the new screen requires input isolation on its first frame, set an
   application modal override for the next arbitration.

A transition never happens in the middle of a system call or a pool traversal.
It happens only before simulation in stage 2 or at this boundary. A transition
request generated during fixed simulation prevents any further fixed step in
the old screen. Input events already consumed by the old screen are not replayed
to the new screen unless the new screen explicitly handles that input value
through application data. New host input arrives on the next poll.

### Stage 7 — Extraction, UI build and next-frame inputs

1. **Render extraction.** The application builds draw commands from the
   current simulation state into its `DrawList`(s). Fixed-step interpolation
   uses the alpha from the clock. Systems may have appended commands during
   simulation; extraction finalizes ordering, cameras, layers and stable
   tie-breakers.
2. **Variable visual state / UI build.** Build the UI for the active screen
   using:
   - the current post-simulation application state (so HUD values are current);
   - the UI input snapshot from stage 3, unless stage 6 applied a transition.
     After a stage 6 transition, the old screen's UI snapshot is discarded and
     the new screen's UI receives a freshly gated snapshot from the current raw
     input with no old claims, only application-level policy and modal
     overrides. The old screen's UI is not built again in this frame.
   The UI layer produces:
   - UI draw commands appended after world draw commands in the agreed layer
     order (unless the application explicitly places a UI layer elsewhere);
   - the next frame's `UiClaims`;
   - UI intents queued as application intents for the next frame's stage 2.
3. UI intents are not applied immediately during the build. A button click
   that changes game state enqueues an intent; the change is visible in the next
   frame. This one-frame latency is accepted. Click-through is prevented
   because the click was claimed before gameplay simulation in this frame.
4. If stage 6 performed a transition, the new screen's stage 7 runs in this
   frame with the new screen state. Previous-screen claims were discarded; the
   new screen's UI build produces claims for the next frame.
5. Any first-frame UI with no previous claims is not protected by claims for
   this frame's already-completed simulation. The application must disable or
   gate gameplay input while such UI is being introduced, or set a modal
   override.
6. Finalize the `FrameOutput`:
   - ordered draw commands (world and UI);
   - audio commands for the frame;
   - asset load and release requests generated by this frame;
   - host requests (cursor mode, window operations, quit request);
   - diagnostics snapshot if enabled.

The application does not call backend drawing functions. Adapters consume the
neutral output.

### Stage 8 — Submit, present, release and clear

1. The host executes asset load requests and records completions/failures for
   the next frame's stage 2.
2. The host executes draw commands in order and audio commands against its
   resources. Commands with non-ready, failed, released or stale asset handles
   are skipped with diagnostics; no invalid backend resource is touched.
3. The host presents the frame and advances its platform event loop.
4. After presentation has consumed this frame's commands, deferred asset
   releases scheduled for this frame are applied to backend resources. The
   core releases its table entries at the corresponding post-presentation
   boundary; no command in this frame can reference them afterward.
5. Per-frame buffers are cleared for the next frame:
   - draw list contents;
   - audio frame commands;
   - per-frame host requests;
   - consumed input edge latches (consumed edges are already cleared by the
     first fixed step; unconsumed edges stay latched);
   - output diagnostics staging.
6. Persistent tables (asset records, IDs, scene pools, event logs not
   published/cleared, queued commands not drained) remain according to their
   own lifetime rules.

A host may combine stages 7 and 8 internally, but the observable rules above
must hold, especially input arbitration before simulation, UI display of
current state, deferred release after presentation, and clearing only
per-frame data.

## 4. No-fixed-step and multiple-fixed-step frames

### Frame with no fixed step

- Stage 4 executes nothing.
- Edge latches produced by stage 3 remain pending.
- Stage 5 may update menus, UI, cameras or animations using variable timing.
- Stage 7 still extracts render output and builds UI using the UI snapshot.
- Claims produced now protect the next frame.
- On the next frame with a fixed step, the first step consumes all latched
  edge transitions plus current held state. The second fixed step sees held
  state and no edges.

### Frame with multiple fixed steps

- Input is sampled once at stage 1.
- Stage 4 runs steps sequentially on the same gated snapshot.
- The first step consumes edges; later steps see held values only.
- The fixed delta is the same for each step.
- Stage 5 receives interpolation alpha for rendering between steps.
- A transition requested in any step stops the remaining steps; the
  accumulator is discarded for the old screen.

## 5. UI and gameplay input boundary

The application maintains:

- **previous claims** — `UiClaims` produced in the previous frame's stage 7;
- **modal override** — optional application value that blocks gameplay input
  immediately (used when the application knows a modal must own input before
  next-frame claims exist);
- **pending intents** — UI/application intents to apply in the next stage 2.

Boundary rules:

1. Arbitration happens once per frame before simulation.
2. Pointer, keyboard and text can be claimed independently.
3. A modal blocker removes gameplay pointer/keyboard/text input except what
   the modal's own UI layer receives in the UI snapshot.
4. Claims are layout-dependent. After resizing, collapsing panels or changing
   screens, stale claims are cleared or replaced by the transition/rebuild
   rules; they cannot hold a pointer forever.
5. UI actions are values queued for the next frame. The UI itself redraws
   feedback (pressed state, hover) from its current frame input immediately.
6. When a UI element disappears, its claim disappears with the next claims
   publication; the next arbitration releases the input. Applications that
   must release input immediately on hide can update the modal override or
   switch screen, which discards claims.
7. A game system never reads raw host input. It receives the gated gameplay
   snapshot or explicit application state derived from it.

## 6. Transitions and resets

Transition rules:

- A transition is a validated application-level request, not a scene pointer
  swap hidden inside a system.
- A transition during fixed simulation stops further fixed steps of the old
  screen and discards its remaining accumulated time.
- A transition requested by a previous-frame UI intent is applied in stage 2
  before any fixed step runs for the old screen.
- Transitions are applied only at the two safe boundaries: stage 2 before
  simulation and stage 6 after simulation/variable update.
- On transition, old screen transient state is cleared or retained only by
  explicit application choice. Persistent application state survives.
- The fixed clock restarts with an empty accumulator and no carried step input
  edges. The new screen does not inherit old UI claims or stale intents.
- Paused gameplay is not a transition: the screen changes to Pause while the
  play scene remains an explicit field. Simulation is skipped, UI and visual
  updates continue, and resuming clears no play state unless requested.

## 7. Determinism guarantees

For a fixed sequence of frame deltas (or fixed-step counts), input snapshots,
asset completion results and explicit system order, the following are
deterministic:

- entity identities and generation progression;
- pool contents for the same sequence of operations;
- command order and budget consumption;
- visible event values at publication boundaries;
- fixed-step timing and interpolation alpha within documented floating-point
  behavior;
- draw command order after explicit sorting and stable tie-breaking;
- UI claims and gated input under the same frame sequence.

Determinism does not promise that unordered map iteration or dense pool order
is insertion-stable. Order-sensitive code sorts by identity or maintains its
own order. Host wall-clock timing, device events and asset I/O completion
order are external inputs and become part of the reproducible input script in
tests.

## 8. Failure handling during a frame

- Asset load failure is applied in stage 2. References report not ready or
  failed; commands using them are skipped at submit time with diagnostics.
- Invalid host event (stale asset generation, unknown handle) is ignored and
  counted.
- Invalid command or intent is ignored with a diagnostic when consumed; it
  does not partially mutate state.
- Render or audio commands with invalid handles are skipped during host
  execution with a diagnostic; valid later commands still execute in order.
- Application-level failures (save errors, validation failures) are values
  returned to the application and may enqueue UI or screen transitions; they
  do not throw or unwind through systems.
- If a system leaves a scene invariant broken, the scene validator reports it
  at the chosen boundary; the host does not attempt to repair memory or
  guess ownership.

## 9. Host integration checklist

A host adapter must:

1. Poll input once per frame and provide a raw neutral snapshot and host
   events.
2. Apply no gameplay logic and call no gameplay systems.
3. Execute neutral draw and audio commands in order.
4. Respect asset readiness and handle generations; never touch released
   backend resources.
5. Report asset completions/failures with generation identity.
6. Release backend resources only after the frame that referenced them has
   been presented.
7. Declare capabilities and limits (viewport, texture formats, lights,
   simultaneous voices, spatialization, render target support) to the
   application as data.
8. Keep all backend-specific types out of gameplay and scene data.

The headless host implements the same stages with scripted input, virtual
time and recorded commands instead of a window or GPU.

## 10. F2 API mapping and clarifications

The neutral contracts in this section are implemented by the F2 modules:

- **Time** — `FixedClock` holds fixed step, maximum step count, maximum frame
  delta, accumulator and scale. `begin_frame(frame_delta_seconds) -> FrameTiming`
  returns the planned step count and interpolation alpha for the frame.
  `next_step() -> StepTiming?` yields steps until the plan is exhausted. Excess
  accumulated time beyond the maximum step budget is discarded and reported in
  `FrameTiming.discarded_seconds` and `FixedClock.discarded_seconds()`. Negative
  deltas clamp to zero. Paused or zero-scale frames plan no steps. `reset()`
  clears accumulator, pending steps, alpha, counters and pause state while
  keeping configured step settings and time scale.
- **Input** — `InputSnapshot` is the neutral polled state. `UiClaims` holds
  pointer regions, keyboard/text capture, modal, focus identifier and cursor
  request. `InputGate.begin_frame(raw, claims, modal_override)` performs stage 3
  arbitration. `gameplay_input()` is the gated variable-update snapshot,
  `ui_input()` is the raw snapshot for the UI build, and
  `fixed_step_input(step_index)` supplies stage 4 input. Step index 0 consumes
  latched edges, text, wheel and pointer motion; later step indexes contain
  held state only.
- **Assets** — `AssetTable` owns typed handles and records. Stage 2 applies host
  completions with `complete_load(kind, handle_code, succeeded, error)` and
  handles stale events by rejection. Requests and releases are drained with
  `take_requests()` / `take_releases()` and placed in `FrameOutput`.
  Stage 8 calls host release logic and then `acknowledge_release(handle_code)`
  after presentation. `released` records remain queryable until the slot is
  reused; reuse increments the generation and invalidates old handles.
- **Draw** — `DrawList` stores commands with explicit layer, depth, entity key
  and sequence. `sort_commands()` performs the stable explicit ordering.
  `FrameOutput.draw_commands` is submitted as the frame's `DrawList`.
  Adapters read commands with `command_at(index)` and typed `as_*` / `is_*`
  accessors.
- **Audio** — `AudioFrame` stores neutral audio commands; adapters iterate with
  `length()`/`command_at()` and typed accessors.
- **Output** — `FrameOutput` carries the draw list, audio frame, asset requests,
  asset releases, host requests and diagnostics, plus host capability data
  supplied by the adapter. `clear_frame()` clears per-frame data but keeps
  declared capabilities.

Clarifications discovered while implementing F2:

1. **Recomputing UI input after a late transition.** If a transition is
   applied in stage 6 after simulation, the old screen's UI snapshot and
   claims are discarded. The new screen's UI build in stage 7 needs a fresh UI
   snapshot from the same raw host poll, with no old claims and only
   application-level modal policy applied. Applications can obtain it by
   starting a fresh `InputGate` arbitration for the new screen (or by using
   the raw snapshot for a UI-only first frame) and produce next-frame claims.
2. **Pause is not a transition.** Pause changes the active screen marker and
   skips fixed simulation while retaining the play scene. The clock can be
   paused or its accumulator left untouched; the application chooses. Input
   edges received while paused remain in the gate's latches unless a pause UI
   claims them. Call `InputGate.reset_latches()` on resume when those edges
   should not replay into the first resumed fixed step.
3. **Input latching covers all gameplay edges.** Key, pointer-button and
   gamepad-button press/release edges, text, wheel delta and pointer motion are
   latched until the next first fixed step. Touches are current held state
   copied with the gated snapshot; a touch pressed and released between fixed
   steps is not replayed as a pulse.
4. **Asset release timing.** Calling a typed release method immediately moves
   the record to `releasing` and queues `AssetRelease`. Commands using that
   handle are no longer ready and are skipped if their frame is executed after
   the release request. The host must not destroy backend resources until after
   the current frame has been presented, then calls `acknowledge_release`.
   Completion events arriving after release are stale and rejected.
5. **Command wrappers and accessors.** `DrawCommand`, `AudioCommand` and
   `HostRequest` have private constructors in the core. Applications append
   through `DrawList`, `AudioFrame` and `FrameOutput` methods. Library-defined
   omens are not matched outside the core realm; adapters use typed accessors
   and marker queries. User-defined screens, commands, events and intents stay
   in the application realm where exhaustive matching is available.
6. **Math and input conventions.** `Camera2D.offset` is the screen position of
   the camera target; rotations and camera field of view are in radians; 3D
   math is right-handed with column-major `Matrix4`. `InputSnapshot` has four
   gamepad slots with eight clamped axes each. `InputMap` axis dead zones
   rescale linearly and choose the binding with the largest raw magnitude.
7. **Focus loss.** Loss of focus clears held input and edges in the snapshot,
   and `InputGate` clears its latches and suppressed pointer buttons. Returning
   focus does not restore stale held keys. Suppressed pointer buttons from a UI
   drag are also cleared by focus loss or `reset_latches()`.

The tests `tests/frame_order.test.pengu`, `tests/input_gate.test.pengu`,
`tests/time_clock.test.pengu`, `tests/render_contract.test.pengu`,
`tests/asset_table.test.pengu`, `tests/audio_contract.test.pengu`,
`tests/input_actions.test.pengu`, `tests/input_snapshot.test.pengu` and
`tests/math_geometry.test.pengu` exercise these rules with scripted input.

## 11. F4 raylib mapping

`adapters/raylib` maps the neutral frame contract as follows: stage 1 uses
`capture_raylib_input(window)` and `raylib_frame_delta_seconds()`; stage 2
applies `AssetLoadCompletion` values returned by `process_asset_requests`;
stage 3 uses `InputGate` with application `UiClaims`; stages 4–6 remain pure
Orquium application code; stage 7 builds the `DrawList` and `AudioFrame` in
`FrameOutput`; stage 8 calls `execute_audio_frame`, then `render_frame` (which
opens the `FrameGuard` and presents), processes cooperative quit/cursor
requests with `process_host_requests`, and acknowledges releases with
`apply_asset_releases` after presentation. Asset loading is main-thread and
stage-based in F4; completions are applied on the next frame rather than
blocking simulation.

## 11. F6 3D and spatial audio mapping

Frame extraction may append a `clear`, an optional render-target block, one or
more 3D view blocks terminated by `push_end_view`, and then 2D/UI commands.
`FrameOutput.draw_commands` carries the ordered `DrawList` unchanged; the
application passes its `MaterialLibrary` and the adapter's
`Render3DCapabilities` to the 3D executor. Audio extraction may update the
listener pose and append spatial sounds or music crossfades alongside existing
audio commands. All capability checks, asset readiness checks and deferred
release ordering remain host-side; missing or unsupported features increment
frame diagnostics instead of altering scene state. See
[RENDER_3D.md](RENDER_3D.md) and [CAPABILITIES.md](CAPABILITIES.md).
