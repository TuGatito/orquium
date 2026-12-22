# Orquium v1 Design

## 1. Purpose

Orquium is a pure PenguScript library for building serious games and
applications with explicit data-oriented code. The application owns the main
loop, the scene data and the order in which systems run. Orquium supplies safe
storage primitives, deterministic frame boundaries and backend-neutral
descriptions of input, rendering, UI claims, assets and audio.

The design targets the current PenguScript language (0.4.0) without compiler
changes. Language constraints discovered during F0 are part of the contract,
not incidental details; see [LANGUAGE_NOTES.md](LANGUAGE_NOTES.md).

## 2. Design rules

1. **Explicit state.** Scenes are runes with named component pools, resources,
   command queues, event logs and draw lists. There is no heterogeneous world,
   runtime type registry or `get<T>()`.
2. **Explicit control flow.** Systems are direct functions called in a visible
   order. There is no runtime system scheduler, hidden lifecycle discovery or
   stored callback collection.
3. **Deferred structural change.** Spawning, despawning and adding or removing
   components go through command values applied at named synchronization
   points. No structure changes while a pool is being traversed.
4. **Values at boundaries.** Components, commands, events and render/audio
   descriptions contain values, small identifiers and opaque handles. They
   never contain references, pointers, backend objects or callbacks.
5. **Safe failure.** Invalid identities, stale handles, foreign worlds, unbound
   storage and exhausted budgets are reported through return values and
   diagnostics. They do not corrupt state.
6. **Backend neutrality.** The core package imports no backend, UI library or
   native module. Adapters translate neutral values into platform operations.
7. **Single-threaded v1.** Systems run sequentially. Parallel scheduling is not
   part of the contract.
8. **No language workarounds leaked to users.** Compiler limitations are
   contained in documented API shapes and patterns.

## 3. Package layers

- `orquium` — pure core in this repository. Contains storage, flow, time,
  input, math, render, audio, assets, UI claims, random generation and
  diagnostics.
- `orquium-kit` — optional pure helpers composed from the core.
- `orquium-headless` — pure simulated host for deterministic tests, replay and
  automation.
- `orquium-raylib` — separate `kind = "cpp"` adapter for windowing, GPU,
  audio and asset loading.
- `orquium-tesela` — pure integration that maps Tesela UI to core input,
  claims and draw commands.

The core never imports an adapter. An application imports the core and the
adapters it chooses, and only its backend entry point knows the adapter types.
See [ADR 0001](ADR/0001-package-organization.md).

## 4. Terms

- **World** — one isolated entity and component namespace identified by a
  positive integer.
- **Entity** — an opaque identity with an associated generation.
- **Component** — a user-defined value stored in a typed `Pool<T>`.
- **Scene** — a user-defined rune that owns one world's registry, pools,
  resources and transient communication values.
- **System** — a direct function that reads or mutates scene state.
- **Command** — a deferred structural or logical request stored in a
  `Queue<T>`.
- **Event** — a small value published through an `EventLog<T>` for observers.
- **Screen** — a small application-level marker describing which mode is
  active.
- **Application** — a user-defined rune holding persistent state, explicit
  scenes and the active screen.
- **Host** — code that polls the platform and presents output (backend or
  headless simulator).
- **Adapter** — a package that implements the host for one backend.

## 5. Identity and worlds

### 5.1 World identifiers

- A world identifier is a positive integer in the public API.
- Identifier `0` is reserved for the **unbound** state required when the
  compiler default-constructs rune fields before a constructor body assigns
  them. Unbound storage is inert: it creates no entities, accepts no inserts
  and appears empty.
- Applications allocate distinct positive world identifiers for distinct
  scenes when isolation matters. A world identifier is a value, not a
  reference to allocated memory.
- An entity, pool or lookup belonging to another world is rejected.

### 5.2 Entity identity

`EntityId` is an opaque value with three private pieces of data:

- world identifier;
- storage slot index;
- generation number.

Only the owning `EntityRegistry` constructs an `EntityId`. Public operations
can query the world, index and generation and compare identities, but cannot
fabricate one or mutate its fields.

Generations start at `1`. When an entity is destroyed, the current generation
is incremented before the slot can be reused. A slot is retired permanently
once incrementing would exceed the configured generation limit; it is never
recycled back to generation `1`. Reusing a slot therefore always produces an
identity different from every earlier identity for that slot.

The consequences are:

- An old identity can never address a newer entity in the same slot.
- Repeated despawn/spawn cycles eventually retire slots instead of silently
  aliasing.
- `EntityRegistry` tracks alive and retired slots separately. Retired slots
  count against slot storage and are not returned by creation.
- A registry that reaches its generation limit for a slot keeps functioning
  for other slots; exhaustion is a per-slot condition.

### 5.3 EntityRegistry

Responsibilities:

- create identities for its world;
- destroy live identities exactly once;
- report whether an identity is alive and belongs to this world;
- provide live and retired counts;
- provide deterministic access to live identities by index for diagnostics and
  stable ordering;
- return dead, foreign, already-destroyed or unbound state as a value.

Required semantics:

- `create()` returns an optional identity. It returns no value when the
  registry is unbound or cannot allocate a slot.
- `destroy(identity)` returns `true` only for an alive identity of this world.
  It invalidates the identity before that slot can be reused.
- `is_alive(identity)` checks world membership, slot bounds, generation and
  alive state.
- Creating an entity does not automatically create components. The scene's
  spawn helper is responsible for inserting all required components and
  rolling back on failure.
- Iterating live identities does not promise insertion order across
  destruction. When order affects simulation or rendering, callers sort by a
  stable key such as the identity value or maintain their own ordered list.
- The registry may be default-constructed only as an unbound placeholder for
  rune composition. Public mutating operations reject it until replaced by a
  bound registry; an unbound registry is never exposed by a properly
  constructed scene.

