# PenguScript Language Notes

This file records the compiler and language behavior verified while building
the F0 viability spikes with PenguScript 0.4.0 (toolchain 0.1.0). The notes
explain why the public API shapes and internal patterns in Orquium look the way
they do. Compiler diagnostics are shown in Spanish by the toolchain; source
code, comments, tests and documentation remain in English.

All examples below were exercised in `/tmp` probes or in `tests/spikes/`.
Compiler behavior can evolve; re-run the spikes when the toolchain changes and
update this file with the new evidence.

## 1. Imported omens cannot be matched across realms

An omen defined in another realm can be:

- constructed by name (`module::Command::Variant(...)`);
- passed as a value to functions and methods;
- stored in fields, vectors and queues;
- queried through methods defined on the omen in its own realm.

A `match` outside the omen's defining realm is rejected, including through
selective imports. A test helper attempting to match an imported `Screen` omen
failed with:

```text
error[E0501]: «match» solo admite omens, se recibió «Screen»
```

The same match compiles inside the realm that defines the omen (including
another file of the same realm).

**Consequence for Orquium:** adapters and applications usually live in other
realms from the core, so adapters must never depend on matching core-defined
omens. Public commands that an adapter interprets use a tagged rune with
realm-local accessor methods:

- the core owns a public wrapper rune such as `DrawCommand`;
- inside the core realm, accessor methods match a private discriminator and
  return a typed optional payload, for example
  `command.as_sprite() -> SpriteCommand?`;
- adapters call accessors (`as_sprite`, `as_text`, and so on) and read public
  payload fields;
- callers append commands through typed list methods such as
  `draw_list.push_sprite(...)` and do not assemble invalid variants.

This is the same shape Tesela uses for `RenderCommand`: its adapter calls
`as_rectangle()`, `as_text()` and other accessors instead of matching an
imported command omen.

User-defined omens — scene commands, scene events, application intents and
screen markers — are defined in the user's own realm or a realm they control,
so the user can match them exhaustively. Library-level input constants can be
constructed and compared/queried, but user code should not be required to
exhaustively match a library omen. This rule is part of the design in
[DESIGN.md](DESIGN.md).

## 2. Omen payload bindings are immutable

Payload bindings introduced by `match` are const references. Mutating a scene
stored inside an omen variant through a binding fails (for example calling a
`mut` method on the bound payload gives `E0406`). Mutating a field of the omen
through a method on `@` has the same limitation when the payload is behind an
immutable binding.

**Consequence for Orquium:**

- Heavy mutable scenes do not live inside screen/mode omen variants.
- The application keeps scenes in explicit fields and uses a small unit-valued
  `Screen` omen to select behavior.
- Pausing changes the screen marker while the play scene remains in its field.
- Scene commands are popped from queues into typed mutable locals before scene
  helpers are called; systems never mutate through an omen binding.

F0 verifies this with `tests/spikes/application.test.pengu`: a `Pause` screen
skips simulation while retaining the play scene, and resuming continues from
the retained state.

## 3. Rune fields are default-constructed before constructor bodies run

For a rune with a constructor, fields are default-constructed before the
constructor body assigns them. C++ code generation rejects a parent rune whose
field type has no default constructor, even when the parent constructor
assigns that field in its body.

Observed failure: `EntityRegistry` and `ComponentPool` without default
constructors could not be fields of `PlayScene`; `PlayScene` without a default
constructor could not be a field of `Application`.

**Consequence for Orquium:**

- Container runes used as fields must provide a valid empty construction state.
- Storage runes use an explicit **unbound** state (reserved world identifier
  `0`). Unbound storage is inert: creation and insertion fail, and lookups are
  empty. A parent scene constructor replaces unbound fields with bound ones
  before exposing the scene.
- Tests must verify that unbound storage cannot create entities or accept
  components.
- Applications should prefer always-constructed scene fields initialized with a
  real world in the application constructor, resetting those scenes explicitly
  when starting a new session, rather than holding partially initialized
  optionals.

Exact public constructor signatures and the unbound-state checks are finalized
in F1.

