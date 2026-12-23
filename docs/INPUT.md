# Input

Orquium represents input as neutral values sampled once per frame by the host.
Nothing in the core reads a device, queries wall-clock time or imports a
backend. See [FRAME_CONTRACT.md](FRAME_CONTRACT.md) for where input sampling,
arbitration and fixed-step consumption happen.

## 1. Neutral values

The input module defines opaque numeric codes with query methods instead of
library omens that consumers would have to match across realms:

- `Key` — keyboard key code.
- `PointerButton` — pointer button code.
- `GamepadButton` — gamepad button code.
- `GamepadAxis` — gamepad axis code.
- `ActionId` — small application action identifier.

Each has a public constructor from its integer code, `code()` and `equals()`.
Common named constants are exported in the `orquium` realm, for example
`key_w`, `key_a`, `key_s`, `key_d`, `key_space`, `key_enter`, `key_escape`,
`key_left`, `key_right`, `key_up`, `key_down`, `key_backspace`, `key_tab`,
`pointer_button_left`, `pointer_button_right`, `pointer_button_middle`,
`gamepad_button_a`, `gamepad_button_b`, `gamepad_button_x`,
`gamepad_button_y`, `gamepad_button_start`, `gamepad_axis_left_x`,
`gamepad_axis_left_y`, `gamepad_axis_right_x` and `gamepad_axis_right_y`.

The numeric values are supplied by the host mapping. Applications should use
the named constants or bindings rather than depending on raw numbers.

## 2. InputSnapshot

`InputSnapshot` holds one polled frame:

- held keys and key press/release edges;
- pointer position, pointer delta and pointer button held/edge states;
- wheel delta;
- touch contacts (`TouchContact` with identifier, position, delta and
  pressure);
- text/IME input for the frame;
- focus flag;
- viewport width/height in logical pixels and device pixel ratio;
- four gamepad slots, each with connection state, button held/pressed/released
  codes and eight clamped axes.

Query methods include:

- `is_key_down`, `was_key_pressed`, `was_key_released`;
- key/pointer enumeration helpers for hosts and gates;
- `pointer_position`, `pointer_delta`, `wheel_delta`;
- `is_pointer_button_down`, `was_pointer_button_pressed`,
  `was_pointer_button_released`;
- `touch_count`, `touch_at`;
- `text_input`;
- `is_focused`, `viewport_width`, `viewport_height`, `device_pixel_ratio`;
- `is_gamepad_connected`, `is_gamepad_button_down`,
  `was_gamepad_button_pressed`, `was_gamepad_button_released`,
  `gamepad_axis_value`.

### Host and test builders

A host or scripted test builds a snapshot with:

```pengu
mut snapshot = orquium::InputSnapshot()
snapshot.set_viewport(1280, 720)
snapshot.set_device_pixel_ratio(1.0)
snapshot.set_key(orquium::key_w, true)
snapshot.set_pointer_position(orquium::Vector2(640.0, 360.0))
snapshot.set_pointer_button(orquium::pointer_button_left, false)
```

`set_key` and `set_pointer_button` update held state and record an edge only
when the held state changes. `set_gamepad_connected`, `set_gamepad_button` and
`set_gamepad_axis` do the same for a gamepad slot. `set_text_input` replaces
the frame text value. `add_touch` appends a touch contact; call
`clear_touches` before filling the next frame.

`clear_frame_edges` clears press/release edges, pointer motion, wheel, text and
gamepad edges while preserving held state, pointer position, viewport, device
pixel ratio, gamepad connection/held/axis values and touches. A host normally
starts a frame from current held state and applies fresh edges, or calls
`clear_frame_edges` after consuming the previous frame.

### Focus loss

`set_focus(false)` clears held keys, pointer buttons, gamepad held/edges/axes,
pointer motion, wheel, text and touches, and marks the snapshot unfocused.
Returning focus does not restore old held state. `InputGate` also clears its
latches when it sees an unfocused snapshot, so stale edges cannot leak into
gameplay after the window regains focus.

### Copying held state

`copy_held_state_from(other)` copies held keys, pointer position, held pointer
buttons, gamepad held/axis state, viewport, pixel ratio, focus and touches. It
does not copy press/release edges, text, wheel or pointer motion. `InputGate`
uses this to build fixed-step snapshots: held state is current, edges come from
latches.

## 3. Actions and InputMap

`InputMap` binds physical inputs to `ActionId` values:

```pengu
mut mapping = orquium::InputMap()
mapping.bind_key(orquium::ActionId(1), orquium::key_w)
mapping.bind_pointer_button(orquium::ActionId(2), orquium::pointer_button_left)
mapping.bind_gamepad_button(0, orquium::ActionId(2), orquium::gamepad_button_a)
mapping.bind_gamepad_axis(0, orquium::ActionId(3), orquium::gamepad_axis_left_x, 0.2, 1.0)
```

