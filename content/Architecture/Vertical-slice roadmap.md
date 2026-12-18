---
title: "Vertical-slice roadmap"
tags:
  - "architecture"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-18"
---

Each slice is small, ends in something runnable and testable, and adds one piece of this architecture on top of the previous ones. The Packages column names the work packages each slice needs (defined in [[Modules, work packages and the implementation contract (Engine, Platform, Game)|Modules and work packages]]); a slice is done when those packages are merged and its runnable result passes. This roadmap replaced v4's on 9 December 2026, when the Engine became standalone ([[Standalone runtime and editor (Engine)]]): 83 Engine slices in ten phases plus an open-ended expansion, and a Game track of 24 slices that follows the Engine and never blocks it.

* **The order is a suggestion** (owner, 18 December 2026): it is the best order known today and changes when development calls for it. Only the packages' Needs bind: a slice moves up when its packages' Needs are met, and a package it needs moves up with it. Numbers follow the current order; Was gives the v4 number, Before 18 Dec 2026 the number before that day's re-plan (Phases B to D), and "(part)" marks a slice split out of another. A letter marks a slice added without renumbering the rest: the five slices the architecture of 8 and 9 December added (52a, 65a, 68a, 69a, 69b) and the online interfaces split out on 18 December (22a).
* **Kind:** Same (v4's slice unchanged; in Phase A, already built on the preview branch); Godot replaced (the same goal, standalone code); New (a rung of the Godot rewrite, or new Engine or Platform work); Added (a Unity or Unreal addition, always a slice of its own, placed where its dependencies allow; see [[Engine systems from Unity and Unreal (Engine)]]); Game moved out (its Game packages went to the Game track); Changed (its packages moved between the Engine and the Platform).
* **Every Engine slice proves itself with test content** in RunicServer, RunicClient and the test project; the Game's version of the same feature is a Game-track slice right after it ([[Engine, Platform and the game project (Engine, Platform, Game)#Engine and game boundary|Engine and game boundary]]). The Engine and its tools come first ([[Principles and performance targets]], principle 10).
* **Record the hours of every slice** from slice 2 on; they recalibrate the rest of the plan.
* **Phases are tags too** (decided 9 December 2026): each slice's Development note is tagged phase/a to phase/k and its issues are labeled phase:A to phase:K, next to their slice label; a Game-track slice takes the phase of the latest Engine slice it follows.

### Phase A starts · Close the preview branch

Decided on 10 December 2026: Phase A includes closing the preview branch, so the whole phase is done in one go, on its own branch.

1. **Slices 1 to 11 of v4 merge as they are.** The owner reviewed them on the preview branch (10 December 2026), so they merge into main with Godot still in them: fast-forward or a merge commit, never a squash, in RunicEngine and on RunicGame's matching branches. Their v4-labeled issues close as done, and the Development notes are regenerated.
2. **Phase A works on its own branch,** `phase/a` in each repository it touches, cut from main after the merge. Inside it the slice pipeline's order holds: the slices in order, each package contract first, one commit per package named after it, and a note per slice in the branch's `phase-a/` folder, as the preview did.
3. **Mirrored placements are built in slice 12, not on the preview** (owner, 10 December 2026): the fix would have changed the Godot scene reader that slice 0 removes, so it is not done on v4's code. A mirrored placement cooks its own collision instead of being refused (slice 9 of v4, D6, whose specification and acceptance tests carry over): COOK-1 mirrors the collision's vertices and reverses every triangle's corner order, IMP-1 and SCENE-1 share one rule for reading a mirrored transform, and the renderer draws an instance whose transform has a negative determinant with its culling flipped.
4. **The GitHub issues already follow the new numbering** (9 December 2026): every slice and package of this roadmap has its issue, labeled with its slice and its phase. The issues of v4's Godot packages and of the v4 slices this roadmap rebuilds keep their v4 numbers with the label v4, which the Development notes skip.
5. **The threading design is delivered during Phase A:** the Engine's threads, the Platform's and how a game interacts with them and configures them, iterated with the owner until approved. Its first version comes before the MainThreadQueue's contract in slice 1.

The review of 1 December 2026 gets new numbers: 11a is slice 15, 11b is 16, 11c is 24, 11d is 25 and 11e is 27. The old slice 12, the transport, is now 30, and the old 13, with the development attach, is 31; slice 12 here is the standalone import and first cook. None of the five is built on Godot first, so no work is done twice, and all five still come before the network. The re-plan of 18 December 2026 renumbered them again (Phase B).

### Phase A · Slices 0 to 11 without Godot (0–14)

**Gate:** Everything slices 0 to 11 showed with Godot runs without it: the client draws, the editor opens a project, and a cooked mesh is walked on.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 0. Build without Godot | Engine and empty game executables build in CI from the external/ pins; no Godot, godot-cpp or SCons; headless targets reach no presentation code; Runic::Math holds every math type; the decided renames land (World becomes Spatial; EndOfFrame, TickBoundary and SyncPoint; Inspector and Panel); shipping executables link the Engine and the game's modules together; the Engine catalog and its RunicDocs table move to the standalone layout in the same change | CMake module helper, dependency, headless and include checks, the test framework, the math layer, the name review | BUILD-1, BUILD-2, MATH-1 | Engine | 0 | Godot replaced |
| 1. Window and layers | A GLFW window opens from RunicClient; the window layer posts events; layers and overlays push, pop and replace at the EndOfFrame; the MainThreadQueue drains there, with Core's concurrency note and a ThreadSanitizer test per primitive | Entry point, ApplicationHost with RunFrame, LayerStack, Runic::Window on GLFW, PostToMainThread, the Engine's RunicServer and RunicClient | CORE-1, APP-1, WIN-1 | Engine | 1 | Godot replaced |
| 2. Render device | Godot's RenderingDevice, render graph and Vulkan driver in Runic types draw a triangle, run a compute dispatch and survive a resize, with validation layers clean and GPU labels; the module's Source/Boundary/ is born here | The renderer's first rung, the boundary convention and its include check, Runic::Math in derived code | REN-1 | Engine | — | New |
| 3. Shaders | Godot's shader language, preprocessor and compiler in Runic types; the built-in GLSL compiled at build time; a pipeline cache; shader errors with their line | Shader compilation to SPIR-V and its cache | REN-2 | Engine | — | New |
| 4. First lit scene | Storage and the Forward+ path draw a cube on a plane with a sun shadow, matching Godot 4.7.2's image of the same scene | Storage, the scene renderer, reference scenes against Godot | REN-3 | Engine | — | New |
| 5. Debug drawing and the overlay | Grid, camera, colored shapes with opacity and text on the Runic renderer; the basic view modes and draw counters; the development overlay in ImGui | RenderData foundation (DebugGeometry, the debug-draw API in Core, the double-buffered RenderFrame), debug layers on the renderer, the development overlay | CORE-3, REN-4, DEV-1 | Engine | 2 | Godot replaced |
| 6. Fixed-step clock | The scheduler runs 60/30/20/10 Hz on the server loop with metrics; settings are JSON with a schema and no environment variables; Tracy and a per-thread trace window in development builds | Scheduler, TickContext, DomainTickCount, metrics registry, process configuration, the CPU timeline | SIM-1, CORE-2, CORE-8, DEV-4 | Engine | 3 | Same |
| 7. ECS and world coordinates | Entities with 64-bit positions are created and queried; one fact reaches two consumers; a state of each category is set and read through the API, with benchmark numbers | Flecs integration behind the Runic API, state categories, 64-bit coordinates and 3D cell keys, event buffers | ECS-1, ECS-2, WORLD-1, EVT-1 | Engine | 4 | Same |
| 8. Moving entities | Entities move on a plane through commands and are drawn; the presenter's change lists go straight into the renderer, positions stay 64-bit per cell and no rebase remains | Phases, commands, render extraction into the RenderFrame, the presenter, camera-relative cells | SIM-2, CLI-1, REN-5 | Engine | 5 | Godot replaced |
| 9. Editor shell | The ImGui RunicEditor's project manager creates a project from a template and the .runicproject names the Engine's version and path and the game's modules; docks list the local world's entities; docking, multi-viewport, dock spaces and the theme; a .runicscene opens and saves; the title bar per OS | The RunicEditor in ImGui, the project manager and template, content IDs, the Scene module, the EditorUI panel API | EDT-1, EDT-2, CNT-1, SCENE-1 | Engine | 6 | Godot replaced |
| 10. Physics | A capsule walks on static terrain far from the origin under GLFW input | Jolt in double precision, CharacterVirtual, the Flecs and Jolt bridge, input mapping | PHYS-1, PHYS-2, SIM-8, CLI-2 | Engine | 7 | Godot replaced |
| 11. Physics view | Collision shapes are drawn and can be inspected in the client and the editor | Debug-geometry extraction, debug layers, the physics Inspector and Panel | PHYS-3, EDT-3 | Engine | 8 | Godot replaced |
| 12. Import and first cook | A mesh made in Blender becomes a Runic mesh and collision through the Importer and the Cooker, then is drawn and walked on; a mirrored placement cooks its own collision; the Cooker reads .runicscene | Asset loading, the Runic Importer, Runic collision cooking (content IDs arrive in slice 9) | ASSET-1, COOK-1, IMP-1 | Engine | 9 | Godot replaced |
| 13. Worker pool | The same scene with several workers gives identical results | Phases on workers, per-worker buffers, deterministic merge, Jolt on the worker pool | PHYS-4, SIM-3 | Engine | 10 | Same |
| 14. Spatial index | 3D cells, volumes and membership drawn; queries visualized | Spatial index and queries | WORLD-2 | Engine | 11 | Same |

### Phase B · Engine essentials (15–20)

**Gate:** The editor edits a test scene with undo, runs every check by name, and plays it as a server and clients it starts, pauses, steps, inspects and edits live, with every process listed.

Re-planned on 18 December 2026 (owner): the editor's everyday tools first, then the scenarios, then live editing and the server and clients the editor starts and controls; the foundations come next and Godot parity after them. The old slice 29 was split (PLAY-1 here, GMOD-1 in slice 22) and so was the old 30 (the transport here, the online interfaces in slice 22a); PLAY-1 and the old 32's PLAY-2 are one slice. The Before column gives each slice's number before that day.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind | Before 18 Dec 2026 |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 15. Editor essentials | Undo and redo, multi-select, gizmos with snapping, saved layouts, shortcuts, file dialogs and an asset browser with thumbnails | The command-based undo stack and the editor's everyday tools | EDT-22 | Engine | — | New | 17 |
| 16. Scenarios | Every check of slices 0 to 14 runs by name, headless in CTest and from the editor's Play menu; key interactions (hold, tap, N taps, repeat) with timed scripted keys; the overlay's metrics and input pages; each key's local name, the input API with contexts and the controls editor; the test project holds content only | Named scenarios, the Engine test project, input interactions and contexts, overlay pages, start failures as results | BUILD-3, CLI-10, DEV-2, APP-2, EDT-24 | Engine | 11a | Godot replaced | 15 |
| 17. Live inspection and editing | A component field or a state edited in the local world's World dock changes at the next tick; the metrics dock shows the local simulation and memory per module; a command typed in the console applies; tick rates come from the project's settings | Component field descriptions, state listing, development commands, Inspectors and Panels, a configurable clock | CORE-9, ECS-3, SIM-9, SIM-10, SIM-13, EDT-18, DEV-3 | Engine | 11b | Godot replaced | 16 |
| 18. Transport | RunicClient reaches RunicServer over GameNetworkingSockets, now in the Engine's Network, as separate processes and through the network conditioner | Transport interface, the GameNetworkingSockets transport, the network conditioner | NET-1, PTR-1, NET-12 | Engine | 12 (part) | Changed | 30 (part) |
| 19. Replication and attach | Two clients see each other move; the editor attaches to the server and to each client, edits them live, and pauses, resumes and steps them | Snapshots, quantization, interpolation, the attach channel, the attach docks, development pause and steps | SIM-6, NET-2, NET-7, EDT-13 | Engine | 13 | Godot replaced | 31 |
| 20. Play from the editor | One button starts a named set of servers and clients on one machine, with network presets; the toolbar's Play, Pause and Step drive them together; the editor lists every process of the session with its state and log, and stops it; Simulate runs the open scene with the attach and clients, through the menus or straight into the game; a crashed play process shows its stack in the Problems panel | Play configurations, multiplayer play, sessions, Simulate, crash reports | PLAY-1, PLAY-2 | Engine | 11a (part), 13 (part) | Added | 29 (part), 32 |

### Phase C · Foundations and the first additions (21–26)

**Gate:** Volumes, game modules, cells, the entity API and Lua work on test content; local tickets guard the connection, and the camera frames it.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind | Before 18 Dec 2026 |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 21. Volumes and queries | A capsule walks into a trigger volume and its entry and exit facts fire; a blocking volume stops it; a sensor on a moving platform reports its riders; rays and shape casts hit bodies and characters; the World dock lists volumes and who is inside them | Volume categories and authored IDs, volume bodies and volume facts, the runtime spatial index, gameplay queries, characters seen by sensors | WORLD-4, SIM-12, PHYS-5, PHYS-6, SIM-11 | Engine | 11d | Same | 25 |
| 22. Game modules | The game's modules load into the editor and the programs and reload after a C++ change | GameModule loading and reload | GMOD-1 | Engine | 11a (part) | Added | 29 (part) |
| 22a. Online interfaces | The online interfaces start with the Local backend, which issues and verifies local tickets; a client finds a server through a file or the local network and is refused with a forged ticket; the integrity channel is ready for an optional client anticheat | The connect-ticket format, OnlineBackend and the Local backend, the integrity channel | PTR-2, ONL-1, NET-9 | Engine | 12 (part) | Changed | 30 (part) |
| 23. Camera system | Shots, brain and blends; a camera per movement mode; collision and bounds; an impulse from a test trigger | Camera shots as definitions, the camera brain | CAM-1, CAM-2 | Engine | — | Added | 28 |
| 24. Cells in the simulation | The client walks a cooked folder drawn as grey shaded collision; RunicServer, the editor and the client load cooked cells through one streaming path; ECS removal hooks | Cell streaming through content handlers, component lifecycle hooks, the Engine's physics-geometry extractor | ECS-4, CLI-11, STREAM-1 | Engine | 11c | Same | — |
| 25. Entity API | Entity kinds, rare components, query kinds and guard-rail metrics, on top of ECS-4's hooks | The entity API's guard rails | ECS-5 | Engine | — | New | 26 |
| 26. Lua scripting | A Lua script reacts to a trigger volume and changes a component and a state; editing it while RunicServer runs changes the behavior at the next tick; a runaway script is stopped and logged without stalling the tick; the editor shows a script error with its file and line | Lua VM per simulation, sandbox and budgets, the core bindings, development reload, annotations | SCR-1, SCR-2, SCR-3 | Engine | 11e | Same | 27 |

### Phase D · Godot parity (27–32)

**Gate:** Every job Godot did for the Engine has a first Runic version: a lit, animated test scene with UI, labels and sound, edited with undo.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind | Before 18 Dec 2026 |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 27. Lighting and effects | Godot's lights, shadows, sky, fog, GI, SSAO, SSR, glow, tonemapping and TAA on reference scenes, each matching Godot's image; world-snapped effects get the camera's cell; GPU time per pass, the effects' view modes and the material editor | The Effects rung, camera cells in grid-snapped effects, GPU timing | REN-6, EDT-25 | Engine | — | New | 18 |
| 28. 2D canvas, text and UI | Godot's canvas renderer and TextServer in Runic types; an RmlUi test screen bound to a view model; translated strings; Runic::UI draws batched, with the TextServer as RmlUi's font engine, and the UI targets are measured | The Canvas rung, the TextServer, the Runic::UI layer over RmlUi, the batching backend | REN-7, TXT-1, UI-1 | Engine | 19 | Godot replaced | 19 |
| 29. World UI | Anchored MSDF labels and diegetic RmlUi panels; a test notice board accepts clicks; the HUD layout mode moves, snaps and saves widgets | The RenderData scene kinds (moved up from slice 47 for the world anchors), world anchors, labels from Label3D and Sprite3D code, panels in render targets, the movable HUD | CORE-4, CLI-6, UI-2, UI-4 | Engine | 23a | Godot replaced | 20 |
| 30. Sound and music | Sound and music through Godot's AudioServer in Runic types, with 3D attenuation; WAV, Ogg Vorbis and MP3 streams; the audio dock with bus meters | The audio rung (mixer, buses, effects, drivers, streams), MusicDirector, soundtrack settings | AUD-1, AUD-2, AUD-3 | Engine | 24 | Godot replaced | 21 |
| 31. Meshes and terrain | The cook's meshes and Terrain3D's clipmaps drawn far from the origin, from loose cooked files | Mesh render data, the Terrain rung, camera-relative cells at distance | REN-8 | Engine | 22 | Godot replaced | 22 |
| 32. Animated characters | Godot's AnimationTree ported: the graph as data, parameters from components, evaluation in systems on the client; the graph editor and clip events; it may change or split at its kickoff | Animation graph and mixer, skinned extraction and rendering, skeleton and clip import, the animation editor | ANIM-1, CLI-5, REN-9, COOK-5, IMP-2, EDT-23 | Engine | 23 | Godot replaced | 23 |

### Phase E · Prediction and gameplay APIs on test content (33–44)

**Gate:** Two clients play together under lag with prediction, and every combat mechanism works with neutral content.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 33. Prediction | Movement stays responsive under the 150 ms preset, proven with a test Shared module | Shared-code prediction, reconciliation, movement modes | SIM-4, GPL-1, NET-3, CLI-3 | Engine | 14 | Game moved out |
| 34. Prediction of other entities and rollback | A pushed crate and a grabbed dummy switch to predicted and back; a refused grab rolls back; predicted components roll back on their own | Prediction modes per entity, prediction switching, generic rollback | NET-13 | Engine | — | Added |
| 35. Character state | A dummy has test attributes, pools and modifiers | Attribute API, modifiers, pools and the lifecycle API | GPL-2 | Engine | 15 | Game moved out |
| 36. Tag requirements | A requirement block gates an action; a renamed tag still works | Tag requirements as data, renames with a redirect | TAG-1 | Engine | 15 (part) | Added |
| 37. Ability toolkit | A test swing and a test projectile hit a dummy | Phase timelines, target slots, hit queries, ServerTime hits, the relation hook | CMB-1, CMB-2 | Engine | 16 | Game moved out |
| 38. Ability waits | A charged shot waits on its release as data; tag rules block an ability | Waits as data, tag rules on abilities | CMB-10 | Engine | 16 (part) | Added |
| 39. Statuses and effects | A test damage over time and a test stagger under two application policies; the resolver debugger shows which rules applied | Status storage with application policies, the rule pipeline, the resolver and its debugger | CMB-3, CMB-4, EDT-5 | Engine | 17 | Game moved out |
| 40. Effect definitions and cues | One effect definition; a persistent cue reaches a late joiner; a cue shakes the camera; the particle effect editor | Effect definitions, persistent cues, the effect editor | CMB-11, CUE-1, EDT-26 | Engine | 17 (part) | Added |
| 41. Defense primitives | Restrictions and hit-resolution stages with test rules | Restrictions, hit resolution | GPL-3, CMB-5 | Engine | 18 | Game moved out |
| 42. Control and threat | Control primitives, threat and the input buffer, with a test HUD | Threat, control primitives, the input buffer | CMB-6, CMB-7 | Engine | 19 | Game moved out |
| 43. Data-driven content | Test skills, items and effects as data with live reload; one custom behavior; assistants | Registries, schemas, Cooker validation, schema inspectors in the editor, assistants, script cooking | CNT-2, COOK-2, EDT-6, EDT-10, SCR-4 | Engine | 20 | Game moved out |
| 44. Data assets and tools | Tagged definitions, the table view, curves and find references | Data authoring tools | DATA-1 | Engine | 20 (part) | Added |

### Phase F · World and presentation (45–50)

**Gate:** A dressed, streamed world on screen, with interest and night.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 45. World partitions | Walk across regions authored as Runic scenes, into a cave and up a cliff; terrain brushes retouch the terrain | World cooking from region scenes, packages, activation streaming, region tools, the Script component, terrain brushes | WORLD-3, ASSET-2, STREAM-2, COOK-3, EDT-7, EDT-8, EDT-17, EDT-27 | Engine | 21 | Godot replaced |
| 46. Data layers | A test layer switches a scene's content when its flag flips | Data layers in three states, with their dock | LAYER-1 | Engine | 21 (part) | Added |
| 47. Streamed world on screen | Cells' meshes and terrain drawn from client packages | The mesh-instance extractor on the RenderData scene kinds of slice 29, presenter instances, client packages | CLI-4, COOK-4 | Engine | 22 | Godot replaced |
| 48. PCG and the override layer | A test region's dressing comes from a graph in the Cooker; edits survive regeneration; the client grows grass | PCG graphs as data, the override layer, client-side grass | PCG-1, PCG-2, EDT-21 | Engine | — | Added |
| 49. Interest | Interest with a test visibility function | Environment clock, light, visibility tiers, priority budgets, detail levels and focus | ENV-1, PRC-1, PRC-2, NET-4 | Engine | 25 | Game moved out |
| 50. Night on screen | Darkness zones and night lighting | Light, environment and volume render data, extractors, lights and fog on the renderer | CORE-5, CLI-7, REN-10 | Engine | 25a | Godot replaced |

### Phase G · Services and delivery (51–54)

**Gate:** Accounts, persistence and patching work end to end, and the editor sees the local Platform.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 51. Service foundation and the plugin | A Go service of the project, on the Go SDK the plugin carries, writes to PostgreSQL idempotently; the runic-platform CLI starts the Platform as processes on the developer's machine; the RunicPlatform plugin is born with both SDKs pinned | Go SDK, persistence, contracts, the local processes environment, the plugin | PINF-1, PCT-1, PSDK-1, PSDK-2, PPLG-1 | Engine, Platform | 26 | Changed |
| 52. Accounts | Log in through the Launcher and receive a real ticket, through the plugin | Service port, accounts, real tickets, the plugin's identity and service port | SIM-5, PCS-1, PBND-1 | Engine, Platform | 27 | Game moved out |
| 52a. Platform area and Control API | The editor connects to the processes environment, lists the services, reads logs and facts and makes an audited test action | The Control API, the editor's Platform area | PCTL-1, PDEV-1 | Engine, Platform | — | New |
| 53. Persistence | A test item survives logout through the ledger | Item runtime, item ledger, loot grants | GPL-4, PBB-1 | Engine, Platform | 28 | Game moved out |
| 54. Content delivery | A content-only patch ships a new catalog and the changed packages; a labeled pack prefetches; a gated pack downloads only for an account that unlocked it | Labels, catalogs, on-demand packs, pack unlocks | ASSET-3, ASSET-4, PCDN-1 | Engine, Platform | — | Added |

### Phase H · Scripted world and AI (55–64)

**Gate:** NPCs live, fight and react, and encounters run.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 55. Scripted sequences | A test boss phase locks an arena; a disconnect releases everything | Interactions, GameplayFlow, restrictions, the termination path | GPL-5, FLOW-1, FLOW-2 | Engine | 29 | Game moved out |
| 56. Cutscene shots | A test cutscene plays its shots and blends back to the player's camera; the cutscene timeline edits it | Cutscene shots that never pause the server, the sequence editor | CAM-3, EDT-28 | Engine | 29 (part) | Added |
| 57. Quests | A persistent test quest driven by facts; a Lua condition passes the same tests as its C++ version | Quest runtime and API, NATS in the SDK and in the plugin's service port, Lua entries behind the registries | QST-1, QST-2, PSDK-3, PBND-4, SCR-5 | Engine, Platform | 30 | Game moved out |
| 58. Navigation and spawning | Navigation and spawning across cells | Spawns, Recast cooking, Detour runtime | GPL-6, COOK-6, NAV-1 | Engine | 31 | Same |
| 59. AI brains | A test NPC patrols, chases and returns | BehaviorTree.CPP adapter, intents, the command bridge | AI-1, AI-2 | Engine | 32 | Same |
| 60. AI editor | Trees in a node editor; a live NPC inspected | The AI editor on imgui-node-editor, live debugging, AI instrumentation (moved up from slice 64: the live debugger needs it) | EDT-11, EDT-12, AI-5 | Engine | 35 | Godot replaced |
| 61. AI state layer | Routine, Alert, Combat and Return over the trees, edited in the AI editor | The state layer over behavior trees | AI-7 | Engine | 32 (part) | Added |
| 62. Smart-object slots | Test NPCs sit, browse a stall and gather to watch an incident; a player and an NPC never take one seat | Slots with the interactions' reservation | AI-8, GPL-9 | Engine | — | Added |
| 63. Perception at night | Perception at night with a test profile | Perception radii, AI lifecycle | PRC-3, AI-3 | Engine | 33 | Game moved out |
| 64. Reactive combat | Reactive combat, with its trace | Reactive combat | AI-4 | Engine | 34 | Same |

### Phase I · Distributed simulation and scale (65–69)

**Gate:** Two simulations, one world, 500 bots; parts and channels by load; the console shows everything.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 65. Multiple simulations | Walk from simulation A into B, with the links and candidate connections in the Engine's Network | Authority, ghosts, simulation links, transfer, the coordinator, candidate connections | DSIM-1, DSIM-2, DSIM-3, NET-5, PCS-2, PTR-3, PTR-4 | Engine, Platform | 36 | Changed |
| 65a. Parts by load | The planner splits a hot part and merges cold ones without cutting indivisible volumes; the process driver starts the simulations on the developer's machine | The PartitionPlanner, placement by load and interaction, the local process driver | PCS-7, PPLN-1 | Platform | — | New |
| 66. Play configurations across simulations | One button starts both simulations and their clients | Multi-simulation play configurations | PLAY-3 | Engine | 36 (part) | Added |
| 67. Cross-border combat | An attack across the border lands once; a sequence, a quest and a mid-charge ability survive handoff | Foreign interactions, foreign combat, sequence and quest handoff | DSIM-4, CMB-8, FLOW-3, QST-3 | Engine | 37 | Same |
| 68. Battle scale | 200, then 500 bots; labels fall back to the batched path | Parallel replication, budgets, degradation order, AI at scale, batched world UI, RunicBot | NET-6, AI-6, UI-3, CLI-9, SIM-14 | Engine | 38 | Godot replaced |
| 68a. Channels | Test worlds run with no channels, with a fixed number and with dynamic channels; in dynamic mode a crowded test region opens a second channel and moves only movable players with a notice; switching by hand works when the game allows it; a fight past the limit gets the overload policy the world sets (moves, time dilation or both) | Channel modes and policies, link reports, time dilation | PCHN-1, SIM-15 | Engine, Platform | — | New |
| 69. Operations | Fleets on Agones, the Platform's web console with Grafana plugged in, staging attach and the remote environment with live coding; the local cluster with kind or k3d | Staging attach, the plugin's lifecycle, metrics export, infrastructure, the console | NET-11, PBND-2, PBND-3, PINF-2, EDT-19, SIM-7, PBND-5, PCON-1 | Engine, Platform | 39 | Changed |
| 69a. Nakama and session fleets | A group formed by Nakama receives a fleet simulation through Runic's FleetManager; login comes from the Platform's accounts | Nakama as a Platform plugin, session fleets | PCS-4, PNKM-1 | Platform | 44+ | New |
| 69b. Integrity | The simulation measures input rhythm, routes and reaction per player and flags suspects with test rules; the Platform crosses the history and puts accounts in the console's review queue | Live bot and macro measures, the integrity mechanism, the review queue | CMB-9, PINT-1 | Engine, Platform | 39 | New |

### Phase J · Water and the living world (70–76)

**Gate:** Ships cross borders and the world keeps its routines.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 70. Water bodies | A river crosses two cells without a seam | WaterSystem, rivers, water cooking, water authoring in the editor | WATER-1, WATER-2, COOK-7, EDT-15 | Engine | 40 | Godot replaced |
| 71. Floating and swimming | Bodies float and characters swim | Buoyancy, water movement components | WATER-3, WATER-4 | Engine | 41 | Same |
| 72. Ships, wind and currents | Ships, wind and currents with test ship data | Wind, current fields and modulation, watercraft | ENV-2, WATER-5, ENV-3, WATER-6 | Engine | 42 | Game moved out |
| 73. Water and currents on screen | Water and currents drawn | Water and field render data, extractors, water and field layers on the renderer | CORE-6, CLI-8, REN-11 | Engine | 42a | Godot replaced |
| 74. Ships across borders | Ships cross borders with passengers standing and steering on a predicted deck | Ship-group handoff through the snapshot-contributor registry | WATER-7 | Engine | 42b | Same; uses slice 34 |
| 75. Tides, waves and weather | Tides, waves and weather across two simulations | Tides, weather overrides, Platform directives | ENV-4, ENV-5, PCS-3 | Engine, Platform | 43 | Game moved out |
| 76. Living world | A test caravan keeps its route by world time; NPCs reappear in their slots when a cell activates | World routines, routine spawning | ENV-6, GPL-8 | Engine | 43a | Game moved out; uses slice 62 |

### Phase K · Expansion (77+)

**Gate:** No fixed end: the expansion list, taken in the order the game needs.

| Slice | Runnable result | Proves | Packages | Owner | Was | Kind |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| 77+. Expansion | Housing, economy, instances, the shop island, the sky world and world transitions, busy-area partitions, crafting, labor and professions, exploration XP, castles, collections, rankings, flight, aerial combat and climbing, launch phases; the production look on the Runic renderer, with Godot's shader baker and lightmapper rewritten when needed; macOS on Metal and Windows on Direct3D 12; the edge layer with relays against DDoS, re-evaluated before launch; the Launcher template and the Examples project | The same boundaries, reused | DSIM-5, NAV-2, NET-8, REN-12, REN-13, CORE-7, COOK-8, GPL-7, PBB-3, PCS-5, PCS-6, GSH-7, GSVC-4, GSVC-6, GSVC-7, GSVC-8, GSVC-10, GSRV-7, GSRV-8, NET-10, PINF-3, GSRV-9, GSVC-12, GAME-2, GAME-3, SCR-6, EDT-29 | All | 44+ | Expansion |

### Game track

Each Game slice starts after the Engine slices it needs (the After column) and never blocks the Engine.

| Slice | Runnable result | Proves | Packages | Owner | Was | After |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| G1. RunicGame on the Engine | RunicGameClient and RunicGameServer start on the Engine, with RunicGame as a project and no submodules; the Game catalog and its RunicDocs table move to the standalone layout | The game project, the game's modules, shipping executables | GAME-0 | Game | 1 | Slice 1 |
| G2. RunicGame as a project | RunicGame opens in the RunicEditor as a .runicproject with the Engine's version and path | The project file, the game's Editor module | GAME-1 | Game | 6 | Slice 9 |
| G3. RunicGame's movement and prediction | RunicGame's movement parameters and prediction set run on the Engine's prediction | Movement parameters, the prediction set | GSH-1 | Game | 14 | Slice 33 |
| G4. Character attributes | Health, Stamina, Mana and the death rule | The Game's attributes and pools on the attribute API | GSH-8 | Game | 15 | Slice 35 |
| G5. First skills and relations | The first skills and the faction relations hit and miss as designed | Skills on the ability toolkit, the relation hook's Game rules | GSH-2, GSH-9 | Game | 16 | Slice 37 |
| G6. Damage types and conditions | Damage types, application policies, Bleed, Stagger and Trip | The Game's statuses and policies | GSH-3 | Game | 17 | Slice 39 |
| G7. Defense | Guard, Evasion and Resolve | The Game's defense rules | GSH-4 | Game | 18 | Slice 41 |
| G8. Combat prototype | The acceptance list below, with the HUD in RmlUi | Game systems end to end, the Game's crowd control, the first game UI | GSH-5, GCL-1 | Game | 19 | Slice 42 |
| G9. Skills, items and effects as data | RunicGame's skills, items and effects as data with live reload | Game content on the registries and schemas | GCNT-1 | Game | 20 | Slices 43 and 44 |
| G10. Arena prototype | Three classes fight 3v3 | Class variety on the combat systems, classes and skill trees as data | GSH-6 | Game | 20a | G8 and G9 |
| G11. Camera rules | A shot per movement mode and combat framing | The Game's camera shots on the camera system | GCL-5 | Game | — | Slice 23 and G8 |
| G12. First world UI | Names over heads, a prompt and a notice board | The Game's world UI | GCL-3 | Game | 23a | Slice 29 and G8 |
| G13. Soundtrack and audio content | The soundtrack screens and the audio content | The Game's audio on the audio rung | GCL-2 | Game | 24 | Slices 28 and 30 |
| G14. Visibility rules | RunicGame's visibility function on the interest system | The Game's visibility tiers | GSRV-10 | Game | 25 | Slice 49 |
| G15. Characters, inventory and loot | Characters, inventory and loot in the Go services of Services/ | Character and Inventory services, loot grants | GSVC-1, GSVC-2, GSRV-1 | Game | 27, 28 | Slices 52 and 53 |
| G16. First encounter | A boss phase and a cutscene | Encounters on GameplayFlow and cutscene shots | GSRV-2 | Game | 29 | Slices 55 and 56 |
| G17. First quests | The first quests, stored and rewarded by the Quest service | Quests on the quest API, the Quest service | GSVC-3, GSRV-3 | Game | 30 | Slice 57 |
| G18. Mob profiles | Mob profiles, light values and trees | The Game's AI and perception content | GSRV-4 | Game | 33 | Slice 63 |
| G19. Exploration prototype | The exploration loop end to end: night, light, mobs, Altars, map knowledge, build persistence | The exploration loop | PBB-2, GSRV-5, GSRV-6, GSVC-5, GCL-4 | Platform, Game | 33a | G18 |
| G20. Ambient reactions | Ambient reactions and small incidents in the open world | The Game's slots and incidents | GSRV-11 | Game | — | Slice 62 |
| G21. Ships and naval rules | Ship classes, sails and naval rules | The Game's ship data on watercraft | GNAV-1 | Game | 42 | Slice 72 |
| G22. Weather and world events | Weather patterns, tides and world events | The Game's weather on the environment | GWTH-1 | Game | 43 | Slice 75 |
| G23. World routines | World routines and their exceptions | The exceptions service | GSVC-9 | Game | 43a | Slice 76 |
| G24. Services in operation | The game's services in operation; the bot rules on the Platform's integrity mechanism | The Game's integrity rules and weights | GSVC-11 | Game | 39 | Slice 69b |

**Combat prototype acceptance list (G8):** two players and a dummy; one melee attack and one projectile; a dodge using one Evasion charge; directional shield Guard; a full CC, Stagger and immunity chain; an AoE that proves damage falloff and the CC target cap; one skill interaction (a Stagger on an already staggered target becomes Trip); a FriendlyLock heal; a PvE taunt; a PvP Challenge; and debug drawing of all of it.