## 4. Fields and methods share a name namespace

A private field and a public method with the same name collide. In F0, an
`Application` field named `title` with a method `title()` made the method
appear as private outside the realm and produced misleading C++ generation
errors. An earlier probe produced a similar conflict for a field named `index`
and a method `index()`.

**Rule:** use distinct names, for example private storage fields
`application_title`, `elapsed_frame_count`, `score_points` and accessor methods
`title()`, `frames_elapsed()`, `total_score()`. Do not rely on overloading
between a field and a method.

## 5. Match branches and fallback syntax

- All branches of a `match` must produce a common type, or all be void-like.
  A branch ending in a call that returns a value makes the match non-void and
  can fail when another branch is void. For effect-only matches, end each
  branch with a declaration or another void statement, for example
  `spawned_player = @spawn_player(x, y)` instead of leaving the call as the
  branch result.
- The fallback keyword is `else`, not `otherwise`. Using `otherwise` produces
  a parse error that suggests `when` or `else`.
- A match over a unit omen must still include all variants or an `else`
  fallback. A match over an imported omen cannot be written at all (section 1).
- Type inference for an omen value sometimes requires an explicitly typed
  local before the match (`current: Screen = @screen`).
- `_ = expression` is accepted in this toolchain for discarding a returned
  value; several F0 tests use it for a call whose result is checked elsewhere.
  Prefer a descriptive binding when it clarifies intent.

## 6. Generic container results lose their concrete type in wrappers

Calling a generic container method such as `Pool<T>.get`, `Queue<T>.pop` or
`EventLog<T>.visible_at` through another rune method can infer the result as an
unresolved `T?` instead of the concrete component or omen type. Assigning
`.value()` directly to an explicitly typed local from that expression fails.

**Verified workaround:**

```pengu
position_option = @positions.get(entity)
if position_option.is_none()
  return none
position: Position = position_option.value()
```

The same pattern is used for queue results before `match` and for foreign
rune values before accessing their fields. In tests, an optional returned by an
application method needed an explicit type annotation before reading component
fields:

```pengu
before_pause: scene_module::Position = application.play_player_position(entity).value()
```

Public APIs should return clear concrete types and examples should show the
typed-local pattern where the compiler needs it. This is an inference
limitation, not a reason to change storage semantics.

## 7. Map insertion does not overwrite by key

`map::insert(key, value)` does not replace an existing entry. Updating an
existing key requires removing it first or assigning through an index update
(`@map[key] = value`). In the sparse-set pool this caused stale dense indices
during swap-remove until the implementation explicitly:

1. updated the moved dense owner's sparse mapping by removing and reinserting
   its key;
2. erased the removed identity's mapping;
3. cleaned any stale mapping for an older generation of the same slot before
   inserting a new component.

Any core structure that uses `map` for lookup tables must test replacement and
swap-remove paths, not only fresh insertion.

## 8. Ranges are inclusive unless written `..<`

- `a..b` includes both bounds.
- `a..<b` is half-open.

A loop written as `for index in 0..#vector` panics at runtime on the final
out-of-range index. Use `0..<#vector` for valid vector indices or a `while`
loop that checks the length before indexing. F0 pools and registries use
explicit `while` loops with checked length comparisons for dense traversal.

`for` binds elements as read-only references by default and forbids structural
mutation of the collection during traversal. Use copy-out/write-back with an
index loop for pools and queue structural commands for creation/destruction.

## 9. Rune methods, privacy and same-realm files

- Methods live in an `enchanting Rune` block after the rune declaration; they
  are not valid inside the rune body. The block repeats generic parameters,
  for example `enchanting Pool<T>`.
- Mutating methods are declared `mut name = (...) -> ...`; calling them on a
  variable requires that variable to be mutable (`mut scene`). A mutable
  function parameter must be requested at the call site with `mut`.
- `private` is opt-in and realm-scoped. It works across multiple files that
  declare the same realm: an opaque `EntityId` with a private constructor and
  private fields can be constructed and inspected by `EntityRegistry` and
  `ComponentPool` in sibling files of the same realm, while other realms cannot
  fabricate identities. This is the foundation of the storage encapsulation.
