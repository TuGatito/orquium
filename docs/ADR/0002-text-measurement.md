# ADR 0002: Text Measurement for UI Layout

- **Date:** 2026-12-22
- **Status:** Accepted and implemented in F5
- **Phases affected:** F0, F2, F5
- **Related:** Tesela `TextMeasurer` in `src/types.pengu`

## Context

Tesela performs immediate-mode layout and needs text measurements before it can
position and draw text. At F0, Tesela exposes an optional function value:

```text
measure_fn: function<(TextMeasureRequest) -> TextLayout>?
```

When no measurer is provided, Tesela uses a monospaced fallback of
approximately `0.6 * font_size` per character. Tesela's raylib adapter has
input and renderer modules but no loaded-font measurer wired into layout.

A later Orquium UI integration must work with real loaded fonts, including line
height, baseline and advance widths, for serious applications. Text layout
happens before drawing and in headless tests, so it cannot depend on calling a
backend after rendering.

PenguScript function values cannot capture a backend object or a mutable font
registry. Closures capture by copy and cannot capture a reference to backend
state. A function value that measures text cannot, by itself, carry a loaded
raylib font handle into Tesela. Storing hidden global font state would break
the no-global-state rule and make headless tests nondeterministic.

Several approaches must be compared:

1. capture a backend font in a `measure_fn` closure;
2. let Tesela call a backend measurement function after layout;
3. use Tesela's default monospace estimate;
4. supply font metrics as pure data and measure in pure code;
5. parse font metric data in the pure UI integration package.

## Decision

1. **Metrics are data, supplied by the adapter or loaded from font data.**
   For each loaded font, the backend supplies neutral metrics data (for
   example glyph advances, ascent, descent, line gap and units scale) through
   the core's asset/font contract. The core and `orquium-tesela` do not query
   backend objects during layout.

2. **`orquium-tesela` performs measurement from that data in pure code.**
   Text measurement for layout becomes a pure, deterministic operation over
   text, style and font metric data. Headless tests can use synthetic metrics
   and assert wrapping, alignment, baseline and caching without a window.

3. **The Tesela API may need a small data-backed measurer extension.**
   If Tesela's function-only `TextMeasurer` cannot consume a data set without
   global state or captured backend state, add the smallest possible extension
   that lets a data-backed measurer be supplied to layout. Document the
   minimum Tesela version and keep the change covered by Tesela and Orquium
   tests. If a pure font metric parser in `orquium-tesela` can satisfy the same
   contract without changing Tesela, that is preferred for the pure package;
   the choice between data supplied by the adapter and a pure parser is
   confirmed in the F5 implementation after the F0 interface spike.

4. **The monospace approximation is only an explicit fallback.**
   It may be used when no font metrics are available and the application
   accepts the limitation. It is not the default correctness target for
   serious UI. A missing or failed font metric request must be reported, not
   silently treated as accurate layout.

5. **Real loaded-font metrics are an F5 acceptance requirement.**
   F5 does not close with only the fallback approximate measurer. Tests must
   demonstrate that layout uses the metrics of the loaded font, with a
   headless test using synthetic metrics and a backend-integration test using a
   real font.

6. **No backend type or hidden global enters the core.**
   `orquium` and `orquium-tesela` remain pure. The raylib adapter extracts or
   provides metrics data and never becomes a dependency of layout code.

## Alternatives considered

- **Function value capturing a backend font.** Rejected: PenguScript function
  values cannot capture references and mutable font state cannot be carried
  safely in a stateless function.
- **Measure via backend after layout.** Rejected: layout requires measurements
  before rendering, headless tests need deterministic measurement and this
  would couple layout to a live backend.
- **Keep the default monospace estimate.** Rejected as the primary solution:
  it does not provide usable typography, baseline alignment or wrapping for
  real fonts.
- **Global metrics registry read by a function.** Rejected: hidden global
  mutable state breaks deterministic tests, multiple fonts and independent
  applications in one process.

## Consequences

- The core's font/asset contract needs a neutral metrics representation before
  F5; F2 freezes the data shape and F5 implements UI use.
- The raylib adapter must expose metrics for loaded fonts in a form that does
  not leak backend objects.
- `orquium-tesela` can test layout headlessly with synthetic metrics.
- A small Tesela extension may be required; its minimum supported version must
  be recorded here and in the adapter README when implemented.
- Applications using fallback metrics must opt into and document that
  limitation.

## Follow-up in F5 — resolved

1. **Chosen interface.** `orquium-tesela` defines pure `FontMetrics` data and a
   `FontMetricsBook`. `make_text_measurer(book)` returns a Tesela
   `TextMeasurer` whose function value captures the book by copy as read-only
   data. No global state or Tesela API extension was needed.
2. **Minimum Tesela version.** Tesela `0.13.0` remains the minimum; the
   existing `TextMeasurer(function<(TextMeasureRequest) -> TextLayout>?)`
   contract is sufficient.
3. **Backend extraction.** `orquium-raylib` exposes `extract_font_metrics`
   returning neutral `RaylibFontMetrics`: glyph advances come from the loaded
   raylib font's glyph table, vertical metrics from `MeasureTextEx`, and
   `units_per_em` is the font base size. `examples/ui_counter.pengu` converts
   this data into `FontMetrics` for layout; no backend call happens during
   measurement.
4. **Fallback.** Missing font identifiers produce an empty layout by default.
   `FontMetricsBook(true)` explicitly opts into Tesela's monospaced estimate.
5. **Coverage.** `adapters/tesela/tests/text_measurement.test.pengu` covers
   synthetic advances, line height/baseline, wrapping, multiline text,
   ellipsis/max-lines, missing-font behavior, explicit fallback and the
   closure-backed measurer. `extract_font_metrics` extracts real metrics from
   the loaded default font and checks non-zero design units and populated glyph
   advances. `examples/ui_counter.pengu` uses those metrics for its live Tesela
   layout.
