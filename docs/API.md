<!-- Generado por pengu doc. No editar a mano. -->

# API de `orquium`

Backend-neutral, explicit data-oriented building blocks for serious PenguScript games and applications.

- **Versión:** `1.0.0`
- **Tipo:** `lib`
- **Kind:** `pengu`
- **Entrada:** `src/lib.pengu`
- **Licencia:** `MIT`

Esta referencia se genera a partir del AST. El parser descarta los
comentarios `--`, así que no hay descripciones por símbolo: el bloque de
comentarios al inicio de cada archivo se usa como resumen del módulo.
Todo símbolo de nivel superior es público; el prefijo `_` es solo una
convención.

## `adapters/raylib/examples/pong/main.pengu`

Orquium Pong over raylib. Run from the adapter package directory: pengu run examples/pong/main.pengu

### Constantes y estado

- const texture_key
- const sound_key

### Funciones

- direction_from_input(snapshot: orquium::InputSnapshot, negative_key: orquium::Key, positive_key: orquium::Key) -> int
- run_pong_session_with(window: penguray::Window, device: penguray::AudioDevice, maximum_frames: int) -> void
- run_pong_session(maximum_frames: int) -> void
- main() -> void

## `adapters/raylib/examples/pong/smoke.pengu`

Display smoke test for the raylib adapter. Opens a real window and audio device, loads one valid texture and sound, reports one missing texture as a value error, validates release/ack and runs three Pong frames. Run manually when a display is available: pengu run examples/pong/smoke.pengu

### Funciones

- smoke_assets(window: penguray::Window, device: penguray::AudioDevice) -> void
- smoke_assets_device(window: penguray::Window, device: penguray::AudioDevice) -> void
- main() -> void

## `adapters/raylib/examples/quickstart/src/main.pengu`

Executable quick-start example entry point. Run from the quickstart package directory with a display available: pengu run src/main.pengu Space toggles Menu/Play, WASD or arrows move in Play, Escape closes.

### Funciones

- main() -> void

## `adapters/raylib/examples/quickstart/src/quickstart_app.pengu`

Quick-start example application over raylib. Uses the explicit kit scene from packages/kit and the public raylib adapter. A/D or arrows move in Play, Space toggles Menu/Play, Escape closes.

Realm: `orquium_quickstart_example`.

### Funciones

- quickstart_summary_text(summary: QuickstartRunSummary) -> string
- run_quickstart_session(maximum_frames: int) -> QuickstartRunSummary
- main() -> void

### Runes

- `rune QuickstartRunSummary` — campos: `frames: int`, `draw_commands: size_t`, `skipped_draw_commands: int`, `screen_code: int`, `player_x: double`, `texture_ready: bool`; constructor `QuickstartRunSummary()`

## `adapters/raylib/examples/quickstart/src/smoke.pengu`

Bounded display smoke test for the quick-start example. Run from adapters/raylib/examples/quickstart with a display available: pengu run src/smoke.pengu

### Funciones

- main() -> void

## `adapters/raylib/examples/vertical_3d/src/main.pengu`

### Funciones

- main() -> void

## `adapters/raylib/examples/vertical_3d/src/smoke.pengu`

Display smoke test for the vertical 3D example. Run from the vertical_3d package directory with a display available: pengu run src/smoke.pengu Verifies real 3D asset loads, sprites/mesh/material/shader/spatial audio execution and that no supported 3D or UI command is skipped.

### Funciones

- main() -> void

## `adapters/raylib/examples/vertical_3d/src/vertical_app.pengu`

Vertical 3D example application over the raylib adapter and Tesela HUD. Demonstrates an orbit 3D scene with lit primitive meshes, instancing, two lights, a spatial audio emitter, the portable material capability contract and a Tesela immediate-mode HUD whose quit intent is applied next frame.

Realm: `orquium_vertical_3d_example`.

### Funciones

- vertical_3d_summary_text(summary: Vertical3DRunSummary) -> string
- build_vertical_3d_hud(mut layer: ui_bridge::TeselaUiLayer, summary: Vertical3DRunSummary, orbit_radius: double) -> void
- run_vertical_3d_session(maximum_frames: int) -> Vertical3DRunSummary

### Runes

- `rune Vertical3DRunSummary` — campos: `frames: int`, `skipped_draw_commands: int`, `skipped_audio_commands: int`, `spatial_sound_commands: int`, `ui_render_commands: size_t`, `ui_intents_processed: int`, `meshes_ready: bool`, `materials_ready: bool`, `sound_ready: bool`, `shader_ready: bool`; constructor `Vertical3DRunSummary()`

## `adapters/raylib/native/assets_host.pengu`

Asset loading, completion reporting, deferred release and text metrics. raylib loads assets synchronously on the main thread. The adapter reports values as AssetLoadCompletion records; the application applies them to the authoritative AssetTable on the next frame's stage 2. Release is deferred: the adapter frees backend resources after presentation and acknowledges the release in the AssetTable. Errors are values, never panics.

Realm: `orquium_raylib`.

### Funciones

- asset_kind_supported(kind: orquium::AssetKind) -> bool
- asset_request_error(request: orquium::AssetRequest) -> string
- process_visual_asset_request(mut adapter_host: RaylibHost, window: penguray::Window, request: orquium::AssetRequest) -> AssetLoadCompletion
- process_audio_asset_request(mut adapter_host: RaylibHost, device: penguray::AudioDevice, request: orquium::AssetRequest) -> AssetLoadCompletion
- process_asset_request(mut adapter_host: RaylibHost, window: penguray::Window, device: penguray::AudioDevice, request: orquium::AssetRequest) -> AssetLoadCompletion
- process_asset_requests(mut adapter_host: RaylibHost, window: penguray::Window, device: penguray::AudioDevice, requests: vector<orquium::AssetRequest>) -> vector<AssetLoadCompletion>
- apply_asset_completion(mut assets: orquium::AssetTable, completion: AssetLoadCompletion) -> bool
- release_asset_resource(mut adapter_host: RaylibHost, release: orquium::AssetRelease) -> bool
- apply_asset_releases(mut adapter_host: RaylibHost, mut assets: orquium::AssetTable, releases: vector<orquium::AssetRelease>, mut diagnostics: orquium::FrameDiagnostics) -> void
- ensure_default_font(mut adapter_host: RaylibHost, window: penguray::Window) -> raylib_raw::Font
- measure_with_font(font: raylib_raw::Font, text: string, font_size: double, spacing: double) -> orquium::Vector2
- measure_text(mut adapter_host: RaylibHost, window: penguray::Window, font_code: int64_t, text: string, font_size: double, spacing: double) -> orquium::Vector2
- metrics_from_raylib_font(font: raylib_raw::Font, font_identifier: string) -> RaylibFontMetrics
- extract_font_metrics(mut adapter_host: RaylibHost, window: penguray::Window, font_code: int64_t, font_identifier: string) -> RaylibFontMetrics?

### Runes

- `rune RaylibFontMetrics` — campos: `font_identifier: string`, `units_per_em: double`, `ascent: double`, `descent: double`, `line_gap: double`, `space_advance: double`, `default_advance: double`, `advances: map<int, double>`; constructor `RaylibFontMetrics(identifier: string = "", em_units: double = 1000.0, ascent_units: double = 800.0, descent_units: double = 200.0, gap_units: double = 0.0, space_units: double = 250.0, fallback_advance: double = 500.0)`
- `rune AssetLoadCompletion` — campos: `kind: orquium::AssetKind`, `handle_code: int64_t`, `succeeded: bool`, `error_message: string`; constructor `AssetLoadCompletion(kind: orquium::AssetKind = …, handle_code: int64_t = …, succeeded: bool = false, error_message: string = "")`

### Métodos (enchantings)

- `enchanting RaylibFontMetrics` — `mut set_advance(codepoint: int, advance_units: double) -> void`, `advance_count() -> size_t`

## `adapters/raylib/native/audio_host.pengu`

raylib audio executor for Orquium AudioFrame commands. The adapter owns raylib voices, track streaming music, applies bus and master volumes, runs linear fades and enforces the host voice limit. Sound commands whose handles are not ready are skipped with diagnostics. Spatial audio and listener updates are not supported in F4 and are skipped or ignored explicitly.

Realm: `orquium_raylib`.

### Funciones

- clamp_audio_volume(value: double) -> double
- clamp_audio_pitch(value: double) -> double
- clamp_audio_pan(value: double) -> double
- refresh_voice_controls(adapter_host: ref<RaylibHost>, voice: AudioVoiceState) -> void
- stop_voice_backend(adapter_host: ref<RaylibHost>, voice: AudioVoiceState) -> void
- pause_voice_backend(adapter_host: ref<RaylibHost>, voice: AudioVoiceState, paused: bool) -> void
- refresh_all_voice_controls(adapter_host: ref<RaylibHost>) -> void
- update_audio_fades(mut adapter_host: RaylibHost, delta_seconds: double) -> void
- advance_audio_host(mut adapter_host: RaylibHost, delta_seconds: double) -> void
- add_audio_fade(mut adapter_host: RaylibHost, target_kind: int, handle_code: int64_t, bus: int, start_volume: double, target_volume: double, duration_seconds: double) -> void
- execute_audio_frame(mut adapter_host: RaylibHost, device: penguray::AudioDevice, assets: orquium::AssetTable, audio_frame: orquium::AudioFrame, delta_seconds: double, mut diagnostics: orquium::FrameDiagnostics) -> void
- inspect_audio_frame(audio_frame: orquium::AudioFrame, assets: orquium::AssetTable) -> AudioInspection

### Runes

- `rune AudioInspection` — campos: `playable_commands: int`, `skipped_asset_commands: int`, `spatial_commands: int`, `malformed_commands: int`; constructor `AudioInspection()`

## `adapters/raylib/native/host_state.pengu`

State owned by the raylib host adapter. The host stores backend resources keyed by Orquium asset handle codes, audio bus volumes, active voices and pending fades. It never exposes raylib handles through the public adapter API. Callers keep the RaylibHost value alive only while its window and audio device are alive; dropping the host releases remaining backend resources through RAII and render-target unload.

Realm: `orquium_raylib`.

### Runes

- `rune AudioVoiceState` — campos: `handle_code: int64_t`, `kind_code: int`, `base_volume: double`, `bus: int`, `pitch: double`, `pan: double`, `loop: bool`, `active: bool`, `paused: bool`, `stopping: bool`, `spatial: bool`, `spatial_position_x: double`, `spatial_position_y: double`, `spatial_position_z: double`, `minimum_distance: double`, `maximum_distance: double`; constructor `AudioVoiceState()`
- `rune AudioFadeState` — campos: `target_kind: int`, `handle_code: int64_t`, `bus: int`, `start_volume: double`, `target_volume: double`, `elapsed_seconds: double`, `duration_seconds: double`, `active: bool`; constructor `AudioFadeState()`
- `rune RaylibHost` — campos: `textures: map<int64_t, raylib_raw::Texture>`, `fonts: map<int64_t, raylib_raw::Font>`, `sounds: map<int64_t, raylib_raw::Sound>`, `music_streams: map<int64_t, raylib_raw::Music>`, `render_targets: map<int64_t, raylib_raw::RenderTexture>`, `meshes: map<int64_t, penguray::MeshHandle>`, `materials: map<int64_t, penguray::MaterialHandle>`, `shaders: map<int64_t, penguray::ShaderHandle>`, `shader_profiles: map<int64_t, int>`, `lighting_shaders: map<int, penguray::ShaderHandle>`, `default_fonts: map<int64_t, raylib_raw::Font>`, `bus_volumes: map<int, double>`, `audio_voices: vector<AudioVoiceState>`, `audio_fades: vector<AudioFadeState>`, `configured_font_size: int`, `configured_render_target_width: int`, `configured_render_target_height: int`, `configured_maximum_voice_count: int`, `listener_position: orquium::Vector3`, `listener_forward: orquium::Vector3`, `listener_up: orquium::Vector3`; constructor `RaylibHost()`; destructor propio

### Métodos (enchantings)

- `enchanting RaylibHost` — `mut set_font_loading_size(pixel_size: int) -> void`, `font_loading_size() -> int`, `mut set_render_target_size(width: int, height: int) -> void`, `render_target_width() -> int`, `render_target_height() -> int`, `mut set_maximum_voice_count(voice_count: int) -> void`, `maximum_voice_count() -> int`

## `adapters/raylib/native/input_capture.pengu`

Polls raylib input into an Orquium neutral InputSnapshot. All native calls stay inside this adapter module and are wrapped in `unsafe` blocks. The returned snapshot contains no raylib values.

Realm: `orquium_raylib`.

### Funciones

- capture_raylib_input(window: penguray::Window) -> orquium::InputSnapshot

## `adapters/raylib/native/raylib_wrapper_support.pengu`

Wrapper functions isolating safe penguray shader and material methods from same-short-name handle collisions with the pure core asset handles.

Realm: `orquium_raylib`.

### Funciones

- shader_location(shader: ray::ShaderHandle, name: string) -> int
- shader_set_int(shader: ray::ShaderHandle, location: int, value: int) -> void
- shader_set_float(shader: ray::ShaderHandle, location: int, value: float) -> void
- shader_set_vec3(shader: ray::ShaderHandle, location: int, value: raylib_raw::Vector3) -> void
- shader_set_vec4(shader: ray::ShaderHandle, location: int, value: raylib_raw::Vector4) -> void
- material_set_shader(mut material: ray::MaterialHandle, shader: ray::ShaderHandle) -> void
- material_set_color(mut material: ray::MaterialHandle, map_type: int, color: raylib_raw::Color) -> void
- material_set_value(mut material: ray::MaterialHandle, map_type: int, value: float) -> void

## `adapters/raylib/native/render_host.pengu`

raylib 2D render executor for Orquium DrawList commands. The executor reads commands through typed accessors, validates handles against the authoritative AssetTable, skips invalid or unsupported commands with FrameDiagnostics counters, and preserves observation order. Native raylib state transitions for cameras, scissors, render targets and blend modes are isolated in this adapter module behind `unsafe` blocks.

Realm: `orquium_raylib`.

### Funciones

- to_pixel_int(value: double) -> int
- draw_rectangle_command(frame_guard: ref<ray::FrameGuard>, command: orquium::RectangleDrawCommand) -> void
- draw_circle_command(frame_guard: ref<ray::FrameGuard>, command: orquium::CircleDrawCommand) -> void
- draw_line_command(frame_guard: ref<ray::FrameGuard>, command: orquium::LineDrawCommand) -> void
- lit_shader_vertex_source() -> string
- lit_shader_fragment_source() -> string
- ensure_lit_shader(mut adapter_host: RaylibHost, window: ray::Window) -> bool
- configure_lit_shader(shader: ray::ShaderHandle, lights: vector<CollectedLight>, camera: orquium::Camera3D, light_count: int, ambient_strength: double) -> void
- apply_material_properties(mut material_handle: ray::MaterialHandle, shader: ray::ShaderHandle, properties: orquium::MaterialProperties, camera: orquium::Camera3D, lights: vector<CollectedLight>, capabilities: orquium::Render3DCapabilities) -> void
- draw_3d_submission(mut adapter_host: RaylibHost, frame_guard: ref<ray::FrameGuard>, submission: orquium::Render3DSubmission, record: CollectedMesh, materials: orquium::MaterialLibrary, capabilities: orquium::Render3DCapabilities, lights: vector<CollectedLight>, camera: orquium::Camera3D, shader: ray::ShaderHandle, mut diagnostics: orquium::FrameDiagnostics) -> void
- complete_three_view(mut adapter_host: RaylibHost, window: ray::Window, frame_guard: ref<ray::FrameGuard>, mut submissions: vector<orquium::Render3DSubmission>, records: vector<CollectedMesh>, lights: vector<CollectedLight>, materials: orquium::MaterialLibrary, capabilities: orquium::Render3DCapabilities, camera: orquium::Camera3D, has_viewport: bool, mut diagnostics: orquium::FrameDiagnostics) -> void
- render_frame_with_materials(mut adapter_host: RaylibHost, window: ray::Window, assets: orquium::AssetTable, draw_list: orquium::DrawList, materials: orquium::MaterialLibrary, capabilities: orquium::Render3DCapabilities, mut diagnostics: orquium::FrameDiagnostics) -> void
- render_frame(mut adapter_host: RaylibHost, window: ray::Window, assets: orquium::AssetTable, draw_list: orquium::DrawList, mut diagnostics: orquium::FrameDiagnostics) -> void
- process_host_requests(window: ray::Window, requests: vector<orquium::HostRequest>) -> bool
- toggle_raylib_fullscreen(window: ray::Window) -> void
- resize_raylib_window(window: ray::Window, width: int, height: int) -> void
- interpret_host_requests(requests: vector<orquium::HostRequest>) -> HostRequestSummary