- Systems that need private scene fields must live in the same realm as the
  scene, or the scene must expose public mutating methods that preserve its
  invariants.
- Constants or helper functions in the **same realm** called unqualified from a
  rune constructor/method can fail C++ code generation (`E0803`, undeclared
  initializer). The verified workaround is to place shared constants/helpers
  in a separate module and import it with an alias, for example
  `invoke "./constants" as constants`, then call `constants::initial_value()`
  from the rune method. F0 keeps constants in imported support modules where
  needed.

## 10. Direct mutable systems and nested scene fields

A top-level system with a mutable scene parameter works:

```pengu
movement_system = (mut scene: PlayScene, delta_time: double) -> void
```

Inside another rune method, a nested scene field can be borrowed mutably for
the call:

```pengu
scene_module::movement_system(mut @play_scene, delta_time)
```

This compiled and ran in `tests/spikes/application.test.pengu`. It confirms the
chosen application pattern: scenes remain explicit fields and systems mutate
them in place without copying the whole scene or moving it through an omen.
Function values still cannot carry mutable parameters, so schedules remain
explicit sequences of direct calls; there is no stored function-value system
list.

## 11. Test harness and toolchain behavior

- `pengu test <directory>` discovers `*.test.pengu` recursively. It expects a
  directory, not a single file path; use `pengu run <file>` for one program.
- Each `*.test.pengu` is a standalone program with `main` and imports
  `std/test`. Verified assertions include `test::is_true`, `test::is_false`,
  `test::equal`, `test::is_some` and `test::is_none`.
- A passing test program prints nothing and exits successfully.
- `pengu check <file>` works for the pure library entry point in the native
  target. With `--target js`, the compiler checks a file as an executable entry
  and reports a missing `main` for `src/lib.pengu`; JS portability is instead
  checked through the standalone spike programs, which compile cleanly with
  `pengu check --target js <test-file>`.
- `src/lib.pengu` is a library entry point, so it is not meant to be run
  directly unless a test program imports it.
- Generated `.pengu-cache` directories are build artifacts and are ignored by
  Git.

## 12. F1 implementation notes

These findings appeared while implementing and testing the production storage
and flow modules.

- **`int` is 32 bits in the portable model.** Arithmetic such as a 31-bit
  linear congruential generator overflows an `int` quickly. Use `int64_t` for
  nanosecond timestamps and totals, and keep test generator intermediates
  inside the 32-bit range. Narrowing casts from a wider integer to `int` are
  not a safe implicit conversion.
- **`#length as double` parses the cast inside the length expression.** The
  form `#samples as double` is interpreted as the length of `samples as
  double`, which fails because a vector cannot be cast to double. Parenthesize
  the length: `(#samples) as double`. This matters in benchmark reporting.
- **`map` has different method sets depending on imports.** Basic indexing,
  `.get`, `.insert` and `.remove` are available with the built-in map. Helper
  methods such as `contains_key` come from `invoke "std/map"` and require that
  import. The standard map has no `.clear()` method; production code resets a
  map field with `@field = map<K, V>{}`. Tests that use `contains_key` invoke
  `std/map` explicitly.
- **Mutating methods require a mutable receiver even for setup code.** Any
  variable that calls `create`, `destroy`, `insert`, `remove`, `push`, `pop`,
  `emit`, `publish`, `clear` or `compact` must be declared `mut`, regardless of
  whether the test treats the call as read-only setup. Error `E0406` reports
  this when a receiver is immutable.
- **Extract generic optionals into explicitly typed locals before conversion.**
  Calling `int64_t::from(optional_value.value())` directly on a value from a
  generic container can infer the value as an unresolved `T`. Bind a typed
  local first (`popped_value: int = popped.value()`) and convert that.
- **Effect-only `if` blocks used as expressions must have compatible branch
  types.** A branch whose last expression is `map.insert` (bool), `vector
  .remove_at` (value) or another non-void call can make the enclosing `if`
  expression differ from a void sibling branch. End effect-only branches with
  a void assertion, a void helper call or a binding declaration, or use
  separate `if` statements for independent actions. This is the same rule as
  `match` branches in section 5.
