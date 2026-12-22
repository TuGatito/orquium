# 3D Render Contract

Orquium represents 3D rendering as ordered, backend-neutral data in
`DrawList`. Gameplay systems append camera views, lights, meshes and material
handles; adapters validate capabilities and asset readiness, then execute the
commands with their own renderer. The pure core never loads GPU resources.

This guide covers the F6 3D surface. See [RENDER_CONTRACT.md](RENDER_CONTRACT.md)
for the complete command catalog, ordering metadata and 2D rules, and
[CAPABILITIES.md](CAPABILITIES.md) for the adapter capability matrix.

## 1. Conventions

- Coordinates are right-handed: +X right, +Y up, cameras look down local -Z.
- Units are application-defined world units. The 3D example uses meters.
- Rotations and camera field of view are in radians. `Transform3D` combines
  position, a `Quaternion` rotation and per-axis scale; `Transform3D.matrix()`
  returns the column-major model matrix (scale, then rotation, then
  translation).
- `Matrix4` stores column-major entries and multiplies column vectors.
  `Camera3D.view_matrix()`, `projection_matrix(aspect)` and
  `view_projection_matrix(aspect)` expose the standard right-handed matrices.
  Perspective projection maps the near plane to NDC z `-1` and the far plane to
  `+1`; orthographic projection uses explicit half-extents.
- Colors are linear RGBA components in `[0, 1]`. Backends convert to display
  space at submission time.
- Mesh vertices follow the adapter's declared winding convention. Portable
  content assumes counter-clockwise front faces viewed from outside unless a
  material sets `double_sided`.

## 2. Views and state blocks

A 3D view is opened with `push_view_3d(camera, ...)` or
`push_view_3d_with_viewport(camera, viewport, ...)` and closed with
`push_end_view(...)`. A view block contains the lights and mesh submissions
that belong to that camera. Adapters consume commands until the matching
`push_end_view`; append 2D/UI commands and `push_end_view` after the block.

The `View3DDrawCommand` payload contains:

- `camera: Camera3D` — position, target, up, field of view and near/far planes;
- `viewport: Rectangle?` — optional logical-pixel viewport. `none` means the
  full host render target. Adapters that declare `viewport_supported = false`
  reject views with a viewport.

Order inside a view: lights, then opaque mesh submissions, then transparent
mesh submissions, using the deterministic rules in section 4. `push_clear_depth`
is a requested depth reset; adapters declare `depth_clear_supported` and reject
it with diagnostics when unsupported.

Render targets and clears use the existing DrawList commands (`push_clear`,
`push_render_target`, `push_end_render_target`). A 3D view can be submitted
between `push_render_target` and `push_end_render_target`.

## 3. Meshes, materials and materials library

Mesh and material commands carry generational handles only:

- `push_mesh(mesh, material, transform, ...)` — `MeshDrawCommand`;
- `push_instanced_mesh(mesh, material, transforms, ...)` —
  `InstancedMeshDrawCommand`, where `transforms` is a vector of
  `Transform3D` values;
- `push_directional_light(direction, color, intensity, ...)` —
  `DirectionalLightDrawCommand`;
- `push_point_light(position, color, intensity, range, ...)` —
  `PointLightDrawCommand`;
- `push_spot_light(position, direction, color, intensity, range, inner_angle, outer_angle, ...)` —
  `SpotLightDrawCommand`.

`MaterialLibrary` maps a `MaterialHandle` code to `MaterialProperties` data.
The library is pure data owned by the application and passed to the adapter
alongside `DrawList`; it is not a GPU resource table. A material handle without
an entry falls back to `MaterialProperties()` default values (basic-lit,
opaque, white albedo, roughness 0.5) and is reported as a malformed/unsupported
entry by preflight where required.

`MaterialProperties` fields:

| Field | Meaning |
|---|---|
| `tier` | `material_tier_unlit` or `material_tier_lit_basic` |
| `albedo` | linear RGBA base color |
| `emissive_color` | linear RGBA emitted color; adapter must declare `material_emissive_supported` to use non-zero values |
| `metallic` | 0..1 scalar hint; portable basic-lit may approximate or ignore it |
| `roughness` | 0..1 scalar hint; portable basic-lit may approximate or ignore it |
| `opacity` | 0..1; values below 1 select the transparent pass |
| `double_sided` | disables back-face culling when declared supported |
| `depth_write` | disables depth writes when false |
| `texture` | optional albedo texture handle; requires `material_texture_supported` |
| `shader` | optional custom shader handle; requires `custom_shaders_supported` |