F1 public surface: `EntityId` exposes `world()`, `index()`, `generation()`,
`belongs_to_world(world_identifier)` and `equals(other)`. `EntityRegistry` is
constructed with a positive world identifier and an optional generation limit
(default 1000, must be at least 1); a default constructor creates an unbound
placeholder. Its queries are `world()`, `generation_limit()`, `is_bound()`,
`is_alive(identity)`, `alive_count()`, `retired_count()`, `slot_count()` and
`alive_at(slot)`. Mutating operations are `create()` and `destroy(identity)`.
Alive and retired counts are maintained in O(1). Reuse takes the most recently
freed slot first and assigns its incremented generation. When a slot at the
generation limit is destroyed, its generation is not incremented further and
the slot is retired permanently, avoiding integer wraparound.

### 5.4 Entity lifecycle protocol

A scene centralizes spawn and despawn in helper methods. Systems enqueue
commands that invoke those helpers; the helpers are also available for setup
code during scene initialization.

**Spawn helper**

1. Ask the registry for a new identity.
2. Insert every required component into its pool.
3. If any insertion fails, remove the components already inserted and destroy
   the identity; do not expose a partially initialized entity.
4. Emit a spawn event only after all required components exist.

The returned identity is only valid after step 4. A failed spawn returns no
value and leaves no live entity behind.

**Despawn helper**

1. Validate that the identity is alive in the registry.
2. Remove the identity from every pool that can contain it. Removal of an
   absent component is not an error.
3. Destroy the identity in the registry.
4. Emit a despawn event after invalidation.

Removing before invalidation ensures a despawned identity cannot observe or
keep components attached. If a pool removal unexpectedly fails, the scene
validator and diagnostics report an invariant violation; the helper does not
silently leave a live identity with inconsistent storage.

**Same-frame and stale commands**

Commands are applied in FIFO order at a synchronization point. There is no
special resurrection rule:

- A command mentioning a dead, foreign or old-generation identity is consumed
  and ignored, and the scene increments a stale-command diagnostic.
- A despawn command followed later by a spawn request creates a new identity
  when the spawn executes.
- A spawn command creates its identity when it executes; later commands can
  reference it only if the application already knows that identity.
- A destroy request for an identity that does not exist yet is ignored at that
  point in the queue; a later spawn is not cancelled.
- Commands enqueued while a drain is running are appended and wait for the
  next drain.

## 6. Component storage

### 6.1 Pool<T>

`Pool<T>` is a typed sparse set:

- a sparse map from entity slot to dense index;
- a dense vector of components;
- a dense vector of owning `EntityId` values.

The dense owner vector stores the full identity, including world and
generation, so every lookup validates generation and world, not only the slot.
The pool stores its owning world identifier and rejects inserts or lookups for
another world.

Operations:

- **insert(identity, component)** — inserts a new component or replaces the
  component of a currently stored identity. Before inserting, it cleans any
  stale sparse mapping left by an older generation of the same slot. It
  returns a boolean and does not require `T` to be default-constructible.
- **get(identity)** — returns an optional copy of the component only when the
  identity belongs to this world and matches the stored generation.
- **remove(identity)** — removes the component if present and returns whether
  anything was removed.
- **entity_at(index)** — returns the dense owner identity at an index for
  iteration, or no value if out of range.
- **length()** — number of stored components.
- **clear()** — removes all entries and returns the pool to an empty state for
  its world.

Removal uses swap-remove: the last dense entry moves into the removed entry's
position, its sparse mapping is updated, and the removed mapping is erased.
This is O(1) expected time but does **not** preserve insertion order. A dense
traversal of the same pool is deterministic for the same sequence of
operations, but order-sensitive gameplay must sort by identity or keep its own
ordered list.

`Pool<T>` does not know whether an identity is still alive in a registry. It
validates only its own stored identities. Scene despawn helpers must remove
every component before destroying an identity, and a scene validator checks
that no pool contains a dead identity. If a caller destroys an identity without
removing its components, the stale entry remains attached to the old identity
until it is overwritten by a newer generation of the same slot, removed through
the old identity, or cleared. Full generation checks ensure the new identity
cannot read that stale entry, and inserting the new generation cleans the old
slot mapping before storing the new component. Scene code must not rely on
this misuse; despawn removes pool entries first.

F1 public surface: `Pool<T>` is constructed with a positive owner world (or
defaults to unbound). Queries are `world()`, `is_bound()`, `length()`,
`is_empty()`, `contains(identity)`, `get(identity)`, `entity_at(dense_index)`.
Mutating operations are `insert(identity, component)`, `remove(identity)` and
`clear()`. `get` returns an optional copy; `insert` returns a boolean and
replaces an existing entry for the same identity; `remove` returns whether an
entry was removed. No capacity hint API is exposed because the current
standard vector does not expose reservation or capacity control. Capacity and
allocation behavior are documented rather than promised.

### 6.2 Access and mutation pattern

Pools return copied component values for reading. Systems use the copy →
compute → write-back pattern:

1. read a component or two from their pools;
2. compute a new value;
3. replace the relevant components with `insert`;
4. release all temporary values before continuing.

Holding a component reference across calls that mutate the same scene is not
part of the public usage pattern. The borrow checker is conservative, and
references escaping into components or commands are forbidden. Components are
expected to be small values suitable for copying; large payloads are stored in
assets and referenced through handles.

Iteration obtains an identity from a dense owner index, looks up the component
values it needs, computes one entity at a time, and writes each result back.
Structural changes generated during traversal are queued and applied later.

### 6.3 Capacity and allocation

V1 uses dynamic storage from the standard library. There is no fixed-capacity
pool contract and no allocator parameter. Pools grow as needed; the language
does not provide const generics for capacity-parameterized runes. Capacity
hints are deliberately deferred: if the standard library exposes reliable
reservation, an optional hint can be added without changing semantics.
Capacity-neutral APIs keep the design open for a future code-generated or
allocator-aware variant.