- **Top-level test helpers can take a mutable map parameter.** A helper such
  as `set_expected_value(mut model: map<size_t, int>, ...)` works and keeps
  reference-model test branches void and readable. Callers pass `mut model`.

## 13. Design checklist derived from these findings

Before adding a public API or example, verify:

1. Adapters never need `match` on a core-defined omen; commands use wrapper
   runes and accessors.
2. Mutable scene state lives in explicit fields, not in omen payloads.
3. New rune fields have a valid empty/unbound construction path, and unbound
   operations fail safely.
4. Field names do not collide with method names.
5. Every `match` branch has a consistent type and uses `else` where needed.
6. Half-open loops use `..<`.
7. Generic results that pass through wrappers are stored in explicitly typed
   locals.
8. Shared constants called from rune methods use a separate realm import.
9. Sparse-set map updates handle replacement and stale generations.
10. Tests cover lifecycle, stale identity, unbound state and cross-realm
    boundary behavior, not only the happy path.

## 14. F2 implementation notes

F2 added more evidence about code generation and collection behavior. Apply
these rules when extending the core.

### 13.1 Importing `std/math` and double helpers

- Use an unaliased import for the standard math realm when calling its
  primitives from library code:

```pengu
invoke "std/math"
-- calls such as math::sin, math::cos, math::sqrt, math::clamp
```

  With `invoke "std/math" as math_module`, calls through the alias generated
  C++ references to `math::sqrt`/`math::sin` while the emitted namespace did
  not contain the declared primitives, producing an `E0803` C++ compilation
  failure. The unaliased form matches how stdlib and Tesela code call these
  functions. Constants such as `math::pi` are emitted normally.
- Double extension methods such as `to_int()` come from `std/double`; import
  `invoke "std/double"` in a module that uses them. `double.to_int()` returns
  an optional and must be unwrapped (`.value()` after checking or in a proven
  conversion path).
- Do not call same-realm top-level constants or helper functions from rune
  methods (F0 finding). Put shared constants in a separate realm module such
  as `src/limits.pengu`, or implement the expression directly in the method.
- To call functions on other runes inside methods, use instance methods
  (`matrix.multiplied(other)`, `vector.added(other)`); this avoids relying on
  same-realm free-function code generation inside methods.

### 13.2 Seals lack default constructors

A `seal` generates a constructor from its underlying value but no
zero-argument constructor. Rune fields are default-constructed before a
constructor body runs, so a rune field whose type is a seal fails C++
generation when the parent is constructed or default-constructed. Default
arguments of seal type also fail for the same reason.

F2 therefore implements opaque handles, keys, buttons, axes, action IDs,
`AssetKind` and `AssetState` as ordinary runes with a private wrapping field
and a constructor accepting the underlying code (defaultable where core
default construction is needed). This preserves type distinction and lets
getters be named differently from private fields. If a future API wants a
seal in a rune field, the language first needs default construction for seals
or a different field initialization model.

### 13.3 Private constructors and cross-realm construction

A rune with a private constructor cannot be constructed from another realm.
This is useful for `DrawCommand`, `AudioCommand`, `HostRequest` and opaque
handles: consumers must use `DrawList`, `AudioFrame`, `FrameOutput` or
`AssetTable` factory methods. Tests in other realms must obtain handles from
an `AssetTable` instead of writing `TextureHandle()` or `SoundHandle()`.
Accessors and query methods on these values remain public.

### 13.4 Collection and integer conversion details

- `vector.fill` is an extension method and was not available without importing
  its defining realm; F2 clears small fixed vectors with explicit index loops
  to avoid extra imports and ambiguity.
- `size_t` does not expose `to_int64()` directly. In F2, `int64_t::from(size_t)`
  works, `size_t::from(int)` constructs a size value, and
  `int::try_from(int64_t)` returns an optional used when decoding handles.
  `as` casts between `size_t` and `int`/`int64_t` require `unsafe`; avoid them
  in pure code. Note `int` is 32-bit on supported targets while `int64_t`,
  `size_t` and vector lengths are wider.