### Runes

- `rune CollectedLight` — campos: `kind: int`, `position: orquium::Vector3`, `direction: orquium::Vector3`, `color: orquium::Color`, `intensity: double`, `range: double`, `inner_cos: double`, `outer_cos: double`; constructor `CollectedLight()`
- `rune CollectedMesh` — campos: `sequence: int64_t`, `instanced: bool`, `transforms: vector<orquium::Transform3D>`; constructor `CollectedMesh()`
- `rune HostRequestSummary` — campos: `quit_requested: bool`, `cursor_changed: bool`, `cursor_visible: bool`, `cursor_captured: bool`; constructor `HostRequestSummary()`

## `adapters/raylib/native/window_host.pengu`

Window and audio-device lifecycle helpers for backend entry points. These helpers keep the minimal application entry point independent of the raylib package alias: it can open the window and audio device through the adapter, while game code remains pure Orquium.

Realm: `orquium_raylib`.

### Funciones

- open_raylib_window(width: int, height: int, title: string) -> penguray::Window
- open_raylib_audio_device() -> penguray::AudioDevice
- window_should_close(window: penguray::Window) -> bool
- set_window_target_fps(window: penguray::Window, frames_per_second: int) -> void
- raylib_frame_delta_seconds() -> double
- raylib_capabilities() -> orquium::HostCapabilities
- raylib_render_3d_capabilities() -> orquium::Render3DCapabilities
- raylib_window_width(window: penguray::Window) -> int
- raylib_window_height(window: penguray::Window) -> int

## `adapters/raylib/src/input_mapping.pengu`

Pure input code mapping between raylib constants and Orquium neutral input. raylib keyboard and pointer button numbers match the neutral key and pointer codes one-to-one. Gamepad face buttons use raylib's hardware layout, so the adapter maps them to Orquium's compact logical button codes.

Realm: `orquium_raylib`.

### Funciones

- neutral_key(raylib_key_code: int) -> orquium::Key
- neutral_pointer_button(raylib_button_code: int) -> orquium::PointerButton
- neutral_gamepad_button(raylib_button_code: int) -> orquium::GamepadButton?
- neutral_gamepad_axis(raylib_axis_code: int) -> orquium::GamepadAxis
- raylib_blend_mode_number(mode: orquium::BlendMode) -> int

## `adapters/raylib/src/lib.pengu`

Orquium raylib adapter entry point.

Realm: `orquium_raylib`.

### Funciones

- capability_summary() -> string

## `adapters/raylib/src/render_support.pengu`

Pure conversions and preflight inspection for the raylib renderer. Colors in Orquium are linear RGBA components; raylib expects display-referred sRGB bytes, so conversion applies the standard sRGB transfer function and rounds to the nearest byte. Vectors, rectangles and cameras convert by value with single-precision raylib scalars.

Realm: `orquium_raylib`.

### Funciones

- linear_to_display_channel(value: double) -> double
- color_channel_value(value: double) -> int
- color_channel_byte(value: double) -> uint8_t
- raylib_color(color: orquium::Color) -> raylib_raw::Color
- raylib_vector2(vector: orquium::Vector2) -> raylib_raw::Vector2
- raylib_vector3(vector: orquium::Vector3) -> raylib_raw::Vector3
- raylib_vector4(x_value: double, y_value: double, z_value: double, w_value: double) -> raylib_raw::Vector4
- raylib_matrix(matrix: orquium::Matrix4) -> raylib_raw::Matrix
- raylib_camera3d(camera: orquium::Camera3D) -> raylib_raw::Camera3D
- raylib_transform(transform: orquium::Transform3D) -> raylib_raw::Matrix
- raylib_rectangle(rectangle: orquium::Rectangle) -> raylib_raw::Rectangle
- raylib_camera2d(camera: orquium::Camera2D) -> raylib_raw::Camera2D
- raylib_roundness(rectangle: orquium::Rectangle, corner_radius: double) -> double
- material_is_supported(properties: orquium::MaterialProperties, capabilities: orquium::Render3DCapabilities) -> bool
- inspect_draw_list_with_capabilities(draw_list: orquium::DrawList, assets: orquium::AssetTable, materials: orquium::MaterialLibrary, capabilities: orquium::Render3DCapabilities) -> DrawInspection
- inspect_draw_list(draw_list: orquium::DrawList, assets: orquium::AssetTable) -> DrawInspection

### Runes

- `rune DrawInspection` — campos: `supported_draw_commands: int`, `skipped_asset_commands: int`, `unsupported_3d_commands: int`, `malformed_commands: int`, `supported_3d_commands: int`, `capability_rejected_commands: int`; constructor `DrawInspection()`

### Métodos (enchantings)

- `enchanting DrawInspection` — `mut record_supported() -> void`, `mut record_skipped_asset() -> void`, `mut record_unsupported_3d() -> void`, `mut record_malformed() -> void`, `mut record_supported_3d() -> void`, `mut record_capability_rejected() -> void`

## `adapters/tesela/examples/app/src/main.pengu`

### Funciones

- main() -> void

## `adapters/tesela/examples/app/src/reference_app.pengu`

Reference application with Tesela UI over the Orquium raylib adapter. Screens: Menu, Play (simulation + HUD), Records (CRUD form/list + modal + versioned JSON save) and Settings. UI intents are queued by widgets and applied at the next frame start; UI claims gate gameplay input through the previous-frame UiClaims contract.

Realm: `orquium_tesela_reference`.

### Funciones

- create_reference_app_state() -> ReferenceAppState
- screen_key(screen_code: int) -> string
- reset_record_form(mut state: ReferenceAppState) -> void
- process_reference_intents(mut state: ReferenceAppState, intents: vector<ui_bridge::UiIntent>) -> void
- simulate_reference_play(mut state: ReferenceAppState, gameplay_input: orquium::InputSnapshot, frame_delta_seconds: double) -> void
- build_reference_world(mut draw_list: orquium::DrawList, state: ReferenceAppState, viewport: types::Dimensions) -> void
- build_menu_screen(mut state: ReferenceAppState, mut layer: ui_bridge::TeselaUiLayer) -> void
- build_play_screen(mut state: ReferenceAppState, mut layer: ui_bridge::TeselaUiLayer) -> void
- build_records_screen(mut state: ReferenceAppState, mut layer: ui_bridge::TeselaUiLayer) -> void
- build_settings_screen(mut state: ReferenceAppState, mut layer: ui_bridge::TeselaUiLayer) -> void
- build_reference_ui(mut state: ReferenceAppState, mut layer: ui_bridge::TeselaUiLayer) -> void
- run_reference_app(maximum_frames: int) -> string

### Runes

- `rune ReferenceAppState` — campos: `screen_code: int`, `pending_screen_code: int`, `quit_requested: bool`, `modal_open: bool`, `document: save_model::WorldDocument`, `next_record_id: int`, `selected_id: int`, `record_name: text_input_widget::TextInputState`, `record_level: number_input_widget::NumberInputState`, `record_enabled: bool`, `save_status: string`, `saved_text: string`, `master_volume: double`, `dark_theme: bool`, `game_time: double`, `game_score: int`, `click_bonus: int`, `orb_position: double`, `clock: orquium::FixedClock`; constructor `ReferenceAppState()`

## `adapters/tesela/examples/app/src/smoke.pengu`

### Funciones

- main() -> void

## `adapters/tesela/src/claims.pengu`

Extraction of neutral Orquium UiClaims from a finished Tesela frame. Every visible interactive, pointer-blocking or visibly backed node contributes a clipped PointerClaim. Focus and text-control membership are mapped to keyboard/text capture, modal overlays set the modal flag, and the layer keeps the focused control identifier and neutral cursor request.

Realm: `orquium_tesela`.

### Funciones

- policy_is_text_control(policy: TeselaCapturePolicy, identifier: string) -> bool
- cursor_request_for_kind(kind: types::CursorKind) -> orquium::CursorRequest
- extract_ui_claims(context: tesela::InterfaceContext, policy: TeselaCapturePolicy, application_modal_active: bool) -> orquium::UiClaims

### Runes

- `rune TeselaCapturePolicy` — campos: `text_control_identifiers: vector<string>`, `text_control_prefixes: vector<string>`, `capture_keyboard_always: bool`; constructor `TeselaCapturePolicy(capture_keyboard_always_flag: bool = false)`

### Métodos (enchantings)

- `enchanting TeselaCapturePolicy` — `mut register_text_control(identifier: string) -> void`, `mut register_text_prefix(prefix: string) -> void`, `mut clear() -> void`

## `adapters/tesela/src/input_bridge.pengu`

Neutral InputSnapshot to Tesela FrameInput bridge. Maps pointer buttons, wheel, keyboard edges, text, focus, navigation keys and common gamepad navigation into Tesela's per-frame input value. A small retained helper tracks double-click timing using frame deltas supplied by the application; no wall-clock query or backend state is used.

Realm: `orquium_tesela`.

### Funciones

- reset_input_bridge(mut bridge: TeselaInputBridge) -> void
- translate_input(mut bridge: TeselaInputBridge, snapshot: orquium::InputSnapshot, frame_delta_seconds: double) -> types::FrameInput

### Runes

- `rune TeselaInputBridge` — campos: `elapsed_seconds: double`, `last_click_time: double`, `last_click_x: double`, `last_click_y: double`, `double_click_window: double`, `double_click_radius: double`; constructor `TeselaInputBridge(double_click_window_seconds: double = 0.35, double_click_radius_pixels: double = 6.0)`

## `adapters/tesela/src/layer.pengu`

Persistent Tesela UI layer for Orquium applications. The layer retains the Tesela InterfaceContext, previous-frame UiClaims, capture policy, input bridge and queued UI intents. Applications begin a UI build after simulation, declare widgets with the context, finish the build to get claims/render commands, and drain intents at the next frame's stage 2.

Realm: `orquium_tesela`.

### Funciones

- reset_ui_layer(mut layer: TeselaUiLayer, screen_identifier: string) -> void
- ensure_ui_screen(mut layer: TeselaUiLayer, screen_identifier: string) -> bool
- begin_ui_build(mut layer: TeselaUiLayer, viewport: types::Dimensions, snapshot: orquium::InputSnapshot, frame_delta_seconds: double) -> void
- finish_ui_build(mut layer: TeselaUiLayer, application_modal_active: bool) -> UiFrameResult
- queue_ui_intent(mut layer: TeselaUiLayer, identifier: string, source_identifier: string, payload: string = "") -> int64_t
- take_ui_intents(mut layer: TeselaUiLayer) -> vector<UiIntent>

### Runes

- `rune UiIntent` — campos: `identifier: string`, `source_identifier: string`, `payload: string`, `sequence: int64_t`; constructor `UiIntent(intent_identifier: string = "", source: string = "", intent_payload: string = "", intent_sequence: int64_t = …)`
- `rune UiFrameResult` — campos: `claims: orquium::UiClaims`, `render_commands: vector<tesela_commands::RenderCommand>`, `focused_control: string`, `cursor_kind_code: int`, `node_count: int`, `event_count: int`; constructor `UiFrameResult()`
- `rune TeselaUiLayer` — campos: `context: tesela::InterfaceContext`, `previous_claims: orquium::UiClaims`, `capture_policy: claims_module::TeselaCapturePolicy`, `text_measurer: types::TextMeasurer`, `input_bridge_state: input_bridge::TeselaInputBridge`, `pending_intents: orquium::Queue<UiIntent>`, `current_screen_identifier: string`, `next_intent_sequence: int64_t`; constructor `TeselaUiLayer(measurer: types::TextMeasurer = …, initial_theme: ui_theme::ThemeTokens? = …)`

## `adapters/tesela/src/lib.pengu`

Orquium Tesela integration entry point.

Realm: `orquium_tesela`.

Sin símbolos públicos.

## `adapters/tesela/src/render_bridge.pengu`

Translation from Tesela RenderCommand values to neutral Orquium DrawList commands. No Tesela type enters the core package.

Realm: `orquium_tesela`.

### Funciones

- convert_color(source: color::Color, opacity: double) -> orquium::Color
- convert_rect(rectangle: types::Rect) -> orquium::Rectangle
- same_rectangle(first: orquium::Rectangle, second: orquium::Rectangle) -> bool
- append_tesela_commands(mut draw_list: orquium::DrawList, source_commands: vector<tesela_commands::RenderCommand>, bindings: UiRenderBindings, layer: int, depth: double) -> int

### Runes

- `rune UiRenderBindings` — campos: `font_handles: map<string, orquium::FontHandle>`, `texture_handles: map<string, orquium::TextureHandle>`, `texture_sizes: map<string, orquium::Vector2>`; constructor `UiRenderBindings(default_font: orquium::FontHandle)`

### Métodos (enchantings)

- `enchanting UiRenderBindings` — `mut bind_font(identifier: string, handle: orquium::FontHandle) -> void`, `mut bind_texture(identifier: string, handle: orquium::TextureHandle, width: double, height: double) -> void`, `font_for(identifier: string) -> orquium::FontHandle?`, `texture_for(identifier: string) -> orquium::TextureHandle?`, `texture_size_for(identifier: string) -> orquium::Vector2?`

## `adapters/tesela/src/text_measurement.pengu`

Pure data-backed text measurement for Tesela layout. Font metrics are plain data supplied by a backend or by tests: glyph advances, ascent, descent, line gap and units per em. Measurement scales those values by the requested font size and never queries a backend during layout. Missing metrics produce an empty layout unless the caller explicitly opts into the monospaced fallback measurer.

Realm: `orquium_tesela`.

### Funciones

- measure_fragment_width(text: string, metrics: FontMetrics, scale: double) -> double
- ellipsize_with_metrics(text: string, max_width: double, metrics: FontMetrics, scale: double) -> string
- measure_with_font_metrics(request: types::TextMeasureRequest, metrics: FontMetrics) -> types::TextLayout
- missing_font_layout(request: types::TextMeasureRequest) -> types::TextLayout
- measure_with_book(request: types::TextMeasureRequest, book: FontMetricsBook) -> types::TextLayout
- make_text_measurer(book: FontMetricsBook) -> types::TextMeasurer

### Runes

- `rune FontMetrics` — campos: `font_identifier: string`, `units_per_em: double`, `ascent: double`, `descent: double`, `line_gap: double`, `space_advance: double`, `default_advance: double`, `advances: map<int, double>`; constructor `FontMetrics(identifier: string = "", em_units: double = 1000.0, ascent_units: double = 800.0, descent_units: double = 200.0, gap_units: double = 0.0, space_units: double = 250.0, fallback_advance: double = 500.0)`
- `rune FontMetricsBook` — campos: `metrics_by_identifier: map<string, FontMetrics>`, `use_fallback_for_missing: bool`, `allow_fallback: bool`; constructor `FontMetricsBook(allow_fallback_for_missing_fonts: bool = false)`

### Métodos (enchantings)

- `enchanting FontMetrics` — `mut set_advance(codepoint: int, advance_units: double) -> void`, `advance_for(codepoint: int) -> double`, `line_height_units() -> double`
- `enchanting FontMetricsBook` — `mut add_font(metrics: FontMetrics) -> void`, `metrics_for(font_identifier: string) -> FontMetrics?`, `has_metrics(font_identifier: string) -> bool`, `fallback_enabled() -> bool`, `font_count() -> size_t`

## `adapters/tesela/tests/support/color_inspection.pengu`

Test helper realm that reads Orquium color fields without importing the Tesela std/color type in the same realm.

Realm: `tesela_test_color_inspection`.

### Funciones

- rectangle_alpha(command: orquium::RectangleDrawCommand) -> double
- text_alpha(command: orquium::TextDrawCommand) -> double

## `benchmarks/entity_registry.pengu`

F1 benchmark for EntityRegistry creation, destruction and slot reuse. Each sample creates a fresh bound registry, allocates a batch of identities (collecting them for later destruction), destroys the batch, then measures create-and-destroy reuse cycles.

### Funciones

- measure_registry_size(operation_count: size_t, sample_count: size_t) -> int
- main() -> void

## `benchmarks/flow.pengu`

F1 benchmark for Queue<T> and EventLog<T>. Measures queue push, drain, steady push-pop with automatic compaction, event emission, publication and non-consuming visible reads.

### Funciones

- measure_flow_size(operation_count: int, sample_count: size_t) -> int64_t
- main() -> void

## `benchmarks/frame_primitives.pengu`

F2 benchmark for frame primitives: fixed clock, input gate, draw list append/sort and asset lifecycle.

### Funciones

- measure_clock(operation_count: int, sample_count: size_t) -> int64_t
- measure_input_gate(operation_count: int, sample_count: size_t) -> int64_t
- measure_draw_list(operation_count: int, sample_count: size_t) -> int64_t
- measure_asset_lifecycle(operation_count: int, sample_count: size_t) -> int64_t
- main() -> void