### Portable material tiers

- **Unlit** (`material_tier_unlit`): displays albedo and opacity without
  lighting. Mandatory portable baseline.
- **Basic lit** (`material_tier_lit_basic`): directional, point and spot lights
  with per-view light limits declared by the adapter. Supports albedo, opacity,
  emissive if declared, double-sided and depth-write flags if declared.
- Optional fields (`texture`, `shader`, non-zero emissive, double-sided) are
  used only when the capability flag is true. An unsupported optional field is
  reported by preflight and rejected/skipped by the executor with diagnostics
  rather than silently changing semantics.
- Custom shaders are identified by asset profiles, not arbitrary backend
  source. A shader handle loaded from a declared profile may be referenced only
  when the adapter declares `custom_shaders_supported`; the F6 raylib adapter
  declares false and accepts profile descriptors as data only.

## 4. Deterministic ordering

`sort_render_3d_submissions(mut submissions, materials)` sorts
`Render3DSubmission` values independently of any backend and of pool traversal
order. The comparator is:

1. opaque pass before transparent pass (transparent when material `opacity < 1`);
2. `layer` ascending;
3. within opaque, `depth` ascending (front-to-back); within transparent,
   `depth` descending (back-to-front);
4. when both submissions carry explicit entity identity, world / slot /
   generation ascending;
5. `sequence` ascending as the stable final tie-break.

Adapters build submissions from mesh/instanced commands, preserve the DrawList
layer and depth and pass explicit sort identity from the DrawList accessors
(`has_sort_entity_at`, `sort_entity_world_at`, `sort_entity_slot_at`,
`sort_entity_generation_at`). Instanced submissions are one logical submission;
transforms are drawn as instances in the declared order.

Culling and depth state per material: opaque submissions normally write depth
and are depth-tested; transparent submissions are sorted back-to-front and may
keep depth testing while respecting `depth_write`. Double-sided materials
disable back-face culling. Backends restore shared state at the end of each view.

## 5. Lights and limits

Lights are collected per 3D view. `Render3DCapabilities.maximum_lights`
declares how many light commands a view may use; a view exceeding the limit is
rejected/skipped by the adapter with diagnostics. The portable baseline covers
directional, point (range attenuation) and spot (range plus inner/outer cone
angles). Shadows, clustered lights and light textures are not portable F6
features; adapters that do not support shadows leave `shadow_supported = false`.

## 6. 3D assets

`AssetTable` handles for `MeshHandle`, `MaterialHandle`, `ShaderHandle` (plus
`TextureHandle` and `RenderTargetHandle`) follow the generational lifecycle in
[ASSETS.md](ASSETS.md). Requests are loaded through the host, completions are
applied at frame start, commands whose handles are loading, failed or stale are
skipped with diagnostics, and releases are acknowledged after presentation.

Portable asset data is loaded by stable key. The raylib adapter's documented
keys are:

- meshes: `primitive:cube`, `primitive:sphere`, `primitive:plane`,
  `primitive:cylinder`, `primitive:cone`, `primitive:torus`;
- materials: any key with the `material:` prefix (backend default material
  resource; visual parameters come from `MaterialLibrary`);
- shaders: `profile:unlit` and `profile:basic_lit` as portable descriptors;
  unknown profiles or custom shader sources fail with explicit errors in the
  F6 raylib adapter.

File-mesh loading is backend-specific and documented in adapter docs. File
model formats are not portable core contracts.

## 7. Headless validation and example

`tests/math_3d.test.pengu` covers vectors, matrices, quaternions, transforms,
cameras and projection conventions. `tests/render_3d_contract.test.pengu`
covers material tiers, capability masks and limits, transparent classification,
stable backend-independent ordering, viewport command payloads and 3D asset
lifecycle. `tests/support/reference/vertical_3d_scene.pengu` is a pure headless
vertical slice with an orbit camera, floor, instanced pillars, rotating cube,
bobbing sphere, transparent glass cube, directional and point lights, spatial
audio listener/source and draw extraction. `tests/vertical_3d.test.pengu`
checks its commands, ordering and capability rejections.

The executable raylib example is `examples/first_person_3d.pengu`: it uses
procedural cube/plane meshes, portable material tiers, lights and a first-person
camera with WASD movement and mouse look. See `examples/README.md` for controls
and build/run commands.
