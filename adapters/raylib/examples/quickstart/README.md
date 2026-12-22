# Orquium quick-start raylib example

Executable quick-start example combining `orquium-kit` with `orquium-raylib`.

```sh
cd adapters/raylib/examples/quickstart
pengu install --frozen
pengu build src/main.pengu
pengu build src/smoke.pengu
DISPLAY=:0 pengu run src/smoke.pengu
```

Manual run:

```sh
DISPLAY=:0 pengu run src/main.pengu
```

Controls and expected behavior:

- Menu starts on screen 0; the background is dark with a lighter floor band.
- Press Space to enter Play (screen 1). The orange square moves with A/D or
  Left/Right and W/S or Up/Down at 120 world units per second.
- The camera follows smoothly; render interpolation is sampled with the fixed
  clock alpha.
- Press Space again to return to Menu; movement stops while in Menu.
- Escape closes the window; the closed-window host request also stops.

The four-frame display smoke checks texture loading through `AssetTable`,
neutral draw command generation and zero skipped supported draw commands.
The headless counterpart is `packages/headless/tests/quickstart_headless.test.pengu`.

This example uses relative imports for the in-repository adapter and kit
sources while declaring only the pinned `orquium` and raylib packages; see the
F5/F6 notes in `docs/LANGUAGE_NOTES.md` about the package resolver.
