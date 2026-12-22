# orquium-raylib Capabilities (F4)

`raylib_capabilities()` declares the neutral `HostCapabilities` value for this
adapter:

| Capability | Value | Meaning |
|---|---|---|
| `maximum_voices` | 32 default | Active sound voice slots; configurable on `RaylibHost`; excess new sound plays are skipped with a diagnostic |
| `maximum_lights` | 0 | 3D light execution is not implemented in F4 |
| `maximum_texture_size` | 16384 | Maximum texture or render-target edge accepted by the adapter configuration |
| `render_targets_supported` | true | Offscreen render targets can be loaded, begun, ended and released |
| `spatial_audio_supported` | false | Spatial sound commands are skipped with `skipped_audio_command_count`; listener commands are accepted and ignored |
| `instancing_supported` | false | Instanced mesh commands are reported as unsupported 3D commands |

## Input mapping

- Keyboard and pointer button numbers are copied one-to-one into `Key` and
  `PointerButton` codes. All numeric raylib key codes 0..511 are polled for
  down/pressed/released edges.
- Pointer position, frame delta, wheel, touches, text characters, focus,
  viewport size and window DPI scale are captured. Text is built from
  `GetCharPressed` codepoints converted to characters; only codepoints
  representable by PenguScript `char` are preserved.
- Gamepad face buttons map to Orquium's logical codes:

  | raylib button | Orquium `GamepadButton` code | Logical button |
  |---|---:|---|
  | 7 (right face down) | 0 | A |
  | 6 (right face right) | 1 | B |
  | 8 (right face left) | 2 | X |
  | 5 (right face up) | 3 | Y |
  | 13 (middle left) | 4 | Back |
  | 15 (middle right) | 5 | Guide |
  | 14 (middle) | 6 | Start |
  | 1..4 (d-pad up/right/down/left) | 10..13 | D-pad |
  | 16/17 (thumb clicks) | 14/15 | Thumb clicks |
  | 9..12 (triggers) | 20..23 | Triggers |

- Gamepad axes 0..5 map directly to Orquium axis codes: left/right sticks
  0..3 and triggers 4..5.
- Focus loss clears held input, edges and touches; unfocused polls return an
  empty focused-state snapshot with viewport metadata.

## Rendering (2D complete, 3D skipped)

Supported 2D commands:

- clear with linear-to-sRGB RGBA conversion;
- `view_2d` / `end_view` through raylib `BeginMode2D`/`EndMode2D`;
- scissor begin/replace and `clear_scissor` (non-positive scissor dimensions
  are skipped with a diagnostic);
- render target begin/end after validating and locating the ready resource;
- blend modes: alpha, additive, multiply and none (raylib custom blend slot 6
  is used for none);
- sprites with full-texture source fallback, explicit source rectangle and
  tint;
- filled and outlined rectangles, rounded rectangles with pixel corner radius
  normalized by the shortest side, filled and outlined circles, and lines;
- text with default font handle code 0 or a ready loaded font handle.

Ordering is preserved exactly as stored in `DrawList`; call
`DrawList.sort_commands()` before rendering when explicit layer, depth, entity
and sequence ordering is required. State blocks are balanced when the command
stream ends; malformed or unmatched state commands are skipped and counted.

3D commands (`view_3d`, mesh, instanced mesh, directional/point/spot lights
and `clear_depth`) are counted by `inspect_draw_list` and skipped by
`render_frame` with `skipped_draw_command_count`.

Color conversion applies the standard linear-to-sRGB transfer function and
rounds to the nearest byte. Coordinates are logical pixels (or raylib camera
coordinates after a view command). Rectangle coordinates use top-left origin.
Text position is raylib's top-left `DrawTextEx` anchor and uses zero extra
letter spacing.

## Audio

Supported commands:

- play/stop sound with volume, pitch, pan, bus and loop;
- play/stop music with volume, loop and fade-in/fade-out;
- pause/resume active voices;
- master bus volume via raylib `SetMasterVolume` and non-master bus volumes
  multiplied into each voice volume;
- linear fades for sound volume, music volume and bus volume over elapsed
  frame deltas.

Limits:

- One active sound voice per loaded sound resource; retriggering restarts the
  resource. When the voice limit is reached, a new sound command is skipped
  with a diagnostic.
- Playing music stops any previous active music voice, so one streaming music
  track is active at a time.
- Sound pitch is clamped to `[0.05, 4.0]`; pan is clamped to `[-1, 1]`;
  volume is clamped to `[0, 1]`.
- Looping sounds replay when raylib reports they are no longer playing;
  looping music is stored in the raylib `Music` value's looping flag.
- Spatial sound commands are skipped with a diagnostic; listener commands are
  accepted and ignored.
- Audio commands referencing not-ready, failed, releasing, released or stale
  handles are skipped with `skipped_audio_command_count`.

## Host requests and window control

- `process_host_requests(window, requests)` applies cursor visibility/capture
  (`hide_cursor`, `disable_cursor`, `show_cursor`/`enable_cursor`) and returns
  whether a quit request was observed. It never calls platform exit directly;
  the backend loop decides when to stop.
- Adapter-specific extensions: `toggle_raylib_fullscreen(window)` and
  `resize_raylib_window(window, width, height)`.
- `open_raylib_window` creates a resizable window with Escape as the platform
  exit key. `open_raylib_audio_device` opens the RAII audio device.
