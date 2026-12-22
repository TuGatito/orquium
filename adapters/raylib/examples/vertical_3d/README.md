# Vertical 3D Example

Executable F6 example combining the pure Orquium vertical 3D scene with the
raylib adapter and a Tesela HUD.

## Contents

- `src/vertical_app.pengu` — opens a 960×540 resizable window and audio device,
  loads primitive meshes, material slots, a shader profile and
  `assets/torch.wav`, owns the fixed-step simulation, builds the Tesela HUD,
  emits spatial audio and renders through `render_frame_with_materials`.
- `src/main.pengu` — interactive entry point.
- `src/smoke.pengu` — six-frame smoke test asserting ready assets, spatial
  audio commands, UI commands and zero skipped draw/audio commands.
- `assets/torch.wav` — short sound used for spatial torch pulses.

## Run

From this directory (`adapters/raylib/examples/vertical_3d`):

```sh
pengu install --frozen
pengu build src/main.pengu
pengu build src/smoke.pengu
DISPLAY=:0 pengu run src/smoke.pengu
DISPLAY=:0 pengu run src/main.pengu
```

The interactive app requires a display and an audio device. The smoke check
runs six frames and prints a summary line.

## Controls

- `A`/`D` or Left/Right — orbit camera around the scene.
- `W`/`S` — zoom the orbit radius.
- `Esc` or the HUD **Quit** button — close the example.
- Mouse clicking the HUD is routed through Tesela claims; the HUD panel
  prevents click-through to gameplay input.

## Expected visual and audio result

- A dark blue background with a lit floor plane and four instanced pillars.
- One cube rotating above the floor, one bobbing sphere, and one translucent
  spinning glass cube sorted in the transparent pass.
- A warm directional light plus a flickering point light above the scene.
- A Tesela HUD card showing frame/asset/command status and a Quit button.
- A spatial torch sound played every 1.5 seconds with volume attenuated and
  panned relative to the camera/listener position.

## Manual verification checklist

1. Smoke test exits 0 and prints
   `vertical 3d smoke passed` with `skipped_draw=0`, `skipped_audio=0`,
   `meshes=true`, `materials=true`, `sound=true`, `shader=true`.
2. Interactive window shows geometry in perspective with visible lighting
   (not a flat unlit silhouette); camera orbit and zoom respond to controls.
3. Transparent glass cube is visible and sorted behind/over opaque geometry
   without z-fighting artifacts.
4. Tesela HUD text is readable using extracted font metrics and the Quit
   button closes the app.
5. Audio device opens without errors and torch pulses are audible.

## Known limitations (by declared capabilities)

- No shadows (`shadow_supported = false`).
- No custom shader execution (`custom_shaders_supported = false`); only
  `profile:basic_lit` data is requested in this example.
- No material albedo textures (`material_texture_supported = false`).
- No `push_clear_depth` execution (`depth_clear_supported = false`).
- Meshes are generated primitives only; arbitrary file models are not loaded.
- Metallic and roughness are accepted material hints but not full PBR shading.

See root `docs/RENDER_3D.md`, `docs/CAPABILITIES.md` and
`adapters/raylib/docs/CAPABILITIES.md` for the full contract.