- `size_t` arithmetic must not mix with `int` loop variables where a method
  expects `size_t`; use `size_t::from(...)` for constants and counters.
- Reassigning a local requires declaring it `mut` on first assignment. This
  applies to loop candidates and temporary conversions in tests as well as
  method locals.
- Field and method names share a namespace. F2 had to rename `FixedClock`
  fields (`fixed_step_interval`, `maximum_step_count`, `maximum_frame_delta`,
  `current_alpha`, `discarded_total_seconds`) and `UiClaims` fields
  (`keyboard_capture_enabled`, `text_capture_enabled`,
  `focused_control_identifier`) because getters with the same names produced
  C++ member conflicts. Use distinct storage and accessor names.
- Calls to mutating methods require a mutable receiver. Copies read from
  containers (for example `gamepad = @gamepads[index]`) must be declared `mut`
  before calling `set_button`, `set_axis`, `clear_frame_edges` and similar
  methods; write the copy back afterward.

### 13.5 Debugging E0803 code generation errors

When the compiler reports `E0803` for generated C++, it may print mostly
warnings after the diagnostic and hide the actual C++ error lines. To inspect
the real failure, compile the newest generated module manually with the same
standard and include directory, for example:

```sh
latest=$(ls -td tests/.pengu-cache/*/ | head -1)
g++ -std=c++20 -I "$latest" "$latest/module.cpp" -o /tmp/orquium-test
```

The resulting error list identifies whether the failure is a missing math
primitive, a member conflict or an invalid type conversion. This is only a
diagnostic technique; keep the pure library free of manual C++ compilation.

### 13.6 Documentation and API implications

- Public command contracts consumed by adapters use wrapper runes with
  accessors and private constructors. Tests and docs should show accessor
  usage, not cross-realm `match`.
- Opaque IDs and handles are useful as rune fields only when they have a
  defaultable placeholder constructor. Document that default handles/IDs are
  invalid values and never mint them in application code.
- Keep fields private and expose query methods for invariants that depend on
  valid generations or ownership (entity IDs, asset handles, world-bound
  storage).


## 14. F3 implementation findings

### 14.1 No static rune methods; normalize inline

PenguScript runes do not support `static` methods. A private helper defined
inside a rune was parsed as a field and failed. Seed normalization is repeated
inline in `Rng`'s constructor, `restore` and `reseed`; top-level helper
functions remain available outside rune methods. Watch the Park-Miller edge
case: a zero seed must map to `1`, not to the modulus, otherwise the next
product reduces to zero and the stream collapses.

### 14.2 `parent` is a reserved identifier

A test local named `parent` failed to parse even though it looked like an
ordinary identifier. Use names such as `parent_generator`.

### 14.3 JSON helpers are free functions, not Value methods

`std/json` defines `Value` as an omen and exposes `as_int`, `as_number`,
`as_text`, `as_array` and similar helpers as realm functions. Write
`json::as_int(value)` and `json::get(value, key)`; calling
`value.as_int()` is rejected. Because omens from another realm cannot be
matched in user code, the CRUD reference uses only these accessors and never
matches `json::Value`.

### 14.4 Omens in rune fields and branch typing

Storing an arbitrary omen directly as a rune field risks default-construction
failure. The application reference stores a small screen code and converts it
to the public `Screen` omen through `screen_of`, keeping the rune
constructible. In `if` and `match` branches, a branch ending in a non-void call
must end with an assignment or other void expression so branches share a
common type; this matters when ignoring boolean returns from pool methods or
despawn helpers.

### 14.5 Mutable locals and optional inference

Loop accumulators, clamped values (`combined`, `difference`) and copied
components that are modified (`velocity`) must be declared `mut` at first
binding. As in F1/F2, assign generic option `.value()` results to explicitly
typed locals before reading fields; expressions such as
`positions.get(entity).value().y` lose the concrete component type in current
code generation.