## `benchmarks/render_3d_sort.pengu`

F6 benchmark for deterministic 3D submission ordering across opaque and transparent passes.

### Funciones

- build_submission_template(submission_count: int, mesh: orquium::MeshHandle, opaque_material: orquium::MaterialHandle, transparent_material: orquium::MaterialHandle) -> vector<orquium::Render3DSubmission>
- measure_render_3d_sort(submission_count: int, sample_count: size_t) -> int64_t
- main() -> void

## `benchmarks/scene_loop.pengu`

F3 benchmark for scene-scale lifecycle, Pong fixed steps, queued command application and event publication.

### Funciones

- measure_entity_lifecycle(entity_count: int, sample_count: size_t) -> int64_t
- measure_pong_fixed_steps(step_count: int, sample_count: size_t) -> int64_t
- measure_pong_command_application(command_count: int, sample_count: size_t) -> int64_t
- measure_pong_event_publish(event_count: int, sample_count: size_t) -> int64_t
- main() -> void

### Runes

- `rune BenchmarkPosition` — campos: `x: double`, `y: double`; constructor `BenchmarkPosition(initial_x: double = 0.0, initial_y: double = 0.0)`

## `benchmarks/storage_pool.pengu`

F1 benchmark for Pool<T> sparse-set operations. For each size and sample, measures insertion, lookup, dense traversal and removal against a freshly bound pool. Entity identities are prepared before each timed operation so the numbers isolate pool work.

### Funciones

- measure_pool_size(operation_count: size_t, sample_count: size_t, seed_value: int) -> int
- main() -> void

### Runes

- `rune BenchmarkComponent` — campos: `value: int`; constructor `BenchmarkComponent(value: int)`

## `benchmarks/support/measurement.pengu`

Shared reporting helper for F1 benchmark programs. Prints one raw sample line per measurement and a summary line with minimum and mean nanoseconds per operation. Timing values come from the standard monotonic clock; workloads consume their results through checksums so work is not removed as dead code.

Realm: `benchmark_support`.

### Funciones

- report_metric(label: string, operation_count: size_t, samples: vector<int64_t>) -> void

## `examples/application/application.pengu`

Pure reference application state machine. The application owns every screen explicitly. Screen is a unit omen used for readable API queries, while the stored screen code keeps the rune default-constructible. Pausing keeps the PlaySession intact, transitions stop remaining fixed steps and apply at a frame boundary, and every transition resets the fixed clock.

Realm: `orquium_application`.

### Funciones

- create_application() -> Application
- screen_of(application: Application) -> Screen
- screen_name_of(application: Application) -> string
- application_is_loading(application: Application) -> bool
- application_is_menu(application: Application) -> bool
- application_is_play(application: Application) -> bool
- application_is_pause(application: Application) -> bool
- application_is_editor(application: Application) -> bool
- play_ticks_of(application: Application) -> int64_t
- play_score_of(application: Application) -> int
- play_paddle_position_of(application: Application) -> double
- enqueue_intent(mut application: Application, intent: AppIntent) -> void
- request_screen_transition(mut application: Application, requested_code: int) -> void
- apply_pending_transition(mut application: Application) -> void
- apply_app_intents(mut application: Application, budget: int) -> int
- simulate_play_fixed_step(mut application: Application, input_direction: int) -> void
- run_application_frame(mut application: Application, delta_seconds: double, input_direction: int) -> AppFrameReport

### Runes

- `rune PlaySession` — campos: `ticks: int64_t`, `score: int`, `paddle_position: double`; constructor `PlaySession()`
- `rune AppFrameReport` — campos: `screen_name: string`, `fixed_steps_run: int`, `play_ticks: int64_t`, `clock_completed_steps: int64_t`, `total_transitions: int64_t`, `quit_requested: bool`; constructor `AppFrameReport()`
- `rune Application` — campos: `screen_code: int`, `pending_transition: bool`, `pending_screen_code: int`, `session: PlaySession`, `clock: orquium::FixedClock`, `intents: orquium::Queue<AppIntent>`, `diagnostics: orquium::Diagnostics`, `launch_count: int`, `total_frames: int64_t`, `total_fixed_steps: int64_t`, `best_score: int`, `pause_after_ticks: int64_t`, `quit_requested: bool`; constructor `Application()`

### Omens

- `omen Screen` — Loading; Menu; Play; Pause; Editor
- `omen AppIntent` — CompleteLoading; StartGame; PauseGame; ResumeGame; OpenEditor; ReturnToMenu; RecordScore(int); Quit

## `examples/crud/save_model.pengu`

Pure headless CRUD and versioned save reference. Runtime scenes hold sparse-set pools and opaque handles that must never be serialized. This example keeps a separate plain-data document, edits it through CRUD functions, validates it, encodes it as versioned JSON and migrates older version-1 saves into the current version-2 shape.

Realm: `orquium_crud`.

### Funciones

- create_document(initial_wallet: int) -> WorldDocument
- find_building_index(document: WorldDocument, record_id: int) -> int
- find_building(document: WorldDocument, record_id: int) -> BuildingRecord?
- create_building(mut document: WorldDocument, record: BuildingRecord) -> bool
- update_building(mut document: WorldDocument, record: BuildingRecord) -> bool
- delete_building(mut document: WorldDocument, record_id: int) -> bool
- select_building(mut document: WorldDocument, record_id: int) -> bool
- validate_document(document: WorldDocument) -> string
- encode_document(document: WorldDocument) -> string
- make_load_failure(message: string) -> SaveLoadResult
- read_int_field(value: json::Value, key: string) -> int?
- read_double_field(value: json::Value, key: string) -> double?
- read_text_field(value: json::Value, key: string) -> string?
- read_bool_field(value: json::Value, key: string) -> bool?
- decode_version_two(root: json::Value) -> SaveLoadResult
- decode_version_one(root: json::Value) -> SaveLoadResult
- load_document_text(save_text: string) -> SaveLoadResult

### Runes

- `rune BuildingRecord` — campos: `id: int`, `name: string`, `x: double`, `y: double`, `level: int`, `enabled: bool`; constructor `BuildingRecord(record_id: int = 0, record_name: string = "", position_x: double = 0.0, position_y: double = 0.0, record_level: int = 1, is_enabled: bool = true)`
- `rune WorldDocument` — campos: `schema_version: int`, `wallet: int`, `selected_id: int`, `buildings: vector<BuildingRecord>`; constructor `WorldDocument()`
- `rune SaveLoadResult` — campos: `succeeded: bool`, `error_message: string`, `document: WorldDocument`; constructor `SaveLoadResult()`

## `examples/pong/pong_scene.pengu`

Pure headless Pong reference scene. The example demonstrates explicit scene state, sparse-set component pools, queued commands, double-buffered events, direct systems with a visible call order, a scene validator and deterministic replay. It never touches a window, clock or device; hosts supply fixed deltas and input frames.

Realm: `orquium_pong`.

### Funciones

- despawn_pong_entity(mut scene: PongScene, entity: orquium::EntityId) -> bool
- spawn_pong_paddle(mut scene: PongScene, side: int, initial_y: double) -> orquium::EntityId?
- spawn_pong_ball(mut scene: PongScene, x_position: double, y_position: double, velocity_x: double, velocity_y: double) -> orquium::EntityId?
- create_pong_scene(seed_value: int64_t) -> PongScene
- find_pong_ball(scene: PongScene) -> orquium::EntityId?
- find_pong_paddle(scene: PongScene, side: int) -> orquium::EntityId?
- apply_pong_commands(mut scene: PongScene, budget: int) -> int
- pong_input_system(mut scene: PongScene, input_frame: PongInputFrame) -> void
- pong_movement_system(mut scene: PongScene, delta_seconds: double) -> void
- pong_scoring_system(mut scene: PongScene) -> void
- pong_render_system(mut scene: PongScene) -> void
- publish_pong_events(mut scene: PongScene) -> void
- step_pong_scene(mut scene: PongScene, input_frame: PongInputFrame, delta_seconds: double, command_budget: int) -> void
- validate_pong_scene(mut scene: PongScene) -> bool
- capture_pong_snapshot(scene: PongScene) -> PongSnapshot
- run_pong_replay(seed_value: int64_t, step_count: int) -> PongSnapshot

### Runes

- `rune PongPosition` — campos: `x: double`, `y: double`; constructor `PongPosition(initial_x: double = 0.0, initial_y: double = 0.0)`
- `rune PongVelocity` — campos: `x: double`, `y: double`; constructor `PongVelocity(initial_x: double = 0.0, initial_y: double = 0.0)`
- `rune PongCollider` — campos: `half_width: double`, `half_height: double`; constructor `PongCollider(width_half: double = 0.0, height_half: double = 0.0)`
- `rune PongPaddle` — campos: `side: int`; constructor `PongPaddle(paddle_side: int = 0)`
- `rune PongBall` — campos: `radius: double`; constructor `PongBall(ball_radius: double = 0.0)`
- `rune PongScore` — campos: `left: int`, `right: int`; constructor `PongScore(left_score: int = 0, right_score: int = 0)`
- `rune PongInputFrame` — campos: `left_direction: int`, `right_direction: int`; constructor `PongInputFrame(left_value: int = 0, right_value: int = 0)`
- `rune PongSnapshot` — campos: `left_score: int`, `right_score: int`, `ball_x: double`, `ball_y: double`, `ball_velocity_x: double`, `ball_velocity_y: double`, `left_paddle_y: double`, `right_paddle_y: double`, `alive_entity_count: size_t`, `event_count: size_t`, `draw_command_count: size_t`; constructor `PongSnapshot()`
- `rune PongScene` — campos: `registry: orquium::EntityRegistry`, `positions: orquium::Pool<PongPosition>`, `velocities: orquium::Pool<PongVelocity>`, `colliders: orquium::Pool<PongCollider>`, `paddles: orquium::Pool<PongPaddle>`, `balls: orquium::Pool<PongBall>`, `commands: orquium::Queue<PongCommand>`, `events: orquium::EventLog<PongEvent>`, `draw_list: orquium::DrawList`, `rng: orquium::Rng`, `diagnostics: orquium::Diagnostics`, `score: PongScore`, `field_width: double`, `field_height: double`, `paddle_speed: double`, `ball_speed: double`, `paddle_half_width: double`, `paddle_half_height: double`, `ball_radius: double`; constructor `PongScene(seed_value: int64_t = …)`

### Omens

- `omen PongCommand` — SpawnBall; SpawnPaddle(int, double); SetPaddleVelocity(orquium::EntityId, double); Despawn(orquium::EntityId); ResetBall
- `omen PongEvent` — BallHitWall(orquium::EntityId); BallHitPaddle(orquium::EntityId, int); PointScored(int); EntitySpawned(orquium::EntityId); EntityDespawned(orquium::EntityId)

## `examples/vertical_3d/vertical_3d_scene.pengu`

Pure headless vertical 3D example scene. The scene owns a small orbit camera, a stylized campfire courtyard built from cube, sphere and plane meshes, two lights, a material library and a spatial audio emitter. It produces only neutral DrawList and AudioFrame values so the same scene runs under the raylib adapter or any headless test.

Realm: `orquium_vertical_3d`.

### Funciones

- create_vertical_3d_state() -> Vertical3DState
- advance_vertical_3d_state(mut state: Vertical3DState, delta_seconds: double, orbit_input: double, zoom_input: double) -> void
- vertical_3d_camera(state: Vertical3DState) -> orquium::Camera3D
- vertical_3d_torch_position(state: Vertical3DState) -> orquium::Vector3
- configure_vertical_3d_materials(mut library: orquium::MaterialLibrary, floor_material: orquium::MaterialHandle, cube_material: orquium::MaterialHandle, sphere_material: orquium::MaterialHandle, glass_material: orquium::MaterialHandle) -> void
- build_vertical_3d_draw_list(mut draw_list: orquium::DrawList, state: Vertical3DState, cube_mesh: orquium::MeshHandle, sphere_mesh: orquium::MeshHandle, plane_mesh: orquium::MeshHandle, floor_material: orquium::MaterialHandle, cube_material: orquium::MaterialHandle, sphere_material: orquium::MaterialHandle, glass_material: orquium::MaterialHandle, viewport_width: double, viewport_height: double) -> void
- emit_vertical_3d_audio(mut audio_frame: orquium::AudioFrame, state: Vertical3DState, torch_sound: orquium::SoundHandle) -> void

### Runes

- `rune Vertical3DState` — campos: `elapsed_seconds: double`, `orbit_angle_radians: double`, `orbit_radius: double`, `camera_height: double`, `orbit_speed: double`, `torch_intensity: double`, `torch_phase: double`; constructor `Vertical3DState(elapsed: double = 0.0, angle: double = 0.55, radius: double = 6.5, height: double = 3.2, speed: double = 0.28, intensity: double = 1.6, phase: double = 0.0)`

## `packages/headless/src/hashing.pengu`

Deterministic bounded frame fingerprint hashing. The hash is only a compact comparison aid for tests and replay checks. It uses a small prime modulus and signed 64-bit safe arithmetic so C++ and JavaScript builds stay deterministic without overflow.

Realm: `orquium_headless_hashing`.

### Constantes y estado

- const digest_modulus: int64_t
- const digest_mix_multiplier: int64_t
- const double_hash_scale: double
- const double_hash_limit: double

### Funciones

- mix_integer(current_digest: int64_t, value: int64_t) -> int64_t
- mix_size(current_digest: int64_t, value: size_t) -> int64_t
- mix_double(current_digest: int64_t, value: double) -> int64_t
- mix_boolean(current_digest: int64_t, value: bool) -> int64_t
- mix_string(current_digest: int64_t, value: string) -> int64_t

## `packages/headless/src/host.pengu`

Public scripted headless host primitives. HeadlessHost combines the core FixedClock, InputGate and a scripted input track. It does not own the application loop or invoke user systems: tests and tools call begin_frame, consume fixed steps and variable input, then record a FrameOutput. Asset events are delivered explicitly to an AssetTable.

Realm: `orquium_headless`.

### Funciones

- focused_snapshot(width_pixels: int = 1280, height_pixels: int = 720) -> orquium::InputSnapshot
- record_output(mut recorder: FrameRecorder, output: orquium::FrameOutput) -> void
- make_snapshot(output: orquium::FrameOutput) -> FrameSnapshot
- recorder_snapshot_at(recorder: FrameRecorder, index: size_t) -> FrameSnapshot?
- host_snapshot_at(headless_host: HeadlessHost, index: size_t) -> FrameSnapshot?
- compare_recorders(first: FrameRecorder, second: FrameRecorder) -> FrameComparison
- compare_hosts(first: HeadlessHost, second: HeadlessHost) -> FrameComparison

### Runes

- `rune ScriptedInput` — campos: `snapshots: vector<orquium::InputSnapshot>`, `cursor: size_t`; constructor `ScriptedInput()`
- `rune AssetCompletionEvent` — campos: `kind: orquium::AssetKind`, `handle_code: int64_t`, `succeeded: bool`, `error_message: string`, `valid: bool`; constructor `AssetCompletionEvent(kind: orquium::AssetKind = …, handle_code: int64_t = …, succeeded: bool = true, error_message: string = "")`
- `rune AssetEventScript` — campos: `events: vector<AssetCompletionEvent>`; constructor `AssetEventScript()`
- `rune FrameRecorder` — campos: `recorded_frames: vector<orquium::FrameOutput>`; constructor `FrameRecorder()`
- `rune HeadlessHost` — campos: `fixed_clock: orquium::FixedClock`, `input_gate: orquium::InputGate`, `scripted_input: ScriptedInput`, `recorder: FrameRecorder`, `current_timing: orquium::FrameTiming`, `viewport_width_value: int`, `viewport_height_value: int`, `started_frame_count: int64_t`; constructor `HeadlessHost(fixed_step_seconds: double = 0.016666666666666666, maximum_steps: int = 8, maximum_frame_delta_seconds: double = 0.25)`

### Métodos (enchantings)

