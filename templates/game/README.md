# Orquium project template

This directory is a complete, compilable starting point for an Orquium game
or application. There is no code generator or runtime template engine to
maintain: copy the directory, rename the package in `pengu.toml`, update
pinned dependency refs for your release, and adjust the backend import path.

## Structure

```text
pengu.toml           Package manifest (bin, cpp backend, pinned dependencies)
src/game_scene.pengu Backend-neutral scene: pools, commands, cleanup, systems, draw extraction
src/main.pengu       raylib backend entry point: window, input, fixed loop, render, host requests
```

The pure scene file imports only `orquium` and contains no backend types; it
can be tested headlessly by importing `game_scene` in a test package.

## What each part demonstrates

- **Package structure:** a `kind = "cpp"` executable package depending on pinned
  `orquium` and `raylib-penguscript` packages. In this repository the raylib
  adapter is imported relatively
  (`../../../adapters/raylib/src/lib`); outside the repository, point the
  import at your installed `orquium-raylib` package instead.
- **Scene:** `GameScene` owns `EntityRegistry(1, 1000)`, explicit component
  pools (`transforms`, `players`), a typed `Queue<GameCommand>` and a neutral
  `DrawList`. No dynamic component lookup or hidden hooks exist.
- **Pool cleanup:** `spawn_player` rolls back partial insertion; `despawn_entity`
  removes from every pool before calling `registry.destroy`.
- **Commands:** `apply_commands` drains `GameCommand` values (`SpawnPlayer`,
  `ResetScene`, `Despawn`) up to a budget at the frame boundary, matching the
  project's explicit deferred-mutation pattern. `ResetScene` loops over the
  pool safely while entities are swap-removed.
- **Frame loop:** main polls raylib input, begins the fixed clock and input
  gate, processes reset input and queued commands at the frame boundary, runs
  fixed steps in a visible order, extracts a sorted neutral draw list, renders
  through the adapter, processes host requests and clears per-frame output.
- **Input:** WASD/arrows move the player, Enter queues `ResetScene` for the
  next boundary, Escape/window close ends the session.

## Build and run

```sh
cd templates/game
pengu install
pengu check src/main.pengu
pengu fmt --check src
DISPLAY=:0 pengu run src/main.pengu
```

`pengu build src/main.pengu` produces the executable; run from the package
directory so relative assets resolve when you add them.

## Next steps

1. Add your own component runes and direct systems, keeping private user data
   private and mutating pools through their public methods.
2. Add assets by requesting handles from `AssetTable`, forwarding
   `take_requests()` to `process_asset_requests`, and applying completions with
   `apply_asset_completions`.
3. Use `orquium-kit` for common movement/sprites/animation/interpolation when
   it simplifies the scene (see `packages/kit/`).
4. Add headless tests with `orquium-headless` around the backend-neutral scene
   and commands before adding backend smoke tests.
5. Pin dependency commits and commit `pengu.lock` for reproducible builds.