### 14.6 Pure reference layout

Pure reference fixtures live under `tests/support/reference/` and are imported
with relative paths by tests and benchmarks. Each fixture declares its own
realm and imports core through `../../../src/lib`. Top-level functions in the
fixture realm access private fields only within the same realm; tests use the
exported top-level query and helper functions instead of matching example
omens across realms. The flat runnable examples under `examples/*.pengu` each
declare a `main` and import adapters relatively while resolving core through
the package's pinned `orquium` dependency.

## 15. F4 raylib adapter findings

### 15.1 `host` is a reserved identifier in binder contexts

A parameter named `host` in adapter functions produced parser diagnostics such
as `se esperaba un identificador en los parámetros` even though it looked like
an ordinary name, likely because `host` is reserved by the platform/target
syntax. Use `adapter_host` for host-state parameters and keep the reserved word
out of identifiers.

### 15.2 Cross-realm handle type names collide with core handles

When the adapter imports both `orquium` (which defines `TextureHandle`,
`FontHandle`, `SoundHandle`, `MusicHandle` and `RenderTextureHandle`) and the
raylib package (which defines wrapper runes with the same short names), method
lookups on `penguray::TextureHandle`/`FontHandle` can fail with diagnostics such
as `el rune «TextureHandle» no tiene «width»` or `no tiene «measure»` even
though the methods exist in the dependency source. Free functions such as
`penguray::measure_text_ex` work, and raw raylib struct fields can also be
opaque across package aliases when same-named types exist in the core realm.

The adapter resolves this by storing raw raylib resources in `RaylibHost` and
calling raw bindings inside its own `unsafe` blocks, while still using the
safe `Window`, `FrameGuard` and `AudioDevice` wrappers. Public gameplay code
never sees these handle/method collisions because it only receives Orquium
types and adapter functions.

### 15.3 Raw rune construction needs explicit values

Raw binding structs without defaults (for example `RenderTexture` with its
three fields) cannot be created with `RenderTexture()` from adapter code. Use
an unsafe expression result when constructing a raw value from a native call:

```pengu
target: raylib_raw::RenderTexture = unsafe
  raylib_raw::LoadRenderTexture(width, height)
```

and keep the value only in a map or local; do not try to zero-initialize it
first.

### 15.4 Field/method name collisions recur in host configuration

`RaylibHost` initially used fields `font_loading_size`, `render_target_width`,
`render_target_height` and `maximum_voice_count` alongside getter methods with
the same names. C++ codegen rejected the generated definitions as conflicting
declarations and assignments to read-only members. Store configuration in
distinct fields (`configured_font_size`, `configured_render_target_width`,
`configured_render_target_height`, `configured_maximum_voice_count`) and keep
public getter names separate.

### 15.5 Default handle construction is private across realms

Core `FontHandle`, `TextureHandle` and `SoundHandle` constructors are private,
so examples/tests in another realm cannot write `FontHandle()` for a default
font placeholder. A default handle can be obtained from another public core
value (for example `TextDrawCommand().font`) or from `AssetTable` requests. The
adapter's text renderer still accepts handle code 0 as the host default font
because commands constructed inside the core carry that value.

### 15.6 Adapter smoke needs one window per process

raylib/GLFW maintains a single active window per process; opening a second
`Window` while the first is alive panics with `could not open the window
(another window is already active or GLFW/OpenGL failed)`. A display smoke must
open one window and audio device and pass them into its session helper instead
of creating nested windows. `DISPLAY=:0` was available in the F4 development
environment for real-window smoke runs; headless unit tests do not open a
window or audio device.

## 16. F5 Tesela and UI integration findings

### 16.1 Map updates on existing keys

`map` assignment `@map[key] = value` panics when the key is absent, and
`insert` does not replace an existing key. Use remove-then-insert or an
explicit membership branch for both new and existing keys. Multiple `_ =`
discard assignments in one scope can also trigger an immutability diagnostic;
prefer remove/insert or binding the result to a named local where a boolean is
needed.

### 16.2 Methods need `enchanting` and mutating methods need `mut`

