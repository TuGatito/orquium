# UI Integration with Tesela

`orquium-tesela` is the pure bridge between the Orquium core and Tesela. It
lets applications build real forms, menus, modals, lists and HUDs while keeping
gameplay/application code free of Tesela and backend types. See
[UI_ARBITRATION.md](UI_ARBITRATION.md) for the core claims contract and
[adapters/tesela/README.md](../adapters/tesela/README.md) for package usage.

## 1. Package layout

| Layer | Location | Kind | Responsibility |
|---|---|---|---|
| Core | repository `src/` | pure | `InputSnapshot`, `InputGate`, `UiClaims`, `DrawList`, `FrameOutput` |
| Tesela bridge | `adapters/tesela/src/` | pure | Input, claims, render translation, persistent layer, data-backed text metrics |
| raylib adapter | `adapters/raylib/` | `cpp` | Window, input polling, render execution, asset/font loading and metrics extraction |
| Example UI | `examples/ui_counter.pengu` | `cpp` bin | Minimal Tesela counter over raylib showing intents, claims and the render bridge |

No Tesela type enters `orquium`; no backend type enters `orquium-tesela`.

## 2. Frame lifecycle with UI

1. **Stage 2 — intents.** Drain `take_ui_intents(mut layer)`, validate and
   apply each application intent once, then apply any pending screen
   transition. `ensure_ui_screen(mut layer, screen_key)` resets layout/focus/
   scroll, previous claims, capture policy, click history and pending intents
   when the screen key changes.
2. **Stage 3 — arbitration.** `InputGate.begin_frame(raw, layer.previous_claims,
   modal_override)` gates gameplay input. Claims always come from the previous
   UI build; the application modal flag covers immediate modal ownership.
3. **Stages 4–5 — simulate.** Run fixed/variable gameplay, updating world state
   before the UI build so HUD values reflect the current frame.
4. **Stage 7 — UI build.** `begin_ui_build(mut layer, viewport, raw_ui_input,
   frame_delta)`, declare widgets using `layer.context` and current state,
   then `finish_ui_build(mut layer, modal_override)`. This returns render
   commands, the new claims and cursor/focus metadata, and stores the claims in
   `layer.previous_claims`.
5. **Stage 8 — render.** Build the world `DrawList` first, append translated UI
   commands with `append_tesela_commands(...)` at a UI layer (for example 100),
   call `sort_commands()` and submit to the backend adapter. HUD text therefore
   shows the simulation state of the same frame.

## 3. Input translation

`translate_input(mut bridge, snapshot, frame_delta_seconds)` produces a Tesela
`FrameInput`:

- pointer position, left/right held and edge flags, touch-first-pointer
  fallback (the first touch also synthesizes left press/release edges when the
  mouse is not active), wheel delta scaled to scroll points and double-click
  detection from retained frame deltas (non-finite/negative deltas are treated
  as zero);
- keyboard press edges for Tab, Enter, Space, Escape, arrows, Home/End,
  PageUp/PageDown, Backspace and Delete with Shift/Ctrl modifiers;
- text from `InputSnapshot.text_input()`;
- common gamepad navigation: d-pad to arrows, A to Enter, B to Escape;
- focus loss parks the pointer offscreen, clears edges and resets click
  timing. `begin_ui_build` also clears Tesela focus so captures are released.

## 4. Claims extraction

`extract_ui_claims(context, policy, application_modal_active)` creates a fresh
`UiClaims` value from the finished Tesela node arena:

- every visible node that is clickable, focusable, pointer-blocking or visibly
  backed (background or border) contributes a `PointerClaim` with its final
  rectangle, clip rectangle and `z_index` layer;
- a focused control identifier is reported; focused text controls registered
  by ID or prefix set text and keyboard capture; other focus, modals or
  `capture_keyboard_always` set keyboard capture;
- visible overlays with a scrim or blocking option set modal claims (and the
  application modal flag is OR-ed in); clipped/invisible overlays do not;
- cursor request defaults to visible/unlocked; Tesela's detailed cursor kind is
  carried in `UiFrameResult.cursor_kind_code`.

### Adversarial guarantees tested

- A click on a claimed panel produces no gameplay press/release.
- Modal overlays block gameplay keyboard, pointer and text while UI still
  receives the raw snapshot.
- A focused text field consumes characters and keys from gameplay.
- Focus loss clears Tesela focus and releases keyboard/text captures.
- A stale claim blocks at most the frame it applies to; a new UI build replaces
  claims, and a disappeared UI produces no regions. Pointer suppression still
  requires the claimed press release, as defined by `InputGate`.
- Clicked widget actions are queued once and drained once at the next frame
  start.

## 5. Render translation

`UiRenderBindings` maps Tesela font and texture identifiers to neutral Orquium
handles and logical texture sizes. `append_tesela_commands` translates:

- rectangles with corner radius and opacity-multiplied color;
- borders as outlined rounded rectangles;
- lines with thickness;
- positioned text using the configured font binding;
- `"image"` custom commands with `stretch`, `contain` or `cover` fit;
- clip-rect changes as scissor push/clear commands;
- unknown custom commands and invalid clips as skipped count values.

The bridge emits commands on a chosen UI layer and preserves Tesela command
order; callers sort the combined DrawList before rendering. No Tesela command
or type is passed to the core.

## 6. Text measurement decision

Following ADR 0002, layout text uses pure font metric data:

- `FontMetrics` stores design-unit advances, ascent, descent, line gap, space
  advance and default advance for a font identifier.
- `FontMetricsBook` stores metrics by Tesela font ID; `make_text_measurer(book)`
  returns a `TextMeasurer` closure capturing the book by copy.
- Measurement wraps words and newlines, handles max lines and ellipsis and
  reports width, height, baseline and minimum word width without backend calls.
- Missing font IDs return an empty layout by default. `FontMetricsBook(true)` is
  the explicit opt-in for Tesela's monospaced fallback.
- The raylib adapter extracts `RaylibFontMetrics` from the actually loaded raw
  raylib font: glyph advances from the font glyph table and vertical metrics
  from `MeasureTextEx`, with `units_per_em` equal to the font base size.
  `examples/ui_counter.pengu` converts this data into `FontMetrics` and builds
  the measurer before creating the UI layer, falling back explicitly only when
  metrics cannot be extracted.

No Tesela extension was required; the supported minimum remains Tesela
`0.13.0`.

## 7. Counter example

`examples/ui_counter.pengu` demonstrates the minimal end-to-end bridge:

- one Tesela screen with a centered column, title, live count and buttons;
- button clicks queued as intents and drained at next frame start;
- the increment intent updating application state before the next UI build;
- previous-frame claims passed through `InputGate` and a dark theme applied to
  `layer.context`;
- real raylib default-font metrics converted to `FontMetrics` with an explicit
  fallback, then `append_tesela_commands` feeding the neutral draw list.

Build and run it from `examples/` with `pengu install --frozen`,
`pengu build ui_counter.pengu` and `DISPLAY=:0 pengu run ui_counter.pengu`.

## 8. Limits

- Claims are one frame behind layout by design. Newly opened screens or panels
  are protected immediately only with `modal_override` or by hiding gameplay.
- Widget kind metadata is not available in Tesela layout nodes; text capture
  uses explicit policy registration by control ID or prefix.
- Neutral `CursorRequest` cannot express cursor shape; backend shape mapping
  uses `UiFrameResult.cursor_kind_code`.
- Custom Tesela render commands other than `"image"` require a future explicit
  extension; they are skipped with a count instead of guessed.
