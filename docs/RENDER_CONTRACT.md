# Render Contract

`DrawList` is Orquium's backend-neutral ordered draw description. Gameplay and
UI code append commands; hosts read them through typed accessors and execute
them with their own API. The core never calls a renderer.

## 1. Command representation

A `DrawCommand` is a wrapper rune with a private payload discriminator and
typed accessors. It is created only by `DrawList` push methods or internal
factories, because the constructor is private and belongs to the core realm.
Adapters in other realms read payloads with accessors instead of matching a
library-defined omen:

```pengu
command = draw_list.command_at(index).value()
sprite_option = command.as_sprite()
if sprite_option.is_some()
  sprite: orquium::SpriteDrawCommand = sprite_option.value()
  -- use sprite.texture, sprite.destination_rectangle, sprite.tint
```

No-payload markers are queried with `is_end_view()`,
`is_clear_scissor()`, `is_end_render_target()` and `is_clear_depth()`.
Every accessor returns `none`/`false` for a different command kind.

All command payloads contain values, vectors, rectangles, colors, cameras,
transforms and asset handles only. They contain no references, pointers,
callbacks or backend objects.

## 2. DrawList operations

- `length()`, `is_empty()`;
- `command_at(index) -> DrawCommand?`;
- `layer_at(index) -> int?`;
- `depth_at(index) -> double?`;
- `sequence_at(index) -> int64_t?`;
- `clear()` — removes entries and resets sequence numbering;
- `sort_commands()` — stable ordering by explicit keys (section 4).

Every push method accepts `layer` (default `0`), `depth` (default `0.0`) and,
for content commands, an optional `sort_entity: EntityId?` used as a stable
tie-breaker. Lower layer values come first; within a layer, lower depth
values come first. Entity-tagged entries sort before untagged entries and are
compared by world, slot and generation. Equal explicit keys preserve
submission sequence. The sort is a stable bottom-up merge sort; callers choose
when to sort (usually once after extraction).

Push methods never validate asset readiness. They store handles as values;
the host skips commands whose handles are not ready or are stale, incrementing
diagnostics.

## 3. Command catalog

### 2D commands (complete contract)

| Method | Payload / marker | Main fields |
|---|---|---|
| `push_clear(color, ...)` | `ClearDrawCommand` | `color` |
| `push_view_2d(camera, ...)` | `View2DDrawCommand` | `camera: Camera2D` |
| `push_end_view(...)` | `is_end_view()` | — |
| `push_scissor(rectangle, ...)` | `ScissorDrawCommand` | `rectangle` |
| `push_clear_scissor(...)` | `is_clear_scissor()` | — |
| `push_render_target(target, ...)` | `RenderTargetDrawCommand` | `target: RenderTargetHandle` |
| `push_end_render_target(...)` | `is_end_render_target()` | — |
| `push_blend_mode(mode, ...)` | `BlendModeDrawCommand` | `mode: BlendMode` |
| `push_sprite(texture, destination, source?, tint, ...)` | `SpriteDrawCommand` | `texture`, `source_rectangle`, `destination_rectangle`, `tint` |
| `push_rectangle(rectangle, color, filled, corner_radius, outline_thickness, ...)` | `RectangleDrawCommand` | matching fields |
| `push_circle(center, radius, color, filled, outline_thickness, ...)` | `CircleDrawCommand` | matching fields |
| `push_line(start, end, color, thickness, ...)` | `LineDrawCommand` | matching fields |
| `push_text(font, text, position, font_size, color, ...)` | `TextDrawCommand` | matching fields |

`BlendMode` is a small descriptor with `is_alpha()`, `is_additive()`,
`is_multiply()` and `is_none()`. Exported constants are `blend_mode_alpha`,
`blend_mode_additive`, `blend_mode_multiply` and `blend_mode_none`.

A view begins with `push_view_2d` and ends with `push_end_view`; nesting and
matching are the application's responsibility and are validated by the
adapter. A render target begins with `push_render_target` and ends with
`push_end_render_target`. Scissor state persists until changed or cleared by
`push_clear_scissor`. Adapters may choose optimal batching only when it does
not change observable order, clipping, blending or state.

### 3D commands (executed in F6)

| Method | Payload / marker | Main fields |
|---|---|---|
| `push_view_3d(camera, ...)` | `View3DDrawCommand` | `camera: Camera3D`, `viewport: Rectangle?` |
| `push_view_3d_with_viewport(camera, viewport, ...)` | `View3DDrawCommand` | same, with explicit viewport |
| `push_end_view(...)` | `is_end_view()` | terminates the 3D block |
| `push_mesh(mesh, material, transform, ...)` | `MeshDrawCommand` | handles and `Transform3D` |
| `push_instanced_mesh(mesh, material, transforms, ...)` | `InstancedMeshDrawCommand` | handles and transform vector |
| `push_directional_light(direction, color, intensity, ...)` | `DirectionalLightDrawCommand` | direction, color, intensity |
| `push_point_light(position, color, intensity, range, ...)` | `PointLightDrawCommand` | position, color, intensity, range |
| `push_spot_light(position, direction, color, intensity, range, inner_angle, outer_angle, ...)` | `SpotLightDrawCommand` | matching fields |
| `push_clear_depth(...)` | `is_clear_depth()` | — |

A 3D view block must be terminated with `push_end_view` before appending 2D or
UI commands. `DrawList` also exposes sort identity accessors
(`has_sort_entity_at`, `sort_entity_world_at`, `sort_entity_slot_at`,
`sort_entity_generation_at`) for adapters constructing `Render3DSubmission`
values. Material tiers, capability rejection and deterministic opaque/
transparent ordering are described in [RENDER_3D.md](RENDER_3D.md) and
[CAPABILITIES.md](CAPABILITIES.md). Unsupported capabilities are reported,
never silently emulated as different visual semantics.

