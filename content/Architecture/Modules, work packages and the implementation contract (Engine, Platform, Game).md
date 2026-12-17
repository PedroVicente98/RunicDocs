---
title: "Modules, work packages and the implementation contract (Engine, Platform, Game)"
tags:
  - "architecture"
  - "repo/engine"
  - "repo/platform"
  - "repo/game"
  - "appendix/rendering-lighting-visibility"
  - "appendix/security"
  - "appendix/ping-resolution"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-26"
---

The code is organized at two working sizes. A **module** is a build target with one owner, a public interface and its own tests; the dependency rules are written between modules. A **work package** is one subsystem of one module, with its tests, built in the slice pipeline (section Building with Claude Code): a contract session, an implementation session and a verify step, with its commits on the slice branch. Modules keep the architecture honest; packages keep each piece of work small enough to be built well.

### Sizes of work

| Size | What it is | Example | Who uses it |
| :---- | :---- | :---- | :---- |
| Group | A folder plus an umbrella build target that links related modules under one name; no code of its own | Runic::GameplayAPI \= Gameplay, Combat, GameplayFlow, Quest | The Game links one name; the documents categorize by it |
| Module | A CMake target with its own folder, public headers, tests and ARCHITECTURE.md; the unit of ownership and dependency | Runic::Combat | Other modules link it and include only its public headers |
| Subsystem | A folder inside a module’s Source/; not linkable on its own | Combat/Cooldowns | Only its own module |
| Work package | A subsystem, or part of one, at a stated maturity stage, with its tests and docs, built in three steps of the slice pipeline: contract, implementation, verify | CMB-3: statuses, cooldowns and resource costs | You approve its plan, its contract and its result; the roadmap lists it |

### Why the code is segmented this way

* **A session builds well what it can hold in mind at once.** One package needs the module’s ARCHITECTURE.md, the public headers of the modules it depends on and its own code. When a session must also design an interface, change neighboring modules or juggle several subsystems, shortcuts and inconsistencies appear.

* **The design decision stays with you.** The public interface and the acceptance tests are written and approved before the implementation. The implementing session then solves a closed problem: make these tests pass inside this folder.

* **One package writes inside one module.** When it needs something elsewhere, it reports the interface change instead of making it, so changes never ripple silently across the codebase.

* **Reviewable size.** As a rule of thumb a package changes at most about 1,500 to 2,500 lines, which fits a careful review of about 30 minutes. Bigger changes get skimmed, and skimmed code is where defects hide.

* **Modules stay coarse on purpose.** Many tiny libraries add build, link and dependency overhead without making the code better. Big modules are split into packages, not into more libraries; a subsystem becomes its own module only when build isolation or reuse proves it necessary.

* **Progress is visible and testable.** Every roadmap slice lists the packages it needs, so done means specific packages merged with green tests.

* **Independent packages run in parallel.** Packages whose prerequisites are merged can be built at the same time in separate sessions.

### Module contract

Every C++ module in the three repositories has the same shape; a module inside a group nests under the group folder. Go packages follow the same idea with Go’s own layout: one directory per package, internal/ for private code, tests beside the code.

Engine/GameplayAPI/Combat/  
├── Public/                 \# the only headers other modules may include  
│   ├── CombatModule.hpp  
│   ├── Ability.hpp  
│   └── CombatEvents.hpp  
├── Source/                 \# implementation; each subsystem is a folder  
│   ├── Abilities/  
│   ├── Cooldowns/  
│   └── HitDetection/  
├── Tests/  
├── ARCHITECTURE.md         \# the module's contract  
└── CMakeLists.txt

Group folders are Foundation, SimulationCore, GameplayAPI, Scripting, WorldSystems, Networking, Presentation, Tools and Editor, next to Programs/, Plugins/ and Templates/; every module lives at Engine/\<Group\>/\<Module\>/. A module with code derived from Godot adds Source/Boundary/, the only part of Source/ that includes other modules' headers ([[Godot-derived code (Engine)#The boundary of every derived module|The boundary]]).

