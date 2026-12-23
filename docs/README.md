<div align="center">

# Orquium Documentation

**Complete architecture, contracts, adapter guides, and references for Orquium `v1.0.0-rc`.**

[← Back to README](../README.md) · [Quick Start](QUICKSTART.md) · [API Reference](API.md) · [Raylib Adapter](../adapters/raylib/README.md) · [Tesela Adapter](../adapters/tesela/README.md)

</div>

---

## Architecture overview

Orquium separates pure simulation code from backend work through explicit data contracts. Your game imports only `orquium` (and optionally `orquium-kit`). Only your application entry point imports an adapter such as `orquium-raylib` or `orquium-tesela`.

```mermaid
flowchart TD
  App["Your Game / Application (main loop)"]
  Game["Pure Gameplay Code (scenes, systems, pools)"]
  Core["orquium (pure core)"]
  Kit["orquium-kit (optional 2D helpers)"]
  Headless["orquium-headless (scripted test host)"]
  RLAdapter["orquium-raylib (adapters/raylib)"]
  TSAdapter["orquium-tesela (adapters/tesela)"]
  RL["raylib-penguscript (window, GPU, audio)"]
  TS["tesela (immediate-mode UI)"]

  App --> Game
  App --> RLAdapter
  App --> TSAdapter
  Game --> Core
  Game -.-> Kit
  Kit --> Core
  Headless --> Core
  RLAdapter --> Core
  RLAdapter --> RL
  TSAdapter --> Core
  TSAdapter --> TS
```

