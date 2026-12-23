# orquium-raylib Capabilities (F6)

`raylib_capabilities()` declares the neutral `HostCapabilities` value for this
adapter:

| Capability | Value | Meaning |
|---|---|---|
| `maximum_voices` | 32 default | Active sound voice slots; configurable on `RaylibHost`; excess new sound plays are skipped with a diagnostic |
| `maximum_lights` | 4 | 3D lights accepted per view; excess lights are skipped with diagnostics |
| `maximum_texture_size` | 16384 | Maximum texture or render-target edge accepted by the adapter configuration |
| `render_targets_supported` | true | Offscreen render targets can be loaded, begun, ended and released |
| `spatial_audio_supported` | true | Listener pose and spatial sound commands are executed with adapter-side attenuation/pan |
| `instancing_supported` | true | Instanced mesh commands are drawn up to 256 transforms |

`raylib_render_3d_capabilities()` declares the 3D executor contract:

| Capability | Value |
|---|---|
| `maximum_lights` | 4 |
| `maximum_instances` | 256 |
| `supported_tier_mask` | 3 (unlit + basic lit) |
| `instancing_supported` | true |
| `custom_shaders_supported` | false |
| `shadow_supported` | false |
| `viewport_supported` | true |
| `render_targets_supported` | true |
| `material_texture_supported` | false |
| `material_emissive_supported` | true |
| `double_sided_supported` | true |
| `depth_clear_supported` | false |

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

## Rendering (2D complete, 3D executed)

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

3D execution is enabled through
`render_frame_with_materials(adapter_host, window, assets, draw_list,
materials, capabilities, diagnostics)`:

- `view_3d` camera block terminated by `push_end_view` (always close the block
  before appending 2D/UI commands);
- optional viewport via `rlViewport` with view/projection override and
  restoration to the active render target or window afterward; without an
  explicit viewport the aspect ratio uses the active render target dimensions;
- directional, point and spot lights (up to four per view) using an embedded
  GLSL 330 basic-lit shader;
- unlit and basic-lit material tiers from `MaterialLibrary`, albedo/opacity,
  emissive, double-sided culling toggle and `depth_write` toggle;
- deterministic opaque front-to-back / transparent back-to-front ordering with
  layer, depth, entity and sequence tie-breaks via
  `sort_render_3d_submissions`;
- meshes drawn with `DrawMesh` and instanced meshes up to 256 transforms with
  `DrawMeshInstanced`;
- capability rejection and diagnostics for material textures, custom shaders,
  shadows, `push_clear_depth`, over-limit lights/instances and invalid handles.

`render_frame` retains the F4 2D signature and delegates with conservative
capabilities so existing 2D examples continue skipping 3D commands with
diagnostics. `inspect_draw_list_with_capabilities` is the pure preflight that
counts supported draw/3D commands, skipped assets, capability rejections,
unsupported 3D commands and malformed entries. It mirrors execution state:
nested 2D/3D views, unmatched end-view markers, 2D commands inside 3D blocks
and meshes/lights outside a view are classified as malformed or unsupported,
and `push_clear_depth` is never counted as supported execution.

Known limitations: no custom shader execution (shader profile keys are data
descriptors), no shadows, no material albedo textures, no depth-clear marker
execution, primitives-only meshes. Metallic/roughness are accepted as material
hints but basic-lit does not implement full PBR.

Color conversion applies the standard linear-to-sRGB transfer function and
rounds to the nearest byte. Coordinates are logical pixels (or raylib camera
coordinates after a view command). Rectangle coordinates use top-left origin.
Text position is raylib's top-left `DrawTextEx` anchor and uses zero extra
letter spacing.

## Audio

Supported commands:

- play/stop sound with volume, pitch, pan, bus and loop;
- play/stop music with volume, loop and fade-in/fade-out;
- music crossfade (fade out active music, fade in new track);
- pause/resume active voices;
- master bus volume via raylib `SetMasterVolume` and non-master bus volumes
  multiplied into each voice volume;
- linear fades for sound volume, music volume and bus volume over elapsed
  frame deltas;
- listener pose plus spatial sound attenuation (linear neutral helper) and
  stereo pan from listener forward/up.

Limits:

- One active sound voice per loaded sound resource; retriggering restarts the
  resource. Finished one-shot voices release their slot. When the voice limit
  is reached, a new sound command is skipped with a diagnostic.
- Music fade-in stores the new voice at zero volume before publishing it, and
  retriggering/release cancels stale fades for the reused or released target.
- At most one active streaming music track is maintained; crossfade fades out
  the previous track and starts the requested one.
- Sound pitch is clamped to `[0.05, 4.0]`; pan to `[-1, 1]`; volume to
  `[0, 1]`. Spatial voices use attenuation multiplied into volume and overwrite
  pan with the helper's listener-relative pan.
- Looping sounds replay when raylib reports they are no longer playing;
  finished one-shot voices are deactivated so they release their voice slot.
  A new fade or playback command replaces stale fades for the same target, and
  releasing a sound/music handle clears matching voices and fades.
- Looping music is stored in the raylib `Music` value's looping flag.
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