- `enchanting ScriptedInput` — `mut add(input_snapshot: orquium::InputSnapshot) -> void`, `snapshot_count() -> size_t`, `snapshot_at(index: size_t) -> orquium::InputSnapshot?`, `cursor_position() -> size_t`, `mut reset() -> void`, `mut clear() -> void`, `mut next_snapshot(fallback: orquium::InputSnapshot) -> orquium::InputSnapshot`
- `enchanting AssetCompletionEvent` — `is_valid() -> bool`
- `enchanting AssetEventScript` — `mut stage_completion(kind: orquium::AssetKind, handle_code: int64_t, succeeded: bool, error_message: string) -> void`, `mut stage_success(request: orquium::AssetRequest) -> void`, `mut stage_failure(request: orquium::AssetRequest, error_message: string) -> void`, `event_count() -> size_t`, `event_at(index: size_t) -> AssetCompletionEvent?`, `mut clear() -> void`, `mut apply_next(mut asset_table: orquium::AssetTable) -> bool`, `mut apply_all(mut asset_table: orquium::AssetTable) -> int`
- `enchanting FrameRecorder` — `mut record(output: orquium::FrameOutput) -> void`, `frame_count() -> size_t`, `frame_at(index: size_t) -> orquium::FrameOutput?`, `mut clear() -> void`
- `enchanting HeadlessHost` — `mut set_viewport(width_pixels: int, height_pixels: int) -> void`, `mut queue_input(input_snapshot: orquium::InputSnapshot) -> void`, `mut clear_scripted_input() -> void`, `mut begin_frame(frame_delta_seconds: double, claims: orquium::UiClaims, modal_override: bool) -> orquium::FrameTiming`, `mut begin_frame_with_snapshot(frame_delta_seconds: double, raw_snapshot: orquium::InputSnapshot, claims: orquium::UiClaims, modal_override: bool) -> orquium::FrameTiming`, `started_frames() -> int64_t`, `timing() -> orquium::FrameTiming`, `mut next_step() -> orquium::StepTiming?`, `mut fixed_step_input(step_index: int) -> orquium::InputSnapshot`, `variable_input() -> orquium::InputSnapshot`, `gameplay_input() -> orquium::InputSnapshot`, `ui_input() -> orquium::InputSnapshot`, `mut reset_input_latches() -> void`, `mut pause_clock() -> void`, `mut resume_clock() -> void`, `mut reset_clock() -> void`, `completed_steps() -> int64_t`, `discarded_seconds() -> double`, `mut record_frame(output: orquium::FrameOutput) -> void`, `recorded_frame_count() -> size_t`, `recorded_frame_at(index: size_t) -> orquium::FrameOutput?`, `mut clear_recorded_frames() -> void`

## `packages/headless/src/lib.pengu`

Public entry point for the pure orquium-headless package. The package builds a simulated host on top of Orquium's neutral contracts. It never opens a window or an audio device. Applications remain responsible for their own frame loop and system calls; this package supplies scripted input, controlled time, asset completion events, frame recording and deterministic snapshot comparison.

Realm: `orquium_headless`.

Sin símbolos públicos.

## `packages/headless/src/snapshot.pengu`

Deterministic frame snapshot and comparison values. A FrameSnapshot projects the observable parts of a FrameOutput into stable integers and a bounded digest. Two runs can be compared without windows, devices or platform-specific values.

Realm: `orquium_headless`.

### Funciones

- hash_rectangle(current_digest: int64_t, rectangle: orquium::Rectangle) -> int64_t
- hash_color(current_digest: int64_t, color: orquium::Color) -> int64_t
- hash_vector2(current_digest: int64_t, vector: orquium::Vector2) -> int64_t
- hash_vector3(current_digest: int64_t, vector: orquium::Vector3) -> int64_t
- hash_transform3d(current_digest: int64_t, transform: orquium::Transform3D) -> int64_t
- hash_draw_command(current_digest: int64_t, command: orquium::DrawCommand, layer: int, depth: double, sequence: int64_t) -> int64_t
- hash_draw_list(draw_list: orquium::DrawList) -> int64_t
- hash_audio_frame(audio_frame: orquium::AudioFrame) -> int64_t
- hash_asset_requests(requests: vector<orquium::AssetRequest>) -> int64_t
- hash_asset_releases(releases: vector<orquium::AssetRelease>) -> int64_t
- hash_host_requests(requests: vector<orquium::HostRequest>) -> int64_t
- make_frame_snapshot(output: orquium::FrameOutput) -> FrameSnapshot
- frame_outputs_match(first: orquium::FrameOutput, second: orquium::FrameOutput) -> bool
- frame_matches_snapshot(first: orquium::FrameOutput, second_snapshot: FrameSnapshot) -> bool
- compare_recorded_outputs(first_frames: vector<orquium::FrameOutput>, second_frames: vector<orquium::FrameOutput>) -> FrameComparison

### Runes

- `rune FrameSnapshot` — campos: `draw_command_count: size_t`, `audio_command_count: size_t`, `asset_request_count: size_t`, `asset_release_count: size_t`, `host_request_count: size_t`, `skipped_draw_command_count: int`, `skipped_audio_command_count: int`, `stale_asset_event_count: int`, `ui_modal_active: bool`, `draw_digest: int64_t`, `audio_digest: int64_t`, `asset_digest: int64_t`, `host_request_digest: int64_t`, `digest: int64_t`; constructor `FrameSnapshot()`
- `rune FrameComparison` — campos: `matches: bool`, `first_mismatch_index: int64_t`, `has_mismatch: bool`, `left_frame_count: size_t`, `right_frame_count: size_t`, `left_digest: int64_t`, `right_digest: int64_t`; constructor `FrameComparison()`

## `packages/kit/benchmarks/kit_systems.pengu`

F7 kit overlay benchmark: compare explicit kit systems with equivalent direct core pool loops for movement, sprite extraction and collision pairs.

### Funciones

- setup_world(entity_count: int) -> orquium::EntityRegistry
- measure_move(entity_count: int, sample_count: size_t) -> int64_t
- measure_sprites(entity_count: int, sample_count: size_t) -> int64_t
- main() -> void

## `packages/kit/benchmarks/support/measurement.pengu`

Shared reporting helper for F1 benchmark programs. Prints one raw sample line per measurement and a summary line with minimum and mean nanoseconds per operation. Timing values come from the standard monotonic clock; workloads consume their results through checksums so work is not removed as dead code.

Realm: `benchmark_support`.

### Funciones

- report_metric(label: string, operation_count: size_t, samples: vector<int64_t>) -> void

## `packages/kit/examples/quickstart_scene.pengu`

Small readable quick-start scene built with orquium-kit. The scene keeps its pools explicit, calls each system in a visible order and produces a neutral DrawList. Screen changes and entity cleanup are ordinary top-level functions; nothing is registered or discovered implicitly.

Realm: `orquium_kit_quickstart`.

### Constantes y estado

- const player_speed_units_per_second: double

### Funciones

- create_quickstart_scene() -> QuickstartScene
- spawn_player(mut scene: QuickstartScene, texture: orquium::TextureHandle) -> orquium::EntityId?
- despawn_entity(mut scene: QuickstartScene, entity: orquium::EntityId) -> bool
- apply_input_system(mut scene: QuickstartScene, snapshot: orquium::InputSnapshot) -> void
- step_scene(mut scene: QuickstartScene, snapshot: orquium::InputSnapshot, delta_seconds: double) -> void
- render_scene(mut scene: QuickstartScene, interpolation_alpha: double) -> void

### Runes

- `rune QuickstartScene` — campos: `registry: orquium::EntityRegistry`, `transforms: orquium::Pool<orquium::Transform2D>`, `velocities: orquium::Pool<kit::Velocity2D>`, `sprites: orquium::Pool<kit::SpriteRenderer>`, `interpolation: orquium::Pool<kit::VisualInterpolation2D>`, `camera: kit::FollowCamera2D`, `draw_commands: orquium::DrawList`, `screen_code: int`, `elapsed_frames: int64_t`; constructor `QuickstartScene()`

## `packages/kit/src/animation.pengu`

Sprite-sheet animation component and explicit update system.

Realm: `orquium_kit`.

### Funciones

- animation_source_rectangle(animation: SpriteAnimation) -> orquium::Rectangle
- update_animations(mut animations: orquium::Pool<SpriteAnimation>, delta_seconds: double) -> size_t

### Runes

- `rune SpriteAnimation` — campos: `columns: int`, `rows: int`, `frame_width: double`, `frame_height: double`, `frame_count: int`, `frame_duration_seconds: double`, `elapsed_seconds: double`, `current_frame: int`, `speed: double`, `looping: bool`, `playing: bool`; constructor `SpriteAnimation(columns: int = 1, rows: int = 1, frame_width: double = 16.0, frame_height: double = 16.0, frame_count: int = 1, frame_duration_seconds: double = 0.1, looping: bool = true)`

## `packages/kit/src/camera.pengu`

2D follow-camera resource, bounds and deterministic shake helpers.

Realm: `orquium_kit`.

### Funciones

- set_camera_bounds(mut camera: FollowCamera2D, bounds_enabled: bool, minimum: orquium::Vector2, maximum: orquium::Vector2) -> void
- add_camera_shake(mut camera: FollowCamera2D, amplitude: double, duration_seconds: double) -> void
- update_follow_camera(mut camera: FollowCamera2D, target: orquium::Vector2, delta_seconds: double) -> void
- follow_camera_shake_offset(camera: FollowCamera2D) -> orquium::Vector2
- camera2d_from_follow(camera: FollowCamera2D) -> orquium::Camera2D

### Runes

- `rune FollowCamera2D` — campos: `center: orquium::Vector2`, `viewport_width: double`, `viewport_height: double`, `zoom: double`, `smoothing: double`, `bounds_enabled: bool`, `bounds_min: orquium::Vector2`, `bounds_max: orquium::Vector2`, `shake_amplitude: double`, `shake_remaining_seconds: double`, `shake_duration_seconds: double`, `shake_elapsed_seconds: double`; constructor `FollowCamera2D(viewport_width: double = 1280.0, viewport_height: double = 720.0, zoom: double = 1.0, smoothing: double = …)`

## `packages/kit/src/collision.pengu`

Basic 2D circle and axis-aligned box collision helpers.

Realm: `orquium_kit`.

### Funciones

- absolute_double(value: double) -> double
- maximum_double(first: double, second: double) -> double
- collider_bounds(transform: orquium::Transform2D, collider: Collider2D) -> orquium::Rectangle
- circle_collider(transform: orquium::Transform2D, collider: Collider2D) -> Circle2D
- closest_point_on_rectangle(rectangle: orquium::Rectangle, point: orquium::Vector2) -> orquium::Vector2
- colliders_intersect(first_transform: orquium::Transform2D, first_collider: Collider2D, second_transform: orquium::Transform2D, second_collider: Collider2D) -> bool
- detect_collision_pairs(transforms: orquium::Pool<orquium::Transform2D>, colliders: orquium::Pool<Collider2D>, layer_mask: int, mut pairs: vector<CollisionPair>) -> size_t

### Runes

- `rune Collider2D` — campos: `offset: orquium::Vector2`, `half_extents: orquium::Vector2`, `circular: bool`, `layer_mask: int`; constructor `Collider2D(offset: orquium::Vector2 = …, half_extents: orquium::Vector2 = …, circular: bool = false, layer_mask: int = 1)`
- `rune CollisionPair` — campos: `first_entity: orquium::EntityId?`, `second_entity: orquium::EntityId?`; constructor `CollisionPair(first_entity: orquium::EntityId, second_entity: orquium::EntityId)`
- `rune Circle2D` — campos: `center: orquium::Vector2`, `radius: double`; constructor `Circle2D(center: orquium::Vector2 = …, radius: double = 0.0)`

### Métodos (enchantings)

- `enchanting CollisionPair` — `first() -> orquium::EntityId?`, `second() -> orquium::EntityId?`

## `packages/kit/src/constants.pengu`

Kit tuning and easing codes. Constants live in a separate realm so rune methods can call them without hitting the same-realm code-generation limitation documented in Orquium's language notes.

Realm: `orquium_kit_constants`.

### Constantes y estado

- const easing_linear: int
- const easing_in_quad: int
- const easing_out_quad: int
- const easing_in_out_quad: int
- const easing_smoothstep: int
- const default_tween_duration_seconds: double
- const default_camera_smoothing: double

## `packages/kit/src/easing.pengu`

Normalized 0..1 easing functions used by tweens and visual interpolation.

Realm: `orquium_kit`.

### Funciones

- apply_easing(easing_code: int, progress: double) -> double

## `packages/kit/src/interpolation.pengu`

Previous/current transform interpolation for fixed-step games.

Realm: `orquium_kit`.

### Funciones

- capture_previous_transforms(mut interpolations: orquium::Pool<VisualInterpolation2D>, transforms: orquium::Pool<orquium::Transform2D>) -> size_t
- update_interpolation_current(mut interpolations: orquium::Pool<VisualInterpolation2D>, transforms: orquium::Pool<orquium::Transform2D>) -> size_t
- sample_interpolated_transform(interpolation: VisualInterpolation2D, alpha: double) -> orquium::Transform2D
- sampled_transform_for_entity(interpolations: orquium::Pool<VisualInterpolation2D>, transforms: orquium::Pool<orquium::Transform2D>, entity: orquium::EntityId, alpha: double) -> orquium::Transform2D?
- insert_interpolated_transform(mut transforms: orquium::Pool<orquium::Transform2D>, mut interpolations: orquium::Pool<VisualInterpolation2D>, entity: orquium::EntityId, transform: orquium::Transform2D) -> bool
- remove_interpolated_transform(mut transforms: orquium::Pool<orquium::Transform2D>, mut interpolations: orquium::Pool<VisualInterpolation2D>, entity: orquium::EntityId) -> bool

### Runes

- `rune VisualInterpolation2D` — campos: `previous: orquium::Transform2D`, `current: orquium::Transform2D`; constructor `VisualInterpolation2D(previous_transform: orquium::Transform2D = …, current_transform: orquium::Transform2D = …)`

## `packages/kit/src/lib.pengu`

Public entry point for the optional pure orquium-kit package. The kit contains small data components, explicit systems and helpers built only on Orquium's public neutral contracts. It has no backend dependency, never accesses private scene pools and never hides system ordering.

Realm: `orquium_kit`.

### Constantes y estado

- const easing_linear: int
- const easing_in_quad: int
- const easing_out_quad: int
- const easing_in_out_quad: int
- const easing_smoothstep: int
- const default_tween_duration_seconds: double
- const default_camera_smoothing: double

## `packages/kit/src/sprite_renderer.pengu`

Sprite component and draw extraction. SpriteRenderer is plain data holding a neutral TextureHandle. Extraction copies values from explicit pools into a DrawList; it never mutates the component pools and preserves the owning entity identity for ordering.

Realm: `orquium_kit`.

### Funciones

- sprite_destination_rectangle(transform: orquium::Transform2D, sprite: SpriteRenderer) -> orquium::Rectangle
- extract_sprite_draws(mut draw_list: orquium::DrawList, transforms: orquium::Pool<orquium::Transform2D>, sprites: orquium::Pool<SpriteRenderer>, layer_offset: int = 0) -> size_t

### Runes

- `rune SpriteRenderer` — campos: `texture: orquium::TextureHandle`, `source_rectangle: orquium::Rectangle?`, `size: orquium::Vector2`, `tint: orquium::Color`, `layer: int`, `depth: double`, `visible: bool`; constructor `SpriteRenderer(texture: orquium::TextureHandle, source_rectangle: orquium::Rectangle? = …, size: orquium::Vector2 = …, tint: orquium::Color = …, layer: int = 0, depth: double = 0.0, visible: bool = true)`

## `packages/kit/src/tween.pengu`

Deterministic 2D tween component and update system.

Realm: `orquium_kit`.

### Funciones

- restart_tween(mut tween: Tween2D) -> void
- tween_value(tween: Tween2D) -> orquium::Vector2
- update_tweens(mut tweens: orquium::Pool<Tween2D>, delta_seconds: double) -> size_t

### Runes

- `rune Tween2D` — campos: `start_position: orquium::Vector2`, `end_position: orquium::Vector2`, `elapsed_seconds: double`, `duration_seconds: double`, `easing_code: int`, `looping: bool`, `yoyo: bool`, `playing: bool`, `reversed: bool`, `completed: bool`; constructor `Tween2D(start_position: orquium::Vector2 = …, end_position: orquium::Vector2 = …, duration_seconds: double = …, easing_code: int = …, looping: bool = false, yoyo: bool = false)`

## `packages/kit/src/velocity.pengu`

2D velocity component and movement systems. Kit systems take explicit pools and never inspect user scenes directly. The application decides which systems run and in what order.

Realm: `orquium_kit`.

### Funciones

- move_with_velocity(mut transforms: orquium::Pool<orquium::Transform2D>, velocities: orquium::Pool<Velocity2D>, delta_seconds: double) -> size_t
- directional_input(snapshot: orquium::InputSnapshot) -> orquium::Vector2

### Runes

- `rune Velocity2D` — campos: `linear: orquium::Vector2`; constructor `Velocity2D(linear_velocity: orquium::Vector2 = …)`

## `src/assets.pengu`

