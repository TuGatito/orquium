# orquium-raylib Asset Lifecycle (F6)

The authoritative asset state remains the pure Orquium `AssetTable`. The
adapter owns only backend resources keyed by the table's handle codes.

## Supported kinds and configuration

| Asset kind | Loaded with | Notes |
|---|---|---|
| Texture | `LoadTexture(key)` | Validated with `IsTextureValid`; unloaded on release |
| Font | `LoadFontEx(key, size, nullptr, 0)` | Size from `RaylibHost.font_loading_size` (default 32) |
| Sound | `LoadSound(key)` | Validated with `IsSoundValid`; unloaded on release |
| Music | `LoadMusicStream(key)` | Validated with `IsMusicValid`; unloaded on release |
| Render target | `LoadRenderTexture(width, height)` | Dimensions from `RaylibHost` (default 320×180) |
| Mesh | Generated raylib primitive | Only `primitive:cube`, `primitive:sphere`, `primitive:plane`, `primitive:cylinder`, `primitive:cone`, `primitive:torus`; other keys fail with an explicit error |
| Material | `LoadMaterialDefault` slot | Key must start with `material:`; visual properties come from core `MaterialLibrary`, the resource is a backend material slot |
| Shader | Profile descriptor | Only `profile:unlit` and `profile:basic_lit`; stored as data profile descriptors, unknown profiles fail. Custom shader execution is declared unsupported |

Mesh, material and shader requests with unsupported keys or empty keys return
failed `AssetLoadCompletion` values with an explicit error string instead of
panicking. Generated meshes upload to GPU during asset processing while the
window context is active. Mesh, material and shader resources are released on
deferred release acknowledgement (or host destruction) through the raylib
handle RAII path; shader profile descriptors release their map entries.

## Load and completion flow

1. Gameplay requests an asset through `AssetTable.request_texture` and friends.
   The table returns a generational handle in loading state and queues an
   `AssetRequest`.
2. The application takes requests with `take_requests()` and calls
   `process_asset_requests(mut adapter_host, window, device, requests)` (or the
   visual/audio variants when no device is needed).
3. The adapter loads synchronously on the main thread and returns one
   `AssetLoadCompletion` value per request with kind, handle code, success flag
   and error message. Successful resources are stored in the adapter host maps.
4. The application applies completions with
   `apply_asset_completion(mut assets, completion)` on the next frame's stage
   2. Stale, mismatched or already-completed events are rejected by the table
   and can be counted by the application.
5. Failures remain values: `AssetTable.is_failed`, `asset_error` and
   `asset_state` are queryable. To retry, release the failed handle, acknowledge
   the release after presentation, then request again; the slot gets a new
   generation and old completions stay stale.

## Deferred release flow

1. Gameplay releases a handle through the typed `AssetTable.release_*` method.
   The record becomes `releasing` immediately and an `AssetRelease` is queued;
   render and audio validation skip the handle from that point.
2. After the frame is presented, call
   `apply_asset_releases(mut adapter_host, mut assets, releases, mut diagnostics)`.
   The adapter frees the backend resource (unloading the raylib texture, font,
   sound, music, render target, mesh handle, material handle or shader profile) and acknowledges the release in the table.
3. Stale releases increment `FrameDiagnostics.stale_asset_event_count`.
4. Dropping `RaylibHost` unloads any remaining backend resources through its
   destructor; the default raylib font is borrowed and never unloaded.

## Text metrics

`measure_text(mut adapter_host, window, font_code, text, font_size, spacing)`
returns an Orquium `Vector2` in logical pixels. Font code 0 uses the host
default font; another code must map to a loaded font resource. This provider is
ready for the F5 Tesela integration and does not leak raylib font values.

## Font metrics extraction (F5)

`extract_font_metrics(mut adapter_host, window, font_code, identifier)`
returns neutral `RaylibFontMetrics` data for the default font (code 0) or a
loaded font asset. Glyph advances 32..255 are queried from the loaded raylib
font with `GetGlyphInfo`, vertical metrics use `MeasureTextEx`, and
`units_per_em` equals the font base size. The reference Tesela app converts
this data into pure `orquium-tesela::FontMetrics` so layout uses the real
loaded font metrics without backend calls during measurement.
