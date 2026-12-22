# UI Input Arbitration

Orquium keeps UI input ownership out of the core layout and widget code. UI
integrations such as Tesela produce neutral claims; `InputGate` uses those
claims to decide which parts of the next frame's input reach gameplay and
which reach UI. See [INPUT.md](INPUT.md) and
[FRAME_CONTRACT.md](FRAME_CONTRACT.md).

## 1. Claims are data

`UiClaims` contains:

- `PointerClaim` regions, each with a rectangle, an optional clip rectangle
  and a layer number;
- keyboard capture flag;
- text capture flag;
- modal flag;
- focused control identifier (string);
- `CursorRequest` with `visible` and `captured` flags.

There are no widgets, layout nodes, Tesela types, callbacks or backend objects
in `UiClaims`. A `PointerClaim` is considered to contain a point when the point
is inside its rectangle and, if present, inside its clip rectangle. Layer is
available for UI hit testing and ordering; arbitration blocks gameplay if any
region claims the pointer, so overlapping regions never leak through.

Build claims with mutating methods:

```pengu
mut claims = orquium::UiClaims()
claims.add_pointer_region(
  orquium::PointerClaim(
    orquium::Rectangle(20.0, 20.0, 240.0, 180.0),
    none,
    10
  )
)
claims.capture_keyboard(true)
claims.capture_text(true)
claims.set_focused_control("player-name")
claims.set_modal(false)
claims.set_cursor_request(orquium::CursorRequest(true, false))
```

Query methods include `pointer_claimed(position)`, `keyboard_claimed()`,
`keyboard_captured()`, `text_claimed()`, `text_captured()`, `is_modal()`,
`focused_control()`, `has_focus()`, `cursor_requested()`,
`pointer_region_count()` and `pointer_region_at(index)`.
`clear_focus()` clears focus, keyboard and text capture. `clear()` resets every
claim and restores the cursor request defaults (`visible = true`,
`captured = false`).

A fresh empty claim set allows all input to pass to gameplay.

## 2. Timing model

UI output and input arbitration are separated by one frame:

| Moment | What happens |
|---|---|
| Frame N, stage 3 | InputGate applies claims produced in frame N-1 to frame N input. |
| Frame N, stage 4 | Gameplay fixed steps use only the gated gameplay snapshot. |
| Frame N, stage 7 | UI is built with the current post-simulation state and the raw UI input snapshot. It produces draw commands, new claims and UI intents. |
| Frame N+1, stage 2 | UI intents from frame N are applied as application intents. |
| Frame N+1, stage 3 | Claims from frame N gate frame N+1 input. |

Consequences:

1. A click over a claimed panel is removed from gameplay input before the
   game simulates. The UI receives that click in its own snapshot and can
   react immediately on screen. Click-through is prevented.
2. A UI action changes game state on the next frame because intents are
   applied at the next stage 2. This one-frame intent latency is accepted. HUD
   display is not delayed: UI is built after simulation and shows the current
   frame's state.
3. The UI layer can still update hover, pressed and focus visuals immediately
   from its current input while its effect on game state arrives next frame.

## 3. Modal ownership

Use `claims.set_modal(true)` for a modal dialog or blocking overlay. While
modal, gameplay receives no keyboard, pointer, gamepad, touch or text input.
UI still receives the raw snapshot.

Because claims come from the previous layout, a modal opened during frame N's
UI build blocks gameplay from frame N+1 onward, not retroactively in frame N.
If the application must block gameplay immediately when it already knows a
modal owns input (for example, right after a screen transition or when opening
a modal from a deterministic game rule), pass `modal_override = true` to
`InputGate.begin_frame`:

```pengu
gate.begin_frame(raw_snapshot, previous_claims, application_modal_active)
```

The override is not a claim replacement: it is an immediate application-level
decision that composes with the claims for that frame. UI code that needs the
raw input for its own processing still uses `gate.ui_input()`.

## 4. Keyboard and text capture

- `capture_keyboard(true)` removes all keyboard held state and key edges from
  gameplay. Text is also removed from gameplay while keyboard is captured.
