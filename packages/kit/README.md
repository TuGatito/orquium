# orquium-kit

Optional pure convenience layer for Orquium. The kit provides small data
components, explicit systems and helpers with no backend dependency and no
access to private scene pools.

```sh
cd packages/kit
pengu install --frozen
pengu check src/lib.pengu
pengu test tests
pengu fmt --check src tests examples benchmarks
pengu audit
```

Public components and systems (realm `orquium_kit`):

- `Velocity2D` and `move_with_velocity`; `directional_input` for WASD/arrows.
- `SpriteRenderer`, `sprite_destination_rectangle` and
  `extract_sprite_draws` for neutral DrawList extraction.
- `SpriteAnimation`, `animation_source_rectangle` and `update_animations`.
- `VisualInterpolation2D`, `capture_previous_transforms`,
  `update_interpolation_current`, `sample_interpolated_transform`,
  `sampled_transform_for_entity`, `insert_interpolated_transform` and
  `remove_interpolated_transform`.
- `Tween2D`, `tween_value`, `update_tweens`, `restart_tween`, easing helpers and
  public easing-code constants.
- `FollowCamera2D`, `update_follow_camera`, `camera2d_from_follow`,
  `set_camera_bounds`, `add_camera_shake` and `follow_camera_shake_offset`.
- `Collider2D`, `Circle2D`, `CollisionPair`, `collider_bounds`,
  `circle_collider`, `colliders_intersect` and `detect_collision_pairs`.

Kit systems take explicit pools and are called in a visible order. See
`examples/quickstart_scene.pengu`, `docs/KIT.md` and `docs/QUICKSTART.md`.
