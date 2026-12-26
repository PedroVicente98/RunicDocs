---
title: "Repositories, build targets and processes"
tags:
  - "architecture"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-26"
---

Three repositories and three products: the RunicEngine is the editor, the runtime and the tools; the RunicPlatform is the online backend; a game such as RunicGame is a project the editor opens. The server never links rendering, player UI or editor code. Who owns what, and why, is in [[Engine, Platform and the game project (Engine, Platform, Game)]]; this note holds the build targets and the processes.

### Repositories

| Repository | License | Owns |
| :---- | :---- | :---- |
| RunicEngine | Open source (C++, MIT) | Engine modules, the entry point and ApplicationHost, the editor modules and the RunicEditor, the Importer, the Cooker and PCG, the programs (RunicServer, RunicClient, RunicBot, runic-cook), the RunicPlatform plugin with the Platform's C++ client SDK and Go SDK pinned, the templates (new projects and the Launcher), the Engine test project; Godot's code copied once and rewritten in Runic types ([[Godot-derived code (Engine)]]) |
| RunicPlatform | Open source (Go and infrastructure, MIT) | Protobuf contracts, the Go SDK, the C++ client SDK, core services (accounts, directory, coordinator, allocator, directives, admission), building blocks (item ledger, currency wallets), the Control API and the web console, the Nakama plugin, the integrity mechanism, the runic-platform CLI, Agones and Kubernetes charts, local profiles and dashboards; no Engine header |
| RunicGame | Closed source | A RunicEngine project: the .runicproject, the game's C++ modules (Shared, Server, Client, Editor), Lua, scenes, content and data, the Go game services in Services/, Deploy/; its shipping executables are RunicGameClient and RunicGameServer (`<Game>Client` and `<Game>Server`) |