- `capture_text(true)` removes text input from gameplay; key queries are also
  suppressed because text editing owns keyboard input.
- Pointer input remains available to gameplay unless the pointer position is
  inside a claimed region or a modal is active.

Call `clear_focus()` when a text field loses focus or is destroyed; it clears
focus, keyboard and text capture. Claims produced after a panel disappears no
longer include its region, and the next arbitration releases pointer input.

## 5. Pointer claims and drags

If a pointer button is pressed while the pointer is over a claimed region:

- gameplay sees neither the press edge nor the held button;
- the button is remembered as suppressed until release;
- moving the pointer outside the region while still holding the button does
  not leak the held press into gameplay;
- the eventual release edge is suppressed and forgotten.

The same suppression applies across releasing pointer motion, wheel and touch
input while the pointer is inside a claimed region. When the pointer is outside
all claimed regions, gameplay receives pointer buttons, motion, wheel and
touches unless a modal or keyboard capture configuration blocks them.

Clearing suppression happens by release, focus loss, `InputGate.reset_latches`,
or when the button is no longer held in a later raw snapshot.

## 6. Layout changes, resizing and transitions

Claims describe the previous frame's layout. Therefore:

- Resizing or collapsing a panel can leave claims valid for one extra frame.
  Rebuild claims in the next UI build; stale regions are replaced then.
- An application that needs an immediate full-screen block after a layout
  change can set the modal override at arbitration time.
- A screen transition applied in frame N clears the old screen's claims and
  pending UI intents. Gameplay in the new screen must not inherit old capture.
- If a transition happens before simulation (stage 2), arbitration in stage 3
  uses no old claims, only application policy/modal override.
- If a transition happens after simulation (stage 6), the old screen's UI
  snapshot is discarded. The new screen's UI in stage 7 receives a fresh UI
  snapshot from current raw input, without old claims. The new UI's claims
  protect frame N+1.
- A newly opened screen's first frame has no previous claims protecting it
  against gameplay simulation that already ran. Applications that combine
  gameplay and uninitialized UI should set a modal override or gate gameplay
  while the first UI claims are being established.

The fixed clock and input latches are reset at screen transitions as described
in the frame contract. Pause is not a transition; to avoid replaying keys
pressed during pause, call `gate.reset_latches()` when resuming if those edges
were not claimed by a pause UI.

## 7. Focus, cursor and host requests

- Calling `UiClaims.set_cursor_request(CursorRequest(visible, captured))`
  expresses the UI's desired cursor mode. The application forwards the
  request to the host through `FrameOutput.request_cursor(...)`; the adapter
  applies it with a host request.
- Window focus loss is reported by the host through the input snapshot. The
  gate drops latches and held gameplay state; claims can remain until the UI
  rebuilds them, but an unfocused snapshot has no edges to leak.
- `UiClaims.focused_control` is an application-defined string identifier.
  The core does not interpret it; a UI integration can use it for its own
  focus bookkeeping.
- `UiClaims.clear()` is appropriate when switching screens or closing the
  entire UI layer; `clear_focus()` is enough when only keyboard focus is lost.

## 8. Integration responsibilities

The `orquium-tesela` package (F5) is responsible for:

1. translating the neutral UI input snapshot into Tesela's frame input;
2. building the UI from current application state;
3. translating Tesela render commands into core draw commands;
4. extracting pointer regions, clipping, keyboard/text capture, modal state
   and cursor requests into a new `UiClaims`;
5. returning UI intents as application values rather than mutating gameplay
   directly.

The core remains free of Tesela imports. Headless tests use synthetic
`UiClaims` and scripted snapshots, as shown in `tests/input_gate.test.pengu`
and `tests/frame_order.test.pengu`.

## 9. F5 implementation status

The pure `orquium-tesela` package implements the integration responsibilities
listed above. Tesela's immediate-mode interaction computes clicks in
`finish_frame()`, so the persistent UI layer exposes the clicked result on the
next widget declaration, queues an intent once, and drains it at the next
frame start. The bridge extracts pointer regions with clips and layers, focus
and text capture policy, modal overlays, and cursor metadata. See
[UI.md](UI.md) and `adapters/tesela/README.md`.