### 6.4 Why there is no generic world

A rune cannot store a heterogeneous collection of arbitrary `Pool<T>` values
without type erasure, raw storage or runtime type identity, none of which is
available safely in PenguScript. Scenes therefore declare their own pools as
named fields. That makes storage explicit, statically checked and monomorphized
for each component type.

## 7. Communication

### 7.1 Shared scene fields

Systems communicate through the scene's explicit fields: components, scene
resources and application state. A system call is a direct function call with
a borrowed scene, for example:

```pengu
movement_system = (mut scene: PlayScene, delta_time: double) -> void
  -- read, compute, write back
```

The call site passes the mutable scene explicitly. The order of such calls is
the schedule. There is no stored system list because function values cannot
have mutable parameters.

Resources are ordinary fields of the scene or application (camera state,
score, wave configuration, selection state). They are copied and replaced with
the same discipline as components; large resources live behind handles or in
the application layer.

### 7.2 Command queues

`Queue<T>` is a generic FIFO buffer used for deferred mutations and intents.
The scene defines its own command omen, so its commands are specific to that
scene and its invariants:

```pengu
omen PlayCommand
  SpawnBall(double, double)
  DespawnEntity(EntityId)
  AddVelocity(EntityId, Vector2)
```

A scene method drains the queue at a synchronization point:

- The drain budget is an explicit limit.
- The drain consumes commands in FIFO order, up to the smaller of the budget
  and the number of commands present when the drain starts.
- Commands added during the drain are processed in the next drain, not in the
  current one.
- Every consumed command counts toward the applied count, including commands
  ignored because they reference stale identities.
- Remaining commands stay queued for a later drain.
- The queue offers optional removal, length, clearing and compaction of the
  consumed prefix. The scene records peak queue length when diagnostics are
  enabled.

F1 public surface: `Queue<T>` is default-constructible and empty. It provides
`push(value)`, `pop() -> T?`, `length()`, `is_empty()`, `clear()` and
`compact()`. A pop from an empty queue returns no value. When the queue
becomes empty the backing vector is cleared immediately. Otherwise, a consumed
prefix of at least 64 elements that is at least half the backing length
triggers O(remaining) compaction, preserving FIFO order and bounding the
popped prefix. `compact()` can be called explicitly at any time. Push, pop and
compaction are amortized O(1) per element in steady use.

Commands are data, not callbacks. A command describes a request; the scene
validates and executes it in its own realm. This is what allows user-defined
commands to use exhaustive `match` while library-defined contracts use
accessor-based values (see section 9.1).

Recommended use:

- Systems enqueue structural operations rather than changing pools while
  traversing them.
- A scene may expose direct helper methods for initialization, and the same
  helpers execute commands.
- A transition or screen reset clears or discards scene-local pending commands
  and events according to the application's policy; stale transient data from
  an old screen must not be interpreted as commands for a new screen.

### 7.3 Event logs

`EventLog<T>` is a double-buffered publication log:

- **pending** — events emitted since the last publication;
- **visible** — events made available to readers by the last publication.

`emit(event)` appends to pending. `publish()` replaces visible with pending and
clears pending. Events emitted after `publish()` wait for the next
publication. Publishing an empty pending batch makes the visible batch empty.
Reading visible events does not consume or modify them; a new publication or
an explicit clear replaces them. `visible_count()`, `pending_count()` and
`visible_at(index)` provide counts and indexed read access with safe bounds
checks. `clear_visible()` clears only the visible batch while preserving
pending events; `clear()` clears both batches.

Events are small copyable values such as score changes, hits, deaths or
publication of completed actions. They are not handles to mutable scene state
and do not carry references. Handlers respond to events by mutating explicit
fields or enqueuing commands, never by calling back into the emitter during
publication.

There is no global event bus. A scene has its own log; communication between
screens goes through application intents, explicit application methods or a
new scene initialized from persistent application data. Publishing is always
explicit so tests and replays can place it at defined boundaries.

### 7.4 Application intents and transitions

The application owns a small queue of intents produced by UI and application
code (for example, "start play", "resume", "save", "open settings"). Intents
are values and are processed at the start of a frame before simulation, as
described in [FRAME_CONTRACT.md](FRAME_CONTRACT.md). A transition changes the
active screen at a safe boundary, resets transient state of the old screen and
retains persistent application state.

## 8. Scenes, systems and application

### 8.1 Scene rune pattern

A scene is a user-defined rune, not a library base class:

```pengu
rune PlayScene
  private registry: EntityRegistry
  private positions: Pool<Position>
  private velocities: Pool<Velocity>
  private players: Pool<Player>
  private score: int
  private commands: Queue<PlayCommand>
  private events: EventLog<PlayEvent>
  private draw_commands: DrawList
```

Recommended invariants:

- The registry, every pool and the world identifier use the same positive world.
- Required component sets are established by the scene's spawn helper.
- Systems and helpers for the scene live in the same realm when they need
  private fields; otherwise the scene exposes deliberate public mutating
  methods that preserve its invariants.
- `register` state, commands, event logs and draw lists are transient scene
  state. They are cleared on reset and not carried across a screen transition
  unless the application explicitly retains the scene object.
- The scene owns no backend types, raw resources or references.

The scene may expose:

- spawn/despawn helpers;
- add/remove component helpers for optional components;
- command enqueue, drain, event publication and reset methods;
- typed read accessors that return component copies or values;
- a sanity validator built from its own pools.

The validator is written per scene because generic reflection over arbitrary
pool fields is not available. It checks at least that every dense owner is
alive in the registry and belongs to the world, that every sparse mapping
points to the matching dense owner, that there are no duplicate dense owners,
and that scene-specific required-component rules hold. Tests run validators at
boundaries; diagnostics counters expose ignored commands and invalid state.