> [!TIP]
> **New to Orquium?** Start with [QUICKSTART.md](QUICKSTART.md), then read [DESIGN.md](DESIGN.md) and [FRAME_CONTRACT.md](FRAME_CONTRACT.md). If you are wiring a real window right away, jump to [Using Orquium with raylib](#using-orquium-with-raylib) below.

---

## Getting started & guides

| Document | Contents |
| :--- | :--- |
| [QUICKSTART.md](QUICKSTART.md) | Step-by-step guide: install Orquium, build a pure scene, run it with `raylib`, and test it headlessly |
| [DESIGN.md](DESIGN.md) | Data model, generational storage, explicit scenes, communication, and core contracts |
| [KIT.md](KIT.md) | Optional `orquium-kit` components and systems (`Velocity2D`, `SpriteRenderer`, `Tween2D`, `FollowCamera2D`, `Collider2D`) |
| [HEADLESS.md](HEADLESS.md) | Deterministic testing with `HeadlessHost`, `ScriptedInput`, `AssetEventScript`, and `FrameRecorder` |
| [../examples/README.md](../examples/README.md) | Build, run, and control instructions for the four runnable examples |

---

## Core contracts

| Document | Contents |
| :--- | :--- |
| [FRAME_CONTRACT.md](FRAME_CONTRACT.md) | Ordered frame stages: input, fixed steps, transitions, UI, asset sync, audio, and presentation |
| [INPUT.md](INPUT.md) | Neutral `InputSnapshot`, `InputMap`, `InputGate`, key/button codes, and edge latching |
| [UI_ARBITRATION.md](UI_ARBITRATION.md) | `UiClaims`, `PointerClaim`, `CursorRequest`, and preventing click-through into gameplay |
| [RENDER_CONTRACT.md](RENDER_CONTRACT.md) | `DrawList`, `DrawCommand` ordering keys, 2D primitives, view blocks, and diagnostics |
| [RENDER_3D.md](RENDER_3D.md) | 3D material tiers, `MaterialLibrary`, lights, instancing, capabilities, and ordering |
| [ASSETS.md](ASSETS.md) | Generational typed handles, `AssetTable`, async/stage-based loading, and deferred release |
| [AUDIO.md](AUDIO.md) | `AudioFrame`, buses, fades, looping, crossfades, spatial audio, and voice limits |
| [CAPABILITIES.md](CAPABILITIES.md) | `HostCapabilities` and explicit rejection/fallback rules |
| [SCENES.md](SCENES.md) | Scene ownership patterns, transitions, and cleanup invariants |
| [SAVE.md](SAVE.md) | Explicit versioned save-data models and migration patterns |
| [DIAGNOSTICS.md](DIAGNOSTICS.md) | App-held `FrameDiagnostics` counters and runtime inspection |

---

## Adapters & UI

### raylib (`orquium-raylib`)

| Document | Contents |
| :--- | :--- |
| [../adapters/raylib/README.md](../adapters/raylib/README.md) | Installation, entry point, per-frame order, examples, and F6 limitations |
| [../adapters/raylib/docs/CAPABILITIES.md](../adapters/raylib/docs/CAPABILITIES.md) | Supported 2D/3D/audio capabilities and diagnostic behavior |
| [../adapters/raylib/docs/ASSETS.md](../adapters/raylib/docs/ASSETS.md) | Loading textures, fonts, audio, render targets, and primitive meshes |
| [../adapters/raylib/docs/NATIVE_BOUNDARY.md](../adapters/raylib/docs/NATIVE_BOUNDARY.md) | Where `unsafe` and native handles live behind `RaylibHost` |

### Tesela UI (`orquium-tesela`)

| Document | Contents |
| :--- | :--- |
| [UI.md](UI.md) | Neutral UI integration contract and lifecycle |
| [../adapters/tesela/README.md](../adapters/tesela/README.md) | Input bridge, `UiClaims` extraction, render bridge, `TeselaUiLayer`, intents, and `FontMetrics` |

---

## Using Orquium with raylib

A minimal raylib-backed app needs:

1. A `kind = "cpp"` application manifest pinning `orquium` and `raylib-penguscript` (see [`examples/pengu.toml`](../examples/pengu.toml)):

   ```toml
   [dependencies.orquium]
   git = "https://github.com/TuGatito/orquium"
   ref = "875e323"
   subpath = "."

   [dependencies.raylib]
   git = "https://github.com/TuGatito/raylib-penguscript"
   ref = "77547f8cb97845422b6913650b0f1ae64d692d95"
   subpath = "."
   ```

2. An entry point that opens the window through `orquium-raylib`, feeds `capture_raylib_input(window)` into your pure frame logic, and executes the resulting neutral `FrameOutput`:

   ```pengu
   invoke "orquium/src/lib" as orquium
   invoke "../adapters/raylib/src/lib" as raylib_adapter

   -- Inside your loop:
   frame_output.clear_frame()
   raw_input = raylib_adapter::capture_raylib_input(window)
   frame_output.draw_commands.push_clear(orquium::Color(0.06, 0.09, 0.14, 1.0), -100, 0.0)
   frame_output.draw_commands.sort_commands()
   raylib_adapter::render_frame(mut adapter_host, window, assets, frame_output.draw_commands, mut frame_output.diagnostics)
   quit_requested = raylib_adapter::process_host_requests(window, frame_output.host_requests)
   ```

3. For 3D scenes, close every 3D view with `push_end_view` before appending 2D/UI commands and call `render_frame_with_materials(...)` with a `MaterialLibrary` and `raylib_render_3d_capabilities()`. See [`examples/first_person_3d.pengu`](../examples/first_person_3d.pengu).

---

## Reference, decisions & quality

| Document | Contents |
| :--- | :--- |
| [API.md](API.md) | Generated API reference (do not edit manually; regenerate with `pengu doc`) |
| [AUDIT.md](AUDIT.md) | Release-candidate audit report |
| [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md) | Known gaps and intentional deferrals in `v1.0.0-rc` |
| [LANGUAGE_NOTES.md](LANGUAGE_NOTES.md) | Verified PenguScript compiler behavior and idioms shaping Orquium |
| [VERSIONING.md](VERSIONING.md) | Semantic versioning, v1 compatibility contract, and publication checklist |
| [TEST_MATRIX.md](TEST_MATRIX.md) | Required coverage and verification commands across all packages |
| [ADR/README.md](ADR/README.md) | Architecture Decision Records (package layout, text measurement, v1 versioning) |
| [../benchmarks/README.md](../benchmarks/README.md) | Benchmark methodology and reporting rules |
| [../benchmarks/RESULTS.md](../benchmarks/RESULTS.md) | Recorded benchmark results across phases |
