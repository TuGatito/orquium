# Convenience kit (`orquium-kit`)

`orquium-kit` is an optional pure package layered on top of Orquium's public
contracts. It makes common 2D game tasks shorter without becoming an engine:
there is no backend dependency, no hidden system scheduler, no runtime
component registry and no access to private user scene pools.

Package: `packages/kit/` (`kind = "pengu"`, realm `orquium_kit`).

## Comfort versus core contract

| Area | Core contract | Kit comfort |
|---|---|---|
| Entity storage | `EntityRegistry`, `Pool<T>`, explicit cleanup | Typed component runes and systems over explicit pools |
| Transform | `orquium::Transform2D` and math | Movement/interpolation helpers accepting core transforms |
| Sprites | `DrawList.push_sprite`, neutral texture handles | `SpriteRenderer` data + `extract_sprite_draws` |
| Animation | Sprite source rects as data | `SpriteAnimation` update/looping and frame rectangle |
| Interpolation | Render alpha from fixed clock | `VisualInterpolation2D` previous/current sampling |
| Tweens | Your values and math | `Tween2D` easing, loop, yoyo and update system |
| Camera | `orquium::Camera2D` | `FollowCamera2D` smoothing, bounds and deterministic shake |
| Collisions | Shapes and math | `Collider2D`, AABB/circle tests and pair collection |
| Input | `InputSnapshot`/`InputMap` | `directional_input` for WASD/arrows |

Kit does not replace the core frame contract: the application still chooses
system order, applies commands at explicit boundaries, extracts a `DrawList`
and submits it through a backend adapter.

## Components and systems

### Movement

`Velocity2D(linear: Vector2)` is a velocity in world units per second.
`move_with_velocity(mut transforms, velocities, delta_seconds)` moves every
entity with both components using copy-out/compute/write-back and returns the
count moved. `directional_input(snapshot)` builds a normalized WASD/arrow
direction.

### Sprites

`SpriteRenderer` holds a neutral `TextureHandle`, optional source rectangle,
size, tint, layer, depth and visibility. `extract_sprite_draws(mut draw_list,
transforms, sprites, layer_offset)` pushes centered destination rectangles
with the entity's sort identity for stable ordering. Texture size is not
queried; supply the desired draw size in the component.

### Animation

`SpriteAnimation(columns, rows, frame_width, frame_height, frame_count,
frame_duration_seconds, looping)` advances frames in `update_animations`.
`speed` scales elapsed time. Non-looping animations stop on the last frame.
`animation_source_rectangle` computes the source rectangle in the sheet.

### Visual interpolation

Use explicit fixed-step synchronization when rendering with
`timing.interpolation_alpha`:

1. `capture_previous_transforms` before fixed simulation shifts previous state
   and creates entries for new entities.
2. Run movement systems.
3. `update_interpolation_current` copies the new transforms into `current`.
4. Sample with `sampled_transform_for_entity(..., alpha)` or
   `sample_interpolated_transform` and draw.

`insert_interpolated_transform` inserts transform + interpolation state for a
new entity; `remove_interpolated_transform` removes both.

### Tweens

`Tween2D` interpolates `start_position -> end_position` with an easing code,
duration, optional looping and yoyo. `update_tweens` carries remaining time
across segments with modular phase arithmetic (bounded work even for large
deltas, non-finite deltas ignored, and overflowing yoyo cycles completing
without NaN/infinite elapsed values); `tween_value` returns the eased value;
`restart_tween` resets it. Public easing codes are `easing_linear`, `easing_in_quad`,
`easing_out_quad`, `easing_in_out_quad`, `easing_smoothstep`, plus
`default_tween_duration_seconds` and `default_camera_smoothing`.

### Camera

`FollowCamera2D` stores center, viewport dimensions, zoom, smoothing response,
optional world bounds and shake state. `update_follow_camera` smooths toward a
target, clamps the view to bounds and advances shake timers.
`camera2d_from_follow` builds a neutral `orquium::Camera2D` with centered
viewport offset and deterministic sine/cosine shake offset.

### Collisions

`Collider2D` stores offset, half extents, circle/box flag and layer mask.
`collider_bounds` returns world AABB bounds (ignoring rotation); `circle_collider`
returns the scaled circle. `colliders_intersect` handles box-box, circle-circle
and circle-box. `detect_collision_pairs` clears and fills a vector of
`CollisionPair` values in dense pool order matching the supplied layer mask.
`CollisionPair.first()`/`second()` return optional identities (optional storage
avoids requiring a private default `EntityId`).

## Quick-start

See `packages/kit/examples/quickstart_scene.pengu` and `docs/QUICKSTART.md`.
The scene keeps its pools explicit and calls systems in this order:
screen edge update, interpolation capture, input/velocity, movement,
interpolation update, camera follow, then neutral draw extraction.

Run kit tests and the overlay benchmark:

```sh
cd packages/kit
pengu install --frozen
pengu test tests
pengu run benchmarks/kit_systems.pengu
```

## Limits

- Rotation does not affect AABB `collider_bounds`; sprites use centered
  destination rectangles from transform position/scale (rotation is kept for
  interpolation and custom renderers).
- Sprites do not query texture dimensions; provide explicit size or source
  rectangles.
- Collision pair collection is an O(n^2) baseline intended for small/medium
  sets or explicit spatial partitioning added by the game.
- Comfort helpers never hide synchronization points: call updates in the
  visible order your frame contract requires.