### 8.2 Systems

A system is a top-level function, typically in the scene's realm:

```pengu
movement_system = (mut scene: PlayScene, delta_time: double) -> void
```

Conventions:

- Systems receive only the state they need. A system may also accept an input
  snapshot or read-only constants from its realm.
- Systems do not store callbacks and do not discover each other. The
  application calls them in an explicit order at each simulation point.
- Systems must not structurally mutate a pool during traversal. They enqueue
  commands or call a helper outside a traversal.
- Systems do not import backend modules. They append neutral commands to the
  scene's draw list or return values for the application to render.
- Fixed-step systems use the fixed delta time and fixed-step timing values;
  variable update code uses interpolation alpha and frame timing for
  presentation, menus or non-authoritative motion.
- Input edges (just pressed/released) are latched for the first fixed step;
  held state is available every step. See the frame contract.

Recommended explicit order inside one fixed step:

1. Read latched input into gameplay state or intent fields.
2. Drain spawn/structural commands from input.
3. Run simulation systems.
4. Drain structural commands generated by simulation.
5. Publish gameplay events and process visible events for the next step or
   presentation.
6. Let the application request a transition if a rule fired.

The order is code, not a data structure. Tests exercise that order and make it
part of the application's contract.

### 8.3 Application and screens

An application rune holds:

- persistent state that survives screen changes (title, settings, save data,
  score across sessions, asset tables);
- explicit scene/state fields, one per concept (menu state, play scene, editor
  state);
- a small marker value describing the active screen;
- pending application intents and an optional transition request.

```pengu
omen Screen
  Loading
  Menu
  Play
  Pause
  Editor

rune Application
  private screen: Screen
  private title: string
  private total_score: int
  private play_scene: PlayScene
  private menu_state: MenuState
```

Two language facts shape this pattern:

1. Omen payload bindings are immutable in `match`, so a heavy mutable scene
   cannot live inside a screen omen variant and still be mutated by systems.
   Scenes stay in explicit application fields.
2. A direct system call can borrow a nested scene field:
   `movement_system(mut @play_scene, delta_time)`. The application method
   calls systems on its own fields instead of moving the scene into an omen.

Screen semantics:

- `Screen` is a small realm-local omen (unit variants or copyable metadata
  only). The application matches it in its own realm.
- Pause is a screen change that skips gameplay simulation while retaining the
  play scene field. Resuming continues from the retained state.
- Starting a new play resets the play scene (or constructs a fresh scene
  value) explicitly. Persistent application state is not reset.
- Scene-specific state that is only valid while its screen is active is reset
  or cleared on exit. Inactive scenes can remain in memory for fast resume or
  background display.
- There is no generic heterogeneous scene stack. A real stack or overlay is
  modeled by explicit fields, nested runes or data owned by the application.
  This keeps ownership visible and avoids type erasure.
- UI intents and transition requests are application-level values. A UI
  button does not mutate the scene directly; it enqueues an intent that is
  validated and applied at the next safe boundary.

### 8.4 Frame orchestration

The application owns the frame method/function; the core does not provide a
runner that calls user callbacks through stored function values. The frame
steps and ordering are specified in [FRAME_CONTRACT.md](FRAME_CONTRACT.md):

1. host polls input and host events;
2. core updates asset state and the application applies pending intents;
3. input is finalized and gated using previous UI claims;
4. fixed-step loop runs systems and drains explicit synchronization points;
5. variable update runs for presentation, UI/menu or non-authoritative state;
6. screen transitions requested during this frame are applied at the boundary;
7. simulation and UI append neutral draw commands; UI claims and intents are
   produced for the next frame;
8. the host submits, presents, releases deferred resources and clears
   per-frame buffers.

The application decides which systems run for each screen and how a transition
is applied. The frame contract fixes the ordering guarantees that adapters,
UI and tests rely on.

## 9. Backend-neutral contracts

### 9.1 Cross-realm command shape

PenguScript allows a value of an imported omen type to be constructed and
passed to functions, but a different realm cannot `match` that imported omen
(refer to the language notes). Adapters and user applications usually live in
different realms from the core. Therefore public contracts that adapters must
interpret — draw commands, audio commands, asset events, host requests — are
**tagged runes with realm-local accessor methods**, not raw omens that the
adapter matches.

Pattern:

- The core defines a public command rune with a private discriminator and
  private payload storage or public payload-specific runes.
- The core provides realm-local accessors such as
  `command.as_sprite() -> SpriteCommand?`, `command.as_text() -> TextCommand?`.
  The accessor matches the private discriminator inside the defining realm and
  returns a typed optional payload.
- Callers append commands through `DrawList` methods or factories, not by
  assembling invalid variants.
- Adapters call the public accessors. They never need to `match` a core omen,
  and they never receive a type-erased object.

User-defined omens (scene commands, events, screens, application intents) are
defined in the user's realm, so those omens are matched exhaustively there.
This split is intentional and is validated by the F0 application spike.

Adapters also never need to match library-defined small enums to do their
job: input values are queried through `InputSnapshot` methods, and render/audio
payloads are read through typed accessors. Standard values may still be
constructed by users and passed to core methods.

### 9.2 Draw contract

`DrawList` is an ordered collection of neutral draw commands. Systems append
commands; the host consumes them in order after extraction and explicit
sorting. Commands contain values and asset handles only.

- **2D (implemented in F2):** view/camera begin/end, viewport and render-target
  selection, scissor clip, sprites with texture handle and source/destination
  rectangles, filled and outlined shapes, rounded rectangles, circles, lines,
  text with font handle and size, and blend state.
- **3D (contract frozen in F2, execution implemented in F6):** views with
  `Camera3D`, mesh and material handles, transforms, directional/point/spot
  lights within declared limits, instancing, render-state controls, and
  clear/depth operations.