Backend-neutral asset state and generational typed handles. The core owns the asset table. Hosts perform I/O and resource creation, then report completion or failure through AssetTable.complete_load. Handles are opaque typed tokens with a generation; stale handles and stale completions are rejected. Release is deferred: release methods mark an asset as releasing and queue an AssetRelease for the host. The host frees the backend resource after presentation and acknowledges the release, after which the slot may be reused with a new generation. Handles are opaque runes with private default construction instead of seals because PenguScript fields are default-constructed before constructor bodies and seals have no default constructor.

Realm: `orquium`.

### Constantes y estado

- const asset_kind_texture: AssetKind
- const asset_kind_font: AssetKind
- const asset_kind_mesh: AssetKind
- const asset_kind_material: AssetKind
- const asset_kind_shader: AssetKind
- const asset_kind_sound: AssetKind
- const asset_kind_music: AssetKind
- const asset_kind_render_target: AssetKind

### Runes

- `rune TextureHandle` — campos: `handle_code: int64_t`; constructor `TextureHandle(handle_code: int64_t = 0)`
- `rune FontHandle` — campos: `handle_code: int64_t`; constructor `FontHandle(handle_code: int64_t = 0)`
- `rune MeshHandle` — campos: `handle_code: int64_t`; constructor `MeshHandle(handle_code: int64_t = 0)`
- `rune MaterialHandle` — campos: `handle_code: int64_t`; constructor `MaterialHandle(handle_code: int64_t = 0)`
- `rune ShaderHandle` — campos: `handle_code: int64_t`; constructor `ShaderHandle(handle_code: int64_t = 0)`
- `rune SoundHandle` — campos: `handle_code: int64_t`; constructor `SoundHandle(handle_code: int64_t = 0)`
- `rune MusicHandle` — campos: `handle_code: int64_t`; constructor `MusicHandle(handle_code: int64_t = 0)`
- `rune RenderTargetHandle` — campos: `handle_code: int64_t`; constructor `RenderTargetHandle(handle_code: int64_t = 0)`
- `rune AssetKind` — campos: `kind_code: int`; constructor `AssetKind(kind_code: int = 0)`
- `rune AssetState` — campos: `state_code: int`; constructor `AssetState(state_code: int = 0)`
- `rune AssetRequest` — campos: `kind: AssetKind`, `handle_code: int64_t`, `key: string`; constructor `AssetRequest(kind: AssetKind = …, handle_code: int64_t = …, key: string = "")`
- `rune AssetRelease` — campos: `kind: AssetKind`, `handle_code: int64_t`; constructor `AssetRelease(kind: AssetKind = …, handle_code: int64_t = …)`
- `rune AssetRecord` — campos: `kind_code: int`, `key: string`, `generation_number: int64_t`, `state_code: int`, `error_message: string`; constructor `AssetRecord()`
- `rune AssetTable` — campos: `records: vector<AssetRecord>`, `free_slots: vector<size_t>`, `pending_requests: vector<AssetRequest>`, `pending_releases: vector<AssetRelease>`; constructor `AssetTable()`

### Métodos (enchantings)

- `enchanting TextureHandle` — `code() -> int64_t`, `is_valid() -> bool`
- `enchanting FontHandle` — `code() -> int64_t`, `is_valid() -> bool`
- `enchanting MeshHandle` — `code() -> int64_t`, `is_valid() -> bool`
- `enchanting MaterialHandle` — `code() -> int64_t`, `is_valid() -> bool`
- `enchanting ShaderHandle` — `code() -> int64_t`, `is_valid() -> bool`
- `enchanting SoundHandle` — `code() -> int64_t`, `is_valid() -> bool`
- `enchanting MusicHandle` — `code() -> int64_t`, `is_valid() -> bool`
- `enchanting RenderTargetHandle` — `code() -> int64_t`, `is_valid() -> bool`
- `enchanting AssetKind` — `code() -> int`, `is_texture() -> bool`, `is_font() -> bool`, `is_mesh() -> bool`, `is_material() -> bool`, `is_shader() -> bool`, `is_sound() -> bool`, `is_music() -> bool`, `is_render_target() -> bool`
- `enchanting AssetState` — `code() -> int`, `is_valid() -> bool`, `is_loading() -> bool`, `is_ready() -> bool`, `is_failed() -> bool`, `is_releasing() -> bool`, `is_released() -> bool`
- `enchanting AssetTable` — `mut request_texture(key: string) -> TextureHandle?`, `mut request_font(key: string) -> FontHandle?`, `mut request_mesh(key: string) -> MeshHandle?`, `mut request_material(key: string) -> MaterialHandle?`, `mut request_shader(key: string) -> ShaderHandle?`, `mut request_sound(key: string) -> SoundHandle?`, `mut request_music(key: string) -> MusicHandle?`, `mut request_render_target(key: string) -> RenderTargetHandle?`, `mut release_texture(handle: TextureHandle) -> bool`, `mut release_font(handle: FontHandle) -> bool`, `mut release_mesh(handle: MeshHandle) -> bool`, `mut release_material(handle: MaterialHandle) -> bool`, `mut release_shader(handle: ShaderHandle) -> bool`, `mut release_sound(handle: SoundHandle) -> bool`, `mut release_music(handle: MusicHandle) -> bool`, `mut release_render_target(handle: RenderTargetHandle) -> bool`, `mut complete_load(kind: AssetKind, handle_code: int64_t, succeeded: bool, error_message: string) -> bool`, `mut acknowledge_release(handle_code: int64_t) -> bool`, `asset_state(handle_code: int64_t) -> AssetState`, `is_loading(handle_code: int64_t) -> bool`, `is_ready(handle_code: int64_t) -> bool`, `is_failed(handle_code: int64_t) -> bool`, `is_releasing(handle_code: int64_t) -> bool`, `is_released(handle_code: int64_t) -> bool`, `asset_error(handle_code: int64_t) -> string`, `asset_key(handle_code: int64_t) -> string`, `pending_request_count() -> size_t`, `pending_release_count() -> size_t`, `mut take_requests() -> vector<AssetRequest>`, `mut take_releases() -> vector<AssetRelease>`, `mut request_asset(kind_code: int, key: string) -> int64_t`, `mut release_asset(kind_code: int, handle_code: int64_t) -> bool`, `record_slot(handle_code: int64_t) -> size_t?`

## `src/audio.pengu`

Backend-neutral audio frame commands. AudioFrame is a per-frame ordered list of values. It describes playback, stopping, pausing, bus volume, fades, listener state and spatial sounds. It does not own a device, voices or mixing. Hosts validate handles, apply voice limits and render or drop commands.

Realm: `orquium`.

### Funciones

- spatial_attenuation(distance: double, minimum_distance: double, maximum_distance: double) -> double
- spatial_pan(source_position: Vector3, listener_position: Vector3, listener_forward: Vector3, listener_up: Vector3) -> double

### Runes

- `rune SoundPlayCommand` — campos: `sound: SoundHandle`, `volume: double`, `pitch: double`, `pan: double`, `bus: int`, `loop: bool`; constructor `SoundPlayCommand(sound: SoundHandle = …, volume: double = 1.0, pitch: double = 1.0, pan: double = 0.0, bus: int = 0, loop: bool = false)`
- `rune MusicPlayCommand` — campos: `music: MusicHandle`, `volume: double`, `fade_in_seconds: double`, `loop: bool`; constructor `MusicPlayCommand(music: MusicHandle = …, volume: double = 1.0, fade_in_seconds: double = 0.0, loop: bool = true)`
- `rune SoundStopCommand` — campos: `sound: SoundHandle`, `fade_out_seconds: double`; constructor `SoundStopCommand(sound: SoundHandle = …, fade_out_seconds: double = 0.0)`
- `rune MusicCrossfadeCommand` — campos: `music: MusicHandle`, `volume: double`, `incoming_fade_seconds: double`, `outgoing_fade_seconds: double`, `loop: bool`; constructor `MusicCrossfadeCommand(music: MusicHandle = …, volume: double = 1.0, incoming_fade_seconds: double = 1.0, outgoing_fade_seconds: double = 1.0, loop: bool = true)`
- `rune MusicStopCommand` — campos: `fade_out_seconds: double`; constructor `MusicStopCommand(fade_out_seconds: double = 0.0)`
- `rune PauseAudioCommand` — campos: `paused: bool`; constructor `PauseAudioCommand(paused: bool = false)`
- `rune BusVolumeCommand` — campos: `bus: int`, `volume: double`, `fade_seconds: double`; constructor `BusVolumeCommand(bus: int = 0, volume: double = 1.0, fade_seconds: double = 0.0)`
- `rune ListenerCommand` — campos: `position: Vector3`, `forward: Vector3`, `up: Vector3`; constructor `ListenerCommand(position: Vector3 = …, forward: Vector3 = …, up: Vector3 = …)`
- `rune SpatialSoundPlayCommand` — campos: `sound: SoundHandle`, `position: Vector3`, `volume: double`, `pitch: double`, `minimum_distance: double`, `maximum_distance: double`, `bus: int`; constructor `SpatialSoundPlayCommand(sound: SoundHandle = …, position: Vector3 = …, volume: double = 1.0, pitch: double = 1.0, minimum_distance: double = 1.0, maximum_distance: double = 30.0, bus: int = 0)`
- `rune AudioCommand` — campos: `payload: AudioPayload`; constructor `AudioCommand(payload: AudioPayload = …)`
- `rune AudioFrame` — campos: `commands: vector<AudioCommand>`; constructor `AudioFrame()`

### Omens

- `omen AudioPayload` — NoopCommand; PlaySoundCommand(SoundPlayCommand); PlayMusicCommand(MusicPlayCommand); CrossfadeMusicCommand(MusicCrossfadeCommand); StopSoundCommand(SoundStopCommand); StopMusicCommand(MusicStopCommand); PauseCommand(PauseAudioCommand); BusVolumeChangeCommand(BusVolumeCommand); ListenerUpdateCommand(ListenerCommand); PlaySpatialSoundCommand(SpatialSoundPlayCommand)

### Métodos (enchantings)

- `enchanting AudioCommand` — `as_play_sound() -> SoundPlayCommand?`, `as_play_music() -> MusicPlayCommand?`, `as_crossfade_music() -> MusicCrossfadeCommand?`, `as_stop_sound() -> SoundStopCommand?`, `as_stop_music() -> MusicStopCommand?`, `as_pause() -> PauseAudioCommand?`, `as_bus_volume() -> BusVolumeCommand?`, `as_listener() -> ListenerCommand?`, `as_play_spatial_sound() -> SpatialSoundPlayCommand?`
- `enchanting AudioFrame` — `length() -> size_t`, `is_empty() -> bool`, `command_at(index: size_t) -> AudioCommand?`, `mut clear() -> void`, `mut play_sound(sound: SoundHandle, volume: double = 1.0, pitch: double = 1.0, pan: double = 0.0, bus: int = 0, loop: bool = false) -> void`, `mut play_music(music: MusicHandle, volume: double = 1.0, fade_in_seconds: double = 0.0, loop: bool = true) -> void`, `mut crossfade_music(music: MusicHandle, volume: double = 1.0, incoming_fade_seconds: double = 1.0, outgoing_fade_seconds: double = 1.0, loop: bool = true) -> void`, `mut stop_sound(sound: SoundHandle, fade_out_seconds: double = 0.0) -> void`, `mut stop_music(fade_out_seconds: double = 0.0) -> void`, `mut set_paused(paused: bool) -> void`, `mut set_bus_volume(bus: int, volume: double, fade_seconds: double = 0.0) -> void`, `mut set_listener(position: Vector3, forward: Vector3, up: Vector3 = …) -> void`, `mut play_spatial_sound(sound: SoundHandle, position: Vector3, volume: double = 1.0, pitch: double = 1.0, minimum_distance: double = 1.0, maximum_distance: double = 30.0, bus: int = 0) -> void`

## `src/diagnostics.pengu`

Application-held diagnostic counters. Diagnostics is a plain value stored by the application or a scene. It records observable counts without printing, logging or touching global state, so runs remain deterministic and testable.

Realm: `orquium`.

### Runes

- `rune Diagnostics` — campos: `stale_command_count: int64_t`, `processed_command_count: int64_t`, `discarded_fixed_seconds: double`, `maximum_step_hit_count: int64_t`, `queue_high_water_count: int64_t`, `asset_error_count: int64_t`, `validation_failure_count: int64_t`, `transition_count: int64_t`, `published_event_count: int64_t`; constructor `Diagnostics()`

### Métodos (enchantings)

- `enchanting Diagnostics` — `stale_commands() -> int64_t`, `processed_commands() -> int64_t`, `discarded_seconds() -> double`, `maximum_step_hits() -> int64_t`, `queue_high_water() -> int64_t`, `asset_errors() -> int64_t`, `validation_failures() -> int64_t`, `transitions() -> int64_t`, `published_events() -> int64_t`, `mut record_stale_command() -> void`, `mut record_processed_commands(count: int64_t) -> void`, `mut record_discarded_seconds(seconds: double) -> void`, `mut record_maximum_step_hit() -> void`, `mut record_queue_length(length: size_t) -> void`, `mut record_asset_error() -> void`, `mut record_validation_failure() -> void`, `mut record_transition() -> void`, `mut record_published_events(count: size_t) -> void`, `mut record_frame_timing(timing: FrameTiming, maximum_step_count: int) -> void`, `mut reset() -> void`

## `src/draw.pengu`

Backend-neutral ordered draw commands. Gameplay and UI code append values to DrawList. Hosts execute commands in order and read typed payloads through accessor methods on DrawCommand. Commands contain only values and asset handles: no backend objects, raw pointers, callbacks or references. Cross-realm consumers cannot match library-defined omens, so DrawCommand is a wrapper rune with a private payload omen and public typed accessors (as_sprite, as_text and so on). DrawList push methods construct commands.

Realm: `orquium`.

### Constantes y estado

- const blend_mode_alpha: BlendMode
- const blend_mode_additive: BlendMode
- const blend_mode_multiply: BlendMode
- const blend_mode_none: BlendMode

### Runes

- `rune BlendMode` — campos: `mode_code: int`; constructor `BlendMode(mode_code: int = 0)`
- `rune SpriteDrawCommand` — campos: `texture: TextureHandle`, `source_rectangle: Rectangle?`, `destination_rectangle: Rectangle`, `tint: Color`; constructor `SpriteDrawCommand(texture: TextureHandle = …, source_rectangle: Rectangle? = …, destination_rectangle: Rectangle = …, tint: Color = …)`
- `rune RectangleDrawCommand` — campos: `rectangle: Rectangle`, `color: Color`, `filled: bool`, `corner_radius: double`, `outline_thickness: double`; constructor `RectangleDrawCommand(rectangle: Rectangle = …, color: Color = …, filled: bool = true, corner_radius: double = 0.0, outline_thickness: double = 1.0)`
- `rune CircleDrawCommand` — campos: `center: Vector2`, `radius: double`, `color: Color`, `filled: bool`, `outline_thickness: double`; constructor `CircleDrawCommand(center: Vector2 = …, radius: double = 0.0, color: Color = …, filled: bool = true, outline_thickness: double = 1.0)`
- `rune LineDrawCommand` — campos: `start: Vector2`, `end: Vector2`, `color: Color`, `thickness: double`; constructor `LineDrawCommand(start: Vector2 = …, end: Vector2 = …, color: Color = …, thickness: double = 1.0)`
- `rune TextDrawCommand` — campos: `font: FontHandle`, `text: string`, `position: Vector2`, `font_size: double`, `color: Color`; constructor `TextDrawCommand(font: FontHandle = …, text: string = "", position: Vector2 = …, font_size: double = 16.0, color: Color = …)`
- `rune View2DDrawCommand` — campos: `camera: Camera2D`; constructor `View2DDrawCommand(camera: Camera2D = …)`
- `rune ScissorDrawCommand` — campos: `rectangle: Rectangle`; constructor `ScissorDrawCommand(rectangle: Rectangle = …)`
- `rune RenderTargetDrawCommand` — campos: `target: RenderTargetHandle`; constructor `RenderTargetDrawCommand(target: RenderTargetHandle = …)`
- `rune ClearDrawCommand` — campos: `color: Color`; constructor `ClearDrawCommand(color: Color = …)`
- `rune BlendModeDrawCommand` — campos: `mode: BlendMode`; constructor `BlendModeDrawCommand(mode: BlendMode = …)`
- `rune View3DDrawCommand` — campos: `camera: Camera3D`, `viewport: Rectangle?`; constructor `View3DDrawCommand(camera: Camera3D = …, viewport: Rectangle? = …)`
- `rune MeshDrawCommand` — campos: `mesh: MeshHandle`, `material: MaterialHandle`, `transform: Transform3D`; constructor `MeshDrawCommand(mesh: MeshHandle = …, material: MaterialHandle = …, transform: Transform3D = …)`
- `rune InstancedMeshDrawCommand` — campos: `mesh: MeshHandle`, `material: MaterialHandle`, `transforms: vector<Transform3D>`; constructor `InstancedMeshDrawCommand(mesh: MeshHandle = …, material: MaterialHandle = …, transforms: vector<Transform3D> = …)`
- `rune DirectionalLightDrawCommand` — campos: `direction: Vector3`, `color: Color`, `intensity: double`; constructor `DirectionalLightDrawCommand(direction: Vector3 = …, color: Color = …, intensity: double = 1.0)`
- `rune PointLightDrawCommand` — campos: `position: Vector3`, `color: Color`, `intensity: double`, `range: double`; constructor `PointLightDrawCommand(position: Vector3 = …, color: Color = …, intensity: double = 1.0, range: double = 10.0)`
- `rune SpotLightDrawCommand` — campos: `position: Vector3`, `direction: Vector3`, `color: Color`, `intensity: double`, `range: double`, `inner_angle_radians: double`, `outer_angle_radians: double`; constructor `SpotLightDrawCommand(position: Vector3 = …, direction: Vector3 = …, color: Color = …, intensity: double = 1.0, range: double = 10.0, inner_angle_radians: double = 0.3, outer_angle_radians: double = 0.6)`
- `rune DrawCommand` — campos: `payload: DrawPayload`; constructor `DrawCommand(payload: DrawPayload = …)`
- `rune DrawEntry` — campos: `command: DrawCommand`, `layer: int`, `depth: double`, `has_sort_entity: bool`, `entity_world: int`, `entity_slot: size_t`, `entity_generation: size_t`, `sequence: int64_t`; constructor `DrawEntry(command: DrawCommand = …, layer: int = 0, depth: double = 0.0, has_sort_entity: bool = false, entity_world: int = 0, entity_slot: size_t = …, entity_generation: size_t = …, sequence: int64_t = …)`
- `rune DrawList` — campos: `entries: vector<DrawEntry>`, `next_sequence: int64_t`; constructor `DrawList()`

