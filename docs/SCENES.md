# Scenes, Systems and Validation

Orquium has no hidden world object, runtime component registry or automatic
hook discovery. A scene is a user-defined rune with explicit fields, and
systems are direct functions called in an order visible in source code.

## Scene rune shape

A scene normally contains:

- an `EntityRegistry` bound to a positive world identifier;
- one `Pool<T>` per component type with the same owner world;
- plain resources such as score, camera state or `Rng`;
- a `Queue<Command>` for deferred requests;
- an `EventLog<Event>` for published frame events;
- app-held `Diagnostics` counters;
- optionally a neutral `DrawList` filled during render extraction.

The reference implementation is `tests/support/reference/pong_scene.pengu`. It defines
`PongScene` with `PongPosition`, `PongVelocity`, `PongCollider`, `PongPaddle`
and `PongBall` pools plus score, RNG, diagnostics, queue, event log and draw
list resources. Component runes contain data and optionally pure helper
methods, never references, pointers or backend handles.

Rune fields are default-constructed before a constructor body runs in current
PenguScript. Every field type therefore needs to be default-constructible.
`EntityRegistry`, `Pool<T>`, `Queue<T>`, `EventLog<T>`, `Rng`, `Diagnostics`,
`DrawList` and `FixedClock` provide valid default constructors. A scene
constructor can then replace fields with world-bound values.

## Spawning and despawning

Spawn through `EntityRegistry.create()`. Insert each component into its pool
with `Pool<T>.insert(entity, component)`. If an insertion fails, remove any
components already inserted and destroy the identity so no partial entity
remains.

Despawning must remove the identity from every pool before calling
`EntityRegistry.destroy(entity)`. The Pong helper
`despawn_pong_entity` demonstrates the protocol. `Pool<T>` ignores stale
identities and stale generations, but a forgotten component still occupies
dense storage and fails the scene validator. Centralized spawn/despawn
helpers keep this protocol in one place.

If a barrier or explicit bulk destruction needs pure traversal, read
`EntityRegistry.alive_at(slot)` and `Pool<T>.entity_at(dense_index)` by value.
Never keep a reference into a pool across mutation.

## Systems and mutation

Systems are direct top-level functions:

```pengu
pong_movement_system = (mut scene: PongScene, delta_seconds: double) -> void
```

Call sites pass the mutable receiver explicitly. There is no stored function
value scheduler because PenguScript function values cannot have `mut`
parameters. Inside a system, follow copy-out, compute, write-back:

1. read an optional component with `Pool<T>.get(entity)`;
2. copy it into an explicitly typed local;
3. compute with local values;
4. write the result back with `Pool<T>.insert(entity, component)`.

The reference `step_pong_scene` fixes the order: apply queued commands, apply
input, move entities, score and request a replacement ball, extract draw
commands, then publish events. Order is part of the code, not inferred from
component presence.

When a generic optional is returned from a pool in another function, assign
its `.value()` to an explicitly typed local before reading fields or invoking
methods; this avoids a generic inference limitation documented in
`LANGUAGE_NOTES.md`.

## Commands and events

`Queue<Command>` decouples mutation requests from the system that produces
them. `apply_pong_commands(scene, budget)` drains at most `budget` requests.
Each command carries values such as an `EntityId`; if that identity is dead,
foreign or stale, the command is ignored and recorded as stale through
`Diagnostics`. No command can resurrect a retired identity.

`EventLog<Event>` has separate pending and visible buffers. Systems `emit`
events. `publish_pong_events` replaces the visible batch with pending events
and clears pending. Application code reads visible events by index after the
step or frame; events are values and should stay small. Emitting during
publish is not possible because publish is a single explicit call.

## Per-scene validation

There is no generic schema reflection runtime. Write a validator function for
each scene and call it in tests and optional debug frames. The Pong validator
checks:

- the registry is bound to world 1;
- every live identity belongs to world 1;
- every entity stored in every component pool is still alive in the registry;
- score values are non-negative;
- the registry alive count matches the position-pool length.

On failure the validator records a validation failure in the scene
`Diagnostics`. `tests/scene_invariants.test.pengu` covers valid scenes,
centralized despawn, stale commands, slot reuse generation and deliberate
corruption detection. Call validators only when debugging or testing large
worlds, since they are linear scans.

## Deterministic reference

`tests/support/reference/pong_scene.pengu` exposes `run_pong_replay(seed, step_count)`.
It uses only fixed `1/60` deltas, scripted input frames and the scene `Rng`.
The same seed and step count produce identical snapshot fields and draw
command counts, verified by `tests/reference_pong.test.pengu`.