- Ordering is explicit: layer, depth key, submission order and identity-based
  stable tie-breaking where required. Opaque and transparent passes follow a
  documented policy per command type; adapters may batch only when it does not
  change observable order or blending.
- UI commands are appended in a UI layer after world commands unless the
  application explicitly inserts them elsewhere.
- Missing, failed or released asset handles cause the command to be skipped
  with a diagnostic when the adapter executes it; no invalid backend resource
  access is performed.

### 9.3 Input, actions and capture

`InputSnapshot` is the neutral description of one host poll: keyboard state and
edges, pointer position/buttons/wheel, touch contacts, gamepad buttons/axes,
text input, focus, viewport size and device pixel ratio. It contains no
backend codes.

- Neutral key/button values are public and constructible. `InputSnapshot` and
  `InputGate` expose queries such as key held/just pressed/just released,
  pointer state and text available.
- `ActionId` is a small serializable value. `InputMap` maps bindings (keys,
  mouse buttons, gamepad buttons/axes with dead zones) to actions and evaluates
  actions from a snapshot.
- Edge semantics are tracked across frames and across frames with zero fixed
  steps. Just-pressed and just-released edges accumulate until consumed by the
  first fixed step; the first step receives all edges that occurred since the
  previous consumed step, including both edges of a quick tap. Held state is
  the latest snapshot. Losing focus clears held state and prevents stale
  edges from leaking into gameplay.
- `InputGate` combines raw snapshot, previous-frame `UiClaims` and an explicit
  application modal override to produce the gameplay snapshot and the UI
  snapshot. Claimed pointer regions, captured keyboard/text input and modal
  blockers are removed from the gameplay snapshot before simulation.
- Input is sampled once per frame. Fixed steps operate on the latched/gated
  snapshot, not on fresh wall-clock queries.

### 9.4 UI claims and arbitration

`UiClaims` is neutral data produced by a UI layer:

- pointer-capture regions with their clip bounds and layer order;
- keyboard or text capture and the focused region;
- modal blocker state;
- requested cursor mode.

Claims are produced after building UI and apply to the **next** frame's input
arbitration. A UI click is therefore removed from gameplay input before the
game sees it, preventing click-through; UI intents are queued and applied next
frame. A HUD rendered after simulation still shows the current frame's state.

Because claims describe the previous layout, a layout change or newly opened
modal becomes fully effective for pointer capture on the next frame. An
application may supply an immediate modal override at arbitration time (for
example, from application state) when keyboard/pointer gameplay must be
blocked on the same frame. Screen transitions discard the old screen's claims
and UI intents; a new screen starts without inherited capture. The first frame
of a new UI that has no previous claims must be protected by application
policy if gameplay input could click through it.

UI can capture pointer, keyboard and text focus independently. Losing focus,
hiding a panel or switching screens releases the corresponding claims.

### 9.5 Assets

The core owns the authoritative asset table. It stores generation-tagged typed
handles (textures, fonts, meshes, materials, shaders, sounds and music), each
with a stable application key, a generation, a state and an optional error.

States include loading, ready, failed, releasing and released. A released
record remains queryable until its slot is reused with a new generation.

- request a load by kind and stable key, receiving a handle;
- apply host completion or failure for a handle and generation;
- query readiness, failure and key;
- release a handle, which takes effect only after the current frame has been
  presented so commands already submitted never use freed resources;
- detect stale handles and stale completions, ignoring them with diagnostics.

The host performs file or GPU work and reports values to the core; the core
never blocks on I/O and no backend resource type appears in game state.
Retrying a failed asset after release creates a new generation. References to
resources stored in components are handles, not pointers.

### 9.6 Audio

`AudioFrame` contains neutral commands: play/stop/pause sound or music, bus
volume, pitch, pan, fades, listener pose for spatialization and streaming
control. Handles are validated like render assets. The adapter owns voices,
mixing and device state; it declares limits such as maximum simultaneous
voices and spatialization support. The core does not allocate voices or mix
audio.

### 9.7 Randomness and diagnostics

- `Rng` is a deterministic seeded value with serializable state and no global
  instance. Its algorithm is fixed and covered by reference vectors in F3; a
  scene owns its generator or receives one explicitly.
- `Diagnostics` is a user-held counter value, not a global. It records stale
  commands, dropped time, maximum fixed steps reached, queue high-water marks,
  failed or stale asset events, missing handles, dropped render/audio commands
  and validation failures. Recording is optional and explicit; the core does
  not print or log by itself.

## 10. Save and load

Orquium does not serialize pools, identities, events, commands, handles or the
application layout. Each application defines versioned data transfer values
for persistent state:

- a save envelope with a format version and typed payload (or explicit
  discriminator with realm-local accessors if it crosses realms);
- stable application identifiers for saved entities; runtime `EntityId`
  values are mapped back through scene spawn helpers on load;
- asset references by stable key, re-requested through the asset table on
  load;
- an explicit migration chain for older versions;
- rejection of unknown future versions, malformed values and impossible
  references.

The core provides storage primitives and patterns, not a serializer. The
reference CRUD application in F3 demonstrates round-trip saving and a version
migration with tests.

## 11. Errors and safety

- Invalid identifiers, foreign worlds, stale handles, missing components,
  exhausted budgets and duplicate entity creation return `false` or no value.
- Public operations do not panic for invalid input. Indexing is performed
  through checked standard-library operations; unchecked indexing is used only
  where an index was proven in range immediately before use.
- Unbound storage (world identifier `0`) is inert and rejected by operations
  that require a world.
- No `unsafe`, `raw<T>`, `extern` or native calls exist in the pure core.
- No global mutable state, thread-local context or hidden singleton exists.
  Tests can run multiple independent worlds and applications in one process.
