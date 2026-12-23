# Audio Contract

`AudioFrame` is a per-frame ordered list of neutral audio commands. The core
does not open an audio device, allocate voices or mix. Hosts interpret the
commands, validate handles, enforce voice limits and render sound.

## 1. Commands and accessors

`AudioCommand` is a wrapper rune with a private payload and public typed
accessors, following the same cross-realm rule as draw commands. Commands are
appended with `AudioFrame` methods and read by adapters with:

- `as_play_sound() -> SoundPlayCommand?`
- `as_play_music() -> MusicPlayCommand?`
- `as_stop_sound() -> SoundStopCommand?`
- `as_stop_music() -> MusicStopCommand?`
- `as_pause() -> PauseAudioCommand?`
- `as_bus_volume() -> BusVolumeCommand?`
- `as_listener() -> ListenerCommand?`
- `as_play_spatial_sound() -> SpatialSoundPlayCommand?`
- `as_crossfade_music() -> MusicCrossfadeCommand?`

`AudioFrame` provides `length()`, `is_empty()`, `command_at(index) -> AudioCommand?`
and `clear()`.

## 2. Commands

| Method | Payload | Fields |
|---|---|---|
| `play_sound(sound, volume, pitch, pan, bus, loop)` | `SoundPlayCommand` | typed handle, volume, pitch, stereo pan, integer bus, loop flag |
| `play_music(music, volume, fade_in_seconds, loop)` | `MusicPlayCommand` | typed handle, volume, fade-in seconds, loop flag |
| `stop_sound(sound, fade_out_seconds)` | `SoundStopCommand` | typed handle, fade-out seconds |
| `stop_music(fade_out_seconds)` | `MusicStopCommand` | fade-out seconds |
| `set_paused(paused)` | `PauseAudioCommand` | pause/resume current music and pausable sounds |
| `set_bus_volume(bus, volume, fade_seconds)` | `BusVolumeCommand` | bus, target volume, fade seconds |
| `set_listener(position, forward, up)` | `ListenerCommand` | 3D listener pose |
| `play_spatial_sound(sound, position, volume, pitch, minimum_distance, maximum_distance, bus)` | `SpatialSoundPlayCommand` | typed handle, 3D position, volume, pitch, distance bounds, bus |
| `crossfade_music(music, volume, incoming_fade_seconds, outgoing_fade_seconds, loop)` | `MusicCrossfadeCommand` | typed handle, target volume, incoming/outgoing fade seconds, loop flag |

Neutral spatial helpers compute a portable default response:
`spatial_attenuation(distance, minimum_distance, maximum_distance)` returns 1
at or below the minimum, 0 at or above the maximum and linear interpolation
between; `spatial_pan(source_position, listener_position, listener_forward,
listener_up)` projects the source onto the listener's right vector
(`forward.cross(up)`), clamps to `[-1, 1]` and returns 0 for degenerate or
non-finite vectors. Non-finite or inverted distance bounds also return 0 from
attenuation. Adapters may apply these helpers directly or document a different
equivalent spatial response; the raylib adapter uses them for effective volume
and stereo pan.

Bus `0` is the master bus by convention. Higher bus numbers are
application-defined mixes (for example music, effects, UI). Volumes are
application-level linear scalars; adapters clamp or map to their device range.
Pitch and pan follow the adapter's documented convention; pan is expected in
`[-1, 1]` and pitch `1` is neutral.

Commands are data. There is no command to query live voice state; hosts own
that state. A sound or music handle must be ready in the `AssetTable` to play;
handles that are loading, failed, releasing, released or stale are skipped by
the host with diagnostics. `play_spatial_sound` carries its world position at
trigger time; continuously moving emitters are represented by issuing new
commands according to game events or by a future streaming extension outside
v1 F2 scope.

## 3. Frame lifecycle

1. Systems and application code append commands to `AudioFrame` during frame
   extraction.
2. The application includes the frame's audio commands in `FrameOutput`.
3. The host executes them after submitting render commands, checking audio
   capabilities and handle readiness.
4. `FrameOutput.clear_frame()` clears the audio list for the next frame.

Commands do not persist across frames merely because they are in an
`AudioFrame`; the host decides whether a `play_sound` request triggers a new
voice, whether looped sounds continue, and how streaming music continues
across frames. To stop or fade a running sound, issue stop or volume commands
explicitly. `set_paused(true)` pauses pausable playback; master volume is
controlled with bus volume on bus `0`.

## 4. Capabilities and limits

`HostCapabilities` declares:

- `maximum_voices` (default 32);
- `spatial_audio_supported` (default false);
- `maximum_lights`, `maximum_texture_size`, render-target and instancing flags
  for the render side.

The adapter documents what happens when `maximum_voices` is exceeded (for
example, reject new voices or steal the oldest quiet voice) and whether pitch
and pan are mutually exclusive or independently applied. Spatialization may be
implemented by pan/attenuation calculated from listener and source positions;
adapters that do not support spatial audio skip spatial commands with a
diagnostic.

## 5. Current scope

F2 defines and tests the neutral command contract and payloads. It does not
play audio. Real playback through raylib (voices, streaming music, fades,
buses, listener/spatial attenuation) is implemented in F4/F6. Headless tests
record `AudioFrame` values and verify command ordering and accessors, as in
`tests/audio_contract.test.pengu`.

## 6. F4 raylib implementation notes

`orquium-raylib` executes audio commands with adapter-owned voices, streaming
music updates, sound/music looping, master and extra bus volumes, linear fades
and a configurable voice limit (32 by default). Ready sound/music handles are
validated against `AssetTable`; not-ready or stale handles increment
`skipped_audio_command_count`. One raw raylib sound resource is used per loaded
sound, so retriggering restarts the resource; finished non-looping voices are
deactivated so they do not consume the voice limit, and new sound plays beyond
the limit are skipped. Playing music replaces the previous active music voice.
Fades target one sound/music voice or bus: a new fade or playback command replaces an
existing fade for the same target, and master-bus fades start from the current
stored master volume.
Pitch is clamped to `[0.05, 4.0]`, pan to `[-1, 1]` and volume/fade targets to
`[0, 1]`. F4 skipped spatial sounds and ignored listener commands.

## 7. F6 spatial audio and crossfade notes

The raylib adapter now declares `spatial_audio_supported = true`. Listener
commands update the host's listener pose and refresh active spatial voices.
Spatial sound commands create a normal sound voice carrying the source
position and distance bounds; effective volume is multiplied by
`spatial_attenuation` from the current listener position, and pan is set from
`spatial_pan` relative to the listener forward/up vectors. Retriggering and
voice limits follow the normal sound rules.

Releasing a sound or music handle clears its active adapter voices and
associated fades. `crossfade_music` validates the target music asset and stream, fades out active
music voices over `outgoing_fade_seconds` (or stops immediately when the fade
is zero or the target is already active) and starts the new track with
`incoming_fade_seconds`. Music remains one active streaming track at a time;
the incoming and outgoing fades are host voice fades inside the frame delta
updates. Non-spatial commands keep the F4 transport behavior and limits.
