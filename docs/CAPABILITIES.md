# Capabilities and Extension Guide

Orquium separates portable contract from backend execution. The core declares
capability values; adapters report honest values for what they implement and
reject or skip unsupported requests with diagnostics instead of changing their
meaning. No capability should be advertised without a test or display smoke.

## 1. Capability values

`HostCapabilities` (frame/asset level):

| Field | Default | Meaning |
|---|---|---|
| `maximum_voices` | 32 | Simultaneous non-streaming sound voices; excess new sound plays are rejected with diagnostics |
| `maximum_lights` | 8 | Per-view 3D light limit |
| `maximum_texture_size` | 4096 | Maximum texture or render-target edge accepted |
| `render_targets_supported` | false | Offscreen render targets can be created and bound |
| `spatial_audio_supported` | false | Listener and spatial sound commands are executed |
| `instancing_supported` | false | Instanced mesh submissions are executed |

`Render3DCapabilities` (3D executor level):

| Field | Meaning |
|---|---|
| `maximum_lights` | Maximum light commands collected in one 3D view |
| `maximum_instances` | Maximum transforms in one instanced mesh command |
| `supported_tier_mask` | Bit 1 (`1`): unlit; bit 2 (`2`): basic lit |
| `instancing_supported` | Instanced mesh commands are drawn |
| `custom_shaders_supported` | Custom shader handles/profiles are executed |
| `shadow_supported` | Shadow casting is provided as a portable feature |
| `viewport_supported` | `View3DDrawCommand.viewport` is applied |
| `render_targets_supported` | 3D views can target offscreen render targets |
| `material_texture_supported` | Material albedo texture handles are bound |
| `material_emissive_supported` | Non-zero `emissive_color` affects lighting |
| `double_sided_supported` | `double_sided` disables back-face culling |
| `depth_clear_supported` | `push_clear_depth` is executed without rejection |

Defaults are conservative: no 3D tiers, no instancing, no spatial audio, no
render targets. A test or headless host may declare a smaller capability set to
verify explicit rejection paths.

## 1b. v1.0.0 adapter/package capability summary

| Package | Type | Execution / capability summary | Verification |
|---|---|---|---|
| `orquium` | pure core | Neutral contracts only; no window/GPU/audio device execution | Root unit/conformance/adversarial/integration tests + JS checks |
| `orquium-headless` | pure simulated host | Scripted input, controlled fixed time, explicit asset events, frame recording/snapshots; no rendering/audio device | 2 package tests + quickstart headless acceptance |
| `orquium-kit` | pure convenience | 2D components/systems over core pools; no backend or private-scene access | 2 package tests + kit benchmark |
| `orquium-raylib` | C++ raylib adapter | 2D complete draw contract; basic 3D tiers/4 lights/256 instances; textures/fonts/primitives/material slots/shader profiles; spatial audio/crossfade/buses/voice limits; declared unsupported features rejected with diagnostics | 4 pure tests, Pong/3D/quickstart display smokes |
| `orquium-tesela` | pure UI bridge | Input bridge, UiClaims extraction, Tesela render-command translation, persistent layer/intents, data-backed font metrics; no backend window/GPU ownership | 5 pure tests + reference app model test and display smoke |

## 2. F6 raylib capability matrix

`adapters/raylib/src/lib.pengu` reports:

- `raylib_capabilities()`:
  `HostCapabilities(32, 4, 16384, true, true, true)`.
- `raylib_render_3d_capabilities()`:
  `Render3DCapabilities(4, 256, 3, true, false, false, true, true, false, true, true, false)`.