- Scene validators and diagnostics make invariant violations visible instead
  of relying on memory unsafety.

## 12. Public API conventions

- English names, full descriptive words, no clipped abbreviations. `id`, `ui`,
  `x` and `y` are permitted conventional terms.
- Functions state their result in the return type; failure uses optional or
  boolean results.
- Constants carry units in their names when the unit is not obvious.
- Public types and functions have `--` documentation comments covering
  responsibility, valid inputs, ownership/lifetime and failure behavior.
- Constructors accept valid values. Detached defaults exist only where the
  compiler requires default construction for rune composition, are documented
  as unbound, and are rejected by public operations until replaced.
- Core command types are appended through typed list methods and read through
  accessors; adapters do not rely on cross-realm `match`.
- Scene and application omens are defined in the game's realm so exhaustive
  matching remains available to the game.
- No API is added only to mirror an engine concept that cannot be implemented
  safely under these rules.

## 13. F2 implementation surface

F2 implements the neutral contracts described above in the shared `orquium`
realm. The detailed guides are [INPUT.md](INPUT.md),
[UI_ARBITRATION.md](UI_ARBITRATION.md),
[RENDER_CONTRACT.md](RENDER_CONTRACT.md), [ASSETS.md](ASSETS.md) and
[AUDIO.md](AUDIO.md); this section is the map for implementers.

### 14.1 Time — `src/time.pengu`

- `FixedClock` consumes host frame deltas, plans a bounded number of fixed
  steps and exposes interpolation alpha. Defaults come from `src/limits.pengu`
  (60 Hz fixed step, at most 8 steps per frame, 0.25 s maximum frame delta).
- `FrameTiming` reports planned step count, fixed delta, clamped host delta,
  alpha, discarded seconds and pause state.
- `StepTiming` reports step index, fixed delta and completed steps before the
  step.
- Invalid configuration and negative time scale are rejected. Negative frame
  deltas clamp to zero. Paused or zero-scale frames plan no steps. Excess time
  beyond the step budget is discarded and counted; the accumulator never grows
  without bound.
- `reset()` clears timing state and pause flag while keeping configuration and
  time scale. The application calls it on scene transitions.

### 14.2 Math — `src/math.pengu`

- Values: `Vector2`, `Vector3`, `Vector4`, `Rectangle`, `Color`, `Matrix4`,
  `Quaternion`, `Transform2D`, `Transform3D`, `Camera2D`, `Camera3D`.
- Factories: `matrix4_translation`, `matrix4_scale`, `matrix4_rotation_x`,
  `matrix4_rotation_y`, `matrix4_rotation_z`, `matrix4_perspective`,
  `matrix4_orthographic`, `matrix4_look_at` and
  `quaternion_from_axis_angle`.
- Conventions: logical pixel 2D coordinates, right-handed 3D, radians,
  column-major `Matrix4` and column vectors, linear RGBA in `0..1`.
- `Camera2D` maps target/offset/rotation/zoom in both directions. `Camera3D`
  produces view, perspective projection and combined view-projection matrices.
- Values are copyable data with no backend types.

### 14.3 Input and UI claims — `src/input.pengu`, `src/ui.pengu`

- Neutral code types `Key`, `PointerButton`, `GamepadButton`, `GamepadAxis`,
  `ActionId` with `code()`/`equals()` and exported constants.
- `TouchContact`, `GamepadState` (four slots, eight axes each) and
  `InputSnapshot` with held/edge state, pointer, wheel, text, focus, viewport
  and device pixel ratio.
- `InputMap` binds keys, pointer buttons, gamepad buttons and gamepad axes to
  actions. Axis dead zones are validated, rescaled linearly, signed by
  direction and resolved by largest raw magnitude.
- `UiClaims` and `PointerClaim` are neutral capture data only. `CursorRequest`
  carries host cursor visibility/capture requests.
- `InputGate` performs the stage-3 arbitration and fixed-step edge latching
  described in the frame contract. Pointers pressed over UI are suppressed
  until release so drags do not leak. Focus loss clears latches and held
  buttons. `reset_latches()` handles transitions and pause boundaries.

### 14.4 Assets — `src/assets.pengu`

- Opaque typed handles for texture, font, mesh, material, shader, sound,
  music and render target. Handles are default-initializable placeholders only
  inside the core and are created by `AssetTable` requests; applications get
  typed wrappers from request methods.
- `AssetKind` and `AssetState` descriptors have query methods instead of
  requiring cross-realm matching.
- `AssetTable` deduplicates active requests by kind/key, queues requests and
  releases, applies completions/failures, rejects stale generations, and
  acknowledges deferred releases. Released records remain queryable until the
  slot is reused with a new generation.
- `AssetRequest`/`AssetRelease` are public data records read by hosts.

### 14.5 Draw and audio — `src/draw.pengu`, `src/audio.pengu`

- `DrawCommand` wraps a private payload omen and exposes typed `as_*`/`is_*`
  accessors. `DrawList` owns entries, push methods, ordering metadata and a
  stable merge sort. The 2D catalog is complete; 3D commands are declared and
  headless-testable, with GPU execution deferred to F6.
- `AudioCommand` follows the same wrapper/accessor pattern. `AudioFrame`
  stores playback, stop, pause, bus volume, listener and spatial-sound
  commands. It contains no device or mixing state.

### 14.6 Frame output — `src/frame.pengu`

- `HostRequest` tagged wrapper (`is_quit()`, `as_cursor_request()`).
- `HostCapabilities` plain data (voices, lights, texture size, render target,
  spatial audio, instancing support).
- `FrameDiagnostics` counters for skipped draw/audio commands, stale asset
  events and modal state.
- `FrameOutput` holds draw commands, audio commands, asset requests/releases,
  host requests, diagnostics and capabilities. `clear_frame()` clears
  per-frame buffers while keeping capabilities.