Forgetting `enchanting Rune` leaves methods parsed as fields. Mutating methods
must be declared `mut method = (...)`; otherwise C++ codegen rejects writes to
read-only `this`. On external dependency types (for example
`InterfaceContext.theme()`, `.open_column()`), importing the module that
defines the type (for example `tesela/src/lib` and `tesela/src/theme`) is
required before method/field lookup resolves.

### 16.3 Cross-package field access and type-name collisions

Reading fields returned from dependency packages can require an explicitly
typed local. When two imported realms expose the same short rune name (for
example Orquium `Color` and `std/color` `Color`), field lookup on an inferred
value can resolve the wrong rune. Tests that need to inspect Orquium payload
colors use a small helper realm that imports only Orquium; production bridge
code reads fields inside its own realm where types are unambiguous.

### 16.4 Data-backed TextMeasurer works with a closure

Tesela's `TextMeasurer(function<(TextMeasureRequest) -> TextLayout>?)` accepts
a closure that captures a `FontMetricsBook` value by copy. Read-only data
metrics need no global state, no mutable capture and no Tesela API extension.
The closure calls a same-realm top-level measurement function and compiled
cleanly. Missing font identifiers must be handled explicitly; default empty
layout and opt-in fallback are both tested.

### 16.5 Immediate-mode click visibility

Tesela's `finish_frame()` runs interaction after widget declarations. A
button's `clicked` state becomes visible to `button()` on the next frame's
declaration. The reference bridge therefore queues an intent on that next
declaration and drains it at the following frame start; the release frame
itself does not report a click. Tests assert this exact timing and that the
intent drains once.

### 16.6 Same-repository dependency commits must align

The package resolver treats two git dependencies on the same repository URL as
a conflict even when they use different `subpath`s and commits. A standalone
example package therefore imports the in-repository adapter sources by relative
path while declaring only the pinned `orquium`, `tesela` and raylib packages.
The pure `orquium-tesela` package and `examples/` depend on the same pinned core
commit as the F4 adapter's core dependency.

## 17. F6 3D adapter and audio findings

### 17.1 Same short-name types across dependency realms

The raylib safe wrappers expose `MaterialHandle`/`ShaderHandle` with the same
short names as the pure core. Calling wrapper methods inside a module that
imports both realms can resolve the method receiver to the wrong rune
(E0506-style errors). Keep a dedicated helper module/realm
(`adapters/raylib/native/raylib_wrapper_support.pengu`) that imports only the
wrapper realm and exposes small top-level functions such as
`material_set_shader` and `shader_set_location`; the executor calls those
functions instead of methods on ambiguous values.

### 17.2 Private core handles still need placeholder construction

Core handle constructors are private, so tests/examples outside the core realm
cannot write `TextureHandle()` or `ShaderHandle()`. For portable default
placeholders obtain an invalid handle from another public core value (for
example `SpriteDrawCommand().texture`) or from `MaterialProperties()` defaults;
adapter code requests real handles through `AssetTable`.

### 17.3 3D view blocks are consumed up to push_end_view

The raylib executor scans forward from a `view_3d` command until it finds a
matching `push_end_view` (or the end of the draw list), collecting lights and
mesh commands. Any 2D/UI command placed before `push_end_view` is consumed as
part of the 3D block and skipped. Always emit `push_end_view` after 3D
geometry and before extracting HUD/UI commands.

### 17.4 Do not mix relative core imports with a git core dependency

A standalone example package that depends on `orquium` by git ref must import
core modules through the dependency (`orquium/src/lib`). Importing the same
repository sources by relative path creates duplicate declarations of realm
`orquium` types, causing duplicate runes/type mismatches. Relative imports are
only appropriate for sibling in-repository adapter sources without a
conflicting git declaration (as in `examples/`).

### 17.5 Raw 3D resources require active window context

raylib shader compilation and mesh upload need an active GL context; the
`load_shared_material` and shader-profile loaders therefore execute inside the
asset request processing step after the window is open. Destroying the
`RaylibHost`/handles after the window still exists releases VAOs and shader
programs cleanly; the historical 3D display smoke confirmed unload order.