Queries:

- `is_action_down(action, snapshot)`;
- `was_action_pressed(action, snapshot)`;
- `was_action_released(action, snapshot)`;
- `action_axis(action, snapshot)`.

Any binding of the action that matches a key, pointer button or gamepad button
produces a boolean action value. For axes, each binding applies its dead zone
and direction:

- a value with magnitude within the dead zone produces `0`;
- larger magnitudes are rescaled linearly to `[0, 1]` and multiplied by
  `direction` (`+1` or `-1`);
- when several axis bindings target the same action, the binding with the
  largest raw magnitude wins.

`bind_gamepad_axis` rejects negative dead zones, dead zones of `1` or more, and
directions other than `+1`/`-1`. `clear_bindings` removes all bindings.
Bindings are data; no callbacks are stored.

## 4. InputGate

`InputGate` combines a raw snapshot, previous-frame UI claims and an optional
immediate modal override. It produces:

- a **gameplay snapshot** with claimed input removed;
- a **UI snapshot** containing the raw input;
- **fixed-step snapshots** with edges delivered exactly once to the first
  fixed step and held state available to every step.

Frame usage:

```pengu
gate.begin_frame(raw_snapshot, previous_claims, modal_override)
variable_input = gate.gameplay_input()
ui_input = gate.ui_input()
fixed_first = gate.fixed_step_input(0)
fixed_second = gate.fixed_step_input(1)
```

### Arbitration rules

- If the modal override is true or the claims set is modal, gameplay receives
  no keys, pointer buttons, wheel, pointer delta, touches, text or gamepad
  input. Pointer position, viewport, focus and device pixel ratio remain
  metadata. UI still receives the raw snapshot.
- If keyboard or text is captured, gameplay receives no keys and no text;
  pointer input can still pass if the pointer is not over a claimed region.
- If the pointer position is inside a claimed region, gameplay pointer
  buttons, wheel, pointer motion and touches are removed. UI receives raw
  input.
- A pointer button pressed while over a claimed region is suppressed for
  gameplay until it is released, even if the pointer later moves outside the
  UI. Its release edge is suppressed too. The same suppression applies to
  buttons held while a modal is active, so closing the modal while a button is
  still down cannot leak held state or an orphaned release into gameplay.
  Suppressed buttons are cleared by focus loss, `reset_latches`, or once
  released.
- The same suppression applies to keys, gamepad buttons and non-zero gamepad
  axes held across a modal or keyboard-capture boundary. They remain hidden
  from gameplay until released, and their suppressed release edges do not
  leak; a fresh press after release is delivered normally.
- Press/release edges are filtered separately from held state, so a claimed
  click cannot appear as a gameplay held button or edge.

### Edge latching across fixed steps

Input is sampled once per frame, but some frames run zero fixed steps. The gate
accumulates gameplay edges until the next first fixed step:

- key, pointer-button and gamepad-button press/release edges are unioned
  without duplicates;
- text input is concatenated;
- wheel delta and pointer delta are summed;
- the latest gameplay held state and pointer position are used for held
  queries.

`fixed_step_input(0)` returns the held state plus all latched edges/text/wheel/
motion and clears the latches. `fixed_step_input(1)` and later indexes return
held state only, with empty edges/text/wheel/motion. If frame one has no fixed
step, its edges remain latched and are delivered by the first fixed step of a
later frame. A quick press and release between steps therefore both appear on
that first step (pressed and released edges both set, held state false).

`gameplay_input()` is for variable-update code. It contains the current
frame's filtered held state and edges, not edges accumulated in earlier
zero-step frames. Variable code should not treat those edges as authoritative
gameplay decisions if replay determinism matters.

### Reset and transitions

`reset_latches()` discards pending edges, text, wheel, pointer motion and
suppressed pointer buttons. Call it:

- when applying a screen transition, so input history does not cross the
  boundary;
- when resuming gameplay from a pause if input received during pause should
  not replay into the first resumed fixed step;
- when replacing the input context entirely.

The gate does not know about frames, clocks or screens; the application calls
`begin_frame` and the appropriate snapshot methods in the order defined by
[FRAME_CONTRACT.md](FRAME_CONTRACT.md).

## 5. Determinism and host contract

- A host samples input once per frame and calls `InputSnapshot` builders with
  current state and edges.
- Window focus loss is reported with `set_focus(false)`; the host must not
  synthesize stale edges afterward.
- A headless host feeds scripted snapshots instead of a window.
- Tests use deterministic snapshots; no wall-clock or device polling occurs in
  the core.
- UI claims for arbitration are described in
  [UI_ARBITRATION.md](UI_ARBITRATION.md).