### 14.7 F2 test host and coverage

`tests/support/frame_test_host.pengu` provides a frame recorder and scripted
input snapshots for headless tests. F2 tests cover math reference values,
fixed-clock accumulation and discard behavior, input snapshots and focus
loss, action mapping and dead zones, UI claims and click-through prevention,
edge latching across zero-step frames, asset lifetimes and stale generations,
render command accessors and explicit ordering, audio payloads and frame-output
clearing. Benchmarks live in `benchmarks/frame_primitives.pengu` and results in
`benchmarks/RESULTS.md`.

No backend, Tesela, widgets, static capacities, parallel scheduling or
automatic serialization enters the core in F2.

## 14. Deferred beyond v1

- Compile-time capacity/allocator parameters for pools.
- Parallel system scheduling and work stealing.
- Dynamic component inspection, runtime reflection or editor introspection.
- Binary plugins or runtime scene loading.
- Automatic serialization of scene storage.
- Full PBR pipeline, advanced shadows, global illumination, skeletal animation
  and post-processing as portable guarantees.
- Network or deterministic lockstep infrastructure.
- Language changes to remove the workarounds in this design.

Deferred items may be added later without changing the explicit scene and
command contracts described here.


## 15. F3 implementation surface

- `src/rng.pengu` adds `Rng`, a value-type Park-Miller minimal-standard
  generator (modulus `2147483647`, multiplier `48271`) whose intermediate
  products fit signed 64-bit integers. Seeds and restored states normalize to
  `[1, modulus - 1]`. It exposes `next_raw`, `next_unit`, range helpers,
  `chance`, `fork_stream`, `state`, `restore` and `reseed`. No global random
  state exists.
- `src/diagnostics.pengu` adds app-held `Diagnostics` counters for stale and
  processed commands, discarded fixed seconds, maximum-step hits, queue high
  water, asset errors, validation failures, transitions and published events.
  It never prints or logs and can be reset explicitly.
- Scene patterns are documented in `docs/SCENES.md` and exercised by
  `tests/support/reference/pong_scene.pengu`: explicit registry/pools/resources, queue
  commands with stale-identity accounting, double-buffered events, direct
  systems with fixed order, centralized despawn before registry destroy,
  per-scene validation and deterministic replay.
- `tests/support/reference/application.pengu` demonstrates the Loading, Menu,
  Play, Pause and Editor screen state machine. Pause retains the play session;
  transitions requested during fixed steps stop the remaining batch, apply at
  the frame boundary and reset the fixed clock. Queued intents are applied at
  frame start.
- `tests/support/reference/save_model.pengu` demonstrates plain-data DTOs, CRUD,
  validation, versioned JSON encoding/decoding and explicit version-1 to
  version-2 migration. Runtime pools, identities and handles are never
  serialized; see `docs/SAVE.md`.
- Diagnostics are documented in `docs/DIAGNOSTICS.md`. F3 tests cover RNG
  reference vectors and forks, every diagnostic counter, scene invariants and
  stale commands, deterministic Pong replay, application screen/transition
  behavior and save round-trip/migration/rejection cases.
- `benchmarks/scene_loop.pengu` measures large-lifecycle spawn, Pong fixed
  steps with extraction, queued command application and event publish;
  recorded results are in `benchmarks/RESULTS.md`.

## 16. F4 raylib adapter surface

- `adapters/raylib/` is a separate `kind = "cpp"` package with a pinned
  `pengu.lock`. It depends on an exact `orquium` commit and a pinned
  `raylib-penguscript` commit; the pure core never imports it.
- `RaylibHost` owns raw raylib resources keyed by Orquium asset handle codes,
  active audio voice states, linear fade states, bus volumes and host
  configuration (font loading size, render-target dimensions and voice limit).
  Its destructor unloads remaining textures, fonts, sounds, music and render
  targets; the borrowed raylib default font is never unloaded.
- `open_raylib_window`/`open_raylib_audio_device` hide backend construction in
  the minimal backend entry point. `window_should_close`,
  `raylib_frame_delta_seconds` and `capture_raylib_input` supply the neutral
  host poll values. `process_host_requests` applies cursor visibility/capture
  and returns a cooperative quit flag; window-mode extensions are explicitly
  marked adapter-specific.
- `render_frame` consumes `DrawList` through accessors, enforces the ready-handle
  check against `AssetTable`, executes 2D commands in stored order, balances
  camera/scissor/render-target/blend state, and skips invalid or unsupported 3D
  commands into `FrameDiagnostics`. `inspect_draw_list` is the pure preflight
  with identical skip rules for headless conformance tests.
- Asset loading is stage-based on the main thread: requests become
  `AssetLoadCompletion` values, applied to the next frame's `AssetTable` state;
  releases free backend resources after presentation and acknowledge the table.
  Missing files and unsupported mesh/material/shader kinds are failed values,
  not panics.
- `execute_audio_frame` owns voices, streaming music updates, sound/music
  looping, volume/pitch/pan, master and extra bus volumes, linear fades and the
  voice limit. Spatial audio is declared unsupported in F4 and skipped with a
  diagnostic; listener updates are accepted and ignored.
- `raylib_capabilities()` declares 32 default voices, no 3D lights, 16384
  maximum texture edge, render targets enabled, spatial audio disabled and
  instancing disabled. The flat examples in `examples/` compose core scenes
  with this adapter and a real window; `ui_counter.pengu` also uses the Tesela
  bridge.

## 17. F5 Tesela UI integration surface

- `adapters/tesela/` is a separate pure `kind = "pengu"` package depending on
  pinned `orquium` and Tesela commits. It never imports raylib and the core
  never imports Tesela.
- `translate_input` maps neutral snapshots to Tesela `FrameInput` including
  pointer edges, wheel points, keyboard navigation, text, focus loss,
  double-click timing and common gamepad navigation without wall-clock queries.
