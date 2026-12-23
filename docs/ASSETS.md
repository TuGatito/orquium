# Assets

The core owns an authoritative asset table with opaque typed handles. Hosts
perform file/GPU/audio work and report completion or failure as values. Game
code never stores backend resource objects, only handles.

## 1. Handles

Typed opaque handle runes:

- `TextureHandle`
- `FontHandle`
- `MeshHandle`
- `MaterialHandle`
- `ShaderHandle`
- `SoundHandle`
- `MusicHandle`
- `RenderTargetHandle`

Each has `code() -> int64_t` and `is_valid() -> bool`. Construction is private
to the core; only `AssetTable` request methods create handles. Handles are
default-initializable to an invalid code `0` only as a compiler-required
placeholder for rune field construction; they cannot be fabricated by
application code. They are distinct runes rather than seals because seals have
no default constructor and default-constructed fields are required when a
parent rune initializes fields in its constructor body.

### Encoding and generations

A handle code encodes a slot number and generation:

```text
code = generation * 1_000_000_000 + slot + 1
```

- Code `0` is invalid.
- The slot is the low part; generation starts at 1 and increases each time a
  released slot is reused.
- Generation per slot is limited to 1,000,000; a slot reaching the limit is
  retired rather than reused, so generations never wrap.
- A record only accepts a handle whose generation matches the current slot
  generation. After reuse, old handles are stale and rejected.

`AssetTable` operations take handle codes internally; typed request/release
methods convert to/from the typed handle wrappers so applications keep type
safety.

## 2. AssetKind and AssetState

`AssetKind` is a public descriptor (code 1..8) with query methods
`is_texture()`, `is_font()`, `is_mesh()`, `is_material()`, `is_shader()`,
`is_sound()`, `is_music()`, `is_render_target()` and `code()`. Exported
constants: `asset_kind_texture`, `asset_kind_font`, `asset_kind_mesh`,
`asset_kind_material`, `asset_kind_shader`, `asset_kind_sound`,
`asset_kind_music`, `asset_kind_render_target`.

`AssetState` is a public descriptor with code:

| Code | State | Query |
|---:|---|---|
| 0 | invalid/stale | `is_valid()` false |
| 1 | loading | `is_loading()` |
| 2 | ready | `is_ready()` |
| 3 | failed | `is_failed()` |
| 4 | releasing | `is_releasing()` |
| 5 | released (record still current) | `is_released()` |

Adapters and game code query state through methods; no cross-realm omen
matching is required.

## 3. AssetTable operations

### Request

Typed request methods return an optional handle:

- `request_texture(key)`
- `request_font(key)`
- `request_mesh(key)`
- `request_material(key)`
- `request_shader(key)`
- `request_sound(key)`
- `request_music(key)`
- `request_render_target(key)`

Behavior:

- Empty keys and unsupported kind codes are rejected (no value/false).
- Active records in loading, ready or failed state are deduplicated by kind
  and key: requesting the same kind/key again returns the existing handle and
  queues no second load request.
- A new request creates or reuses a slot, sets state `loading`, stores key and
  generation, queues an `AssetRequest(kind, handle_code, key)`, and returns a
  typed handle.
- Requests queued since the last drain are returned by `take_requests()`;
  `pending_request_count()` exposes the queue size.
- A request can be issued from gameplay/UI code at any time. It becomes
  visible to the host when the output frame's asset requests are collected.

### Completion or failure

`complete_load(kind, handle_code, succeeded, error_message) -> bool`:

- accepts only a loading record whose current generation matches and whose
  kind equals `kind`;
- success moves to `ready` and clears error;
- failure moves to `failed` and stores `error_message`;
- any other state or stale generation returns false and changes nothing;
- duplicate completions are rejected.

`is_ready(code)`, `is_loading(code)`, `is_failed(code)`,
`asset_state(code)`, `asset_error(code)`, `asset_key(code)` return safe values
for any code; an unknown or stale code yields invalid state and empty strings.