### Omens

- `omen DrawPayload` — SpriteCommand(SpriteDrawCommand); RectangleCommand(RectangleDrawCommand); CircleCommand(CircleDrawCommand); LineCommand(LineDrawCommand); TextCommand(TextDrawCommand); View2DCommand(View2DDrawCommand); EndViewCommand; ScissorCommand(ScissorDrawCommand); ClearScissorCommand; RenderTargetCommand(RenderTargetDrawCommand); EndRenderTargetCommand; ClearCommand(ClearDrawCommand); BlendModeCommand(BlendModeDrawCommand); View3DCommand(View3DDrawCommand); MeshCommand(MeshDrawCommand); InstancedMeshCommand(InstancedMeshDrawCommand); DirectionalLightCommand(DirectionalLightDrawCommand); PointLightCommand(PointLightDrawCommand); SpotLightCommand(SpotLightDrawCommand); ClearDepthCommand

### Métodos (enchantings)

- `enchanting BlendMode` — `code() -> int`, `is_alpha() -> bool`, `is_additive() -> bool`, `is_multiply() -> bool`, `is_none() -> bool`
- `enchanting DrawCommand` — `as_sprite() -> SpriteDrawCommand?`, `as_rectangle() -> RectangleDrawCommand?`, `as_circle() -> CircleDrawCommand?`, `as_line() -> LineDrawCommand?`, `as_text() -> TextDrawCommand?`, `as_view_2d() -> View2DDrawCommand?`, `as_scissor() -> ScissorDrawCommand?`, `as_render_target() -> RenderTargetDrawCommand?`, `as_clear() -> ClearDrawCommand?`, `as_blend_mode() -> BlendModeDrawCommand?`, `as_view_3d() -> View3DDrawCommand?`, `as_mesh() -> MeshDrawCommand?`, `as_instanced_mesh() -> InstancedMeshDrawCommand?`, `as_directional_light() -> DirectionalLightDrawCommand?`, `as_point_light() -> PointLightDrawCommand?`, `as_spot_light() -> SpotLightDrawCommand?`, `is_end_view() -> bool`, `is_clear_scissor() -> bool`, `is_end_render_target() -> bool`, `is_clear_depth() -> bool`
- `enchanting DrawEntry` — `comes_before(other: DrawEntry) -> bool`
- `enchanting DrawList` — `length() -> size_t`, `is_empty() -> bool`, `command_at(index: size_t) -> DrawCommand?`, `layer_at(index: size_t) -> int?`, `depth_at(index: size_t) -> double?`, `sequence_at(index: size_t) -> int64_t?`, `has_sort_entity_at(index: size_t) -> bool?`, `sort_entity_world_at(index: size_t) -> int?`, `sort_entity_slot_at(index: size_t) -> size_t?`, `sort_entity_generation_at(index: size_t) -> size_t?`, `mut clear() -> void`, `mut sort_commands() -> void`, `mut push_view_2d(camera: Camera2D, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_end_view(layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_scissor(rectangle: Rectangle, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_clear_scissor(layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_render_target(target: RenderTargetHandle, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_end_render_target(layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_clear(color: Color, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_blend_mode(mode: BlendMode, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_sprite(texture: TextureHandle, destination: Rectangle, source: Rectangle? = …, tint: Color = …, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_rectangle(rectangle: Rectangle, color: Color, filled: bool = true, corner_radius: double = 0.0, outline_thickness: double = 1.0, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_circle(center: Vector2, radius: double, color: Color, filled: bool = true, outline_thickness: double = 1.0, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_line(start: Vector2, end: Vector2, color: Color, thickness: double = 1.0, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_text(font: FontHandle, text: string, position: Vector2, font_size: double, color: Color, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_view_3d(camera: Camera3D, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_view_3d_with_viewport(camera: Camera3D, viewport: Rectangle, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_mesh(mesh: MeshHandle, material: MaterialHandle, transform: Transform3D, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_instanced_mesh(mesh: MeshHandle, material: MaterialHandle, transforms: vector<Transform3D>, layer: int = 0, depth: double = 0.0, sort_entity: EntityId? = …) -> void`, `mut push_directional_light(direction: Vector3, color: Color, intensity: double, layer: int = 0, depth: double = 0.0) -> void`, `mut push_point_light(position: Vector3, color: Color, intensity: double, range: double, layer: int = 0, depth: double = 0.0) -> void`, `mut push_spot_light(position: Vector3, direction: Vector3, color: Color, intensity: double, range: double, inner_angle_radians: double, outer_angle_radians: double, layer: int = 0, depth: double = 0.0) -> void`, `mut push_clear_depth(layer: int = 0, depth: double = 0.0) -> void`, `mut push_command(command: DrawCommand, layer: int, depth: double, sort_entity: EntityId?) -> void`

## `src/flow.pengu`

Core deferred communication primitives: FIFO command queue and event log. Queue<T> stores deferred values for explicit draining. EventLog<T> separates pending events from the visible batch published to readers. Neither module knows about scenes, backend types or unsafe storage. Both are default-constructible fields with an empty valid state.

Realm: `orquium`.

### Runes

- `rune Queue<T>` — campos: `elements: vector<T>`, `head_index: size_t`; constructor `Queue()`
- `rune EventLog<T>` — campos: `visible_items: vector<T>`, `pending_items: vector<T>`; constructor `EventLog()`

### Métodos (enchantings)

- `enchanting Queue<T>` — `length() -> size_t`, `is_empty() -> bool`, `mut push(value: T) -> void`, `mut pop() -> T?`, `mut clear() -> void`, `mut compact() -> void`, `mut compact_if_needed() -> void`
- `enchanting EventLog<T>` — `mut emit(event: T) -> void`, `mut publish() -> void`, `visible_count() -> size_t`, `pending_count() -> size_t`, `visible_at(index: size_t) -> T?`, `mut clear_visible() -> void`, `mut clear() -> void`

## `src/frame.pengu`

Per-frame neutral output and host capability data. FrameOutput collects everything a host needs to execute one frame: ordered draw commands, audio commands, asset load/release requests, host requests and lightweight diagnostics. It contains no platform types and does not perform I/O. HostCapabilities is plain data declared by the host.

Realm: `orquium`.

### Runes

- `rune HostRequest` — campos: `payload: HostRequestPayload`; constructor `HostRequest(payload: HostRequestPayload = …)`
- `rune HostCapabilities` — campos: `maximum_voices: int`, `maximum_lights: int`, `maximum_texture_size: int`, `render_targets_supported: bool`, `spatial_audio_supported: bool`, `instancing_supported: bool`; constructor `HostCapabilities(maximum_voices: int = 32, maximum_lights: int = 8, maximum_texture_size: int = 4096, render_targets_supported: bool = false, spatial_audio_supported: bool = false, instancing_supported: bool = false)`
- `rune FrameDiagnostics` — campos: `skipped_draw_command_count: int`, `skipped_audio_command_count: int`, `stale_asset_event_count: int`, `ui_modal_active: bool`; constructor `FrameDiagnostics(skipped_draw_command_count: int = 0, skipped_audio_command_count: int = 0, stale_asset_event_count: int = 0, ui_modal_active: bool = false)`
- `rune FrameOutput` — campos: `draw_commands: DrawList`, `audio_commands: AudioFrame`, `asset_requests: vector<AssetRequest>`, `asset_releases: vector<AssetRelease>`, `host_requests: vector<HostRequest>`, `diagnostics: FrameDiagnostics`, `capabilities: HostCapabilities`; constructor `FrameOutput()`

### Omens

- `omen HostRequestPayload` — NoopRequest; QuitCommand; CursorRequestCommand(CursorRequest)

### Métodos (enchantings)

- `enchanting HostRequest` — `is_quit() -> bool`, `as_cursor_request() -> CursorRequest?`
- `enchanting FrameDiagnostics` — `mut clear() -> void`
- `enchanting FrameOutput` — `mut add_asset_request(request: AssetRequest) -> void`, `mut add_asset_release(release: AssetRelease) -> void`, `mut add_host_request(request: HostRequest) -> void`, `mut request_quit() -> void`, `mut request_cursor(request: CursorRequest) -> void`, `mut clear_frame() -> void`

## `src/input.pengu`

Backend-neutral input snapshots, action mapping and UI-aware input gating. The host samples the platform once per frame into an InputSnapshot. Input values are small opaque numeric codes with query methods; consumers never need to match a library-defined omen. InputMap maps physical bindings to small action identifiers. InputGate removes input claimed by UI and latches edges across frames with zero fixed steps so the first fixed step receives all press/release transitions exactly once. No backend types, global state or wall-clock queries live here.

Realm: `orquium`.

### Constantes y estado

- const key_a: Key
- const key_d: Key
- const key_s: Key
- const key_w: Key
- const key_space: Key
- const key_enter: Key
- const key_escape: Key
- const key_left: Key
- const key_right: Key
- const key_up: Key
- const key_down: Key
- const key_backspace: Key
- const key_tab: Key
- const pointer_button_left: PointerButton
- const pointer_button_right: PointerButton
- const pointer_button_middle: PointerButton
- const gamepad_button_a: GamepadButton
- const gamepad_button_b: GamepadButton
- const gamepad_button_x: GamepadButton
- const gamepad_button_y: GamepadButton
- const gamepad_button_start: GamepadButton
- const gamepad_axis_left_x: GamepadAxis
- const gamepad_axis_left_y: GamepadAxis
- const gamepad_axis_right_x: GamepadAxis
- const gamepad_axis_right_y: GamepadAxis

### Runes

- `rune Key` — campos: `key_code: int`; constructor `Key(key_code: int = 0)`
- `rune PointerButton` — campos: `button_code: int`; constructor `PointerButton(button_code: int = 0)`
- `rune GamepadButton` — campos: `button_code: int`; constructor `GamepadButton(button_code: int = 0)`
- `rune GamepadAxis` — campos: `axis_code: int`; constructor `GamepadAxis(axis_code: int = 0)`
- `rune ActionId` — campos: `action_code: int`; constructor `ActionId(action_code: int = 0)`
- `rune TouchContact` — campos: `identifier: int`, `position: Vector2`, `delta: Vector2`, `pressure: double`; constructor `TouchContact(identifier: int = 0, position: Vector2 = …, delta: Vector2 = …, pressure: double = 1.0)`
- `rune GamepadState` — campos: `connected_flag: bool`, `button_codes_down: vector<int>`, `button_codes_pressed: vector<int>`, `button_codes_released: vector<int>`, `axis_values: vector<double>`; constructor `GamepadState()`
- `rune InputSnapshot` — campos: `key_codes_down: vector<int>`, `key_codes_pressed: vector<int>`, `key_codes_released: vector<int>`, `pointer_location: Vector2`, `pointer_motion: Vector2`, `pointer_button_codes_down: vector<int>`, `pointer_button_codes_pressed: vector<int>`, `pointer_button_codes_released: vector<int>`, `wheel_motion: Vector2`, `touch_contacts: vector<TouchContact>`, `text_characters: string`, `has_focus: bool`, `viewport_width_pixels: int`, `viewport_height_pixels: int`, `device_pixel_scale: double`, `gamepad_states: vector<GamepadState>`; constructor `InputSnapshot()`
- `rune KeyBinding` — campos: `action: ActionId`, `key: Key`; constructor `KeyBinding(action: ActionId = …, key: Key = …)`
- `rune PointerButtonBinding` — campos: `action: ActionId`, `button: PointerButton`; constructor `PointerButtonBinding(action: ActionId = …, button: PointerButton = …)`
- `rune GamepadButtonBinding` — campos: `gamepad_index: int`, `action: ActionId`, `button: GamepadButton`; constructor `GamepadButtonBinding(gamepad_index: int = 0, action: ActionId = …, button: GamepadButton = …)`
- `rune GamepadAxisBinding` — campos: `gamepad_index: int`, `action: ActionId`, `axis: GamepadAxis`, `dead_zone: double`, `direction: double`; constructor `GamepadAxisBinding(gamepad_index: int = 0, action: ActionId = …, axis: GamepadAxis = …, dead_zone: double = 0.15, direction: double = 1.0)`
- `rune InputMap` — campos: `key_bindings: vector<KeyBinding>`, `pointer_button_bindings: vector<PointerButtonBinding>`, `gamepad_button_bindings: vector<GamepadButtonBinding>`, `gamepad_axis_bindings: vector<GamepadAxisBinding>`; constructor `InputMap()`
- `rune InputGate` — campos: `current_raw: InputSnapshot`, `current_claims: UiClaims`, `modal_override_active: bool`, `current_gameplay: InputSnapshot`, `latched_key_presses: vector<int>`, `latched_key_releases: vector<int>`, `latched_pointer_presses: vector<int>`, `latched_pointer_releases: vector<int>`, `latched_gamepad_presses: vector<int>`, `latched_gamepad_releases: vector<int>`, `latched_text: string`, `latched_wheel: Vector2`, `latched_pointer_movement: Vector2`, `suppressed_pointer_buttons: vector<int>`; constructor `InputGate()`

### Métodos (enchantings)

