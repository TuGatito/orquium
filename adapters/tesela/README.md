# orquium-tesela

`orquium-tesela` is the pure PenguScript bridge between the Orquium core and
[Tesela](https://github.com/TuGatito/tesela). It translates neutral Orquium
input into Tesela `FrameInput`, extracts neutral `UiClaims` from a finished
Tesela frame, translates Tesela render commands into `DrawList` commands,
keeps a persistent UI layer with queued intents and provides pure data-backed
text measurement.

The package is `kind = "pengu"` with pinned `orquium` and `tesela` dependencies
in `pengu.lock`. It contains no native code, unsafe operations or backend
types. The core package never imports Tesela.

## Modules

| Module | Responsibility |
|---|---|
| `src/input_bridge.pengu` | `InputSnapshot` to Tesela `FrameInput`: pointer/buttons, wheel, keyboard navigation edges, text, focus loss, double-click timing and gamepad navigation |
| `src/claims.pengu` | `UiClaims` extraction: clipped pointer regions, interactive/background nodes, focus/text/keyboard capture, modal overlays and neutral cursor request |
| `src/render_bridge.pengu` | Tesela `RenderCommand` to Orquium `DrawList`: rectangles, borders, lines, text, scissor clips, opacity, image stretch/contain/cover and unknown-custom skip count |
| `src/layer.pengu` | Persistent `TeselaUiLayer` holding `InterfaceContext`, previous `UiClaims`, capture policy, input bridge and queued intents; screen reset and intent drain |
| `src/text_measurement.pengu` | Pure `FontMetrics` data book, wrapping/multiline/ellipsis measurement and closure-backed Tesela `TextMeasurer` |

## Usage

```pengu
invoke "orquium/src/lib" as orquium
invoke "tesela/src/types" as types
invoke "orquium-tesela/src/lib" as ui_bridge

mut layer = ui_bridge::TeselaUiLayer(types::TextMeasurer())
ui_bridge::ensure_ui_screen(mut layer, "menu")

-- Frame start stage 2: apply intents queued by the previous UI build.
intents = ui_bridge::take_ui_intents(mut layer)
for intent in intents
  -- apply application action exactly once

-- Stage 3: previous claims gate gameplay input.
gate.begin_frame(raw_input, layer.previous_claims, modal_override)

-- Stage 7: build UI after simulation, then finish.
ui_bridge::begin_ui_build(mut layer, viewport, ui_input, frame_delta)
-- declare widgets on layer.context
result = ui_bridge::finish_ui_build(mut layer, modal_override)
-- append result.render_commands into the world DrawList with bindings
```

## Frame order and UI intents

1. UI intents queued during frame N's UI build are drained at frame N+1's
   stage 2 and applied before simulation.
2. Claims produced by frame N's UI build are stored in
   `layer.previous_claims` and used by `InputGate` in frame N+1.
3. The UI build runs after simulation using current application state and raw
   UI input, so HUD text reflects the same frame's simulation result.
4. A screen change resets `InterfaceContext` layout/focus/scroll, previous
   claims, capture policy, input click history and pending intents.

Tesela is immediate-mode: `finish_frame()` computes interaction after widget
declarations, so a widget click becomes visible to its `button()` result on the
next frame's declaration. The reference app queues an intent on that result;
the intent is then applied at the following frame start. This keeps actions
exactly once and prevents click-through.

## Text metrics

`FontMetrics` stores advances, ascent, descent, line gap and units per em in
font design units. `FontMetricsBook` holds metrics by Tesela font identifier and
`make_text_measurer(book)` returns a Tesela `TextMeasurer` whose closure
captures the book as read-only data. Missing font identifiers produce an empty
layout by default; `FontMetricsBook(true)` explicitly opts into Tesela's
monospaced fallback for unknown identifiers.

The `orquium-raylib` adapter extracts real metrics from a loaded raylib font
through `extract_font_metrics(...)` (default font or loaded font handle). The
reference app converts those neutral metrics into `FontMetrics` and supplies
them to layout before drawing.

## Verification

```sh
cd adapters/tesela
pengu install --frozen
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests examples
pengu audit
```

Tests are headless and cover input mapping, claims extraction and adversarial
arbitration, render translation, layer/intent timing and pure text metrics.

## Reference application

`examples/app` is a separate `kind = "cpp"` executable package that imports
this package by relative source path and uses `orquium-raylib` from this
repository. It includes Menu, Play with live HUD and world click scoring,
Records CRUD with form/list/modal/versioned JSON save, and Settings.

```sh
cd adapters/tesela/examples/app
pengu install --frozen
pengu test tests
pengu build src/main.pengu
pengu build src/smoke.pengu
DISPLAY=:0 pengu run src/smoke.pengu
```

The app smoke opens a real window for five frames, renders the Tesela UI with
real default-font metrics extracted through raylib and exits successfully.

## Known limits

- Tesela has no explicit widget-kind metadata in layout nodes, so the
  integration uses `TeselaCapturePolicy` to identify text-editing node IDs or
  prefixes for text capture.
- Claims reflect the previous frame's layout; stale regions may block for one
  extra frame after a layout change. Use a modal override or hide gameplay
  while a new screen establishes claims.
- UI render translation supports the core 2D command catalog. Custom commands
  other than the standard `"image"` payload are skipped and counted, not
  guessed.
- Neutral `CursorRequest` has visibility/capture only; `UiFrameResult` carries
  the Tesela `cursor_kind_code` for backends that can map cursor shapes.