### Release and deferred destruction

Typed release methods:

- `release_texture(handle)`, `release_font`, `release_mesh`,
  `release_material`, `release_shader`, `release_sound`, `release_music`,
  `release_render_target`.

Releasing a loading, ready or failed record:

1. returns false for stale, wrong-kind, releasing or already released handles;
2. immediately marks the record `releasing` (so `is_ready` becomes false and
   the handle cannot be used for new work);
3. queues an `AssetRelease(kind, handle_code)` returned by `take_releases()`;
   `pending_release_count()` exposes queue size.

`acknowledge_release(handle_code) -> bool` completes release after the host
has presented the current frame and destroyed backend resources:

- accepts only a releasing record matching the code generation;
- marks the record `released`;
- pushes the slot to the free list if its generation is below the limit;
- rejects duplicate or stale acknowledgements.

A released record remains queryable as `released` until its slot is reused. It
is not ready and cannot be used for rendering or playback. Once a new request
reuses the slot, the old handle becomes invalid (generation mismatch).

## 4. Host lifecycle

Recommended order for one asset:

1. Gameplay calls `request_texture("sprites/player")`.
2. Application collects pending requests from the table and carries them in
   the frame's `asset_requests`.
3. Host begins/finishes loading asynchronously and later calls
   `complete_load(asset_kind_texture, handle.code(), true, "")` (or failure).
4. Gameplay checks readiness or simply emits draw commands; adapter skips
   commands for not-ready/stale handles.
5. On game-side unload, game calls `release_texture(handle)`, which marks it
   releasing and queues a release request.
6. Host receives the release via the frame's `asset_releases`, stops using
   the resource after the frame is presented, frees it, then calls
   `acknowledge_release(handle.code())`.
7. A future request may reuse the slot with a new generation.

If a loading asset is released before completion, its state becomes releasing;
a later completion for that handle is rejected. The host should process the
release and may cancel the load. Completion events arriving after release are
stale and must not make the handle ready.

The release is deferred relative to rendering in the sense that a release
requested while commands referencing the asset are already in the current
frame must not let the host free the resource before those commands have been
executed and the frame presented. The `releasing` state prevents new uses
immediately; the host's post-presentation acknowledgement performs destruction.

## 5. Diagnostics and failure handling

`FrameDiagnostics` carries host-side counters including stale asset events and
skipped draw/audio commands. The asset table itself returns booleans and safe
queries; it does not print or log.

- Failed loads are values (`is_failed`, `asset_error`), not panics.
- Retrying a failed asset after release creates a new generation with a fresh
  handle; old handles stay stale.
- Stale completions/releases are ignored; callers can count rejected
  operations in their diagnostics.
- The core never blocks on I/O and never treats a handle code as a backend
  resource; only the adapter maps a ready handle to its backend resource table.

The F2 tests in `tests/asset_table.test.pengu` and
`tests/frame_order.test.pengu` cover request deduplication, completion/failure,
stale events, release while loading, post-presentation acknowledgement, slot
reuse and generation checks.

## 6. F4 raylib host implementation

The `orquium-raylib` adapter keeps `AssetTable` authoritative and stores
backend resources in `RaylibHost` keyed by handle code. `process_asset_requests`
loads textures, fonts, sounds, music and render targets synchronously on the
main thread and returns `AssetLoadCompletion` values; missing files and
unsupported mesh/material/shader requests fail as values with error strings.
Completions are applied to the next frame's table stage. `apply_asset_releases`
frees backend resources after presentation and calls
`AssetTable.acknowledge_release`, counting stale releases in
`FrameDiagnostics.stale_asset_event_count`. Only releases accepted by the
asset table free backend resources; stale release events are counted and
ignored. Releasing sound or music also clears matching active voices and fades
in the adapter. Failed handles retry after release through a new generation;
old completions remain stale. Font loading size and
render-target dimensions come from `RaylibHost` configuration. See
`adapters/raylib/docs/ASSETS.md`.