No submodules: the project names the Engine version it wants and, for a source build, the Engine's path; Services/go.mod names the Go SDK version; for daily work the three repositories are sibling checkouts, with a CMake option for the plugin's C++ client SDK and a go.work for the Go SDK ([[Engine, Platform and the game project (Engine, Platform, Game)#Repositories and versions|Repositories and versions]]). The Engine pins its third-party libraries in external/ with SHA-256 and uses them as released.

**The module tables below are the code's catalogs.** CI in each repository compares its CMake catalog with its table here (`checks.catalog_sync`), so each table keeps describing the code as it is, Godot included, until the slice that changes the catalog changes the table in the same change: slice 0 for the Engine (BUILD-1, BUILD-2, MATH-1), G1 and G2 for RunicGame (GAME-0, GAME-1), and slices 30, 51 and 52 for the Platform's C++ (the transport moves to the Engine, the server bindings to the plugin). The layout they move to follows each table.

### Engine modules

The catalog of the code on the preview branch, with Godot; slice 0 replaces it with the layout in [[#Standalone module layout]].

| Group | Module | Contains | Depends on | Headless | Packages |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Foundation | Runic::Core | Plain ID types, time types, math (GLM), world-space types (WorldPosition, WorldDelta), memory, logging, config, worker pool, metrics registry, debug-stream registry, inspection-provider registry; RenderData (plain render structs shared by the Client, GodotBridge and debug tools, including DebugGeometry and the debug-draw API) | — | yes | CORE-1 to CORE-9 |
| Foundation | Runic::Application | Entry point, Application, ApplicationHost (Run and RunFrame), LayerStack, loop policies, application events; no window class (the window comes from Godot) | Core | yes | APP-1, APP-2 |
| Foundation | Runic::Events | Typed tick-safe event buffers and readers, multi-consumer delivery, stable event IDs | Core | yes | EVT-1 |
| Foundation | Runic::Content | Namespaced ContentId (engine:, game:), registries, versioned schemas, validation, loading, live reload | Core | yes | CNT-1, CNT-2 |
| Foundation | Runic::Assets | AssetId, handles, cache, native cooked formats, random-access packages with Zstandard decompression, manifests, client and server package selection, streaming | Core, Content | yes | ASSET-1, ASSET-2 |
| Simulation core | Runic::ECS | Flecs integration behind the Runic API, conventions, component field descriptions, state declarations and their storage categories; the opt-in Runic::ECSNative target | Core; Flecs stays private, reachable only through Runic::ECSNative | yes | ECS-1 to ECS-4 |
| Simulation core | Runic::World | Region-local origins and conversions over Core’s 64-bit world-space types (real Y, 1 cm minimum unit), the world registry (what each WorldId is), Regions, Sectors, sparse 3D Cells, authored volumes (including indivisible ones) with their categories and authored IDs, spatial index and exact XYZ queries, activation volumes and streaming state | Core, ECS | yes | WORLD-1 to WORLD-4 |
| Simulation core | Runic::Physics | Jolt v5.6 in double precision behind Runic types: bodies, shapes, CharacterVirtual, queries, collision layers, debug-geometry extraction, the Jolt job system on the Core worker pool | Core, World (Jolt private) | yes | PHYS-1 to PHYS-6 |
| Simulation core | Runic::Simulation | SimulationRuntime: multi-rate scheduler, phases, barriers, commands, event flush, worker integration, client prediction subset, the replication registry, the service port (outgoing durable operations, accepted results applied at safe ticks; header-only Runic::SimulationPort target); the physics bridge (transforms and Physics handles in Flecs, sync around the step); volume bodies and volume facts; the runtime spatial index of entities; the development command queue (development builds only); the simulation’s inspection providers; the Simulation layer | Core, Application, ECS, Events, World, Physics, Content | yes | SIM-1 to SIM-14 |
| Simulation core | Runic::Streaming | Cell streaming: puts cooked cells into a simulation and takes them out at safe ticks through content handlers that modules register (static collision and volumes here; nav tiles, water fragments and spawn areas from their own modules; visual lists and collision for prediction on the client), with load requests from World’s activation volumes or a whole cooked folder for tests and the editor, asynchronous reads through Assets and a per-tick budget | Core, Assets, World, Physics, Simulation | yes | STREAM-1, STREAM-2 |
| GameplayAPI | Runic::Gameplay | The attribute API and modifiers, resource pools, tags, the lifecycle API (Kill, death and kill facts), the relation hook, the movement-mode registry and modes, restrictions, interaction framework, item and equipment runtime, spawn and routine spawning | Simulation, Environment (wind for gliding), Streaming (spawn areas) | yes | GPL-1 to GPL-8 |
| GameplayAPI | Runic::Combat | Ability toolkit and phase timelines, hit timing per skill, the input buffer, target slots and selection helpers, combat volumes and hit detection, status storage with Game application policies, cooldowns, rule pipeline, behavior registries, hit resolution, invulnerability restrictions, threat table, control primitives, foreign combat | Gameplay, Physics, Environment (projectile wind), DistributedSimulation | yes | CMB-1 to CMB-8 |
| GameplayAPI | Runic::GameplayFlow | Sequences with trigger, condition and action registries, timers on simulation time, presentation cues, source-owned cleanup, handoff policies | Gameplay, DistributedSimulation (handoff snapshot) | yes | FLOW-1 to FLOW-3 |
| GameplayAPI | Runic::Quest | Quest runtime and the quest-creation API: definitions, objectives, triggers from facts, instances, durable-fact bridge | GameplayFlow, DistributedSimulation (handoff snapshot) | yes | QST-1 to QST-3 |
| Scripting | Runic::Scripting | The Lua runtime (one sandboxed VM per simulation, memory and instruction budgets), bindings over the Runic API with opaque handles, Lua entries behind the GameplayFlow, Quest and interaction registries, the ScriptBinding component, hot reload, the bytecode format the Cooker writes | Gameplay, GameplayFlow, Quest, Simulation, Content (Lua private) | yes | SCR-1 to SCR-6 |
| World systems | Runic::Perception | Light emitters, ambient and skylight, luminosity queries, concealment, warn and detect radii, visibility tiers chosen by a Game function | Gameplay, World, Environment (time of day, weather), Water (underwater light) | yes | PRC-1 to PRC-3 |
| World systems | Runic::Navigation | Detour and DetourTileCache runtime, nav tiles streamed by cell, path queries behind the MoveGoal contract, 3D flight paths for flying actors | World, Simulation, Assets, Streaming (nav tiles; Detour private) | yes | NAV-1, NAV-2 |
| World systems | Runic::AI | BehaviorTree.CPP adapter, working memory, AI scheduling (wake, sleep, leash), intents to commands, reactive combat | Gameplay, Combat, Perception, Navigation (BehaviorTree.CPP private) | yes | AI-1 to AI-6 |
| World systems | Runic::Environment | Environment clock, wind and current routines (cyclic baseline, direction and signed speed), current modulation, tides, gameplay waves, weather state and time-boxed overrides, world routines (route positions from world time) | Core, World, Simulation | yes | ENV-1 to ENV-6 |
| World systems | Runic::Water | WaterSystem, bodies, rivers and routes, ocean current fields, cooked fragments, buoyancy, character, object and watercraft movement | World, Physics, Simulation, Gameplay, Environment, DistributedSimulation (ship-group handoff), Streaming (water fragments) | yes | WATER-1 to WATER-7 |
| Networking | Runic::Network | Transport interface (header-only Runic::NetworkTransport target), ingress and egress queues, all wire encoding (snapshots, quantization, deltas, simulation-link messages such as ghost deltas and transfers), interest and priority budgets, prediction and reconciliation, parallel replication, world transitions; the Network layer and the Diagnostics layer (network metrics and the RunicEditor attach channel) | Application, Simulation, DistributedSimulation, Gameplay, Perception | yes | NET-1 to NET-11 |
| Networking | Runic::DistributedSimulation | Authority state and epochs, ghost state as plain data (Network encodes it), transfer (prepare, final snapshot, commit) with a snapshot-contributor registry that other modules register into, foreign-interaction contract, authority partitions that never cut indivisible volumes | Simulation, Events, World | yes | DSIM-1 to DSIM-5 |
| Presentation | Runic::Client | Client runtime: the Prediction and Presentation layers, the extractor registry and Engine extractors, camera, interpolation, input mapping with interactions and the command builder; the RunicBot runtime | Application, Simulation, Network, Perception, Environment, Water, Animation, Audio, Assets, Streaming | no | CLI-1 to CLI-11 |
| Presentation | Runic::GodotBridge | The GodotLayer (LibGodot instance, window, input), the presenter (RenderFrame to RenderingServer), debug layers and the development overlay, world UI (anchored, diegetic, batched), the view-model binder, the audio backend on the AudioServer; the production look later | Application, Client, Audio, Assets (libgodot and godot-cpp private) | no | GDB-1 to GDB-15 |
| Presentation | Runic::Animation | Skeletons, clips, animator, blending, poses (scope set by the open animation decision) | Core, Assets | no | ANIM-1 |
| Presentation | Runic::Audio | Backend interface (implemented by GodotBridge on the AudioServer), buses and mixing, semantic sound events, MusicDirector, albums, soundtrack presets, local profiles | Core, Assets | no | AUD-1, AUD-2 |
| Tools | Runic::GodotTools | RunicEditor plugins: marker nodes, schema inspectors and Runic file formats in the editor, world and region tools, docks (world, ECS, physics, metrics, resolver, AI editor on GraphEdit, live attach to development processes and staging servers), the editor extension interface for project editor libraries, the project template and assistants, Run orchestration, the export plugin that calls the Cooker, script resources and their parameters | Most modules, Cooker (libgodot editor build and godot-cpp private) | never shipped | GDT-1 to GDT-20 |
| Tools | Runic::Cooker | Cooking orchestration and Runic format writers: Jolt cooking, Recast, meshoptimizer for collision, Zstandard; reads geometry from the scenes Godot imported; runs inside the RunicEditor and headless on build machines | Core, Content, Assets, World, Physics, Navigation, Water, Scripting (each runtime module owns its cooked format; the Cooker links its writer) | tool | COOK-1 to COOK-8 |

Runic::GameplayAPI is the umbrella target of the GameplayAPI group: it links Gameplay, Combat, GameplayFlow and Quest so the Game links one name, while each module keeps its own boundary and tests.

### Standalone module layout

The planned layout of the Engine after slice 0 ([[Standalone runtime and editor (Engine)#The Engine repository|The Engine repository]]); each module joins the catalog in the slice of its first package, with its row in the catalog table above. Presentation never reads Physics or the simulation: the client builds a list of what to show each frame (render extraction) and the renderer draws it. Physics debug drawing works the same way: Physics fills plain debug-geometry buffers defined in Core, and the renderer's debug layer draws them, so neither module links the other.

| Group | Planned module | Contains | Depends on | Headless | Packages |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Foundation | Runic::Math | GLM types under Runic names and Runic geometry (AABB, Plane, Frustum, Ray, Rect, a Basis with its convention in the type) | — | yes | MATH-1 |
| Foundation | Runic::Core | As in the catalog, with math moved to Math; Inspectors in place of inspection providers | Math | yes | CORE-1 to CORE-9 |
| Foundation | Runic::Application | Entry point, ApplicationHost, LayerStack, PostToMainThread and the MainThreadQueue, loop policies, the game-module loader | Core | yes | APP-1, APP-2, GMOD-1 |
| Foundation | Runic::Events, Runic::Content | As in the catalog; settings files in JSON with a schema | Core | yes | EVT-1, CNT-1, CNT-2 |
| Foundation | Runic::Assets | As in the catalog, plus labels, catalogs and on-demand packs | Core, Content | yes | ASSET-1 to ASSET-4 |
| Simulation core | Runic::ECS | As in the catalog, plus entity kinds, rare components, query kinds and guard rails | Core | yes | ECS-1 to ECS-5 |
| Simulation core | Runic::Spatial | The catalog's Runic::World, renamed | Core, ECS | yes | WORLD-1 to WORLD-4 |
| Simulation core | Runic::Physics, Runic::Simulation | As in the catalog; the Simulation adds time dilation and the movable-player report, and applies results at the TickBoundary | As in the catalog | yes | PHYS-1 to PHYS-6, SIM-1 to SIM-15 |
| Simulation core | Runic::Streaming | As in the catalog, plus data layers | As in the catalog | yes | STREAM-1, STREAM-2, LAYER-1 |
| Simulation core | Runic::Scene | .runicscene and .runicprefab files, the section registry, instantiation into an ECS world, stable IDs ([[Scenes, prefabs and the project file (Engine)]]) | Core, Content, ECS | yes | SCENE-1 |
| GameplayAPI, Scripting, World systems | As in the catalog | Gameplay adds tag requirements, cues and shared slot reservation; Combat adds waits and effect definitions; AI adds the state layer and smart-object slots ([[Engine systems from Unity and Unreal (Engine)]]) | As in the catalog | yes | GPL-1 to GPL-9, TAG-1, CUE-1, CMB-1 to CMB-11, AI-1 to AI-8, and the rest as in the catalog |
| Networking | Runic::Network | As in the catalog, plus the GameNetworkingSockets transport, connect tickets and simulation links (moved from the Platform), the network conditioner, prediction of other entities; the Diagnostics layer becomes the AttachChannel | Application, Simulation, DistributedSimulation, Gameplay, Perception | yes | NET-1 to NET-13, PTR-1 to PTR-4 |
| Networking | Runic::Online | The OnlineBackend interfaces and the Local backend ([[Online interfaces, game shapes and services (Engine, Platform)]]) | Core, Network, Simulation | yes | ONL-1 |
| Networking | Runic::DistributedSimulation | As in the catalog | Simulation, Events, Spatial | yes | DSIM-1 to DSIM-5 |
| Presentation | Runic::Window | SDL3 windows, input and text input with IME, gamepads, cursors, the Vulkan surface, the title bar's hit test | Application | no | WIN-1 |
| Presentation | Runic::Renderer | Godot's renderer in Runic types: Device, Shaders, Storage, Scene, Effects, Canvas, Terrain; debug layers and view modes; the presenter's storage path | Core, Math, Window, Assets | no | REN-1 to REN-13 |
| Presentation | Runic::Text | Godot's TextServer and TranslationServer in Runic types; RmlUi's font engine | Core, Assets | no | TXT-1 |
| Presentation | Runic::UI | Runic::UI over RmlUi: screens, view models, world panels, the HUD layout, batched drawing ([[UI, input and animation (Engine)]]) | Renderer, Text, Client | no | UI-1 to UI-4 |
| Presentation | Runic::Client | As in the catalog, over the Window and the Renderer instead of Godot | As in the catalog, plus Window | no | CLI-1 to CLI-11 |
| Presentation | Runic::Camera | Shots, the camera brain, cutscene shots | Client, Physics | no | CAM-1 to CAM-3 |
| Presentation | Runic::Animation | Godot's AnimationTree and mixer in Runic types, evaluated in ECS systems | Core, Assets, ECS, Simulation | no | ANIM-1, ANIM-2 |
| Presentation | Runic::Audio | Backend interface, buses, MusicDirector; Godot's AudioServer, drivers and streams behind it | Core, Assets | no | AUD-1 to AUD-3 |
| Presentation | Runic::DevOverlay | ImGui overlay, pages, console, CPU trace; development builds only | Application, Window, Renderer | no | DEV-1 to DEV-4 |
| Tools | Runic::Importer | glTF, images, fonts and audio into runtime data; .runicmeta per asset | Core, Content, Assets | tool | IMP-1, IMP-2 |
| Tools | Runic::Cooker | As in the catalog, reading the Importer's output and Runic scenes | As in the catalog, plus Scene and Importer | tool | COOK-1 to COOK-8 |
| Tools | Runic::PCG | Graphs as data run by the Cooker, the override layer | Cooker, Scene | tool | PCG-1, PCG-2 |
| Editor | EditorUI, ProjectManager, Viewport, Inspector, AssetBrowser, Play, WorldTools, DataTools, AITools, AnimationTools, AttachDocks | The RunicEditor in ImGui ([[Standalone runtime and editor (Engine)#The editor|The editor]]) | Most modules | never shipped | EDT-1 to EDT-29, PLAY-1 to PLAY-3, DATA-1 |
| Plugins | RunicPlatform | The online backend over the Platform, the lifecycle layer, the service port over gRPC and NATS, the editor's Platform area; the Platform's C++ client SDK and Go SDK pinned | Online, Application, Simulation, Core; the Platform's C++ client SDK | yes, except its editor part | PPLG-1, PBND-1 to PBND-5, PDEV-1 |

Leaving with Godot: Runic::GodotBridge and Runic::GodotTools. The programs (RunicServer, RunicClient, RunicEditor, RunicBot, runic-cook) live in Engine/Programs/ and are not modules.

### Game modules

The catalog of RunicGame's code today; G1 and G2 replace it with the planned layout below.

| Target | Contains | Depends on |
| :---- | :---- | :---- |
| RunicGame::Shared | Rules compiled into both executables. GameCombat: skills mapped to the ability toolkit, the character’s attributes and pools and the death rule, status application policies and crowd control, damage types and formula, resolver order, hit-resolution stages and defense, targeting selectors and input-buffer settings, threat, relations (factions, PvE mode, Outlaw, pirates, groups), custom behaviors. GameBuilds: ten fixed loadouts, named classes (loadout \+ Discipline, one role each), weapon skills unlocked by level and one merged tree per class with points in the Discipline skills, context kits (mount and aerial trees), armor rules. Movement parameters, item rules, client-safe content definitions | Runic::GameplayAPI, Perception |
| RunicGame::Server | Server-only rules. GameCore registers Game systems, hooks and actions. GameWorld: continents, regions, volumes (caves, flight zones, castle zones), world rules, castles, world routines. GameAI: mob profiles, trees, custom nodes. GameQuests: quests built with the Quest API. GameEncounters: boss phases, dungeon scripts and cutscenes on GameplayFlow. GameNaval, GameInstances. GameExploration: death and respawn, durability, Altars, map knowledge, cartography and exploration XP. GameProduction (expansion): gathering, crafting, farming, professions, trade packs, labor. Spawns, loot, world events, service clients, persistence bridge | Shared, Runic::Simulation, Network, AI, Water, Environment; Platform server bindings and contracts |
| RunicGame::Client | GameClientPresentation: camera rules, animation, VFX and audio binding, cutscene presentation. GameUI: Godot UI scenes bound to view models, including the map with fog of war. Audio content, input bindings | Shared, Runic::Client, GodotBridge, Animation, Audio |
| RunicGame::Editor | The game’s marker nodes, docks and inspectors, built as the project’s editor library and loaded by the RunicEditor; it links no Engine library and reaches the editor through the editor extension interface | Runic::GodotTools (until GDT-20; then the Runic::EditorExtension interface and godot-cpp only) |
| GameServer (executable) | Composes the server layers: the Engine’s Network, Simulation and Diagnostics layers and the Platform’s services-bridge and lifecycle layers | RunicGame::Server, Runic::Application, Platform transport and server bindings |
| GameClient (executable) | Composes the client layers, the GodotLayer on top; links libgodot (template build) | RunicGame::Client, Runic::Application, Platform transport |
| Game services (Go) | Character (characters, builds — loadout, Discipline, skill points and level choices, with class and role derived — exploration XP and professions, faction and crime state, map knowledge (per Lineage), discovered Altars (per character), labor (per Lineage), account-wide collections); Inventory (rules over the Platform item ledger); Quest (stores progress, commits rewards); Economy and upgrades with a global auction house, the auction tax and the land fund; Trade; Guild; Mail; Housing and land; World events; Rankings; World routines (player-caused exceptions to routines) | Platform Go SDK, item ledger, wallets |
| Game content | Scenes, assets and data authored in the RunicEditor (Content/, Data/), split into Shared, Client and Server, cooked by the Cooker and exported as the client .pck | — |

Each Game library target is created by the first package that writes into it (decided in slice 1).

**Planned (G1, G2).** RunicGame::Shared, Server, Client and Editor stay, as game modules the Engine's programs load in development and the shipping executables link (GMOD-1). Client links Runic::Client, UI, Camera, Animation and Audio instead of GodotBridge, and its GameUI is RmlUi documents. Editor links the Engine's editor modules instead of GodotTools; the narrow editor extension interface is gone. Server links Runic::Online instead of the Platform's server bindings; the RunicPlatform plugin, enabled in the .runicproject, supplies the services bridge and lifecycle. The executables are RunicGameServer and RunicGameClient, linked from the Engine and the modules by the export.

### Platform modules (Platform)

The catalog of RunicPlatform's code today; slices 30, 51 and 52 move its C++ out (the transport and links to the Engine's Network, the server bindings to the Engine's RunicPlatform plugin), after which the Platform includes no Engine header.

| Module | Contains | Depends on | Packages |
| :---- | :---- | :---- | :---- |
| Transport (C++) | GameNetworkingSockets implementation of the Engine transport interface; connect-ticket checks; authoritative and candidate connections; simulation-to-simulation links chosen by locality (in-memory queue, local socket or shared memory, GameNetworkingSockets) | Runic::NetworkTransport (the Engine transport interface), Contracts | PTR-1 to PTR-4 |
| Contracts | Protobuf service APIs, published facts and the connect-ticket format, generated for C++ and Go; games add their own messages. Realtime messages are encoded by Runic::Network, not Protobuf | — | PCT-1 |
| Server bindings (C++) | ServicesBridgeLayer (implements the Engine service port with asynchronous gRPC and NATS; completions queued for safe ticks), LifecycleLayer (Agones SDK), Prometheus exporter for the Core metrics registry; they implement the Engine’s Layer interface | Engine interface targets only: Runic::Application (Layer), Runic::SimulationPort (service port), Runic::Core (metrics registry); Contracts | PBND-1 to PBND-4 |
| Go SDK | Service skeleton, configuration, gRPC and NATS wiring, persistence (PostgreSQL), transactions, migrations, idempotency store, metrics | Contracts | PSDK-1 to PSDK-3 |
| Core services (Go) | Accounts and entitlements, connect tickets, World Coordinator (worlds, regions and placement by load and traffic), instance allocation, world directives, chat and party groups, admission | Go SDK | PCS-1 to PCS-7 |
| Building blocks (Go) | Item ledger (containers, slots, atomic transfers, operation IDs), currency wallets and transfers that move items and currency in one transaction; mechanisms only, with no game rules | Go SDK | PBB-1 to PBB-3 |
| Infrastructure | Local development stack, Agones fleets, Kubernetes manifests, Prometheus and Grafana dashboards | — | PINF-1, PINF-2 |

**Planned.** Contracts (protobuf service APIs and facts; the connect-ticket format moves to the Engine), the C++ client SDK (cpp/client: calls to the Platform, usable by any C++ program), the Go SDK, core services (accounts and entitlements, directory, coordinator with the PartitionPlanner and channels, allocator with its Agones and process Drivers, directives, admission), building blocks, the Control API and the web console, the Nakama plugin, the integrity mechanism, content delivery, the runic-platform CLI and infrastructure (charts, Agones, local profiles, monitoring). Packages: PCT-1, PSDK-1 to PSDK-3, PCS-1 to PCS-7, PPLN-1, PCHN-1, PBB-1 to PBB-3, PCTL-1, PCON-1, PNKM-1, PINT-1, PCDN-1, PINF-1 to PINF-3 ([[Modules, work packages and the implementation contract (Engine, Platform, Game)#Platform|Platform packages]]).

### Processes

| Process | Owner | Runs | Shipped |
| :---- | :---- | :---- | :---- |
| `<Game>Client` (RunicGameClient) | Game | The game: client layers on the Engine, linked with the game's modules | Yes; no development overlay, attach or ImGui |
| `<Game>Server` (RunicGameServer) | Game | Server layers on the Engine, linked with the game's modules; one or more simulations, owning the parts and channels the coordinator assigns | Yes, to the server fleet |
| Launcher | Game, from an Engine template | Login, updates and the Play button | Yes |
| RunicEditor | Engine | The editor with every game module loaded; Play, the attach and the Platform area | Never |
| RunicServer | Engine | The development server: loads the game's Shared and Server modules, or none for Engine slices | Never |
| RunicClient | Engine | The development client: loads the game's Shared and Client modules, or none for Engine slices; `--local` runs single-player | Never |
| RunicBot | Engine | The client runtime without presentation, many bot sessions per process, for scale tests | Never |
| runic-cook | Engine | Headless cooking on build machines | Never |
| Game services | Game | Go services on the Platform SDK, in the project's Services/ | Yes, to the server fleet |
| Platform services | Platform | Core services, building blocks, Nakama, the Control API and the console | Yes, to the server fleet |
| runic-platform | Platform | The CLI that starts and stops environments and deploys; the editor calls it | A tool |

### Four axes that must stay separate

| Axis | Question it answers | Mechanism |
| :---- | :---- | :---- |
| Compile-time dependencies | Which code may use which code? | CMake targets |
| Process composition | Which coarse features run in this executable, and in what order? | ApplicationHost \+ LayerStack |
| Simulation scheduling | What simulation work runs now, and before what? | 60 Hz master scheduler, 30/20/10 Hz domains, explicit phases |
| Distributed topology | Which simulation owns this cell or entity, and in which channel? | The coordinator (parts and channels by load), SimulationOwner, authority epochs |

### Three event families

| Family | Examples | Delivery |
| :---- | :---- | :---- |
| Application events | Key press, resize, UI focus, connection state | LayerStack: top layer first, can be marked handled |
| Simulation facts | HitEvent, DamageEvent, EntityKilled, RegionChanged | Tick-safe buffers; every consumer receives them |
| Distributed messages | Quest facts, inventory operations, world-event directives | Transport, gRPC or NATS, with explicit reliability and idempotency |
