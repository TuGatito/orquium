# Diagnostics

`Diagnostics` is a plain app-held counter rune in `src/diagnostics.pengu`.
It never prints, logs, allocates global state or depends on wall-clock time.
An application or scene stores one instance and records recoverable events as
they occur; tests and debug overlays read counters when needed.

## Counters

- `stale_commands`: commands ignored because an identity was dead, foreign or
  otherwise invalid.
- `processed_commands`: valid commands applied; stale commands are not counted
  as processed.
- `discarded_seconds`: fixed-step time dropped because the clock step budget
  was reached.
- `maximum_step_hits`: frames whose planned steps reached the configured
  maximum step count.
- `queue_high_water`: largest queue length observed after a drain, useful for
  sizing and spotting bursty command usage.
- `asset_errors`: failed or invalid asset operations observed by app code.
- `validation_failures`: failed scene validation passes.
- `transitions`: accepted application/screen transitions.
- `published_events`: events moved from pending to visible by event publish.

Use `record_frame_timing(timing, maximum_step_count)` after
`FixedClock.begin_frame` to accumulate discarded time and budget hits without
duplicating logic. Recording a negative discarded value is ignored. Queue high
water only increases until `reset()`.

## Usage pattern

Keep the diagnostics value in the scene or application, not in a global. Pass
it explicitly to command application, transition handling and validators.
`tests/diagnostics.test.pengu` verifies every counter, peak behavior and
`reset()`. The Pong and application examples record stale commands, processed
commands, queue lengths, published events, frame timing, transitions and
validation failures. Applications may expose counters through a debug overlay
or read them in headless tests; choosing a destination for diagnostic output
remains a host concern.