* **Public/ is the compile boundary.** Library types (Flecs, Jolt, RmlUi, SDL, BehaviorTree.CPP, Detour, GameNetworkingSockets) never appear in a public header; they stay in Source/ behind Runic types. An exception is approved and recorded in the module’s ARCHITECTURE.md. Two are approved: GLM types under Runic names in Math’s public headers (the Engine’s math vocabulary) and BehaviorTree.CPP node base types for Game custom AI nodes. Third-party libraries are used as released: pinned, never modified, integrated through their own interfaces. Modules register components, states, systems and queries through Runic types (see [[Simulation core Flecs and Jolt (Engine)#The Runic API over Flecs and Jolt|The Runic API over Flecs and Jolt]]); the Flecs world itself is reachable only through the opt-in Runic::ECSNative target, which is discouraged, and the configure-time dependency check lists every module that links it. Jolt, Detour and GameNetworkingSockets stay hidden, and Godot types appear nowhere else.

* **One target per module**, named Runic::\<Module\> in the Engine, RunicPlatform::\<Module\> in the Platform and RunicGame::\<Module\> in the Game. A group is an INTERFACE target that only links its modules. A module may also export one header-only interface target for an interface a plugin implements (Runic::NetworkTransport from Network, Runic::SimulationPort from Simulation, the online interfaces from Online); those headers include only Core types.

* **Allowed dependencies are a ceiling.** A package links only what it uses. A module dependency is PUBLIC only when its types appear in this module’s public headers; third-party libraries are PRIVATE except the approved exceptions (GLM is a PUBLIC dependency of Math).

* **Headless modules** never link Window, Renderer, Text, UI, Audio, Animation, Camera, DevOverlay, ImGui, SDL, Vulkan or editor code. CI builds the server target alone and fails if any of them appears.

* **Explicit names.** Public files say what they hold (PhysicsWorld.hpp, never Types.hpp), and the namespace matches the module (Runic::Physics).

* **Named values.** Production code (modules, programs and services) writes no bare string or number. Every value with a meaning (a name, flag, key, path, size, rate, time, count, threshold, coordinate, exit code) is a named constant (constexpr with a k prefix in C++, const in Go), defined once in the narrowest scope its users share, and every use refers to it, so a change reaches every use. 0 and 1, true and false, are values too: the name says what the choice affects (RequestStop(kCleanExit), maxFrames = kRunUntilStopped); a field or setter named for the value counts as its name (bool pressed = false), and loop counters and a formula’s own arithmetic stay bare (i = 0, n + 1). A log or error message used once keeps its wording where it is used, with its values taken from the constants. Tests may write their values directly, since they vary them.

* **Tests live inside the module** and register with CTest. One C++ test framework, GoogleTest, is used in all three repositories (decided in slice 0); Go uses its standard testing package.

* **No Game content in public repositories.** Game rules, names and numbers never appear in Engine or Platform code, tests included; tests use neutral IDs such as engine:test\_ability.

\# Illustrative: one call per module. The helper creates the target and alias,  
\# wires Public/Source/Tests, warnings, test registration and the headless check.  
\# Combat at its final shape: DistributedSimulation is linked from CMB-8  
\# (foreign combat) on, because a package links only what it uses.  
runic\_add\_module(Combat  
    GROUP        GameplayAPI  
    PUBLIC\_DEPS  Runic::Gameplay Runic::Physics  
    PRIVATE\_DEPS Runic::DistributedSimulation  
    HEADLESS)

\# A group is an umbrella that only links its modules.  
add\_library(RunicGameplayAPI INTERFACE)  
target\_link\_libraries(RunicGameplayAPI INTERFACE  
    Runic::Gameplay Runic::Combat Runic::GameplayFlow Runic::Quest)  
add\_library(Runic::GameplayAPI ALIAS RunicGameplayAPI)

Each module’s ARCHITECTURE.md is written from its catalog row and the sections of this document that concern it, and changes in the same pull request as its code.

| ARCHITECTURE.md section | What it answers |
| :---- | :---- |
| Purpose | Why the module exists and what it provides |
| Public API | The headers and types other modules may use |
| Owns | State, lifetimes, threads, resources and meanings owned here |
| Does not own | Responsibilities that belong elsewhere |
| Allowed dependencies | Modules and libraries it may link |
| Forbidden dependencies | Links that would invert the architecture |
| Threading and tick model | Which threads and tick domains call it, and where mutation happens |
| Data ownership | Who owns authoritative state, caches, handles and IDs |
| Integration points | Commands, events, hooks and registries used to talk to other modules |
| Work packages | Its packages, each with acceptance tests and status |
| Future extensions | Work allowed later that must not leak into current packages |

### Dependency rules

Dependencies point one way. A game depends on the Engine and, for its Go services, on the Platform’s Go SDK. The Engine defines the online interfaces, and its RunicPlatform plugin implements them over the Platform’s C++ client SDK; the Platform includes no Engine header, and the Engine core never includes Platform or Game code (decided 9 December 2026, [[Engine, Platform and the game project (Engine, Platform, Game)]]). Inside the Engine, low-level modules never depend on the feature modules that use them; a feature plugs in by registering into a registry or interface owned by the lower module.

The layered view in the Architecture overview shows the groups from bottom to top; the module catalogs under Repositories, build targets and processes list every module’s allowed dependencies.

| Forbidden dependency | Why |
| :---- | :---- |
| Engine core → Platform or Game | Wrong direction: only the RunicPlatform plugin talks to the Platform, and a game composes the Engine |
| Platform → Engine headers | The Platform stays usable by any program; the plugin is the only bridge |
| Engine core → Agones, Kubernetes, gRPC, NATS, databases, Go | Engine code runs locally and headless with no infrastructure; the plugin and the Platform supply those |
| Physics → Combat, Gameplay or Game | Physics answers geometric questions; it never knows damage, factions, blocks or dodges |
| Physics ↔ Renderer | Physics extracts debug geometry as plain data and the renderer draws plain data; neither links the other |
| Renderer, UI or Audio → Simulation or Physics state | Presentation draws an extracted frame; it never becomes game logic |
| Simulation → feature modules or Game code | Gameplay modules and the Game register systems into the Simulation, which stays reusable |
| AI → direct combat, physics or persistence mutation | AI emits intents that become validated commands |
| GameplayFlow or Quest → Combat or AI internals | Sequences act through Simulation commands and Gameplay APIs, the same doors players use |
| Gameplay, GameplayFlow or Quest → Scripting | Scripting registers Lua entries into their registries; they never know which language implements an entry |
| Lua scripts → Flecs, Jolt or a module’s internals | A script reaches only what Scripting binds over the public Runic API, no more than Game C++ can |
| Platform → Game rules | The Platform stays reusable: mechanisms, never policy |
| Game client → server-only rules or content | The client gets presentation data and request contracts only |
| Region, Sector or Cell → simulation process identity | The world partition is stable; which simulation owns what is an operational decision |
| Any module → another module’s Source/ | Only Public/ headers cross a module boundary |
| Headless modules → Window, Renderer, Text, UI, Audio, Animation, DevOverlay, ImGui or editor code | The server stays headless |
| Code derived from Godot → another module’s headers | Derived code talks to the Engine only through its module’s Source/Boundary/ and Public/; Core and Math are the exception, and an include check enforces it |
| `<Game>Client` → editor modules, ImGui or the attach channel | Editor and development code never ships to players |
| Player UI documents → Flecs or simulation state | The UI reads world anchors from the RenderFrame and content from view models |

### Work packages

A package ID is the module prefix plus its build order inside the module: CMB-3 is the third Combat package. Every package is defined by five things:

* **Write scope:** one module folder, its CMake target and its docs. Nothing else is edited.

* **Interface change:** the public headers it adds or changes, approved before the implementation.

* **Done when:** the acceptance behavior, written as automated tests.

* **Needs:** the packages that must be merged first. A package starts only when all of them are merged.

* **Slice:** the roadmap slice that first needs it. Packages are Stage A unless the table says otherwise (see [[Modules, work packages and the implementation contract (Engine, Platform, Game)#Maturity stages|Maturity stages]]).

Big modules carry several packages; small ones one or two. The tables cover every package through the current roadmap; expansion packages (slice 77 onward) get their full definition when those slices are planned.

**Prefixes.** Engine: BUILD build skeleton, MATH Math, CORE Core, APP Application, GMOD game modules (Application), EVT Events, CNT Content, ASSET Assets, ECS, WORLD Spatial (formerly World), PHYS Physics, SIM Simulation, STREAM Streaming, LAYER data layers (Streaming), SCENE Scene, GPL Gameplay, TAG and CUE tags and cues (Gameplay), CMB Combat, FLOW GameplayFlow, QST Quest, SCR Scripting, PRC Perception, NAV Navigation, AI, ENV Environment, WATER Water, NET Network, PTR the Network's transports and links, ONL Online, DSIM DistributedSimulation, WIN Window, REN Renderer, TXT Text, UI, CLI Client, CAM Camera, ANIM Animation, AUD Audio, DEV DevOverlay, IMP Importer, COOK Cooker, PCG, EDT the editor modules, PLAY Play, DATA DataTools, PPLG, PBND and PDEV the RunicPlatform plugin. Platform: PCT Contracts, PSDK Go SDK, PCS Core services, PPLN and PCHN the coordinator's planner and channels, PBB Building blocks, PINF Infrastructure, PCTL Control API, PCON console, PNKM Nakama plugin, PINT integrity, PCDN content delivery. Game: GAME executables, GSH Shared rules, GSRV Server module, GCL Client module, GCNT content, GSVC Go game services, GNAV naval, GWTH weather.

#### Engine: foundation

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| BUILD-1 | Build skeleton in all three repositories, without Godot: runic\_add\_module helper, presets, CI, GoogleTest, automated headless, forbidden-dependency and include checks, the catalogs compared with RunicDocs (checks.catalog\_sync), third-party libraries pinned in external/ with SHA-256, an AVX2 (x86-64-v3) CPU baseline; the Engine catalog moves to the standalone layout with its RunicDocs table in the same change | Every repository configures and builds with no Godot, godot-cpp or SCons; the server target links no presentation module; a forbidden link fails CI | — | 0 |
| BUILD-2 | Build plumbing for module packages in all three repositories: a configure-time check that no two modules or interface targets export the same header path (case ignored); modules join the build from the catalog when their folder has a CMakeLists.txt, with each group’s umbrella target, and the Engine’s programs join the same way; third parties are pinned recipes, fetched once when a configured module links them; the name review of slice 0: World becomes Spatial, "safe point" becomes EndOfFrame, TickBoundary and SyncPoint, Inspectors become Inspectors and Panels, the Diagnostics layer becomes the attach channel | A duplicate header path fails configure naming both modules; a module joins the build by adding only its own CMakeLists.txt; a third party no configured module links is never downloaded; no old name is left in the code | BUILD-1 | 0 |
| BUILD-3 | Engine test project and named scenarios: RunicClient and RunicServer start a scenario by name (--scenario); the checks of slices 0 to 14 become scenarios, and a scenario that needs a server and clients starts them together; Engine/TestProject holds content and scenarios only, with no editor library or tools of its own; CTest runs the same scenarios headless; one launch configuration with a scenario picker | Every check of slices 0 to 14 runs as a named scenario, headless in CTest and from the editor's Play menu | BUILD-2, DEV-2 | 15 |
| MATH-1 | Runic::Math, below Core: GLM types under Runic names (vectors, matrices, quaternions) and Runic geometry (AABB, Plane, Frustum, Ray, Rect, a Basis whose row or column convention is written in the type); the math types move out of Core; geometry algorithms from Godot carry their origin | No other module defines math types; a test pins each type's convention, and a GLM matrix costs what Godot's does in the benchmark | BUILD-1 | 0 |
| MATH-2 | Runic::Math on Godot 4.8: the 4.7.2 to 4.8 changes of the geometry files in its Origin table; origin lines and table updated | The convention and geometry tests pass; every derived file names 4.8-stable (6b1d992) | MATH-1 | 14a |
| CORE-1 | Plain ID types (GlobalEntityId, GlobalPlayerId, SimulationId, WorldId, InstanceId, TickId, AuthorityEpoch, and value types other modules give meaning to, such as AssetId, WaterBodyId, FieldId and WidgetId; Core defines the types, the Game’s data gives the values), Result, asserts, logging hooks, time types, the world-space types (on Runic::Math) every spatial operation uses (WorldPosition and WorldDelta in Core/Public/WorldSpace.hpp, ToLocal to 32-bit), and fixed-capacity containers for allocation-free paths (ring buffers, small vectors) | Unit tests cover IDs, Result, time conversions and world-space arithmetic; adding two WorldPositions or converting one to a float vector does not compile; fixed-capacity containers never allocate after construction | BUILD-2, MATH-1 | 1 |
| CORE-2 | Worker pool, metrics registry (per-tick timings and counters), debug-stream registry where modules publish traces, and the per-tick arenas and per-worker buffers the simulation phases write into | Jobs run on the pool; metrics are recorded per tick domain; a per-tick arena resets without returning memory to the system | CORE-1 | 6 |
| CORE-3 | RenderData foundation: the double-buffered RenderFrame, DebugGeometry (lines, triangles, text, cached debug meshes) and the debug-draw API that turns shapes into it | A frame is written on one thread and read on another with no lock; debug vertices need no conversion before upload; every debug shape becomes lines and triangles | CORE-1 | 5 |
| CORE-4 | RenderData scene kinds: mesh instances with a stable RenderInstanceId, skinned instances with pose buffers and animation intent, world anchors | Every kind round-trips through a frame packet in tests | CORE-3 | 47 |
| CORE-5 | RenderData world-state kinds: lights, environment frame, volumes | Every kind round-trips through a frame packet in tests | CORE-3 | 50 |
| CORE-6 | RenderData water and field kinds: water surface state, field grids | Versions change only when their source changes | CORE-3 | 73 |
| CORE-7 | RenderData effect kinds: particles, decals, trails | Defined when the production look is planned | CORE-3 | 77+ |
| CORE-8 | Process configuration: typed settings read once at start from defaults, the module's JSON settings file (checked against its schema) and the command line (--key=value), in that order of precedence (worker count, ports, paths, development flags); no environment variables | A setting resolves from each source in precedence order; an unknown key or a bad value is reported with its source; an environment variable changes nothing | CORE-1 | 6 |
| CORE-9 | Inspectors and the field vocabulary: plain field descriptions (name, type, place, unit, range, flags) that component descriptions (ECS-3), data schemas (CNT-2) and inspection records share; a registry where modules register Inspectors that describe their state as self-describing records of those fields with their values, read by the editor's Panels in the same process or through the attach channel | A reader that knows only the registry lists a test Inspector's records with their typed fields; an Inspector nobody reads costs nothing per tick | CORE-2 | 16 |
| APP-1 | Entry point, Application, ApplicationHost, Layer, LayerStack with changes queued to the EndOfFrame, application events, loop policies, RunFrame so a host can drive one frame at a time; PostToMainThread and the MainThreadQueue, drained at the EndOfFrame; the Engine's RunicServer program on the entry point (fixed 60 Hz loop) | Layer order, events top-down until handled, updates bottom-up, push and pop at the EndOfFrame, no allocation per event; a task posted from a worker runs on the main thread at the next EndOfFrame (ThreadSanitizer clean); RunicServer starts and stops cleanly | CORE-1 | 1 |
| APP-2 | A failed start reported as a Result: CreateApplication can fail with a reason, and the host exits with its code, with no layer that fails to attach on purpose | A program with a bad configuration exits with its error and code 1 through CreateApplication’s Result | APP-1 | 15 |
| GMOD-1 | Game modules: the GameModule entry through which a game's Shared, Server, Client and Editor modules register components, systems, handlers and tools and unregister before a reload; the editor and the programs load the modules the .runicproject names; the editor saves the open world, reloads a rebuilt module and restores the world by stable IDs; export links the Engine and the modules into `<Game>Server` and `<Game>Client`. Replaces the editor extension interface (GDT-20) | A test module's component shows in the editor's Inspector; rebuilding it reloads without closing the editor and the world comes back the same; the exported executables run the same scenario | APP-1, EDT-2, SCENE-1 | 29 |
| EVT-1 | Typed tick-safe event buffers and readers, multi-consumer delivery, stable event IDs (SimulationId plus sequence) | Two consumers read the same fact; IDs stay stable on replay | CORE-1 | 7 |
| CNT-1 | ContentId with engine: and game: namespaces, registries, lookup | Duplicate and unknown IDs are reported with their source | CORE-1 | 9 |
| CNT-2 | Versioned schemas, validation, loading, live-reload hooks | A changed definition reloads without a restart | CNT-1, CORE-9 | 43 |
| ASSET-1 | AssetId, handles, cache, loading of native cooked mesh and collision formats | A cooked test mesh loads on client and server | CNT-1 | 12 |
| ASSET-2 | Random-access packages and manifests with Zstandard decompression, client and server package selection, asynchronous reads on I/O threads for Runic::Streaming | Cells load from a package without stalling a tick or a frame | ASSET-1 | 45 |
| ASSET-3 | Labels and catalogs: labels on definitions and assets; the Cooker groups packages by label; one catalog per build (ID to package, hash, size and URL) that the client loads at login; Prefetch, IsReady and Release by label; a report of assets packed twice | A content-only patch is a new catalog plus the changed packages; Prefetch(label) has a test arena ready before it is entered | ASSET-2, COOK-4 | 54 |
| ASSET-4 | On-demand packs: packs left out of the install and downloaded when the server says they are needed, through signed links that expire | A pack marked on demand is absent after install and arrives when the server asks for it | ASSET-3 | 54 |

#### Engine: simulation core

WORLD packages belong to Runic::Spatial, the module formerly named World; their IDs stay. LAYER (data layers) belongs to Streaming.

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| ECS-1 | Flecs world wrapper on Flecs 4.2; component, system and query registration through Runic types; conventions; the opt-in Runic::ECSNative target | Entities are created, queried and destroyed through Runic types; Flecs types appear only in Runic::ECSNative, and the configure check lists every module that links it | CORE-1 | 7 |
| ECS-2 | State declarations: one declaration per state, whose category picks its Flecs storage (hot flag as a toggle, fact with a target as a relationship with DontFragment for high-cardinality targets, content flag as a bit in a compact per-entity container, value as a container field, derived as a computed condition), with owner, observable, visibility and lifetime fields; a benchmark harness for tag, toggle, container and DontFragment | A state of each category is set, read and cleared through the API, and hot and content flags never move the entity to another table; observable states emit StateEntered and StateExited facts; the benchmark reports nanoseconds per operation and milliseconds per tick for 2,000 entities, recorded in the package docs | ECS-1, EVT-1 | 7 |
| ECS-3 | Component field descriptions given once at registration (name, type, place in the struct, unit, range, and flags such as editable in development or hidden), from which ECS reads, writes, formats and parses a value by name; a listing of the declared states | A component’s fields are read and written by name; a value round-trips through text; every declared state is listed with its category | ECS-1, ECS-2, CORE-9 | 16 |
| ECS-4 | Component lifecycle hooks behind the Runic API: on add and on remove of a component, for the systems that keep something per entity (the physics bridge, streaming, volume membership); a Relation whose target is destroyed exits with its fact | Removing a component or destroying its entity calls the hook once; an observable Relation whose target is destroyed emits StateExited | ECS-2 | 24 |
| ECS-5 | The entity API's guard rails: entity kinds (placed and data entities), rare components (DontFragment), query kinds (cached, uncached, lookup) named in the API, and the guard-rail metrics (table moves per tick, table count, uncached queries inside a tick, modules linking ECSNative) | A rare component never moves an entity between tables; an uncached query inside a tick is counted and flagged; the Metrics dock warns past a threshold the project sets | ECS-3, ECS-4 | 26 |
| WORLD-1 | Region-local origins and conversions over Core’s 64-bit world-space types (real Y, 1 cm minimum unit); the world registry that gives each WorldId (one seamless world) its coordinate space, origin and partition, with instances as InstanceIds of a world; Region, Sector and sparse 3D Cell keys | Conversions round-trip exactly far from the origin; a cell key round-trips at any altitude or depth; a WorldId the registry does not know is rejected | ECS-1 | 7 |
| WORLD-2 | Sparse 3D spatial index (XZ columns holding only occupied Y cells), exact XYZ candidate queries (radius, box, ellipsoid), membership updates; authored volumes (caves, rule areas, indivisible volumes) with point-in-volume queries; the volume kind picks the backend (static rule areas in the index, a volume that moves with an entity as a Physics sensor) | Query results match brute force in 3D and draw in the debug view; a point inside a cave volume is reported inside it; a static rule area creates no Physics body | WORLD-1 | 14 |
| WORLD-3 | Activation: per-player asymmetric ellipsoid activation volumes, their union, prepare, commit and release hysteresis, load and unload requests per cell | Walking back and forth on an edge never thrashes loads; a cell far above or below the player stays unloaded until approached | WORLD-2 | 45 |
| WORLD-4 | Volume categories and authored IDs: each volume kind belongs to a category that decides what the Engine does with it and which marker the editor shows (trigger, blocking, rule area, spawn area, presentation; the Game names its kinds inside each), and each placed volume has a stable authored ID (a Core plain ID the Cooker derives from its content name) that data and scripts refer to; entries and exits answered for a point moving between two positions | A point moving through a trigger volume enters and leaves it exactly once each; a volume is found by its authored ID; two volumes with one ID fail to load | WORLD-2 | 25 |
| PHYS-1 | PhysicsWorld, bodies, shapes and collision layers on Jolt v5.6 in double precision, kept private | Bodies collide without jitter far from the origin | WORLD-1 | 10 |
| PHYS-2 | CharacterVirtual integration and ground movement | A capsule walks, climbs steps and stops at walls | PHYS-1 | 10 |
| PHYS-3 | Debug-geometry extraction: Jolt's debug interface implemented inside Physics, written into Core DebugGeometry buffers | Bodies and shapes come out as plain lines and triangles; Physics links no renderer | PHYS-1, CORE-3 | 11 |
| PHYS-4 | Jolt job system on the Core worker pool: a JobSystem adapter inside Physics, so Jolt never owns threads | A physics step on the pool matches a single-thread step; no thread is created outside the pool | PHYS-1, CORE-2 | 13 |
| PHYS-5 | Gameplay queries: ray, shape cast, overlap, per-worker query queues | Results are identical for a fixed scene with any worker count | PHYS-1, SIM-3 | 25 |
| PHYS-6 | Characters visible to sensors and queries: each CharacterVirtual gets an inner body (or Jolt’s equivalent) in the character layer, so sensors report characters and queries hit them | A sensor reports a character entering it; a ray hits a character | PHYS-2 | 25 |
| SIM-1 | SimulationRuntime: 60 Hz master clock, 30/20/10 Hz domains, TickContext, the Simulation layer, domain metrics; RunicServer runs it with its settings from configuration | Domain tick counts stay exact over a long run, with no drift | APP-1, CORE-2, CORE-8 | 6 |
| SIM-2 | Phases, commands and command queue, deferred mutation, event flush at barriers | Commands apply in phase order; facts are visible to the next phase | SIM-1, ECS-1, EVT-1 | 8 |
| SIM-3 | Phases on the worker pool, per-worker buffers, deterministic merge; the physics step runs through PHYS-4 | The same scene with one worker and with many gives identical results | SIM-2, PHYS-4 | 13 |
| SIM-4 | Client prediction subset: selected systems run on the client with the game's Shared module, proven with a test module | The same inputs give the same result on client and server | SIM-3 | 33 |
| SIM-5 | Service port: an outbox of durable operations with stable operation IDs and an inbox of accepted results drained at the TickBoundary; the Engine interface the Platform services bridge implements, shipped as the header-only Runic::SimulationPort target (Core types only) | A fake port that delivers a result twice is applied once; no I/O callback touches Flecs | SIM-2, EVT-1 | 52 |
| SIM-6 | Replication registry: modules register replicated components and world-state values (schema, quantization profile, relevance); Network encodes only what is registered | A test component and a world-state value replicate without Network depending on the modules that own them | SIM-2 | 31 |
| SIM-7 | Behavior counters: modules and the project register small per-player counters (histograms, counts, route fingerprints). The Simulation keeps them in fixed memory and flushes one compact summary per player per interval through the service port. Enqueue only; when the queue is full the oldest summaries are dropped and counted. | Summaries flush on the interval with no measurable tick cost, and a RunicBot session shows in them | SIM-5, CLI-9 | 69 |
| SIM-8 | Physics bridge: Flecs holds transforms and opaque Physics handles; a sync phase writes kinematic targets and character movement before the step and transforms back after it; body creation and removal follow their entities at the barrier; contact and sensor callbacks only fill buffers read as facts in the next phase | The capsule’s Flecs transform matches its CharacterVirtual after every step; destroying an entity removes its body at the next barrier; a contact reaches the next phase as a fact and no callback touches Flecs | SIM-2, PHYS-2 | 10 |
| SIM-9 | Development command queue: commands that set a component field by name, or set, toggle, clear, give a value to or retarget a state, applied in the Commands phase; compiled only into development builds; each write logged as a development command, the one exception to a state’s single owner | A field set by a command reads back at the next tick; a state toggled by a command emits its facts once; a shipping build has no queue | SIM-2, ECS-3 | 16 |
| SIM-10 | The simulation's Inspectors: the world summary, entities with their components and states, queries, command queues, physics bodies and the "see what the server sees" geometry, registered in Core's registry (EntityWorldInspector, PhysicsInspector) | The editor's World and Physics Panels show the same entities and bodies through the Inspectors as the simulation holds | CORE-9, ECS-3 | 16 |
| SIM-11 | Volume bodies and volume facts: World’s blocking volumes become static bodies and its moving volumes sensor bodies that follow their entities; VolumeEntered and VolumeExited facts for every trigger, from the runtime spatial index for static triggers and from sensor overlaps for moving ones; removing a volume removes its body at the next barrier; a volume that follows an entity travels with it as the entity’s component | A blocking volume stops the walking capsule; a capsule entering and leaving a trigger emits one VolumeEntered and one VolumeExited; a sensor on a moving platform moves with it and reports its riders | SIM-8, SIM-12, WORLD-4, PHYS-6 | 25 |
| SIM-12 | The runtime spatial index of entities: the simulation keeps World’s spatial index of its entities, updated from their WorldTransform after movement on the worker pool, with the entities that moved this tick; targeting, hit detection, interest, perception and volume membership query it | Query results match brute force after a thousand entities move; the update’s cost per tick is in the metrics registry | SIM-3, WORLD-2 | 25 |
| SIM-13 | A configurable clock: the master rate and each domain’s rate come from the project’s configuration (the defaults are 60, 30, 20 and 10 Hz), and domains are named by their role (realtime, perception, slow) so gameplay counts ticks of a role, not of a fixed rate | A project that sets 64 Hz realtime runs its realtime phases 64 times a second with exact counts over a long run; no Engine code names a rate | SIM-1 | 16 |
| SIM-14 | Battle-scale parallelism: the physics bridge’s sync and write-back on the worker pool, and the systems of one phase that touch different components run at once from their declared access | The write-back of 500 characters on every worker gives the result of one; two systems with disjoint access run at the same time with identical results | SIM-3, SIM-8 | 68 |
| SIM-15 | Time dilation and link reports: a simulation's tick slows under overload, down to a floor from settings, when the game's overload policy asks for it, and the dilation is reported to its clients and the coordinator; each player's links (taking part in a fight, or a visible link to someone who does, from the relations a game setting names) are reported through the CoordinatorLink | A fight past the limit dilates its simulation's tick when the policy asks for it and recovers when load falls; a player linked to a fighter is never reported movable | SIM-13, SIM-14 | 68a |
| STREAM-1 | Cell streaming, first version: a cooked folder put into a simulation through content handlers that modules register (static collision as bodies; volumes into World), and taken out again; RunicServer, the editor’s local world and the Cooker’s test use it instead of their own copies; a client scenario walks the folder with its collision drawn as shaded surfaces | RunicServer, the editor and the client load the same folder and a character walks on it; unloading leaves no body or volume behind | ASSET-1, WORLD-2, SIM-8 | 24 |
| STREAM-2 | Activation streaming: load and unload requests from WORLD-3’s activation volumes, packages read asynchronously through ASSET-2, cells applied at the TickBoundary within a per-tick budget, server and client content | Walking across cells loads and unloads them without stalling a tick; a burst of cells spreads over several ticks within the budget; a re-cooked cell replaces its loaded version in a running server at the TickBoundary | STREAM-1, WORLD-3, ASSET-2 | 45 |
| LAYER-1 | Data layers: content sets with a scope and a default state that a world-state value switches, in three states (unloaded, loaded, active), with a dock; no per-player phasing | Flipping a test flag activates its layer's content in every client and the server; the dock shows each layer's state | STREAM-2, WORLD-3 | 46 |
| SCENE-1 | Runic::Scene: the .runicscene and .runicprefab format with sections, the section registry, instantiation into an ECS world and validation; stable IDs per entity, scene instances with overrides, ServerOnly and ClientOnly tags, script parameters, versions with migrations and a streaming policy, each wired when its consumer arrives | Loading and saving returns the same file; simulating from the copy gives the same result as from the original; an unknown section survives a save | ECS-1, CNT-1 | 9 |

#### Engine: GameplayAPI group

TAG and CUE (tag requirements and cues) belong to Gameplay.

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| GPL-1 | Movement-mode registry and modes (walk, sprint, dash hook, glide, mount; Water registers swimming) with movement parameters from data; gliding reads wind once ENV-2 provides it | Modes switch without teleporting; parameters come from Game data | PHYS-2 | 33 |
| GPL-2 | Attribute API and modifiers: attributes the Game declares (ID, type, default, limits, replication, prediction) plus the Engine’s own movement and interaction attributes; modifier stacks with a replaceable aggregation; resource pools with a regeneration scheduler that runs Game rules; tags; the lifecycle API Kill(entity, source), which emits the death and kill facts (Combat fills in the source); the relation hook | Modifier order is deterministic; pools clamp; a test game declares Health and dies through Kill; the Engine declares no game attribute | SIM-2, CNT-1 | 35 |
| GPL-3 | Restrictions: source-owned restriction sets, acquire and release by source, command-validation hooks | Blocked commands are rejected on the server; releasing a source clears everything it held | GPL-2 | 41 |
| GPL-4 | Item and equipment runtime that mirrors ledger containers | Equipping changes modifiers; the mirror matches the ledger after a reload | GPL-2 | 53 |
| GPL-5 | Interaction framework: interactables, reservation, interaction facts | Two players cannot reserve the same target | GPL-2, EVT-1 | 55 |
| GPL-6 | Spawn primitives, including spawn areas driven by rule data over cooked candidate points | A spawner keeps its population; a spawn area keeps its rule’s count and refills by elapsed time when its cell loads | GPL-2, COOK-3, STREAM-2 | 58 |
| GPL-7 | Flight and climbing movement modes: flight, glide and climbing as separate modes, the modes each mount or vehicle can use set by data, flying vehicles, climbing mounts; mode permission through restrictions and Game rules | A Game rule that forbids flight hands over to gliding; a restriction blocks both; a mount climbs a marked wall | GPL-1, GPL-3, WORLD-2, ENV-2 | 77+ |
| GPL-8 | Routine spawning: when a cell activates, routine entities (escorts, caravans, ships, mob routines) spawn where their routine puts them; stored exceptions override the routine and fade back into it | A caravan appears at the right point of its route when a player arrives; a delayed escort rejoins its routine over time | GPL-6, ENV-6, WORLD-3, STREAM-2 | 76 |
| GPL-9 | Slot reservation shared by players and NPCs: the interactions' reservation extended to smart-object slots | A player and an NPC never take one seat | GPL-5 | 62 |
| TAG-1 | Tag requirements as data (require, block, cancel) on actions and abilities; a renamed tag keeps working through a redirect | A requirement block gates a test action; a tag renamed with a redirect still matches | GPL-2 | 36 |
| CUE-1 | Cues: one ID per predicted action so a cue plays once; persistent cues that follow replicated state with no extra bytes; camera impulses | A persistent cue reaches a client that joins late; a predicted cue plays once; a cue shakes the camera | SIM-6, CAM-2 | 40 |
| CMB-1 | Ability toolkit: timelines of named phases from data, phase lengths set by a Game hook when the ability starts, phase events, cancel requests and phase-time adjustment, a release input routed to the active ability; hit timing per skill (ServerTime, CappedRewind) | Timeline phases fire on exact ticks; a Game hook lengthens a phase | GPL-2, CNT-1 | 37 |
| CMB-2 | Targeting: target slots the Game names, selection helpers (under the aim ray, nearest in a cone, cycling a filtered list), targets in the command payload checked for range, line of sight and relation, aim-assist and homing hooks; combat volumes and hit detection over Physics queries: every hit ordered along the hit timeline with deterministic tie-breaking, filters, and per-ability hit limits the Game sets (stop at the first hit, the third or never), with each hit target’s relation | A melee arc and a projectile each hit a dummy exactly once; a target out of range or out of sight is rejected | CMB-1, PHYS-5, SIM-12 | 37 |
| CMB-3 | Status storage (instances, timers, periodic ticks, apply, refresh and remove, events, queries by tag, replication), every application going through a policy the Game registers; cooldowns with shared groups and charges; costs as a list against Game pools | Durations, ticks and cooldowns expire on the right tick; two test policies (refresh and intensity stacking) change the result with no Engine change; a shared cooldown group behaves as a global cooldown | CMB-1 | 39 |
| CMB-4 | Rule pipeline and behavior registries (fixed hooks for Game code); value variants selected by a per-hit context the Game defines | A test rule and a test behavior run in order; a value with a base and a contextual variant resolves by the hit context; the Engine holds no game rule | CMB-3 | 39 |
| CMB-5 | Hit resolution: each detected hit carries Game-defined fields and runs through Game-registered stages in order, which decide what it does; invulnerability as a restriction that ignores hits by tag | Stages run in registration order; an invulnerability restriction blocks tagged hits; the Engine applies no damage of its own | CMB-4, GPL-3 | 41 |
| CMB-6 | Threat table and control primitives: control restriction sets (input, movement, abilities), forced motion (push, launch, pull) through Movement, control-state hooks | A test policy built on statuses and primitives stuns and knocks back a dummy; threat orders an NPC’s targets | CMB-5 | 42 |
| CMB-7 | Input buffer: depth, window and priority classes set by the Game; a buffered action starts on the first legal tick and is validated then; priority inputs skip it when the current ability allows the cancel | An early input fires on the first legal tick; a restriction in between cancels it | CMB-1, SIM-4 | 42 |
| CMB-8 | Foreign combat: volumes crossing an authority border become requests to the owner | The target is damaged exactly once, by its owner | CMB-5, DSIM-4 | 67 |
| CMB-9 | Combat behavior samples: reaction time from a telegraph cue to the defense input's view-time stamp (the server estimates when the cue could first be shown to that client from the fact's send tick and the client's latency), and aim error against player targets, recorded into the behavior counters. No extra traffic. Live flags: the game's rules read the counters inside the simulation and raise suspicion facts with the reason, also without the Platform. | A scripted defender that reacts instantly produces a reaction histogram at zero; a delayed one shows its delay; a test rule raises a suspicion fact for a bot | SIM-7, CMB-5 | 69b |
| CMB-10 | Ability waits as data: a phase that ends on a condition (a release, a target, a time), handed off between simulations as data; tag rules on abilities | A charged shot waits on its release; a tag rule blocks an ability | CMB-1, TAG-1 | 38 |
| CMB-11 | Effect definitions: one definition of duration, period, modifiers and the cues an effect raises | One test effect definition drives a damage over time and its cue | CMB-3, CUE-1 | 40 |
| FLOW-1 | Sequence runtime: trigger, condition and action registries, scheduler, timers on simulation time | A sequence waits, branches and acts only through commands and Gameplay APIs | GPL-5 | 55 |
| FLOW-2 | Termination path, restriction ownership, watchdog, presentation cues | Complete, abort, timeout, disconnect and shutdown all release everything the sequence held | FLOW-1, GPL-3 | 55 |
| FLOW-3 | Handoff policies and sequence state in the transfer snapshot | Transferable keeps its timers; PinAuthority blocks transfer; AbortOnTransfer cleans up; the same holds with Lua entries | FLOW-2, DSIM-3, SCR-5 | 67 |
| QST-1 | Quest runtime and quest-creation API: definitions, objectives, triggers from facts, instances | A quest defined only in data advances from kill and interaction facts | FLOW-1 | 57 |
| QST-2 | Durable bridge: outgoing quest facts with stable IDs through the service port; accepted results applied at the TickBoundary | A replayed fact never doubles progress; no service callback touches Flecs | QST-1, SIM-5 | 57 |
| QST-3 | Quest instances registered as a transfer-snapshot contributor | A quest in progress crosses a simulation border with its objectives and timers intact, also with a Lua condition | QST-1, DSIM-3, SCR-5 | 67 |

#### Engine: scripting

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| SCR-1 | Lua runtime: one Lua VM per simulation, run on the simulation thread; the Lua version pinned with the build; a sandboxed environment (no io, os, load, debug or package); a memory cap per VM through its allocator; an instruction budget per call through the count hook; errors isolated per entry and logged with the script, line and entity | A runaway loop is stopped within its budget and logged while the tick completes; a script cannot reach io, os or load; a script error fails only its own entry | SIM-2, CNT-1 | 27 |
| SCR-2 | Core bindings: Entity, GlobalEntity and WorldPosition as opaque handles that keep their C++ type rules (a Lua integer never stands in for them); component fields read and written by name through their field descriptions; states read and changed through the states API; Lua functions run on facts (a state entered, a volume entered) and at a low rate; development commands and scripted test scenarios in Lua; structural changes queued as commands; state between calls only in components | A script that reacts to a trigger volume’s entry changes a component field and a state, and the same change made in C++ lands on the same tick; a script cannot reach Flecs or Jolt | SCR-1, ECS-3, SIM-9, SIM-11 | 27 |
| SCR-3 | Development reload and annotations: a script edited while RunicServer runs is reloaded from its source at the next TickBoundary, keeping simulation state (development builds); a lua-language-server annotation file generated from the bindings; the scripting Inspector (VMs, memory, budgets, errors with file and line, reloads) | A script edited while RunicServer runs changes the behavior at the next tick, with no restart; the annotation file lists every bound function; the editor shows a script error with its file and line | SCR-2, CORE-9 | 27 |
| SCR-4 | Script cooking: the Cooker compiles scripts to bytecode for the pinned Lua version, and servers outside development load cooked scripts | A syntax error fails the cook with the file and line; a cooked script behaves as its source | SCR-3, CNT-2, COOK-2 | 43 |
| SCR-5 | The registry adapter: read-only contexts of GameplayFlow, Quest and interactions; a Lua function registered under an ID as an action, condition or trigger, behind the same registries as C++ entries; the ScriptBinding component (script and parameters) that an interactable or a volume calls | A boss phase and a quest condition written in Lua pass the same tests as their C++ versions; data that names an entry stays the same when its implementation moves between C++ and Lua | SCR-2, GPL-5, FLOW-2, QST-1 | 57 |
| SCR-6 | Script ECS views: components declared from Lua (typed data fields, storage chosen by ECS-2 from the declared usage), observers on add, set and remove, low-rate script systems with an interval, a time budget and a warning on large matches; predicted script hooks on the client if the open question allows them | Defined when the expansion slices are planned | SCR-5, ECS-2 | 77+ |

#### Engine: world systems

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| PRC-1 | Light: emitters, ambient profiles, skylight curve driven by the Environment clock, luminosity at a point | Luminosity matches emitter falloff; client and server agree | WORLD-2, GPL-2, ENV-1, SIM-12 | 49 |
| PRC-2 | Visibility tiers as data (what each tier sends), picked per pair by a Game-registered function, with a reveal hook | Tiers change with a test function’s distances and light levels | PRC-1 | 49 |
| PRC-3 | Perception profiles: warn and detect radii from light and concealment, with a minimum | Radii shrink with darkness and stealth but never below the minimum | PRC-1 | 63 |
| NAV-1 | Detour runtime, nav tiles streamed by cell, path queries behind MoveGoal | Paths cross cell borders; tiles load and unload with cells | WORLD-3, COOK-6, STREAM-2 | 58 |
| NAV-2 | Flight navigation: 3D paths through free space over the sparse cells for flying actors, respecting volumes and altitude ceilings | A flying NPC reaches a target behind an obstacle without entering a forbidden volume | NAV-1, WORLD-2 | 77+ |
| AI-1 | AI contracts and runtime shell: components, intents, working memory, AIDefinition, BehaviorTree.CPP adapter, brain pool, wake and sleep | A test tree ticks only while its NPC is awake | GPL-2, SIM-3 | 59 |
| AI-2 | Command bridge and data assets: intents become movement and combat commands; tree loading, registries, personality profiles | AI commands pass the same validation as player commands | AI-1, NAV-1, CMB-2 | 59 |
| AI-3 | Perception lifecycle: Aggroable, warn and detect wake, target validation, leash, return home, sleep | A mob walks toward a warning, attacks on detection and returns past its leash | AI-1, PRC-3 | 63 |
| AI-4 | Reactive combat: SkillStarted perception, incoming threat, reaction timer, defense choice | A mob answers a telegraphed skill with a defensive action within its reaction time | AI-2, CMB-5 | 64 |
| AI-5 | Instrumentation: per-brain trace, memory, utility and intent diagnostics | The trace explains each decision | AI-2 | 64 |
| AI-6 | Scale tests with thousands of loaded NPCs and controlled awake percentages | The tick budget holds at the target counts | AI-4 | 68 |
| AI-7 | The AI state layer over the behavior trees: Routine, Alert, Combat, Flee and Return as states that run trees, edited in the AI editor | A test NPC goes from Routine to Alert to Combat and back on events | AI-2 | 61 |
| AI-8 | Smart-object slots: objects declare slots (sit, sell, watch) that NPCs find, claim, use and release; only in active cells | Test NPCs sit, browse a stall and gather to watch an incident | AI-7, GPL-9 | 62 |
| ENV-1 | Environment clock: world time, day and night phase, sun direction and the skylight input Perception reads; the world epoch comes from configuration until PCS-2 issues it | Two simulations agree on the time of day; night starts at the same world time everywhere | SIM-1, WORLD-1 | 49 |
| ENV-2 | Deterministic wind field with a cyclic baseline routine: per-region direction at any angle and a signed speed (0 has no effect; a negative speed reverses the push without changing the angle) | The same position and time give the same wind on two simulations; a negative speed reverses the push without changing its angle | ENV-1 | 72 |
| ENV-3 | Current modulation over time: cyclic baseline routine, tide phase, season, weather | Every simulation samples the same current at the same time | ENV-1, WATER-5 | 72 |
| ENV-4 | Tides and gameplay waves | A tide opens and closes a path on schedule | ENV-1 | 75 |
| ENV-5 | Weather state and time-boxed overrides (effective time and duration) for weather, wind and currents; the baseline routine returns when they end | A storm and a wind event reach two simulations at the same world time and end on schedule, after which the routine resumes | ENV-1 | 75 |
| ENV-6 | World routines: cooked routes and schedules evaluated as position \= f(route, world time, seed), with slow deterministic drift (a cycle that does not match the clock plus a small seeded variation) | Two simulations compute the same routine position at the same world time, drift included | ENV-1 | 76 |
| WATER-1 | WaterSystem registry, planar water, WaterSample, cell fragments | Height and flow can be sampled anywhere; fragments load with cells | WORLD-3, PHYS-1, STREAM-2 | 70 |
| WATER-2 | Spline rivers, flow, connections and routes | A descending river crosses two cells without a seam | WATER-1 | 70 |
| WATER-3 | BuoyantBody on Jolt bodies, with an optional righting strength | A platform floats without drifting | WATER-1 | 71 |
| WATER-4 | Character and object water movement | A crate drifts with the current; a character swims with current influence | WATER-3, GPL-1 | 71 |
| WATER-5 | Ocean current fields from cooked vector grids | Current interpolates smoothly across the grid | WATER-1 | 72 |
| WATER-6 | WatercraftMovement: sail force, sail angle, lateral resistance | Faster downstream and with a favorable wind; a crosswind pushes sideways | WATER-4, ENV-2 | 72 |
| WATER-7 | Ship-group handoff: a watercraft, its crew, passengers and cargo registered as one transfer-snapshot group | A ship with passengers and cargo crosses a simulation border with nothing lost or left behind | WATER-6, DSIM-3 | 74 |

#### Engine: networking

PTR-1 to PTR-4 moved from the Platform into Runic::Network on 9 December 2026 and keep their IDs; ONL is Runic::Online.

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| NET-1 | Transport interface, tick-safe ingress and egress queues, connect-ticket hook, the Network layer; the interface and hook ship as the header-only Runic::NetworkTransport target (Core types only) | A loopback transport passes ping and echo tests | SIM-1 | 30 |
| NET-2 | Snapshots: extraction, quantization, deltas against the last acknowledged state, interpolation buffers | Two clients see each other move smoothly under packet loss | NET-1, SIM-6 | 31 |
| NET-3 | Prediction and reconciliation: input history, replay, blend or snap | Movement stays responsive under simulated lag; corrections show in the debug view | NET-2, SIM-4 | 33 |
| NET-4 | Interest: candidates by cell, priority and budgets, visibility tiers applied, detail levels per component and the client’s focus hint | Only relevant entities arrive and per-client budgets hold; a focused entity arrives with its full detail level | NET-2, WORLD-2, PRC-2, SIM-12 | 49 |
| NET-5 | Simulation links: ghost deltas and transfer messages encoded with the snapshot codec over simulation-to-simulation connections | Ghosts stay in sync across a border under packet loss; a message with a stale epoch is dropped | NET-2, DSIM-2 | 65 |
| NET-6 | Parallel replication and the degradation order | 500 bots in one region fit the per-client budget | NET-4, SIM-3 | 68 |
| NET-7 | The attach channel, development part: network and replication metrics recorded in the Core metrics registry; the RunicEditor attach channel over a local development socket inside Network, which lists the process's Inspectors and debug streams, sends their records, debug shapes and metrics, and receives development commands (compiled only into development and staging builds; development builds accept local connections only) | The RunicEditor attaches to a local development server and to a client, lists what each offers and sees the server's shapes; an edit reaches the server as a development command; a production build has no attach endpoint | NET-1, CORE-2, CORE-9, SIM-9 | 31 |
| NET-8 | World transitions: the session leaves one world’s simulation after a checkpoint and joins another world’s simulation with a new connect ticket; no handoff or ghosts across worlds | A character moves between two worlds with its checkpointed state, and the old simulation keeps no copy | NET-1, SIM-5, PCS-1 | 77+ |
| NET-9 | Client-integrity channel: opaque messages between a client-side and a server-side integrity provider (a client anticheat the developer chooses; the Engine ships none), on their own lane with a budget; a server hook lets the provider close a connection. No provider types in public headers. | A test provider exchanges messages through the channel and closes a connection it rejects | NET-1 | 30 |
| NET-10 | Occlusion-aware interest: a hostile player is sent only when it could become visible to the client soon (precomputed visibility per cell plus a short margin), so wallhacks have nothing to draw. | Defined when PvP measurements show wallhack ESP is a real problem | NET-4 | 77+ |
| NET-11 | Staging attach: the attach channel authenticated for staging servers (credentials, encryption, a record of who did what) and a list of many servers to pick from; never compiled into production | Attaching to a staging server succeeds with credentials and fails without them; a production build has no endpoint | NET-7 | 69 |
| NET-12 | Network conditioner in front of the transport interface: latency, jitter, loss and bandwidth per connection, set from play configurations, for any transport | A preset of 150 ± 20 ms with 1% loss measures within tolerance over loopback and GameNetworkingSockets | NET-1 | 30 |
| NET-13 | Prediction of other entities: a prediction mode per entity (interpolated, predicted, owner-predicted), prediction switching while the local player interacts with an entity, and generic rollback of the components flagged predicted in their declaration (a ring buffer per tick, restored before replay) | A pushed crate and a grabbed dummy switch to predicted and back; a refused grab rolls back; a new predicted component rolls back with no hand-written reconciliation | NET-3, SIM-4 | 34 |
| PTR-1 | GameNetworkingSockets transport in Runic::Network, behind the transport interface: the production transport between processes (moved from the Platform on 9 December 2026) | A client and a local server exchange reliable and unreliable messages in separate processes | NET-1 | 30 |
| PTR-2 | Connect tickets in the Engine: the ticket format and its verification inside the simulation (signature, expiry, key ID) against a configured set of public keys; the Local backend signs with a local key, the Platform with its own | Bad or expired tickets are rejected with no service call; a ticket from either issuer is accepted when its key is configured | PTR-1 | 30 |
| PTR-3 | Candidate connections (up to three), promotion, simulation-to-simulation links, in the Engine's Network | Promotion happens with no loading screen | PTR-2, DSIM-3 | 65 |
| PTR-4 | Simulation links chosen by locality: an in-memory queue in one process, a local socket or shared-memory channel on one machine, GameNetworkingSockets between machines, in the Engine's Network | The same transfer test passes on every channel with identical results; the link picks its channel from the peers’ placement | PTR-3 | 65 |
| ONL-1 | Runic::Online: the OnlineBackend interfaces (Identity, Directory, Matchmaking, Tickets, the service port's backend, CoordinatorLink) and the Local backend: local tickets signed with a local key or open connections on a local network, a directory from a file, a direct address or local-network discovery; its service-port handlers and fixed split are wired when SIM-5 and DSIM-3 arrive | A client connects with a local ticket and is refused with a forged one; a client finds a server through the file and through local-network discovery | NET-1, PTR-2 | 30 |
| DSIM-1 | Authority state, epochs, GlobalEntityId mapping | Messages with a stale epoch are rejected | SIM-2 | 65 |
| DSIM-2 | Ghosts: ghost state near borders as plain data; Network encodes the deltas (NET-5) | Ghosts follow their owners near the border | DSIM-1 | 65 |
| DSIM-3 | Transfer: prepare, final snapshot, authority commit; a snapshot-contributor registry where modules add their state (sequences, quests, ship groups) | A player walks from A to B with no loading screen; the input sequence continues | DSIM-2 | 65 |
| DSIM-4 | Foreign-interaction contract | A request carries enough context for the owner to resolve it | DSIM-1 | 67 |
| DSIM-5 | Authority partitions inside one region (busy areas such as a city) that never cut an indivisible volume (an island, a castle, a docked ship) | Two simulations share a city, each entity has one owner, and no indivisible volume is split | DSIM-3 | 77+ |

#### Engine: presentation

REN packages run through the rewrite of Godot's renderer ([[Godot-derived code (Engine)]]): REN-1 to REN-5 in Phase A, REN-14 and the whole rest in REN-6 and REN-7 since the replan of 26 December 2026, so their numbers no longer follow the build order; the modules with derived code follow the boundary convention.

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| WIN-1 | Runic::Window on SDL3, built with only the subsystems the Engine uses: windows, the Vulkan surface, input, text input with the input method's composition (IME), gamepads and cursors, turned into AppEvents by the window layer at the bottom of the client stack; the hit test the editor's title bar uses; headless mode; the Engine's RunicClient program on the window layer | RunicClient opens a window, receives key, text and resize events as AppEvents and exits cleanly; with text input on, an input method's composition and its committed text arrive as separate events; a headless run opens no window | APP-1, BUILD-1 | 1 |
| REN-1 | Render device: Godot's RenderingDevice, render graph and Vulkan driver in Runic types behind Source/Boundary/; a swapchain per window; GPU resource names and debug labels; the include check of derived code | A triangle draws, a compute dispatch runs and a resize survives with the Vulkan validation layers clean; derived code includes no other module | WIN-1, MATH-1 | 2 |
| REN-2 | Shaders: Godot's shader language, preprocessor and compiler in Runic types; the built-in GLSL compiled to SPIR-V at build time; a pipeline cache; compiler errors with their line | Every built-in shader compiles at build time; a material shader compiles at run time and a broken one reports its line | REN-1 | 3 |
| REN-3 | Storage and the scene renderer: meshes, materials, textures, lights and render targets; culling and the Forward+ path; reference scenes rendered by Godot 4.7.2 as the check | A cube on a plane with a sun shadow matches Godot 4.7.2's image of the same scene within the tolerance | REN-2 | 4 |
| REN-4 | Debug drawing on the Runic renderer: Core's DebugGeometry (CORE-3) drawn batched with depth-tested and overlay materials; toggled layers; the basic view modes (wireframe, overdraw, unshaded) and the draw counters | Every debug shape and text draws batched in one frame; layers and view modes toggle; the counters show objects, primitives and draw calls | REN-3, CORE-3 | 5 |
| REN-5 | Presenter into the renderer: the presenter's change lists go straight into storage by RenderInstanceId; instances keep 64-bit positions per cell, with one camera-relative offset per visible cell each frame; no rebase | 50,000 static instances cost nothing per frame unless they change; a 20 km walk shows no jitter and no hitch; the cost per changed instance is measured and recorded | REN-4, CLI-1 | 8 |
| REN-6 | The 3D renderer whole: everything of Godot 4.8's Forward+ renderer that slices 2 to 5 left out, one to one in Runic types. The rest of the device and storage; RendererSceneCull with DynamicBVH (one pair, geometry and volumes, per cell, positions local to the cell), threaded culling on Core's pool, occlusion culling on Embree, visibility ranges, mesh LOD selection, repeat instancing and multimesh, the light culler; the cluster builder, every light and shadow mode; sky, fog, volumetric fog, GI; every effect, MSAA, SMAA, TAA and FSR; decals, reflection probes, particles, skeletons and trails; texture streaming, contact shadows and multi-bounce AO; ubershaders and background pipeline compiles. World-snapped effects receive the camera's cell; GPU time per pass; all of Godot's view modes. Internal checkpoints in [[Godot-derived code (Engine)#The port in one slice]] | Every renderer row of the [[Godot parity table (Engine)]] is ported or excluded by the owner; each checkpoint's reference scenes match Godot 4.8's images within the tolerance, and the visible sets match in the culling scenes; GI and shadows stay stable while the camera crosses cells; culling and frame time at 50,000 instances are recorded beside Godot 4.8's; the overlay shows the GPU time of each pass | REN-14, CORE-2 | 14b |
| REN-7 | 2D canvas: Godot 4.8's canvas culling and renderer whole in Runic types (batching, 2D lights and shadows, SDF), which later draws RmlUi's geometry and 2D shapes | A test canvas of sprites, shapes, 2D lights and text matches Godot 4.8's image of the same canvas | REN-6, TXT-1 | 14b |
| REN-8 | Meshes and terrain: mesh instances from cooked cells and entities, on the renderer's instancing and LODs; Terrain3D's clipmap mesher and shader on the renderer, from the cooked heightmap the server also reads | Cooked meshes and terrain draw correctly far from the origin, from loose cooked files | REN-6, COOK-1, IMP-4 | 22 |
| REN-9 | Skinned instances: poses from the Animation module into the skeletons the renderer already has (REN-6), through the presenter's change lists | An animated character renders | REN-6, REN-8, CLI-5 | 23 |
| REN-10 | Lights, environment and volumes from RenderData: torches, skylight, darkness zones and fog | Torches, skylight, darkness zones and fog show and toggle | REN-6, CLI-7 | 50 |
| REN-11 | Water surfaces and field grids (arrows, streaks, heatmaps, water materials) | A river surface and the ocean current draw from cooked data | REN-6, CLI-8 | 73 |
| REN-12 | Production look on the Runic renderer: the Game's materials, terrain look, water shading, VFX and decals fed by RenderData (the decals and particles themselves are ported in REN-6); Godot's shader baker and lightmapper rewritten when needed; Game render features as materials and presenter hooks | Defined when a substantial game slice justifies it | REN-8 | 77+ |
| REN-13 | More platforms: macOS on Metal and Windows on Direct3D 12, from Godot's drivers | Defined when the platforms are planned | REN-1 | 77+ |
| REN-14 | The renderer on Godot 4.8: the 4.7.2 to 4.8 changes of every file in the renderer's Origin table (device, graph, Vulkan driver, shader language, storage, scene, scene shader, debug view modes), sorted into fix, performance, feature and refactor; the reference scenes rendered again by 4.8 | The first lit scene matches Godot 4.8's image within the tolerance; the validation layers are clean; every derived file names 4.8-stable (6b1d992) | REN-5, MATH-2 | 14a |
| REN-15 | GPU-driven culling: culling and indirect draws in compute with two-phase Hi-Z occlusion, beside Godot's CPU culling, which stays as the reference | The visible image matches CPU culling's; the gain in the test city and forest is recorded; off, the renderer behaves as Godot's | REN-6, REN-8 | 47a |
| REN-16 | Cached shadow maps: the shadows of static geometry are kept between frames and only what moved is drawn again | Shadows match the uncached image; the GPU time saved in the test city is recorded; off, the renderer behaves as Godot's | REN-6, REN-8 | 47a |
| REN-17 | Upscalers beyond Godot's: DLSS, XeSS and newer FSR behind Godot's upscaler interface, on the motion vectors TAA uses; libraries used as released, each optional, with its license checked before it ships | Each upscaler turns on where the GPU supports it and off everywhere else; the reference scenes run without them | REN-6 | 47a |
| REN-18 | Ray-traced GI as an optional Ultra setting, on the device's ray tracing ported in REN-6 | Defined when it is planned | REN-15 | 77+ |
| TXT-1 | Runic::Text: Godot 4.8's TextServer Advanced whole in Runic types, with HarfBuzz, ICU, FreeType and MSDF from their own releases; the TranslationServer for UI strings | Mixed-script text shapes with fallback fonts, with the same glyphs and positions as Godot 4.8's; a translated string switches language at run time | MATH-2 | 14b |
| UI-1 | Runic::UI over RmlUi: screens and view models bound to client state, input routing, RmlUi's font-engine interface implemented on the TextServer, and the batching RenderInterface (compiled geometry in one GPU buffer; consecutive records with the same texture, scissor and shader merged into indirect draws); RmlUi types never in public headers | A test HUD of 500 elements draws in at most 10 draw calls (a target to revisit), with its CPU time per frame recorded next to a naive backend; an RmlUi document renders its text through the TextServer; a click on the skill bar triggers its action and never reaches the world | REN-7, TXT-1 | 19 |
| UI-2 | World UI: anchored labels with MSDF text from Label3D and Sprite3D code; diegetic RmlUi panels in render targets on quads or mesh surfaces, with ray input into document coordinates | Labels follow entities; a click on a world board reaches its document and becomes a command | UI-1, CLI-6 | 20 |
| UI-3 | Batched world UI and mode fallbacks: name plates rendered to an atlas and drawn batched, bars as instanced quads; widgets move between live, atlas, MSDF and hidden by distance, count and battle budgets | 500 name plates draw in one call and the frame budget holds in a 500-player fight | UI-2 | 68 |
| UI-4 | HUD layout mode: HUD widgets declare themselves movable; drag, snap, resize, hide and reset, saved per player; the editor builds the default layout with the same mode | A widget moved in the layout mode stays there after a restart; reset restores the default | UI-1 | 20 |
| CLI-1 | Presentation layer and extractor registry; the first extractor writes entities as debug shapes; camera | Entities are drawn from the RenderFrame only | ECS-1, CORE-3 | 8 |
| CLI-2 | Input mapping, actions and command builder over the AppEvents the window layer forwards: modifiers, chords, press and release events, and the layouts and presets the Game defines; keys stored as an SDL scancode plus keycode, named from the layout when shown; an API with contexts, starting with one | Key presses become movement commands; a modifier plus a key maps to its own action; input the UI consumed never reaches them | WIN-1, SIM-2 | 10 |
| CLI-3 | Prediction layer driving the prediction subset and reconciliation each frame | The local player moves at once and corrects on server state | SIM-4, NET-3 | 33 |
| CLI-4 | Mesh-instance extractor with interpolation, camera-relative conversion and a stable RenderInstanceId | Cooked meshes appear at their entities’ positions far from the origin | CLI-1, CORE-4, STREAM-2 | 47 |
| CLI-5 | Skinned-instance extractor: poses from the Animation module per entity into the RenderFrame | Characters animate on screen | CLI-1, ANIM-2 | 23 |
| CLI-6 | World-anchor extractor: position, distance, visibility tier and priority per entity | Anchors follow entities; an entity in a tier without anchors produces none | CLI-1, CORE-4 | 20 |
| CLI-7 | Light, environment and volume extractors from Perception and Environment | Darkness and torches on screen match the server’s light values | CLI-1, CORE-5, PRC-1 | 50 |
| CLI-8 | Water-surface and field-grid extractors from Water and Environment, change-driven | Grids re-extract only when the current or the wind changes | CLI-1, CORE-6, WATER-5 | 73 |
| CLI-9 | RunicBot: the client runtime without presentation, many bot sessions per process, a simple brain (walk, fight, follow a quest) | One process holds hundreds of bots against a local server; no presentation module is linked | CLI-3, NET-4 | 68 |
| CLI-10 | Input interactions: a binding may carry press, release, hold, hold and release (with the time held), tap, N taps, pulse or combo, with its parameters in the Game’s presets; action events carry their times (when pressed, how long held, how many taps) for Game code, the input buffer and Lua | Each interaction fires on the right frame for scripted input with exact times; a double tap and a hold on one key are told apart; a preset changes a hold’s time with no Engine change | CLI-2 | 15 |
| CLI-11 | The Engine's physics-geometry extractor: Physics' debug geometry into the RenderFrame from a Client extractor any client program reuses | RunicClient and the cooked-folder scenario draw collision through the Client extractor | CLI-1, PHYS-3 | 24 |
| CAM-1 | Camera shots as definitions and the camera brain: shots chosen and blended by priority, a shot per movement mode | Walking, sprinting and mounting each switch to their shot with a blend | CLI-1, CNT-1 | 28 |
| CAM-2 | Camera collision and bounds, two-target framing and impulses from triggers | The camera never passes through a wall; a test trigger shakes it | CAM-1, PHYS-5 | 28 |
| CAM-3 | Cutscene shots: a sequence's shots played on every client and blended back to the player's camera, never pausing the server | A test cutscene plays its shots on two clients and blends back | CAM-2, FLOW-1 | 56 |
| ANIM-1 | Runic::Animation, the port: Godot 4.8's AnimationTree, state machine, blend tree, blend spaces, AnimationMixer and Animation tracks whole in Runic types; the graph as data, with no node and no ECS binding yet | A test graph played with scripted parameters gives the poses Godot 4.8 gives for the same graph, clip and times, within the tolerance | ASSET-1, MATH-2 | 14b |
| ANIM-2 | The graph in the ECS: parameters bound to components (movement mode, attack phase and its start tick, flags); evaluation in a system on the client in chunks of 256 on the worker pool; clip events as cues. The decision may change at slice 23's kickoff | A test character walks, runs and attacks in phases from the ECS state; a client that joins late fast-forwards an attack to its phase; poses reach the renderer through the change lists | ANIM-1, SIM-3 | 23 |
| AUD-1 | Audio interface over the ported AudioServer: semantic sound events, buses and mixing as the rest of the Engine sees them, 3D attenuation at the listener; the Audio dock with bus meters | A sound event resolves through the registry and plays through its bus with volume control and 3D attenuation; the dock shows each bus's peak | ASSET-1, AUD-3 | 21 |
| AUD-2 | MusicDirector: contexts, fallback chains, albums, presets, radio playback, local profile | A context change switches album and remembers the position | AUD-1 | 21 |
| AUD-3 | The audio port: Godot 4.8's AudioServer, its 17 effects, the OS drivers (PulseAudio, ALSA, WASAPI, CoreAudio), the WAV, Ogg Vorbis and MP3 streams and AudioStreamPlayer3D's attenuation, whole in Runic types | The same streams, buses and effects mix to the samples Godot 4.8 mixes, within the tolerance; each driver plays on its system | ASSET-1, CORE-2 | 14b |
| DEV-1 | Development overlay: ImGui as an overlay layer in development builds, with an OnDevUI hook on every layer; debug-layer toggles | The overlay toggles debug layers; a shipping build links no ImGui | WIN-1, REN-4 | 5 |
| DEV-2 | Development overlay pages and timed scripted input: a metrics page (frame, presenter, extractors and the registry's domains), an input page (held actions and fired interactions, with each key's local name), and scripted keys with press and release times | The metrics page shows the client registry's timings; a scripted key held for two seconds holds its action for two seconds | DEV-1, CLI-10 | 15 |
| DEV-3 | Development console in the client overlay: development commands typed and applied to the client's own simulation (the editor's console reaches servers through the attach); memory counters per module in the overlay and the Metrics dock | A typed command changes the client's local world at the next tick; the memory page lists each module's allocations | DEV-2, SIM-9 | 16 |
| DEV-4 | CPU timeline: zones through Runic macros on every thread, a per-thread trace window in the Metrics dock and Tracy for detailed captures, development builds only | A frame's zones per thread show in the trace window; a shipping build compiles the macros to nothing | CORE-2 | 6 |

#### Engine: tools

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| IMP-1 | Runic::Importer: glTF through fastgltf and meshoptimizer into meshes and collision sources, images through Godot's Image code into GPU-compressed textures, the AssetId and import settings in a .runicmeta per asset; collision presets per file and Godot's naming suffixes (-col, -colonly, -convcolonly; -rcol stays an alias) | A Blender mesh imports into Build/Cache and cooks into walkable collision; importing again with the same settings changes nothing | ASSET-1, CNT-1 | 12 |
| IMP-2 | Skeleton, skin and clip import from glTF, with clip events from the clips' markers | A rigged character and its clips import and play | IMP-1 | 23 |
| IMP-3 | The Importer on Godot 4.8: the 4.7.2 to 4.8 changes of the Image code and the other files in its Origin table | The Importer's tests pass; every derived file names 4.8-stable (6b1d992); importing the test project again reports what changed | IMP-1 | 14a |
| IMP-4 | Mesh LODs and shadow meshes at import, as Godot 4.8's ImporterMesh makes them with meshoptimizer | An imported test mesh gets the LOD levels and screen errors Godot 4.8 gives it, and the renderer picks among them | IMP-3 | 14b |
| COOK-1 | First cooker proof: geometry from the Importer's output (no second glTF importer) into Jolt collision and a cell visual list; a mirrored placement cooks its own collision | A Blender mesh renders through the Runic renderer and is walkable; a mirrored placement is walkable | ASSET-1, PHYS-1, IMP-1 | 12 |
| COOK-2 | Validation of data-driven definitions | Invalid definitions fail the cook with clear errors | CNT-2 | 43 |
| COOK-3 | World cooking from scenes: regions, sectors, sparse 3D cells, authored volumes, spawn areas, manifests, packages, Zstandard; client cell visual lists | Two region scenes and a cave volume cook into random-access packages | COOK-1, WORLD-2 | 45 |
| COOK-4 | Client packages: textures, LODs and materials as the Importer prepares them, packed by the Cooker with presets that exclude Tools/ and scripts | A shipping client runs from its packages alone | COOK-1 | 47 |
| COOK-5 | Skinned meshes, skeletons and animation clips, with the animation graphs as data | A rigged character, its clips and its graph cook | COOK-1, IMP-2 | 23 |
| COOK-6 | Navigation tiles with Recast; candidate points for spawn areas checked against the navmesh | Tiles cook per cell; every candidate point is reachable | COOK-3 | 58 |
| COOK-7 | Water fragments and current fields | A river and an ocean field cook with their cells | COOK-3 | 70 |
| COOK-8 | Incremental cooking at scale | Only changed inputs cook again across a continent | COOK-3 | 77+ |
| PCG-1 | PCG graphs as data run by the Cooker, deterministic per seed, with their output cooked like other content | A test region's dressing comes from its graph, the same for the same seed | COOK-3 | 48 |
| PCG-2 | The override layer with stable IDs, so edits survive regeneration; grass generated on the client around the camera | An edited rock keeps its edit after the graph runs again; grass grows around the camera with no server data | PCG-1, REN-8 | 48 |

#### Engine: editor

EDT packages keep the numbers of the GodotTools packages they replace (GDT-n became EDT-n where the meaning survived); GDT-4 became IMP-1, GDT-9 became PLAY-1 and PLAY-2, GDT-20 became GMOD-1, and GDT-1, GDT-14 and GDT-16 were dropped with Godot.

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| EDT-1 | The RunicEditor shell: an ImGui Application on the entry point with the Runic::EditorUI layer (theme tokens from a JSON file, an icon font, the panel API), the docking branch with multi-viewport on by default, the dock-space API with named layouts saved per user, viewports as render targets, and the title bar per OS in Runic::Window with the system bar as the fallback | The editor opens, docks panels and saves the layout; a panel dragged out becomes its own window on X11, Windows and macOS; every panel takes the theme | WIN-1, REN-4 | 9 |
| EDT-2 | Project model: the project manager (New from a template, Open), the .runicproject with the Engine's version and path and the game's modules, the runic-mmo template; IDE bridge (compile\_commands.json, go.work, VS Code tasks); the first docks with world and ECS inspection over a local simulation in the editor process | The editor creates and opens a project and inspects entities of a local world; a project that asks for another Engine version says so | EDT-1, SIM-2, SCENE-1 | 9 |
| EDT-3 | Physics inspection: the physics Panel, selectable bodies with their properties, the physics geometry layer (DebugGeometry from PHYS-3, with cached meshes for large shapes) and the "see what the server sees" layer in the client and the editor viewport. Module: Runic::Inspector, with the Panel's own model until SIM-10's PhysicsInspector (owner, 17 December 2026) | Bodies are selectable with their properties; cooked collision draws over the visual and lines up with gameplay shapes | EDT-2, PHYS-3, REN-4 | 11 |
| EDT-5 | Resolver debugger panel, reading the resolver's Inspector in the local world or through the attach | It shows which rules applied to a hit and why | EDT-2, CMB-4, EDT-13 | 39 |
| EDT-6 | Runic data in the editor: readers and writers for Runic files, inspectors and validation generated from schemas, live reload into a running server, background cooking with progress | A skill edited in the inspector reloads in the running server; a long cook never freezes the editor | EDT-2, CNT-2, COOK-2 | 43 |
| EDT-7 | Markers as components and world cooking from scenes: volumes by category (trigger, blocking, rule area, presentation) with their authored IDs, spawn areas, interactables, routes and colliders as components in a scene's entities section, placed with the editor's tools; incremental cooking of the touched cells; spawn-area preview of candidate points | A region scene with a cave volume and a spawn area cooks into cells; moving a rock re-cooks only its cells | IMP-1, COOK-3, WORLD-4, SCENE-1 | 45 |
| EDT-8 | Region tools: the world scene with region proxies, New region from layout, read-only neighbor proxies with a border band, 64-bit region origins | Opening a 100 km² world loads only proxies; a region opens with its neighbors as proxies | EDT-7 | 45 |
| EDT-10 | Assistants: New Flecs system, New behavior, New quest condition or action, New AI node, New data type, New component, New Go service | Each assistant writes compiling files, registers them and opens them in the IDE | EDT-6 | 43 |
| EDT-11 | AI editor: behavior-tree canvas on imgui-node-editor, palette from the runtime registration, inspector, asset browser, XML save and load | A tree is edited, saved and reloaded | EDT-2, AI-2 | 60 |
| EDT-12 | AI tools: NPC definition and personality editors, content-ID validation, live NPC debugger | A running NPC’s tree state is visible live | EDT-11, AI-5, EDT-13 | 60 |
| EDT-13 | Development attach docks: a source picker (the editor's local world, a development server, a client), Panels opened for the Inspectors the process lists, the server's debug shapes in the viewport, edits sent as development commands; the server view, a detachable panel with the process's log, metrics and debug render (capsules, bodies, terrain, water, no textures) | The editor attaches to a server and two clients and inspects and edits each of them live; the server view draws the server's capsules and bodies | EDT-2, NET-7, EDT-18 | 31 |
| EDT-15 | Water and field authoring: water-body components on splines, flow profiles, current and wind map painting | A river drawn in a region cooks into fragments and its flow arrows match the cooked data | EDT-7, WATER-2 | 70 |
| EDT-17 | Scripts in the editor: the Script component with the parameters the script declares, an inspector for them, the New Lua action or condition assistant | A script assigned in the inspector cooks into a ScriptBinding component; the assistant writes a script that registers and opens in the IDE | EDT-7, EDT-10, SCR-4 | 45 |
| EDT-18 | Live editing docks on the editor's local world: editable component fields and states (an edit becomes a development command), a metrics dock and a command console; the World and Physics Panels read Inspectors | A field edited in the World dock changes the local world at the next tick; a state toggles from the dock; the metrics dock shows the local simulation’s domains | EDT-3, SIM-9, SIM-10 | 16 |
| EDT-19 | Staging attach docks: credentials and a server picker over many staging servers | The editor attaches to a staging server with credentials and is refused without them | EDT-13, NET-11 | 69 |
| EDT-21 | PCG graph editor: graphs as data on imgui-node-editor with a live preview of the Cooker's output, and the override layer's edits | A graph edited in the editor previews its dressing; an override made in the viewport is kept | PCG-1, EDT-22 | 48 |
| EDT-22 | Editor essentials: the command-based undo stack, multi-select, move, rotate and scale gizmos with snapping (ImGuizmo), saved layouts, the shortcut editor, native file dialogs, drag and drop between docks, the asset browser with thumbnails, editor settings and per-module settings panels | Every edit undoes and redoes; a multi-selection moves with snapping; the asset browser shows thumbnails of Content/ | EDT-2 | 17 |
| EDT-23 | Animation editor: state machine, blend tree and blend-space editors on imgui-node-editor, clip events on a clip timeline, and the live graph of an entity with its state and weights | A state machine edited in the editor drives a test character; the live view shows its current state and weights | ANIM-2, EDT-22 | 23 |
| EDT-24 | Controls editor: named actions and their keys, the default bindings (WASD, space, shift, E), each key's local name from the layout, saved to Data/Input/ | An action rebound in the editor works in RunicClient; on an AZERTY layout the key in W's position shows Z | CLI-10, EDT-2 | 15 |
| EDT-25 | Material editor: the material inspector with a preview sphere and compiler errors with their line; the shader text stays in the IDE | A material edited in the inspector updates its preview; a broken shader shows its line in Problems | REN-6, EDT-22 | 18 |
| EDT-26 | Effect editor: a particle-effect inspector with curves and a preview | A test effect edited with curves previews in the viewport | REN-6, EDT-22 | 40 |
| EDT-27 | Terrain brushes: Terrain3D's brush logic (height, texture, holes) with an ImGui interface, writing the terrain sources the Cooker reads | A brushed hill cooks into the server's heightfield and the client's terrain | REN-8, EDT-7 | 45 |
| EDT-28 | Cutscene timeline: shots, animations, sounds and lines placed in time, saved as a sequence the GameplayFlow plays | A cutscene built on the timeline plays on two clients | CAM-3, FLOW-2 | 56 |
| EDT-29 | The Examples project and the Launcher template in the Engine's distribution: the test project's content turned into examples, and a Launcher template with login and patch | Defined when the Engine's distribution is planned | BUILD-3 | 77+ |
| PLAY-1 | Play configurations: named sets of processes in Data/Play/ (servers, clients, bots, environment, starting world, checks, skipping the menus), the Play menu that runs them, rebuild and recook of what changed before a run, Sessions with a log per process, development tickets | One button starts a named set of simulations and clients on one machine; a scenario runs headless by name in CTest | BUILD-3, EDT-2 | 29 |
| PLAY-2 | Multiplayer play mode: servers and clients with a network preset per client and the attach opened on each; Simulate (the open scene on a server with clients, through the menus or straight into the game); a crashed play process shows its stack in the Problems panel | A configuration starts a server and three clients with 150 ms on one of them; Simulate starts the open scene; a crashed client's stack reaches Problems | PLAY-1, NET-2, NET-12, EDT-13 | 32 |
| PLAY-3 | Play configurations across simulations: a configuration splits a test region between simulations at a fixed border, starts them with their clients and attaches to each | One button starts two simulations sharing a border and their clients | PLAY-2, DSIM-3 | 66 |
| DATA-1 | Data authoring tools: tagged definitions, the table view (sort, filter, edit many rows, paste from a spreadsheet), curves as a field type baked to tables at load, find references from the Cooker's dependency graph; gameplay never writes a definition | Twelve definitions edited at once in the table view reload in the running server; find references lists every user of a curve | CNT-2, EDT-6 | 44 |

#### Engine: RunicPlatform plugin

The plugin lives in the Engine (Plugins/RunicPlatform), ships with it and is enabled per project ([[Engine, Platform and the game project (Engine, Platform, Game)#Repositories and versions|Repositories and versions]]). The server bindings (PBND) moved into it from the Platform on 9 December 2026 and keep their IDs; they use the Platform only through its C++ client SDK and its contracts.

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| PPLG-1 | The RunicPlatform plugin: Plugins/RunicPlatform in the Engine, enabled per project; the PlatformOnlineBackend over the Platform's C++ client SDK (a pinned package, or the sibling checkout); the pinned Go SDK copy, with the editor keeping Services/go.mod current; the version check against an environment's Platform | A project with the plugin enabled builds and runs against the local processes environment; a version mismatch is reported on connect; a project without it runs on the Local backend | ONL-1, PSDK-1 | 51 |
| PBND-1 | The plugin's service port: the Engine service port's backend with asynchronous gRPC calls; completions queued for the TickBoundary | A slow service never delays a tick | PCT-1, PPLG-1, SIM-5 | 52 |
| PBND-2 | The plugin's lifecycle layer: Agones SDK ready, health and shutdown, plus a local stub mode for development without Agones | Against the Agones local SDK server the layer reports Ready, sends health pings and drains on shutdown; the stub mode runs with no Agones | PPLG-1 | 69 |
| PBND-3 | Prometheus endpoint for the Core metrics registry (tick-domain timings, and the network metrics the attach channel records); it works without the Platform, and the plugin registers it with the cluster's scraping | A scrape returns time per tick domain in Prometheus format | CORE-2, SIM-1 | 69 |
| PBND-4 | NATS in the plugin's service port: durable facts published from the outbox; world directives and other subscriptions delivered to the inbox at the TickBoundary | A fact published from a tick reaches a test subscriber once; a slow broker never delays a tick | PBND-1, PSDK-3 | 57 |
| PBND-5 | Behavior summaries from the service port published to NATS on a lossy stream; never blocks a tick; drops under backpressure and counts the drops. | Summaries from a simulation reach a test subscriber, and a stalled subscriber never slows the simulation | PBND-4, SIM-7 | 69 |
| PDEV-1 | The editor's Platform area: Environments, Services, Facts, Data, Simulations, Fleets, Metrics and Deploy panels over the Control API and the runic-platform CLI; live coding pushes to remote simulations | The editor connects to the processes environment, lists the services, reads logs and facts, and makes an audited test action | PCTL-1, PPLG-1, EDT-2 | 52a |

#### Platform

The Platform includes no Engine header: its services, the Go SDK, the C++ client SDK, the Control API and the CLI build and test on their own. PPLN and PCHN belong to the coordinator (PCS), PNKM is the Nakama plugin, PINT the integrity mechanism, PCTL the Control API, PCON the console and PCDN content delivery.

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| PCT-1 | Protobuf service APIs and fact messages; C++ and Go code generation (the connect-ticket format moved to the Engine) | Both languages round-trip the same message | BUILD-1 | 51 |
| PSDK-1 | Go service skeleton: configuration, gRPC wiring, metrics | A sample service answers a gRPC call and reports metrics | PCT-1 | 51 |
| PSDK-2 | Persistence: PostgreSQL, transactions, migrations, idempotency store | A retried operation commits once | PSDK-1 | 51 |
| PSDK-3 | NATS wiring: publish, subscribe, JetStream where replay is needed | A fact published once is consumed once per subscriber | PSDK-1 | 57 |
| PCS-1 | Accounts and entitlements, GlobalPlayerId issue, login, connect tickets signed with rotating keys whose public halves the simulations load | Login returns a signed ticket the simulation accepts | PSDK-2, PTR-2 | 52 |
| PCS-2 | World Coordinator: worlds and region map, neighbor topology, handoff candidates, the world epoch | The Coordinator names the candidates for a border | PSDK-1 | 65 |
| PCS-3 | World directives with an effective time and a duration (weather, wind and current events) | A directive applies and expires at the same world time everywhere | PSDK-3, PBND-4 | 75 |
| PCS-4 | Session fleets: instances and matches allocated from fleets through the allocator's Driver (Agones on a cluster, processes on a developer's machine), with Nakama's matchmaker as the first client through Runic's FleetManager | A request for a session gets a ready simulation from a fleet, and the simulation returns to the fleet at the end | PCS-2 | 69a |
| PCS-5 | Chat and party groups | Defined when the expansion slices are planned | PSDK-3 | 77+ |
| PCS-6 | Admission: per-world capacity limits, login queue and cohort waves for the launch phases | Defined when the expansion slices are planned | PCS-1 | 77+ |
| PCS-7 | Placement by load, interaction and traffic: scores by load, memory and inter-simulation traffic, with distance from the regions' global coordinates; moves high-traffic pairs onto one machine by move-by-handoff, up to a per-machine cap; the allocator's process driver for a developer's machine | Two simulations with heavy link traffic end on one machine with no loading screen; no machine passes its cap; the same planner runs on processes and on Agones | PCS-2, PTR-4 | 65a |
| PBB-1 | Item ledger: containers, slots, atomic transfers, operation IDs; mechanisms only | Concurrent transfers never duplicate or lose an item | PSDK-2 | 53 |
| PBB-2 | Currency wallets: balances and atomic transfers with operation IDs; mechanisms only | A balance changes once per operation ID under concurrent requests | PSDK-2 | G19 |
| PBB-3 | One-transaction transfers that move ledger items and wallet currency together; mechanisms only | Defined when the expansion slices are planned | PBB-1, PBB-2 | 77+ |
| PINF-1 | The runic-platform CLI and the local processes environment: PostgreSQL, NATS and the services started as processes by one command, from profiles in infra/ | The environment starts and the service tests pass against it | — | 51 |
| PINF-2 | Agones fleets, Kubernetes manifests, Prometheus and Grafana dashboards; the local cluster profile (kind or k3d) and the remote environment profile | A fleet runs in a development cluster, servers report Ready, and Grafana shows time per tick domain; the same profile starts on kind | PBND-2, PBND-3 | 69 |
| PINF-3 | Edge and DDoS protection, re-evaluated before launch: the directory can hand out an edge's address (a filtering provider, an anycast accelerator or own relays) instead of a simulation's; login, website and APIs behind a CDN with rate limits; a kernel-level filter (eBPF or XDP) that drops non-handshake packets at scale; the same edge carries relay routing for latency; a flooded node is handled as a lost node | Defined when the launch plan is made; provider to be chosen | PINF-2 | 77+ |
| PCTL-1 | Control API: gRPC with roles (dev, ops, GM), an audit record of every write, the development part the editor uses and the operations part the console uses | A write without the role is refused; every write leaves an audit record with who, when, what and the result | PSDK-2, PCS-1 | 52a |
| PCON-1 | The Platform's web console: servers, simulations, fleets, services and the review queue over the Control API, with Nakama, Agones and Grafana plugged in as panels | An operator sees a fleet's servers and a simulation's load and acts through an audited directive | PCTL-1, PINF-2 | 69 |
| PPLN-1 | PartitionPlanner, inside the coordinator: initial parts from the world manifest; splits along cell borders that cut no indivisible group; merges of cold neighbors; moves by handoff; hysteresis and per-machine limits; borders where interaction is lowest; testable with recorded manifests and loads | A recorded load splits a hot part without cutting a castle, merges cold parts and never oscillates | PCS-2 | 65a |
| PCHN-1 | Channels, in the coordinator, in the mode each world sets: none, a fixed number per region, or dynamic (a region's channel opens above cost X and empty ones close); the game's policies decide who moves (movable players, with a notice, forced only at a limit), whether players switch by hand (the directory lists each region's channels for the client) and what happens when a fight passes a simulation's limit (unlinked players move out, the tick dilates through SIM-15, new entries are refused, or a mix); the numbers in settings | Test worlds run with no channels, with two fixed channels and with dynamic channels; in dynamic mode a crowded region opens a second channel and moves only movable players; nobody linked to a fight is moved; each overload policy works on a test fight | PPLN-1, SIM-15 | 68a |
| PNKM-1 | Nakama as a Platform plugin: its deployment, custom authentication linked to Platform accounts, matchmaker queues and rules from project data, and Runic's FleetManager over the allocator's Driver | A group formed by Nakama receives a fleet simulation and connects with Platform tickets | PCS-4, PCS-1 | 69a |
| PINT-1 | Integrity mechanism: each account's history of the simulations' suspicion facts and behavior summaries across sessions, days and accounts, scored by the rules and weights a game provides through the SDK, with a review queue in the console and actions as directives; nothing is banned automatically | RunicBot sessions under test rules reach the review queue and a human test session does not; a GM action becomes a directive | CMB-9, PBND-5, PCON-1, PSDK-3 | 69b |
| PCDN-1 | Pack unlocks and the CDN: signed download links that expire, given only to accounts that unlocked a pack's content | A gated pack downloads for an account that unlocked it and never for one that did not | PCS-1, PSDK-2 | 54 |

#### Game

| ID | Package | Done when | Needs | Slice |
| :---- | :---- | :---- | :---- | :---- |
| GAME-0 | RunicGameClient and RunicGameServer on the Engine: the shipping executables link the Engine and the game's modules; RunicGame is a project with no submodules; the Game catalog moves to the standalone layout with its RunicDocs table | Both start and stop cleanly in CI; the server links no presentation module | APP-1, WIN-1 | G1 |
| GAME-1 | RunicGame as a RunicEngine project: the .runicproject with the Engine's version and path and the game's modules, the template's folder layout, the Editor module the RunicEditor loads | The RunicEditor opens RunicGame and loads its modules. In G2 the game's Editor module is linked into the RunicEditor built in RunicGame's tree and adds a panel; loading and reloading modules come with GMOD-1 (slice 29) | EDT-2 | G2 |
| GAME-2 | Client anti-cheat: Easy Anti-Cheat through Epic Online Services in RunicGameClient, with its server counterpart in RunicGameServer over the Engine integrity channel (NET-9). Kernel driver on Windows; user mode only on Linux and Steam Deck. RunicGameServer stays headless. | Defined when the launch plan is made; a client that fails the provider's checks is disconnected | NET-9 | 77+ |
| GAME-3 | Signed releases and the launcher: builds and patch manifests signed with an offline key that never touches CI; the launcher verifies signatures before running anything and repairs changed files; the client does not connect after a failed integrity check (there is no mod support, so any change is tampering or damage); Windows code signing. Player soundtrack files live outside the checked files. | A changed byte in an installed file is repaired by the launcher, and an unsigned patch is refused | ASSET-2, COOK-4 | 77+ |
| GSH-1 | Movement parameters and the prediction set in RunicGame::Shared | Client and server move identically for the same inputs | SIM-4, GPL-1 | G3 |
| GSH-2 | First skills on the ability toolkit: one melee, one projectile | Both hit a dummy with Game timings | CMB-2, GSH-8, GSH-9 | G5 |
| GSH-3 | Damage types, resolver order, status application policies (build-up and stacking), Bleed, Stagger and one interaction | A Stagger on an already staggered target becomes Trip | CMB-4 | G6 |
| GSH-4 | Defense rules: hit-resolution stages (Guard modes, armor), Evasion charges and the dodge’s invulnerability restriction, Resolve T1 and T2 and Tolerance as status application policies | A dodge spends a charge; Guard blocks from the front | CMB-5 | G7 |
| GSH-5 | Crowd-control types and the CC target cap on the control primitives; threat, taunt, Challenge; FriendlyLock and the aim-assist strength on the targeting API; input-buffer settings (one slot, Dodge and Guard first); the combat prototype acceptance list | The full prototype list passes; FriendlyLock never selects a hostile | CMB-6, CMB-7 | G8 |
| GSH-6 | Arena class set: three named classes, one per role (from Sword \+ Shield, Spear and Wand \+ Focus), their weapon and Discipline skill trees and armor weights as Shared data and rules | Each class fills its role in a 3v3 arena test with Game values and equal point totals | GSH-5, GCNT-1 | G10 |
| GSH-7 | Context kits: mount and aerial skill trees per named class with their own points; mount, glider and wing kit swaps and modifications; flight zones and the altitude ceiling as movement-mode permissions | Defined when the expansion slices are planned | GSH-6, GPL-7 | 77+ |
| GSH-8 | Character attributes and pools: Health, Stamina and Mana declared on the Engine attribute API, their regeneration rules, and the death rule (Health at zero calls Kill) | A dummy loses Health, dies through Kill and emits one kill fact; pools regenerate by RunicGame’s rule | GPL-2 | G4 |
| GSH-9 | Relations: the function the Engine asks (hostile, friendly or neutral), built from factions, PvE mode, Outlaw, pirates and groups | A dummy is hostile and a party member friendly; changing a test character’s faction flips the result | GPL-2 | G5 |
| GCNT-1 | Skills, items and effects as data; one custom behavior | A skill changes through data with live reload | CNT-2 | G9 |
| GCL-1 | First game UI in RmlUi: HUD and skill bar, bound to view models | The skill bar triggers abilities and UI clicks never attack | UI-1 | G8 |
| GCL-2 | Soundtrack settings screens and audio content | A player assigns an album to a music context | AUD-2, UI-1 | G13 |
| GCL-3 | First world UI: nameplates and health bars, an interaction prompt, one diegetic notice board | The board accepts clicks in the world; Hidden players show no nameplate | UI-2 | G12 |
| GCL-4 | Map screen with fog of war over the character’s map knowledge | The map shows only what this character has discovered | UI-1, GSRV-6 | G19 |
| GCL-5 | RunicGame's camera rules: a shot per movement mode and combat framing on the camera system | Each movement mode switches to its shot; a fight frames both targets | CAM-2, GCL-1 | G11 |
| GSVC-1 | Character service | A character saves and reloads | PSDK-2 | G15 |
| GSVC-2 | Inventory service: stacking, binding and trade rules over the Platform item ledger | A loot grant is applied once across reconnects | PBB-1 | G15 |
| GSVC-3 | Quest service: stores progress, deduplicates facts, commits rewards | Replaying a fact changes nothing | QST-2, PSDK-3 | G17 |
| GSVC-4 | Economy, trade, the global auction house, guild, mail and housing services | Defined when the expansion slices are planned | PBB-2, PBB-3 | 77+ |
| GSVC-5 | Build persistence in the Character service: loadout, Discipline, skill points and level choices (class and role are derived); Altar reset that redistributes the points | A build survives relog; an Altar reset rebuilds the loadout and redistributes the points exactly once | GSVC-1, GSH-6, PBB-2 | G19 |
| GSVC-6 | Account-wide collections: transmog wardrobe, mounts, pets | Defined when the expansion slices are planned | GSVC-1 | 77+ |
| GSVC-7 | Labor: spending and regeneration, offline regeneration for subscribers checked through entitlements | Defined when the expansion slices are planned | GSVC-1, PCS-1 | 77+ |
| GSVC-8 | Rankings service: region-boss contribution, PvP honor and ranking | Defined when the expansion slices are planned | PSDK-3 | 77+ |
| GSVC-9 | World routines service: stores player-caused exceptions to routines and how they fade back | A delayed escort stays delayed across a simulation restart and rejoins its routine on schedule | PSDK-2 | G23 |
| GSVC-10 | Exploration XP, the exploration shop and profession proficiency in the Character service | Defined when the expansion slices are planned | GSVC-1 | 77+ |
| GSVC-11 | RunicGame's integrity rules and weights on the Platform's integrity mechanism (PINT-1): reaction-time distributions, consistency over a session, route repetition, session shape, and currency or items flowing from many accounts to one, weighted for this game's economy and play. Flags players for human review; never bans by itself. Thresholds, features and weights are secret and server-side. | RunicBot sessions are flagged for review and a human test session is not | PINT-1, PSDK-3 | G24 |
| GSVC-12 | Moderation service: a review queue fed by reports and the scoring service; reports weighted by the reporter's history; a sanction ladder (warning, mute, trade lock, temporary ban, permanent ban; bots and real-money trading go straight to a ban); appeals; ban waves; an audit log of every GM action. | Defined when the launch plan is made | PSDK-2, GSVC-11 | 77+ |
| GSRV-1 | Loot rules and durable grant requests | Kill, loot, log out and keep the item | GPL-4, PBND-1 | G15 |
| GSRV-2 | First encounter: a boss phase and a cutscene on GameplayFlow | Every exit path releases the player’s restrictions | FLOW-2 | G16 |
| GSRV-3 | First quests built with the Quest API | A kill-and-interact quest completes and persists | QST-1 | G17 |
| GSRV-4 | Mob profiles, light values, behavior trees and custom nodes | Mobs warn, detect and leash at night with Game values | AI-3, PRC-3 | G18 |
| GSRV-5 | Death and respawn at the nearest discovered Altar in the same world, Altar discovery, durability loss, Altars as interactables | A character dies to a mob, respawns at an Altar and its gear loses durability | GPL-5, GSVC-1 | G19 |
| GSRV-6 | Map knowledge: discovered cells per Lineage, charts per node and layer, and cartography | Explored cells persist per Lineage; a chart unlocks its node layer for the Lineage | WORLD-2, GSVC-1 | G19 |
| GSRV-7 | Gathering, crafting, farming and trade-pack production | Defined when the expansion slices are planned | GSVC-2, GSVC-7 | 77+ |
| GSRV-8 | Castles (neutral continent only): one per region in a designated zone, built by the ruling guild, fixed once placed, an indivisible volume | Defined when the expansion slices are planned | GSVC-4, WORLD-2 | 77+ |
| GSRV-9 | Reports and in-world sanctions: a report command that attaches the last 60 seconds (example) of facts and positions around the reported player; mute, trade lock and kick enforced in the simulation from moderation decisions. | A report reaches the moderation service with its evidence, and a trade lock stops a trade at once | GSVC-12, PBND-1 | 77+ |
| GSRV-10 | Visibility: Full or Hidden from class range, ambient light, target emission and weather (1 m to 1 km, with hysteresis), registered as the Engine’s visibility function; anonymous contact events drawn as frozen silhouettes | The range follows light and emission; an entity at the edge doesn’t blink; contact events never carry identity | PRC-2 | G14 |
| GSRV-11 | RunicGame's ambient reactions and small incidents on smart-object slots | A broken cart draws bystanders to its watch slots and a player can help | AI-8 | G20 |
| GNAV-1 | Ship classes, sails and naval rules | A ship class sails with its Game stats | WATER-6 | G21 |
| GWTH-1 | Weather patterns, tide gameplay and the wind and current routines; the world-events service that decides storms and schedules operator events | A Game weather pattern runs on schedule; an operator event changes a current for its duration and the routine resumes | ENV-5, PCS-3 | G22 |

### Building with Claude Code

Claude Code builds the roadmap one slice at a time, and each slice one package at a time, in a fixed pipeline (decided 13 November 2026). Each step ends when you say so, after as many prompts as it needs. A design is fixed before code depends on it, and a package that would not suit the next one is caught at that package’s plan, before the slice is built. Each coding session gets a closed, testable problem.

#### The slice pipeline

1. **Slice kickoff** (once per slice). Claude Code writes the slice brief in the slice’s issue: the package order (from Needs), the seams between the packages (for each pair, a few lines showing how the later package calls the earlier one), the runnable result written as a check, and the owner decisions the slice needs, asked together. You approve the brief or change it.

2. **Each package, in order:**

   1. **Contract session.** First a one-page plan in the package’s issue: what the package adds, an API sketch, decisions, risks and its consumers (who calls this API, in this slice and in later ones, from the Needs graph). Once you approve the plan, Claude Code writes the contract: the module’s ARCHITECTURE.md, the public headers the package adds and the acceptance tests, which fail at first. Nothing in Source/ yet. You approve the contract or ask for changes; this is the cheapest moment to change a design.

   2. **Implementation session.** A fresh session implements Source/ until the tests pass, inside the write scope only. When it needs something from an earlier package of the slice, it stops and reports it, and the fix is a commit of that package, never part of this one. A need outside the slice is an interface change for you to decide.

   3. **Verify and fix.** The tests of the three repositories, a review of the diff, the module’s ARCHITECTURE.md and README.md, and the issue’s checklist. The package is done when you say so: its issue closes and its code stays on the slice branch.

3. **Slice walkthrough** (once per slice, decided 14 November 2026). After the last package's verify, Claude Code publishes a walkthrough of the slice's code: the order to read it in, what each part is and where it lives, one frame or tick traced through the code, the tests and what each proves, what is finished and what is set up for later slices, and anything noticed while writing it. You read it until you understand every part, ask about what is unclear, and approve the code before the slice check: passing tests are not enough, because the code is directed by you.

4. **Slice check** (once per slice). The runnable result is shown (by you, when it needs a window); pull requests from the slice branches run CI with both compilers; the branches merge into main in Needs order; the slice issue closes and the Development notes are regenerated. What later slices need to know goes into their packages’ issues and, when it changes the plan, into this vault.

**A continuous run** (decided 26 December 2026) builds a whole phase from one prompt: the same steps in the same order, with the owner's approvals gathered at the phase's gate. Its rules, state and prompt are in [[Continuous development (Engine)]].

Small packages, with a few hundred lines and no new public types, may combine the contract and implementation sessions.

When a slice’s packages share one subsystem closely (networking, for example), the kickoff writes the contracts of all of them in one design pass, reviewed together as one set, and each contract session only adjusts its own package’s contract before its implementation. A walking skeleton (a thin end-to-end version of the whole slice first) is not used: it needs placeholders in other modules and throwaway code, and risky integrations are retired by spikes first, as GDT-1 retired LibGodot in v4.

#### Sessions

* A fresh session for each step: the kickoff, each contract session, each implementation session with its verify and fix, the slice walkthrough, and the slice check. The slice brief, the plans and the contracts carry the slice’s context from one session to the next, not a long conversation: every prompt sends the whole conversation again, so a long session costs more per prompt and ends in lossy summaries. Each step ends by recording in the slice brief what it decided and why.

* Each session starts by reading the slice brief, the package’s issue, the module’s README.md and ARCHITECTURE.md, the public headers of the packages before it, and the notes its README lists.

* Effort follows the step: the highest for the kickoff and the contract sessions, where the design is decided; lower for implementing an approved contract and for the checks.

* Questions are asked together at the start of a step. Each package’s issue carries the pipeline state as a checklist (plan, contract, implementation, verified).

#### Branches

* One branch per slice in each code repository the slice touches (`slice/1`). A package’s commits name the package (`CORE-1: …`, `CORE-1 fix: …`), and a package still writes only inside its module.

* The slice check merges the branches into main in Needs order, by fast-forward or a merge commit, never squashed or rebased: RunicPlatform’s and RunicGame’s pins name commits of the slice branches.

* RunicDocs changes go straight to main.

This vault is the only copy of the architecture: the repositories keep no copy of it (decided 12 November 2026). Claude Code reads these notes directly, from the RunicDocs checkout next to the three repositories, together with each repository’s code-adjacent documents: CLAUDE.md, each module’s README.md (its folders and the package that fills each one) and ARCHITECTURE.md (its contract), and the build helpers' README in cmake/. A repository’s docs folder holds only generated API documentation (later, from the code); RunicGame’s also holds its content-creation vault (lore, maps, quests). A work package may also edit the Engine program that shows its result (RunicServer, RunicClient, the RunicEditor), because programs are composition roots, not modules.

An implementation session starts from a task like this one:

```text
TASK
  Implement CMB-3 (Stage A): statuses and effects, cooldowns, resource costs.

SLICE BRIEF
  [the slice’s issue: package order, seams, decisions so far]

WRITE SCOPE
  Engine/GameplayAPI/Combat/**   (Public, Source, Tests, ARCHITECTURE.md)
  the Runic::Combat target in CMake

READ-ONLY
  Public headers of Runic::Core, Events, Simulation, Gameplay
  Docs: Engine gameplay APIs, Simulation core, Modules and work packages

APPROVED PLAN AND INTERFACE
  [the plan in the package’s issue; public headers from the contract session]

DONE WHEN
  [acceptance tests from the package table and ARCHITECTURE.md]

RULES
  - Edit nothing outside the write scope; report needed interface changes.
  - No library types in Public/; the server build stays headless.
  - No game rules, names or numbers; tests use engine: test IDs.
  - Never block a tick on I/O; never mutate Flecs from an I/O callback.
  - Build only what the tests need; no placeholders in other modules.
```

### Maturity stages

| Stage | Meaning | When |
| :---- | :---- | :---- |
| A — vertical proof | The smallest real implementation that proves the module’s boundaries inside a roadmap slice | Every package starts here |
| B — generalize | Broader interface and data coverage once a second real consumer exists | When a later slice needs more |
| C — harden | Performance, scale, recovery, tooling, compatibility and adversarial tests | Battle scale, operations and pre-launch slices |

**Modules ported from Godot are the exception to Stage A** (decided 26 December 2026): they come in whole, one to one, whatever the first consumer needs ([[Godot-derived code (Engine)#One to one]]).

A consumer never waits for its dependency to reach Stage C; vertical slices validate the architecture first, then it is generalized and hardened.

### Parallel work

* Packages whose Needs are all verified can run at the same time, each in its own Claude Code session and git worktree; inside a slice, the pipeline order is the default. Examples: GDB-2 alongside SIM-1; PCT-1 alongside NET-1; GDT-2 alongside PHYS-1.

* Two or three sessions at once is the practical limit, because every plan, contract and verify step still needs your review.

* Two packages that write the same module never run at the same time.

### Automated checks

| Check | Catches |
| :---- | :---- |
| Headless build of the server | Presentation, UI, audio or editor code reaching the server |
| Dependency check per module | Links outside the allowed list; includes of another module’s Source/ |
| Public-header scan | Library types in Public/ beyond the approved exceptions |
| Boundary include check | Code derived from Godot that includes another module outside Source/Boundary/ |
| Client package check | Server-only data, scripts, editor-only code or Tools/ content in a client package |
| Module tests | The Done when behavior of every merged package |
| Docs check | A code change without its ARCHITECTURE.md or package-status update |