- `enchanting Key` — `code() -> int`, `equals(other: Key) -> bool`
- `enchanting PointerButton` — `code() -> int`, `equals(other: PointerButton) -> bool`
- `enchanting GamepadButton` — `code() -> int`, `equals(other: GamepadButton) -> bool`
- `enchanting GamepadAxis` — `code() -> int`, `equals(other: GamepadAxis) -> bool`
- `enchanting ActionId` — `code() -> int`, `equals(other: ActionId) -> bool`
- `enchanting GamepadState` — `mut set_connected(connected: bool) -> void`, `is_connected() -> bool`, `mut set_button(button: GamepadButton, down: bool) -> void`, `mut set_axis(axis: GamepadAxis, value: double) -> void`, `is_button_down(button: GamepadButton) -> bool`, `was_button_pressed(button: GamepadButton) -> bool`, `was_button_released(button: GamepadButton) -> bool`, `axis_value(axis: GamepadAxis) -> double`, `button_down_count() -> size_t`, `button_down_at(index: size_t) -> GamepadButton?`, `button_pressed_count() -> size_t`, `button_pressed_at(index: size_t) -> GamepadButton?`, `button_released_count() -> size_t`, `button_released_at(index: size_t) -> GamepadButton?`, `mut add_button_pressed_edge(button: GamepadButton) -> void`, `mut add_button_released_edge(button: GamepadButton) -> void`, `mut clear_frame_edges() -> void`, `mut clear_held_state() -> void`
- `enchanting InputSnapshot` — `mut clear_frame_edges() -> void`, `mut set_key_down(key: Key, down: bool) -> void`, `mut add_key_pressed_edge(key: Key) -> void`, `mut add_key_released_edge(key: Key) -> void`, `mut set_key(key: Key, down: bool) -> void`, `is_key_down(key: Key) -> bool`, `was_key_pressed(key: Key) -> bool`, `was_key_released(key: Key) -> bool`, `key_down_count() -> size_t`, `key_down_at(index: size_t) -> Key?`, `key_pressed_count() -> size_t`, `key_pressed_at(index: size_t) -> Key?`, `key_released_count() -> size_t`, `key_released_at(index: size_t) -> Key?`, `mut set_pointer_position(position: Vector2) -> void`, `mut set_pointer_delta(delta: Vector2) -> void`, `mut set_pointer_button_down(button: PointerButton, down: bool) -> void`, `mut add_pointer_button_pressed_edge(button: PointerButton) -> void`, `mut add_pointer_button_released_edge(button: PointerButton) -> void`, `mut set_pointer_button(button: PointerButton, down: bool) -> void`, `is_pointer_button_down(button: PointerButton) -> bool`, `was_pointer_button_pressed(button: PointerButton) -> bool`, `was_pointer_button_released(button: PointerButton) -> bool`, `pointer_button_down_count() -> size_t`, `pointer_button_down_at(index: size_t) -> PointerButton?`, `pointer_button_pressed_count() -> size_t`, `pointer_button_pressed_at(index: size_t) -> PointerButton?`, `pointer_button_released_count() -> size_t`, `pointer_button_released_at(index: size_t) -> PointerButton?`, `pointer_position() -> Vector2`, `pointer_delta() -> Vector2`, `mut set_wheel_delta(wheel_delta: Vector2) -> void`, `mut add_wheel_delta(wheel_delta: Vector2) -> void`, `wheel_delta() -> Vector2`, `mut add_touch(contact: TouchContact) -> void`, `mut clear_touches() -> void`, `touch_count() -> size_t`, `touch_at(index: size_t) -> TouchContact?`, `mut set_text_input(text: string) -> void`, `text_input() -> string`, `mut set_focus(focused: bool) -> void`, `is_focused() -> bool`, `mut set_viewport(width_pixels: int, height_pixels: int) -> void`, `viewport_width() -> int`, `viewport_height() -> int`, `mut set_device_pixel_ratio(ratio: double) -> void`, `device_pixel_ratio() -> double`, `gamepad_count() -> size_t`, `gamepad_at(index: int) -> GamepadState?`, `mut set_gamepad(index: int, state: GamepadState) -> void`, `mut set_gamepad_connected(index: int, connected: bool) -> void`, `mut set_gamepad_button(index: int, button: GamepadButton, down: bool) -> void`, `mut set_gamepad_axis(index: int, axis: GamepadAxis, value: double) -> void`, `mut add_gamepad_button_pressed_edge(index: int, button: GamepadButton) -> void`, `mut add_gamepad_button_released_edge(index: int, button: GamepadButton) -> void`, `is_gamepad_connected(index: int) -> bool`, `is_gamepad_button_down(index: int, button: GamepadButton) -> bool`, `was_gamepad_button_pressed(index: int, button: GamepadButton) -> bool`, `was_gamepad_button_released(index: int, button: GamepadButton) -> bool`, `gamepad_axis_value(index: int, axis: GamepadAxis) -> double`, `mut copy_held_state_from(other: InputSnapshot) -> void`
- `enchanting InputMap` — `mut bind_key(action: ActionId, key: Key) -> void`, `mut bind_pointer_button(action: ActionId, button: PointerButton) -> void`, `mut bind_gamepad_button(gamepad_index: int, action: ActionId, button: GamepadButton) -> void`, `mut bind_gamepad_axis(gamepad_index: int, action: ActionId, axis: GamepadAxis, dead_zone: double = 0.15, direction: double = 1.0) -> bool`, `mut clear_bindings() -> void`, `is_action_down(action: ActionId, snapshot: InputSnapshot) -> bool`, `was_action_pressed(action: ActionId, snapshot: InputSnapshot) -> bool`, `was_action_released(action: ActionId, snapshot: InputSnapshot) -> bool`, `action_axis(action: ActionId, snapshot: InputSnapshot) -> double`
- `enchanting InputGate` — `mut begin_frame(raw_snapshot: InputSnapshot, claims: UiClaims, modal_override: bool) -> void`, `gameplay_input() -> InputSnapshot`, `ui_input() -> InputSnapshot`, `mut fixed_step_input(step_index: int) -> InputSnapshot`, `mut reset_latches() -> void`, `mut latch_from(snapshot: InputSnapshot) -> void`

## `src/lib.pengu`

Orquium public entry point. Orquium is a pure PenguScript library for explicit, data-oriented game and application code. The v1 core owns deterministic data primitives and backend-neutral frame contracts. Backends live in separate adapter packages and never become dependencies of this module. Importing this entry point loads and exposes the public core modules in the shared `orquium` realm: storage primitives in src/storage.pengu (EntityId, EntityRegistry, Pool<T>), flow primitives in src/flow.pengu (Queue<T>, EventLog<T>), math values in src/math.pengu, fixed-step timing in src/time.pengu, input and UI claims in src/input.pengu and src/ui.pengu, assets, draw, audio and frame contracts in their own modules.

Realm: `orquium`.

### Funciones

- identity() -> string

## `src/limits.pengu`

Internal tuning constants shared by pure core modules. These constants live in a separate realm because PenguScript cannot call same-realm constants from rune methods without a C++ code-generation issue; see docs/LANGUAGE_NOTES.md. They are not gameplay configuration.

Realm: `orquium_limits`.

### Constantes y estado

- const queue_compaction_minimum_count: size_t
- const default_fixed_step_seconds: double
- const default_maximum_frame_delta_seconds: double
- const default_maximum_fixed_steps: int
- const rng_modulus: int64_t
- const rng_multiplier: int64_t
- const rng_default_state: int64_t
- const rng_fork_multiplier: int64_t

## `src/math.pengu`

Backend-neutral 2D and 3D math values. Conventions: - Right-handed world space; +X right, +Y up, -Z forward for cameras. - Rotations and field-of-view angles are in radians. - Colors use red/green/blue/alpha components in the 0..1 range. - Matrix4 is stored column-major (column * 4 + row) and multiplies column vectors. Default construction is the identity matrix. - All values are plain data with no backend types or global state.

Realm: `orquium`.

### Funciones

- matrix4_translation(x: double, y: double, z: double) -> Matrix4
- matrix4_scale(x: double, y: double, z: double) -> Matrix4
- matrix4_rotation_x(angle_radians: double) -> Matrix4
- matrix4_rotation_y(angle_radians: double) -> Matrix4
- matrix4_rotation_z(angle_radians: double) -> Matrix4
- matrix4_perspective(field_of_view_radians: double, aspect_ratio: double, near_plane: double, far_plane: double) -> Matrix4
- matrix4_orthographic(left: double, right: double, bottom: double, top: double, near_plane: double, far_plane: double) -> Matrix4
- matrix4_look_at(eye: Vector3, target: Vector3, up: Vector3) -> Matrix4
- quaternion_from_axis_angle(axis: Vector3, angle_radians: double) -> Quaternion

### Runes

- `rune Vector2` — campos: `x: double`, `y: double`; constructor `Vector2(x: double = 0.0, y: double = 0.0)`
- `rune Vector3` — campos: `x: double`, `y: double`, `z: double`; constructor `Vector3(x: double = 0.0, y: double = 0.0, z: double = 0.0)`
- `rune Vector4` — campos: `x: double`, `y: double`, `z: double`, `w: double`; constructor `Vector4(x: double = 0.0, y: double = 0.0, z: double = 0.0, w: double = 0.0)`
- `rune Rectangle` — campos: `x: double`, `y: double`, `width: double`, `height: double`; constructor `Rectangle(x: double = 0.0, y: double = 0.0, width: double = 0.0, height: double = 0.0)`
- `rune Color` — campos: `red: double`, `green: double`, `blue: double`, `alpha: double`; constructor `Color(red: double = 1.0, green: double = 1.0, blue: double = 1.0, alpha: double = 1.0)`
- `rune Matrix4` — campos: `entries: vector<double>`; constructor `Matrix4(entries: vector<double> = …)`
- `rune Quaternion` — campos: `x: double`, `y: double`, `z: double`, `w: double`; constructor `Quaternion(x: double = 0.0, y: double = 0.0, z: double = 0.0, w: double = 1.0)`
- `rune Transform2D` — campos: `position: Vector2`, `rotation_radians: double`, `scale: Vector2`; constructor `Transform2D(position: Vector2 = …, rotation_radians: double = 0.0, scale: Vector2 = …)`
- `rune Transform3D` — campos: `position: Vector3`, `rotation: Quaternion`, `scale: Vector3`; constructor `Transform3D(position: Vector3 = …, rotation: Quaternion = …, scale: Vector3 = …)`
- `rune Camera2D` — campos: `target: Vector2`, `offset: Vector2`, `rotation_radians: double`, `zoom: double`; constructor `Camera2D(target: Vector2 = …, offset: Vector2 = …, rotation_radians: double = 0.0, zoom: double = 1.0)`
- `rune Camera3D` — campos: `position: Vector3`, `target: Vector3`, `up: Vector3`, `field_of_view_radians: double`, `near_plane: double`, `far_plane: double`; constructor `Camera3D(position: Vector3 = …, target: Vector3 = …, up: Vector3 = …, field_of_view_radians: double = 1.0471975511965976, near_plane: double = 0.1, far_plane: double = 1000.0)`

### Métodos (enchantings)

- `enchanting Vector2` — `added(other: Vector2) -> Vector2`, `subtracted(other: Vector2) -> Vector2`, `scaled(factor: double) -> Vector2`, `negated() -> Vector2`, `length_squared() -> double`, `length() -> double`, `normalized() -> Vector2`, `dot(other: Vector2) -> double`, `distance_to(other: Vector2) -> double`, `lerped(other: Vector2, amount: double) -> Vector2`
- `enchanting Vector3` — `added(other: Vector3) -> Vector3`, `subtracted(other: Vector3) -> Vector3`, `scaled(factor: double) -> Vector3`, `multiplied(other: Vector3) -> Vector3`, `negated() -> Vector3`, `length_squared() -> double`, `length() -> double`, `normalized() -> Vector3`, `dot(other: Vector3) -> double`, `cross(other: Vector3) -> Vector3`, `distance_to(other: Vector3) -> double`, `lerped(other: Vector3, amount: double) -> Vector3`
- `enchanting Vector4` — `added(other: Vector4) -> Vector4`, `subtracted(other: Vector4) -> Vector4`, `scaled(factor: double) -> Vector4`
- `enchanting Rectangle` — `right() -> double`, `bottom() -> double`, `contains(point: Vector2) -> bool`, `intersects(other: Rectangle) -> bool`, `inset(amount: double) -> Rectangle`
- `enchanting Color` — `clamped() -> Color`, `with_alpha(alpha: double) -> Color`
- `enchanting Matrix4` — `element(row: int, column: int) -> double`, `multiplied(other: Matrix4) -> Matrix4`, `transformed_direction(direction: Vector3) -> Vector3`, `transformed_point(point: Vector3) -> Vector3`, `transposed() -> Matrix4`
- `enchanting Quaternion` — `normalized() -> Quaternion`, `conjugate() -> Quaternion`, `multiplied(other: Quaternion) -> Quaternion`, `rotated_vector(vector: Vector3) -> Vector3`
- `enchanting Transform2D` — `transformed_point(point: Vector2) -> Vector2`, `transformed_direction(direction: Vector2) -> Vector2`
- `enchanting Transform3D` — `transformed_point(point: Vector3) -> Vector3`, `transformed_direction(direction: Vector3) -> Vector3`, `matrix() -> Matrix4`
- `enchanting Camera2D` — `world_to_screen(world_position: Vector2) -> Vector2`, `screen_to_world(screen_position: Vector2) -> Vector2`
- `enchanting Camera3D` — `view_matrix() -> Matrix4`, `projection_matrix(aspect_ratio: double) -> Matrix4`, `view_projection_matrix(aspect_ratio: double) -> Matrix4`

## `src/render3d.pengu`

Portable 3D material, capability and ordering contracts. This module defines data that stays independent from any graphics backend: portable material tiers and parameters, explicit capability declarations, and deterministic opaque/transparent ordering helpers. Host adapters read MaterialLibrary values and execute supported commands; unsupported material tiers or limits are reported through diagnostics instead of silently pretending full portability.

Realm: `orquium`.

### Constantes y estado

- const material_tier_unlit: MaterialTier
- const material_tier_lit_basic: MaterialTier
- const render_3d_pass_opaque: Render3DPass
- const render_3d_pass_transparent: Render3DPass

### Funciones

- render_3d_pass_for(properties: MaterialProperties) -> Render3DPass
- submission_properties(submission: Render3DSubmission, materials: MaterialLibrary) -> MaterialProperties
- render_3d_submission_comes_before(first: Render3DSubmission, second: Render3DSubmission, materials: MaterialLibrary) -> bool
- sort_render_3d_submissions(mut submissions: vector<Render3DSubmission>, materials: MaterialLibrary) -> void

### Runes

- `rune MaterialTier` — campos: `tier_code: int`; constructor `MaterialTier(tier_code: int = 0)`
- `rune MaterialProperties` — campos: `tier: MaterialTier`, `albedo: Color`, `emissive_color: Color`, `metallic: double`, `roughness: double`, `opacity: double`, `double_sided: bool`, `depth_write: bool`, `texture: TextureHandle`, `shader: ShaderHandle`; constructor `MaterialProperties(tier: MaterialTier = …, albedo: Color = …, emissive_color: Color = …, metallic: double = 0.0, roughness: double = 0.5, opacity: double = 1.0, double_sided: bool = false, depth_write: bool = true, texture: TextureHandle = …, shader: ShaderHandle = …)`
- `rune MaterialLibrary` — campos: `entries: map<int64_t, MaterialProperties>`; constructor `MaterialLibrary()`
- `rune Render3DCapabilities` — campos: `maximum_lights: int`, `maximum_instances: int`, `supported_tier_mask: int`, `instancing_supported: bool`, `custom_shaders_supported: bool`, `shadow_supported: bool`, `viewport_supported: bool`, `render_targets_supported: bool`, `material_texture_supported: bool`, `material_emissive_supported: bool`, `double_sided_supported: bool`, `depth_clear_supported: bool`; constructor `Render3DCapabilities(maximum_lights: int = 0, maximum_instances: int = 0, supported_tier_mask: int = 0, instancing_supported: bool = false, custom_shaders_supported: bool = false, shadow_supported: bool = false, viewport_supported: bool = false, render_targets_supported: bool = false, material_texture_supported: bool = false, material_emissive_supported: bool = false, double_sided_supported: bool = false, depth_clear_supported: bool = false)`
- `rune Render3DPass` — campos: `pass_code: int`; constructor `Render3DPass(pass_code: int = 0)`
- `rune Render3DSubmission` — campos: `mesh: MeshHandle`, `material: MaterialHandle`, `transform: Transform3D`, `layer: int`, `depth: double`, `has_sort_entity: bool`, `entity_world: int`, `entity_slot: size_t`, `entity_generation: size_t`, `sequence: int64_t`; constructor `Render3DSubmission(mesh: MeshHandle = …, material: MaterialHandle = …, transform: Transform3D = …, layer: int = 0, depth: double = 0.0, has_sort_entity: bool = false, entity_world: int = 0, entity_slot: size_t = …, entity_generation: size_t = …, sequence: int64_t = …)`

### Métodos (enchantings)

- `enchanting MaterialTier` — `code() -> int`, `is_valid() -> bool`, `is_unlit() -> bool`, `is_lit_basic() -> bool`
- `enchanting MaterialProperties` — `is_transparent() -> bool`, `has_texture() -> bool`, `has_custom_shader() -> bool`
- `enchanting MaterialLibrary` — `mut set(handle: MaterialHandle, properties: MaterialProperties) -> void`, `get(handle: MaterialHandle) -> MaterialProperties?`, `properties_for_code(handle_code: int64_t) -> MaterialProperties?`, `contains(handle: MaterialHandle) -> bool`, `count() -> size_t`, `mut remove(handle: MaterialHandle) -> bool`, `mut clear() -> void`
- `enchanting Render3DCapabilities` — `supports_material_tier(tier: MaterialTier) -> bool`, `light_count_supported(light_count: int) -> bool`, `instance_count_supported(instance_count: int) -> bool`
- `enchanting Render3DPass` — `code() -> int`, `is_opaque() -> bool`, `is_transparent() -> bool`

## `src/rng.pengu`

Deterministic seeded pseudo-random generator. Rng is a value type with serializable internal state. It uses the Park-Miller minimal-standard generator (modulus 2147483647, multiplier 48271), whose intermediate products fit exactly in signed 64-bit integers. The library never owns global random state: each scene or application keeps its own Rng and can save, restore or fork it explicitly.

Realm: `orquium`.

### Runes

