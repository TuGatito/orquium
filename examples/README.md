# Orquium Examples

Four small, self-contained programs live in this flat package:

| File | What it shows |
| --- | --- |
| `hello_world.pengu` | Open a raylib window, clear it, draw text and quit with Escape. |
| `ui_counter.pengu` | Tesela immediate-mode UI with a button, UI intents and the Orquium render bridge. |
| `platformer_2d.pengu` | A minimal rectangle platformer using sparse-set pools, fixed timestep input and 2D drawing. |
| `first_person_3d.pengu` | First-person camera movement and mouse look over procedural 3D primitives and lit materials. |

The examples only import `orquium/src/lib` plus the in-repository adapter
sources (`../adapters/raylib/src/lib` and `../adapters/tesela/src/lib`). They
never call `raylib` directly, and they require no external textures, models,
fonts or audio files.

## Run an example

PenguScript resolves `pengu.toml` from the current directory, so run commands
from `examples/`:

```bash
cd examples
pengu install --frozen
pengu run hello_world.pengu
pengu run ui_counter.pengu
pengu run platformer_2d.pengu
pengu run first_person_3d.pengu
```

A display is required to open a window. To verify every example compiles
without opening a window:

```bash
cd examples
pengu build hello_world.pengu
pengu build ui_counter.pengu
pengu build platformer_2d.pengu
pengu build first_person_3d.pengu
```

## Controls

- `hello_world.pengu`: Escape quits.
- `ui_counter.pengu`: click **Increment** to raise the counter; **Quit** or Escape exits.
- `platformer_2d.pengu`: A/D or Left/Right moves, Space/W/Up jumps, Escape quits.
- `first_person_3d.pengu`: WASD moves, the mouse looks around, Escape quits.

The pinned dependencies in `pengu.toml` provide `orquium`, `raylib` and
`tesela`. The adapters are separate packages under `adapters/raylib` and
`adapters/tesela`; see their READMEs for their own tests and tooling. A starter
project template is intentionally deferred until the library stabilizes; these
examples are the minimal reference for now.