## 4. Ordering rules

`DrawEntry` stores the command plus ordering metadata:

1. `layer` ascending (signed integer);
2. `depth` ascending (double; equal values keep submission order);
3. entity-tagged entries before untagged entries, then `entity_world`,
   `entity_slot`, `entity_generation` ascending;
4. `sequence` ascending (the submission order since the last clear).

The comparator is total for entries produced by the same list. Sorting is
stable in the sense that equal keys preserve sequence. Untagged entries with
the same layer and depth therefore keep submission order. Entity-tagged entries
are deterministic across pool traversal order because their identity fields
are explicit.

Typical layer conventions are application-defined; for example world layer
`0`, HUD layer `100`, modal overlay layer `200`. UI draw commands are appended
after world extraction according to the UI integration's chosen layers.

## 5. Coordinates, color and units

Math conventions are documented in `src/math.pengu` and summarized here:

- 2D coordinates use logical pixels with origin at the top-left by convention.
  `Camera2D` maps world points with target, offset (screen position of the
  target), rotation in radians and zoom.
- 3D uses right-handed coordinates, +X right, +Y up, cameras looking down
  local -Z, rotations and field of view in radians, and right-handed
  perspective/orthographic matrices. `Matrix4` is column-major and multiplies
  column vectors.
- Colors are linear RGBA components in `[0, 1]`; `Color.clamped()` clamps
  components and `with_alpha(alpha)` replaces alpha.
- Text position is an adapter-defined anchor; F5 UI integration and adapter
  docs must state the baseline/origin policy. Font handle `0` means the host's
  default font when available.
- Rectangle coordinates are top-left `x`, `y`, `width`, `height`;
  `right()`/`bottom()`, `contains(point)` and `intersects(other)` are provided.

## 6. Asset handles in commands

Commands carry typed, generational handles (`TextureHandle`, `FontHandle`,
`MeshHandle`, `MaterialHandle`, `ShaderHandle`, `RenderTargetHandle`). See
[ASSETS.md](ASSETS.md). The host checks readiness and generation before using a
backend resource:

- handle not ready or releasing: skip command, increment
  `skipped_draw_command_count` in `FrameDiagnostics`;
- released handle whose slot has not been reused: still not ready, skip;
- stale handle after slot reuse: generation mismatch, skip;
- failed asset: skip, diagnostic available from the asset table.

A handle being loaded when a command is queued is legal. By submit time the
host may have completed it; if not, the command is skipped for that frame. A
command submitted while the asset was ready and released only after
presentation is safe: release methods defer backend destruction to
post-presentation.

## 7. Adapter responsibilities

A render adapter must:

1. read commands through accessors and preserve observable order after
   `sort_commands`;
2. apply camera, scissor, render target, clear, blend, shape, sprite and text
   semantics for commands it supports;
3. validate asset handles and skip invalid commands with diagnostics;
4. declare render capabilities (maximum lights, render target support,
   instancing support, texture size) through `HostCapabilities`;
5. reject or report unsupported 3D features rather than changing their meaning;
6. never call gameplay code or mutate scene data;
7. release backend resources after the frame has been presented, in
   coordination with `AssetTable.acknowledge_release`.

The F2 headless host records `DrawList` snapshots instead of rendering. Tests
in `tests/render_contract.test.pengu` cover accessors, payload fields, stable
ordering, entity tie-breaks, clear/sequence reset and the declaration of 3D
commands. Adapter rendering itself starts in F4.

## 8. F4 raylib implementation notes

`adapters/raylib/src/render_support.pengu` converts linear RGBA colors with the
standard sRGB transfer function and rounds to the nearest display byte.
`inspect_draw_list(draw_list, assets)` is the pure preflight used by headless
conformance tests: it counts supported 2D commands, commands skipped for
not-ready/stale handles, unsupported 3D commands and malformed entries using
the same readiness rules as the executor. Default font code 0 is accepted for
text; loaded font handles must be ready.

`render_frame` in `render_host.pengu` opens one safe `FrameGuard`, executes 2D
commands in stored order, balances camera/scissor/render-target/blend state and
presents on guard exit. Text uses raylib's top-left `DrawTextEx` anchor and zero
extra letter spacing; `measure_text` returns logical pixel metrics for UI work.
Unsupported 3D commands and invalid handles increment
`skipped_draw_command_count`. The adapter declares 16384 maximum texture edge,
render targets supported, zero 3D lights and no instancing in F4.

## 9. F6 raylib 3D implementation notes

`render_frame_with_materials(adapter_host, window, assets, draw_list,
materials, capabilities, diagnostics)` executes 3D view blocks up to their
`push_end_view` marker: it applies optional viewport and camera matrices,
collects at most the declared light limit, validates mesh/material readiness
and material tier/optional-field capabilities, sorts submissions with the
core `sort_render_3d_submissions`, and draws meshes/instances with an embedded
GLSL 330 basic-lit shader or the unlit path. `render_frame` keeps its F4 2D
signature and delegates with conservative capabilities (3D commands skipped).

The adapter's 3D capabilities are `Render3DCapabilities(4, 256, 3, true, false,
false, true, true, false, true, true, false)`: four lights, 256 instances,
unlit plus basic-lit tiers, instancing, viewport, render targets, emissive and
double-sided support; no custom shader execution, shadows, material textures or
depth-clear marker. See [CAPABILITIES.md](CAPABILITIES.md) and
[adapters/raylib/docs/CAPABILITIES.md](../adapters/raylib/docs/CAPABILITIES.md).