- `rune Rng` — campos: `state_value: int64_t`; constructor `Rng(initial_seed: int64_t = …)`

### Métodos (enchantings)

- `enchanting Rng` — `state() -> int64_t`, `mut restore(saved_state: int64_t) -> void`, `mut reseed(seed_value: int64_t) -> void`, `mut next_raw() -> int64_t`, `mut next_unit() -> double`, `mut next_range_double(minimum: double, maximum: double) -> double`, `mut next_range_int(minimum: int, maximum: int) -> int`, `mut chance(probability: double) -> bool`, `mut fork_stream(salt: int) -> Rng`

## `src/storage.pengu`

Core entity identity, generational registry and typed component pool. This module owns the pure storage primitives of Orquium. It has no backend, UI or unsafe dependencies. Identities are opaque values created only by a registry; pools are typed sparse sets owned by one world. Storage runes are default-constructible so they can be fields of user runes. The default state is unbound (world identifier 0) and inert: it cannot create, destroy or store entities. A scene constructor replaces unbound fields with bound ones before exposing them.

Realm: `orquium`.

### Runes

- `rune EntityId` — campos: `world_identifier: int`, `slot_index: size_t`, `generation_number: size_t`; constructor `EntityId(world_identifier: int, slot_index: size_t, generation_number: size_t)`
- `rune EntityRegistry` — campos: `world_identifier: int`, `maximum_generation: size_t`, `generations: vector<size_t>`, `alive_flags: vector<int>`, `free_indices: vector<size_t>`, `alive_slots: size_t`, `retired_slots: size_t`; constructor `EntityRegistry(world_identifier: int = 0, generation_limit: size_t = 1000)`
- `rune Pool<T>` — campos: `owner_world_identifier: int`, `sparse_indices: map<size_t, size_t>`, `components: vector<T>`, `owners: vector<EntityId>`; constructor `Pool(owner_world_identifier: int = 0)`

### Métodos (enchantings)

- `enchanting EntityId` — `world() -> int`, `index() -> size_t`, `generation() -> size_t`, `belongs_to_world(world_identifier: int) -> bool`, `equals(other: EntityId) -> bool`
- `enchanting EntityRegistry` — `world() -> int`, `generation_limit() -> size_t`, `is_bound() -> bool`, `mut create() -> EntityId?`, `mut destroy(entity: EntityId) -> bool`, `is_alive(entity: EntityId) -> bool`, `alive_count() -> size_t`, `retired_count() -> size_t`, `slot_count() -> size_t`, `alive_at(slot: size_t) -> EntityId?`
- `enchanting Pool<T>` — `world() -> int`, `is_bound() -> bool`, `length() -> size_t`, `is_empty() -> bool`, `contains(entity: EntityId) -> bool`, `get(entity: EntityId) -> T?`, `entity_at(dense_index: size_t) -> EntityId?`, `mut insert(entity: EntityId, component: T) -> bool`, `mut remove(entity: EntityId) -> bool`, `mut clear() -> void`, `find_dense_index(entity: EntityId) -> size_t?`, `mut remove_dense(dense_index: size_t) -> void`

## `src/time.pengu`

Deterministic fixed-step clock. The clock consumes frame deltas supplied by the host, accumulates time in seconds and grants a bounded number of fixed steps per frame. It never reads wall-clock time, so systems and tests control the exact timing input. Excess time beyond the configured maximum is discarded and counted instead of building an unbounded backlog.

Realm: `orquium`.

### Runes

- `rune FrameTiming` — campos: `step_count: int`, `fixed_delta_seconds: double`, `frame_delta_seconds: double`, `interpolation_alpha: double`, `discarded_seconds: double`, `paused: bool`; constructor `FrameTiming(step_count: int = 0, fixed_delta_seconds: double = 0.0, frame_delta_seconds: double = 0.0, interpolation_alpha: double = 0.0, discarded_seconds: double = 0.0, paused: bool = false)`
- `rune StepTiming` — campos: `step_index: int`, `delta_seconds: double`, `completed_steps_before: int64_t`; constructor `StepTiming(step_index: int = 0, delta_seconds: double = 0.0, completed_steps_before: int64_t = 0)`
- `rune FixedClock` — campos: `fixed_step_interval: double`, `maximum_step_count: int`, `maximum_frame_delta: double`, `accumulator_seconds: double`, `current_alpha: double`, `frame_step_index: int`, `remaining_frame_steps: int`, `completed_step_count: int64_t`, `discarded_total_seconds: double`, `paused: bool`, `scale: double`; constructor `FixedClock(fixed_step_seconds: double = …, maximum_steps: int = …, maximum_frame_delta_seconds: double = …)`

### Métodos (enchantings)

- `enchanting FixedClock` — `fixed_step_seconds() -> double`, `maximum_steps() -> int`, `maximum_frame_delta_seconds() -> double`, `interpolation_alpha() -> double`, `completed_steps() -> int64_t`, `discarded_seconds() -> double`, `is_paused() -> bool`, `time_scale() -> double`, `mut set_configuration(fixed_step_seconds: double, maximum_steps: int, maximum_frame_delta_seconds: double) -> bool`, `mut set_paused(paused: bool) -> void`, `mut pause() -> void`, `mut resume() -> void`, `mut set_time_scale(scale: double) -> bool`, `mut reset() -> void`, `mut begin_frame(frame_delta_seconds: double) -> FrameTiming`, `mut next_step() -> StepTiming?`

## `src/ui.pengu`

Neutral UI input claims. UiClaims describes only what a UI layer wants to capture from the next frame's input. It contains no widgets, layout, Tesela types or backend data. UI integrations produce claims after building their layout; InputGate uses the previous frame's claims for arbitration.

Realm: `orquium`.

### Runes

- `rune PointerClaim` — campos: `rectangle: Rectangle`, `clip: Rectangle?`, `layer: int`; constructor `PointerClaim(rectangle: Rectangle = …, clip: Rectangle? = …, layer: int = 0)`
- `rune CursorRequest` — campos: `visible: bool`, `captured: bool`; constructor `CursorRequest(visible: bool = true, captured: bool = false)`
- `rune UiClaims` — campos: `pointer_regions: vector<PointerClaim>`, `keyboard_capture_enabled: bool`, `text_capture_enabled: bool`, `modal: bool`, `focused_control_identifier: string`, `cursor_request: CursorRequest`; constructor `UiClaims()`

### Métodos (enchantings)

- `enchanting PointerClaim` — `contains(position: Vector2) -> bool`
- `enchanting UiClaims` — `mut clear() -> void`, `mut add_pointer_region(region: PointerClaim) -> void`, `mut capture_keyboard(captured: bool) -> void`, `mut capture_text(captured: bool) -> void`, `mut set_modal(modal: bool) -> void`, `mut set_focused_control(control_id: string) -> void`, `mut clear_focus() -> void`, `mut set_cursor_request(request: CursorRequest) -> void`, `pointer_region_count() -> size_t`, `pointer_region_at(index: size_t) -> PointerClaim?`, `pointer_claimed(position: Vector2) -> bool`, `keyboard_claimed() -> bool`, `text_claimed() -> bool`, `keyboard_captured() -> bool`, `text_captured() -> bool`, `is_modal() -> bool`, `focused_control() -> string`, `has_focus() -> bool`, `cursor_requested() -> CursorRequest`

## `templates/game/src/game_scene.pengu`

Template scene: explicit pools, queued commands, centralized cleanup, deterministic fixed-step systems and neutral draw extraction.

Realm: `orquium_game_template`.

### Funciones

- create_game_scene() -> GameScene
- spawn_player(mut scene: GameScene) -> orquium::EntityId?
- despawn_entity(mut scene: GameScene, entity: orquium::EntityId) -> bool
- apply_commands(mut scene: GameScene, maximum_commands: int) -> int
- apply_movement_system(mut scene: GameScene, input: orquium::InputSnapshot, delta_seconds: double) -> void
- step_scene(mut scene: GameScene, input: orquium::InputSnapshot, delta_seconds: double) -> void
- render_scene(mut scene: GameScene) -> void

### Runes

- `rune PlayerTag` — campos: `speed: double`; constructor `PlayerTag(speed_units_per_second: double = 220.0)`
- `rune GameScene` — campos: `registry: orquium::EntityRegistry`, `transforms: orquium::Pool<orquium::Transform2D>`, `players: orquium::Pool<PlayerTag>`, `commands: orquium::Queue<GameCommand>`, `draw_commands: orquium::DrawList`; constructor `GameScene()`

### Omens

- `omen GameCommand` — SpawnPlayer; ResetScene; Despawn(orquium::EntityId)

## `templates/game/src/main.pengu`

Backend main for the project template over raylib. Copy the template directory, keep src/game_scene.pengu backend-neutral, and replace this file's window/title/asset flow for your project. In this repository the raylib adapter is imported relatively; when copying outside the repository add or point to the orquium-raylib package instead.

### Funciones

- run_template_session(maximum_frames: int) -> void
- main() -> void

## `tests/spikes/support/application/application.pengu`

Spike support: application rune with persistent state, a screen marker omen and an explicit play scene. Screen changes never own the mutable scene.

Realm: `orquium_spike_application`.

### Runes

- `rune Application` — campos: `application_title: string`, `screen: screens_module::Screen`, `world_identifier: int`, `elapsed_frame_count: size_t`, `score_points: int`, `play_scene: scene_module::PlayScene`; constructor `Application(world_identifier: int, title: string)`

### Métodos (enchantings)

- `enchanting Application` — `current_screen() -> screens_module::Screen`, `title() -> string`, `frames_elapsed() -> size_t`, `total_score() -> int`, `mut add_score(points: int) -> void`, `mut begin_play() -> void`, `mut pause() -> bool`, `mut resume() -> bool`, `mut return_to_menu() -> void`, `is_playing() -> bool`, `is_in_menu() -> bool`, `mut spawn_play_player(x: double, y: double) -> identity::EntityId?`, `mut enqueue_play_move(entity: identity::EntityId, horizontal: double, vertical: double) -> void`, `mut apply_play_commands(budget: size_t) -> size_t`, `mut step(delta_time: double) -> void`, `mut play_player_position(entity: identity::EntityId) -> scene_module::Position?`, `alive_play_players() -> size_t`, `mut publish_play_events() -> void`

## `tests/spikes/support/application/screens.pengu`

Spike support: unit-valued screen markers. Heavier scene state lives in the application rune so systems can mutate it without opaque omen payloads.

Realm: `orquium_spike_application`.

### Omens

- `omen Screen` — Loading; Menu; Play; Pause; Editor

## `tests/spikes/support/flow/event_log.pengu`

Spike support: double-buffered event log with explicit visibility publish.

Realm: `orquium_spike_flow`.

### Runes

- `rune EventLog<T>` — campos: `visible_items: vector<T>`, `pending_items: vector<T>`; constructor `EventLog()`

### Métodos (enchantings)

- `enchanting EventLog<T>` — `mut emit(event: T) -> void`, `mut publish() -> void`, `visible_count() -> size_t`, `pending_count() -> size_t`, `visible_at(index: size_t) -> T?`, `mut clear_visible() -> void`

## `tests/spikes/support/flow/queue.pengu`

Spike support: FIFO queue backed by a growable vector.

Realm: `orquium_spike_flow`.

### Runes

- `rune Queue<T>` — campos: `items: vector<T>`, `head: size_t`; constructor `Queue()`

### Métodos (enchantings)

- `enchanting Queue<T>` — `length() -> size_t`, `is_empty() -> bool`, `mut push(value: T) -> void`, `mut pop() -> T?`, `mut clear() -> void`

## `tests/spikes/support/scene/play_scene.pengu`

Spike support: user-defined scene with explicit pools, command queue, event log and direct system functions. This is an experiment, not production API.

Realm: `orquium_spike_scene`.

### Funciones

- movement_system(mut scene: PlayScene, delta_time: double) -> void

### Runes

- `rune Position` — campos: `x: double`, `y: double`; constructor `Position(x: double, y: double)`
- `rune Velocity` — campos: `horizontal: double`, `vertical: double`; constructor `Velocity(horizontal: double, vertical: double)`
- `rune PlayScene` — campos: `registry: registry_module::EntityRegistry`, `positions: pool_module::ComponentPool<Position>`, `velocities: pool_module::ComponentPool<Velocity>`, `commands: queue_module::Queue<SceneCommand>`, `events: event_log_module::EventLog<SceneEvent>`; constructor `PlayScene(world: int = 0)`

### Omens

- `omen SceneCommand` — SpawnPlayer(double, double); MovePlayer(identity::EntityId, double, double); DespawnPlayer(identity::EntityId)
- `omen SceneEvent` — PlayerSpawned(identity::EntityId); PlayerMoved(identity::EntityId); PlayerDespawned(identity::EntityId)

### Métodos (enchantings)

- `enchanting PlayScene` — `mut enqueue(command: SceneCommand) -> void`, `mut spawn_player(x: double, y: double) -> identity::EntityId?`, `mut despawn_player(entity: identity::EntityId) -> bool`, `mut move_player(entity: identity::EntityId, horizontal: double, vertical: double) -> bool`, `mut apply_commands(budget: size_t) -> size_t`, `mut publish_events() -> void`, `alive_players() -> size_t`, `player_position(entity: identity::EntityId) -> Position?`, `tick_events() -> size_t`, `event_at(index: size_t) -> SceneEvent?`

## `tests/spikes/support/storage/component_pool.pengu`

Spike support: a generic sparse-set component pool. Components deliberately have no default constructor, proving the pool does not require one.

Realm: `orquium_spike_storage`.

### Runes

- `rune Position` — campos: `x: double`, `y: double`; constructor `Position(x: double, y: double)`
- `rune ComponentPool<T>` — campos: `owner_world: int`, `sparse: map<size_t, size_t>`, `components: vector<T>`, `owners: vector<identity::EntityId>`; constructor `ComponentPool(owner_world: int = 0)`

### Métodos (enchantings)

- `enchanting ComponentPool<T>` — `world() -> int`, `length() -> size_t`, `find_dense_index(entity: identity::EntityId) -> size_t?`, `mut remove_dense(dense_index: size_t) -> void`, `get(entity: identity::EntityId) -> T?`, `mut insert(entity: identity::EntityId, component: T) -> bool`, `mut remove(entity: identity::EntityId) -> bool`, `entity_at(dense_index: size_t) -> identity::EntityId?`

## `tests/spikes/support/storage/entity_id.pengu`

Spike support: opaque entity identity shared with registry and pools in one storage realm. Not a public production API; F1 replaces this experiment.

Realm: `orquium_spike_storage`.

### Runes

- `rune EntityId` — campos: `world_identifier: int`, `slot: size_t`, `generation_number: size_t`; constructor `EntityId(world: int, index: size_t, generation: size_t)`

### Métodos (enchantings)

- `enchanting EntityId` — `world() -> int`, `index() -> size_t`, `generation() -> size_t`, `belongs_to_world(world: int) -> bool`, `equals(other: EntityId) -> bool`

## `tests/spikes/support/storage/entity_registry.pengu`

Spike support: generational entity registry storing opaque IDs.

Realm: `orquium_spike_storage`.

### Runes

- `rune EntityRegistry` — campos: `world_identifier: int`, `generation_limit: size_t`, `generations: vector<size_t>`, `alive_flags: vector<int>`, `free_indices: vector<size_t>`; constructor `EntityRegistry(world: int = 0, generation_limit: size_t = 1000)`

### Métodos (enchantings)

- `enchanting EntityRegistry` — `alive_count() -> size_t`, `is_alive(entity: identity::EntityId) -> bool`, `mut create() -> identity::EntityId?`, `mut destroy(entity: identity::EntityId) -> bool`, `retired_count() -> size_t`

## `tests/support/frame_test_host.pengu`

Internal F2 test support: stores scripted input snapshots and recorded FrameOutput values for headless frame-order tests. Not production API.

Realm: `orquium_test_host`.

### Funciones

- focused_snapshot() -> orquium::InputSnapshot

### Runes

- `rune FrameRecorder` — campos: `recorded_frames: vector<orquium::FrameOutput>`; constructor `FrameRecorder()`
- `rune ScriptedInput` — campos: `snapshots: vector<orquium::InputSnapshot>`; constructor `ScriptedInput()`

### Métodos (enchantings)

- `enchanting FrameRecorder` — `mut record(output: orquium::FrameOutput) -> void`, `frame_count() -> size_t`, `frame_at(index: size_t) -> orquium::FrameOutput?`, `mut clear() -> void`
- `enchanting ScriptedInput` — `mut add_snapshot(snapshot: orquium::InputSnapshot) -> void`, `snapshot_count() -> size_t`, `snapshot_at(index: size_t) -> orquium::InputSnapshot?`, `mut clear() -> void`