## 18. F7 package and kit findings

### 18.1 Helper functions calling methods on snapshot parameters can trip E0610

Passing an `InputSnapshot` through a top-level helper that immediately called
`was_key_pressed`/`is_key_down` inside an `if` produced the IR safety error
`E0610` ("temporary used without initialization") in a package example even
though equivalent calls compiled in tested loops. The reliable workaround is
to keep the input/screen check inline in the same top-level system function
that receives the snapshot (or have the caller pass an already computed bool).
The quick-start scene therefore checks Space directly in `step_scene`.

### 18.2 Private-handle and EntityId fields need default-safe storage

Rune fields are default-constructed before the constructor body. A custom kit
rune storing `EntityId` or a core handle directly in a non-optional field
fails C++ code generation because the core private/default constructors are
not accessible from another realm. Handle-bearing components such as
`SpriteRenderer` accept a required handle constructor parameter and rely on the
core handle type's public C++ default construction, while `CollisionPair`
stores `EntityId?` optional fields and exposes `first()`/`second()` optional
accessors. Keep invalid/dummy values out of public constructors; obtain real
identities/handles from the core or public factories.

### 18.3 Constants in an internal realm are not re-exported by package alias

Kit constants used by rune default arguments live in a separate imported realm
(`orquium_kit_constants`) to avoid same-realm codegen pitfalls. Consumers
importing only the package entry alias cannot name those internal realm
constants directly, so `src/lib.pengu` also exposes public `const` aliases in
the public realm (easing codes and default durations). Imported modules in the
public realm merge with the package entry; helper realms remain private.

### 18.4 Relative imports for in-repository kit/adapter examples

The flat `examples/` package declares pinned `orquium`, raylib and Tesela
dependencies, then imports in-repository adapter sources by relative path. The
adapter source itself imports `orquium/src/lib`, which resolves through the
enclosing package's pinned core dependency. Do not also declare a git
dependency on the same repository subpath/commit when relative imports are
used; the resolver can reject conflicting same-repo references.

### 18.5 Optional package manifests and locks

`orquium-headless` and `orquium-kit` are separate packages with their own
`pengu.toml`/`pengu.lock` pinned to a concrete core commit. Run
`pengu install` after editing a manifest, commit the generated lock, and keep
each package's `pengu test tests` self-contained. Root core tests do not
import these optional packages; headless integration tests import the kit
example relatively and resolve core through the headless package dependency.


## 19. F8 final audit and template findings

### 19.1 Match pattern binding names share generated C++ scopes

Extra local declarations inside an omen `match` branch can collide with
payload bindings from another branch in generated C++ scope (for example a
local `entity` declared in a `Spawn` branch resolved to the `Despawn(entity)`
binding and failed C++ compilation as undeclared). Give payload bindings and
branch locals distinct descriptive names (`despawn_target`, `spawned_entity`)
when multiple branches are present.

### 19.2 Branch result typing requires a void statement in effect-only branches

An effect-only `if`/`match` branch ending in a function that returns `bool`
has type `bool`; the other branch is `void`, producing E0501. End the effect
branch with a local binding/assignment or call the cleanup helper through a
local assignment so every branch is void.

### 19.3 `pengu doc` output shape

`pengu doc --out <path> --force` writes a single generated document for the
package (with all source files/modules) and uses a Spanish generated header.
The pinned toolchain discards `--` symbol comments from its AST, so generated
module summaries come from file header comments while detailed docs remain in
source and Markdown guides. Commit the generated output as `docs/API.md` and
regenerate it when public surface/version changes.

### 19.4 Test helper snapshots and UI claims

Core UI tests use `UiClaims.add_pointer_region(PointerClaim(...))`,
`capture_keyboard`, `set_modal` and `InputGate.begin_frame(raw, claims,
modal_override)`; creating a raw snapshot requires declaring it mutable before
calling setters, and handle-code arithmetic tests must use a code outside the
current record table (a nearby `+1` may equal another live slot's handle).