- `extract_ui_claims` converts the finished Tesela node arena into fresh
  `UiClaims`: clipped pointer regions for interactive/backed nodes, focus ID,
  text/keyboard capture policy, modal detection and neutral cursor request.
- `append_tesela_commands` translates Tesela render commands into neutral
  `DrawList` commands with scissor clips, opacity, shapes, text, image fit and
  skipped-custom accounting at an explicit UI layer.
- `TeselaUiLayer` retains `InterfaceContext`, previous claims, capture policy,
  input bridge and intent queue. `begin_ui_build`/`finish_ui_build` bracket a
  post-simulation UI build; `take_ui_intents` drains actions at next frame
  start; `ensure_ui_screen` resets transient state on screen changes.
- `FontMetrics` and `FontMetricsBook` implement ADR 0002 in pure code.
  `make_text_measurer` returns a Tesela `TextMeasurer` closure capturing the
  book by copy; missing fonts yield empty layout unless fallback is explicitly
  enabled. The raylib adapter extracts real loaded-font metrics as neutral
  `RaylibFontMetrics` data.
- `examples/ui_counter.pengu` exercises the bridge over real raylib frames
  with a centered counter, an increment button, drained intents, previous-frame
  claims for gameplay input and the render command bridge. The UI contract is
  covered headlessly by the adapter tests.

## 18. F6 3D render and audio extension surface

- `src/math.pengu` adds `Transform3D.matrix()` and keeps right-handed +Y up
  conventions; `tests/math_3d.test.pengu` validates vectors, matrices,
  quaternions, transforms, view/projection matrices and projection depth range.
- `src/draw.pengu` extends `View3DDrawCommand` with an optional viewport and
  exposes `push_view_3d_with_viewport` plus DrawList sort-identity accessors for
  adapters. A 3D view block is closed with `push_end_view`.
- `src/render3d.pengu` adds portable material tiers and property data,
  `MaterialLibrary`, `Render3DCapabilities`, pass classification and
  backend-independent `Render3DSubmission` sorting: opaque before transparent,
  layer ascending, opaque depth ascending, transparent depth descending, entity
  tie-break when both tagged, then sequence. No GPU types or callbacks enter
  the core.
- `src/audio.pengu` adds `MusicCrossfadeCommand`, `AudioFrame.crossfade_music`
  and neutral linear spatial attenuation/pan helpers used by adapters.
- `adapters/raylib/` extends the asset host with generated primitive meshes,
  material slots and portable shader-profile descriptors; adds the 3D executor
  with an embedded basic-lit GLSL shader, light limits, viewport and matrix
  override, opaque/transparent sorting, instancing up to 256 transforms,
  emissive and double-sided/depth-write flags; and implements listener/spatial
  audio and music crossfades. Unsupported custom shaders, shadows, material
  textures and `push_clear_depth` are rejected or skipped through diagnostics.
  `raylib_capabilities()` and `raylib_render_3d_capabilities()` declare exact
  limits documented in `docs/CAPABILITIES.md`.
- `tests/support/reference/vertical_3d_scene.pengu` is the pure headless
  vertical slice (orbit camera, multiple meshes, instanced pillars, lit and
  transparent materials, two light types, spatial listener/audio commands)
  tested by `tests/vertical_3d.test.pengu`. `examples/first_person_3d.pengu`
  demonstrates the raylib adapter's procedural primitives, lights, materials
  and 3D draw submission with a first-person camera.
- `docs/RENDER_3D.md` and `docs/CAPABILITIES.md` define the 3D contract,
  capability matrix, rejection behavior, portable-native extension guide and
  asset interoperability rules. `benchmarks/render_3d_sort.pengu` measures
  deterministic submission sorting.


## 19. F7 kit and headless surface

- `packages/headless/` is a separate pure package (`orquium-headless`, realm
  `orquium_headless`) depending on a pinned core commit. `HeadlessHost` holds a
  `FixedClock`, `InputGate`, `ScriptedInput` and `FrameRecorder`; callers keep
  their explicit loop and consume `next_step()`/`fixed_step_input()`. It never
  invokes user systems or callbacks.
- `AssetEventScript` stages `AssetCompletionEvent` values from asset requests
  and applies success/failure explicitly to `AssetTable`, preserving stale
  event behavior and diagnostics.
- `FrameSnapshot` projects counts, diagnostics and bounded deterministic digests
  of neutral draw/audio/asset/host data. `FrameComparison`/`compare_hosts`/
  `compare_recorders` report matching runs and the first mismatch frame.
  Digests are comparison aids, not cryptographic hashes or pixel/audio proofs.
- `packages/kit/` is a separate optional pure package (`orquium-kit`, realm
  `orquium_kit`) depending only on core. Components are plain data; systems are
  direct top-level functions taking explicit pools/draw lists. It uses core
  `Transform2D`, `Vector2`, `Rectangle`, `Color`, `Camera2D`, handles and
  `DrawList`; it never accesses private user pools or adapter types.
- Kit covers `Velocity2D` movement and directional input, `SpriteRenderer`
  centered draw extraction, `SpriteAnimation` looping/non-looping updates,
  `VisualInterpolation2D` explicit capture/current-update/sample workflow,
  `Tween2D` easing/loop/yoyo, `FollowCamera2D` smoothing/bounds/deterministic
  shake and `Collider2D` AABB/circle overlap plus pair detection.
  `CollisionPair` stores optional identities to remain default-constructible.
- `packages/kit/examples/quickstart_scene.pengu` is the small readable scene
  (explicit pools, commands/screen rule, movement, interpolation, sprites,
  cleanup) driven headlessly by the kit/headless tests. The flat examples in
  `examples/` are the minimal executable references; a starter project
  template is deferred until the library stabilizes, and no generator runtime
  is required.