| Feature | raylib F6 | Notes / limitations |
|---|---|---|
| Unlit material tier | supported and smoke-tested | Albedo/opacity shader path |
| Basic-lit material tier | supported and smoke-tested | Embedded GLSL 330 shader, directional/point/spot lights, ambient term, up to 4 lights per view |
| Instancing | supported up to 256 transforms | Drawn via raylib `DrawMeshInstanced`; over-limit commands rejected by preflight/executor |
| Viewport | supported | Applied with `rlViewport` and view/projection matrix override; restored after view |
| Render targets | supported | Existing 2D render-target contract; 3D view can be emitted inside a bound target |
| Material emissive color | supported | Shader uniform when non-zero |
| Double-sided materials | supported | Back-face culling toggled around submission and restored |
| Material `depth_write` | supported | Depth mask toggled around submission and restored |
| Material albedo textures | not supported | `material_texture_supported = false`; preflight rejects, executor skips with diagnostics |
| Custom shaders | not supported | `custom_shaders_supported = false`; `profile:*` keys are data descriptors only; unknown profiles fail loading |
| Shadows | not supported | `shadow_supported = false`; no shadow command exists in portable v1 |
| Clear depth marker | not supported | `depth_clear_supported = false`; preflight counts capability rejection and executor skips with diagnostics |
| Spatial audio | supported | Adapter-side linear attenuation and stereo pan from listener pose; raylib has no listener API, so rays/pan are computed in the adapter |
| Music crossfade | supported | Fades out previous active music and fades in new track over declared seconds |
| Buses / voice limit | supported | Bus volumes multiplied per voice; active sounds beyond configured limit skipped with diagnostic |
| Mesh assets | supported | Primitive keys only (`primitive:cube/sphere/plane/cylinder/cone/torus`); file mesh loading is not part of F6 contract |
| Material assets | supported | `material:*` keys load a default material; visual data comes from `MaterialLibrary` |
| Shader assets | supported | `profile:unlit` and `profile:basic_lit` descriptors only; execution of custom source not advertised |
| Basic-lit metallic/roughness | accepted as data, approximated/ignored | Portable shader does not implement full PBR; fields are hints, not guarantees |

Other hosts can declare different values. Pong and other 2D-only examples use
the same adapter with `render_frame`; callers opt into 3D execution with
`render_frame_with_materials(mut adapter_host, window, assets, draw_list,
materials, capabilities, mut diagnostics)`.

## 3. Capability rejection behavior

- The pure preflight
  `inspect_draw_list_with_capabilities(draw_list, assets, materials, capabilities)`
  reports `supported_draw_commands`, `supported_3d_commands`,
  `skipped_asset_commands`, `capability_rejected_commands`,
  `unsupported_3d_commands` and `malformed_commands`.
- The raylib executor increments `FrameDiagnostics.skipped_draw_command_count`
  for unsupported, malformed or capability-rejected commands and continues
  rendering remaining valid commands. Missing/unmatched view ends are handled
  without panicking; views are balanced/closed at stream end.
- A 3D view whose camera is followed by non-3D commands before
  `push_end_view` is a malformed ordering; always terminate a 3D block with
  `push_end_view`.
- Light count and instancing count beyond declared limits are rejected before
  drawing rather than partially executed. Over-limit instances are skipped with
  a diagnostic; over-limit lights cause the excess lights to be skipped (the
  view still draws with accepted lights) and are reported.
- Audio commands referencing not-ready/stale handles or exceeding voice limit
  are skipped with `skipped_audio_command_count`. Unsupported spatial audio is
  skipped by adapters that declare `spatial_audio_supported = false`.

## 4. Portable-native extension guide

When adding a new backend or device feature:

1. Add neutral data to the pure core only if multiple backends can agree on
   its meaning (fields, units, limits). Otherwise keep it adapter-specific.
2. Add corresponding capability flags with conservative defaults and document
   the exact rejection/fallback behavior.
3. Validate handles through `AssetTable`; never expose raw backend handles in
   public contracts.
4. Add a headless test for command payload, ordering, capability rejection and
   release lifecycle. Add an adapter preflight test and a display/device smoke
   if the feature touches native resources.
5. Implement native calls only under `native/` or another directory excluded
   from the pure-package audit. Wrap backend types in the adapter host and keep
   public functions safe; avoid cross-realm type-name collisions by using a
   dedicated wrapper realm/module when necessary (see LANGUAGE_NOTES F6 notes).
6. State unsupported profiles explicitly. Never silently substitute a visually
   different approximation when a command requested an unsupported capability.
7. Update `docs/CAPABILITIES.md`, adapter docs, CHANGELOG, test matrix and
   benchmarks when the measured path changes.

## 5. Asset interoperability notes

- Portable keys are stable identifiers, not file paths. A backend may map a
  key to a file, an embedded primitive or a data descriptor.
- Mesh keys currently cover basic generated primitives. Loading arbitrary model
  files requires backend-specific key rules and is documented per adapter;
  formats, materials, animation and skeleton data are not portable F6
  guarantees.
- Materials are authoritative data in `MaterialLibrary`; a loaded material
  handle represents a backend resource slot, not a serialized material. Save
  files must store logical material names/keys, never handles or backend IDs.
- Shader handles name declared profiles (for example `profile:basic_lit`) only.
  Unknown profiles fail as values; custom shader source requires a future
  capability flag and backend-specific extension.
- Deferred release applies to meshes, materials, shaders and textures alike.
  Releasing a handle during a frame makes it non-ready immediately; the
  backend resource is unloaded after presentation acknowledgement or on host
  destruction.
