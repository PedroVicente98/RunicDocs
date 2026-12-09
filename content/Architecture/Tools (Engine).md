---
title: "Tools (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-09"
---

The RunicEditor is the Engine's own editor, an ImGui application ([[Standalone runtime and editor (Engine)#The editor|The editor]]); the Importer and the Cooker run inside it, or headless as runic-cook on build machines. None of them is ever distributed to players. This note covers what the tools show and how content gets authored; the editor's shell, windows and play configurations are in [[Standalone runtime and editor (Engine)]].

### RunicEditor

* **The editor's world.** Opening a scene loads it into a local ECS world ([[Scenes, prefabs and the project file (Engine)]]). Every edit is a command with undo, and saving writes the scene back. The viewport draws that world through the same presenter path as the client, so what you see while editing is what the client draws.
* **Runic tools:** markers as components (volumes, spawn areas, interactables, routes, colliders, water bodies, regions), inspectors generated from schemas for Runic data files, region tools, the "see what the server sees" layer, assistants that generate code, play configurations and Simulate.
* **Docks:** world, ECS and physics Panels with editable component fields and states, a metrics dock with a CPU trace window, and a command console; the behavior-tree and animation editors on imgui-node-editor with live debugging; a resolver debugger that shows which rules applied to a hit and why it landed or missed.
* **Live attach** to any development process, servers and clients alike (a local socket, from slice 31: NET-7, EDT-13), and to staging servers (authenticated, slice 69: NET-11, EDT-19), through the process's attach channel: the editor lists the Inspectors the process offers, opens Panels for them, draws the server's debug shapes in the viewport and in the server view, and sends edits back as development commands (see [[#Inspection and live editing]]).
* **The game's code** is loaded by the editor as game modules (GMOD-1), so the editor knows every game component and tool from the game's own code; a rebuilt module reloads with the editor open ([[Engine, Platform and the game project (Engine, Platform, Game)#The game project|The game project]]).
* **One look.** Every panel takes the theme through the EditorUI panel API, so no tool styles itself; game tools added by the game's Editor module look like the rest of the editor. Player UI follows the same rule with the project's own RCSS styles.
* **The Platform area,** with the RunicPlatform plugin enabled, shows environments, services, facts, data and simulations ([[Development environments and the Platform console (Engine, Platform)]]).

### Inspection and live editing

Decided on 1 December 2026, so that the tools exist before the systems they inspect ([[Principles and performance targets]], principle 10); named on 9 December 2026: Inspector for the data, Panel for the screen.

* **Inspectors (CORE-9, SIM-10).** Each module describes its own state through Inspectors registered in a registry in Core, next to the debug-stream registry. The Simulation registers the world (EntityWorldInspector: entities with their components and states, queries, command queues) and physics (PhysicsInspector: bodies, their properties, the "see what the server sees" geometry); later modules add their own (replication, the resolver, scripts, AI brains, streamed cells). An Inspector answers with self-describing records: named, typed fields with their values and whether they can be edited. The editor's Panels (EntityWorldPanel, PhysicsPanel and the rest) read Inspectors directly in the editor's own local world and through the attach in any other process, so a module that adds an Inspector needs no change in Network or in the editor.
* **Field descriptions (ECS-3).** A component describes its fields once, when it is registered: name, type, place in the struct, unit, range and flags (editable in development, read only, hidden). From that one description the Panels show and edit the fields, development commands parse values, the attach encodes them, Lua reads them by the same names and data schemas reuse them.
* **Development commands (SIM-9).** A Panel edit becomes a command (set a component field; set, toggle, clear, give a value to or retarget a state), applied in the Commands phase like any other command, so only the simulation's phases change the world. The same commands come from the client overlay's console, the editor's console, tests and Lua. They exist only in development builds, and each write is logged as a development command, the one exception to a state's single owner. Nothing is saved: a value to keep goes to data or code, and changing a component's layout is a code change and a rebuild.

### Development screens

The screens live in three places. In the client, the development overlay in ImGui, in development builds only. In the editor, docks in ImGui, with their source picked from the editor's local world or a connected process. For a server, the server view: an editor panel, detachable into its own window, that reads the process through the attach and shows its log, metrics and a debug render with capsules, bodies, terrain and water, without textures; the same panel serves a remote server. The Platform appears in the editor through the plugin's area, and operations live in the Platform's web console.

| Screen | Where | Data from | Slice | Packages |
| :---- | :---- | :---- | :---- | :---- |
| Debug layers | Overlay and the editor's viewport | Client, editor | 5 | REN-4, DEV-1 |
| Renderer view modes (wireframe, overdraw, lighting and others) | Viewport menu and overlay | Renderer | 5; 18 | REN-4, REN-6 |
| Client metrics: frame, presenter, extractors; later network and prediction | Overlay | Client | 15; 31; 33 | DEV-2 |
| GPU time per pass | Overlay and Metrics dock | Renderer | 18 | REN-6 |
| CPU timeline per thread | Trace window in the Metrics dock; Tracy for detailed captures, development builds only | Any process | 6 | DEV-4 |
| Live input: actions, interactions, times | Overlay | Input map | 15 | CLI-10 |
| Command console | Overlay and editor | Any process | 16 | SIM-9, DEV-3, EDT-18 |
| World and ECS: entities, editable components, states | World dock | Local world; attach | 16; 31 | ECS-3, SIM-9, SIM-10, EDT-18 |
| Physics: bodies, properties, what the server sees | Physics dock and viewport | Local world; attach | 11; 31 | PHYS-3, EDT-3, EDT-13 |
| Process metrics: clock domains (p50, p99), backlog, time per system, memory per module | Metrics dock | Local world; attach | 16; 31 | EDT-18, DEV-3 |
| Debug streams and the server's debug shapes | Streams dock and viewport | Attach | 31 | NET-7, EDT-13 |
| Network: connections, bandwidth, snapshot sizes, loss | Network dock and overlay | Servers and clients | 31 | The Network's Inspector |
| Prediction: corrections, predicted against authoritative | Overlay and dock | Client | 33; 34 | CLI-3, NET-13 |
| Volumes and who is inside them | World dock and debug layer | Servers and clients | 25 | SIM-11 |
| Cells and streaming | Dock and debug layer | Servers and clients | 24; 45 | STREAM-1, STREAM-2 |
| Audio: buses and meters | Audio dock | Client, editor | 21 | AUD-3 |
| Animation: the live graph, state and weights | Animation dock | Client, editor | 23 | ANIM-1, EDT-23 |
| HUD layout | Layout mode in the client and the editor | UI | 20 | UI-4 |
| Resolver debugger: which rules applied to a hit | Dock | Attach | 39 | EDT-5 |
| Data: schema inspectors, table view, curves, references | Inspector and Data dock | Data/ | 43; 44 | EDT-6, DATA-1 |
| Scripts: assignment to an entity, VMs, memory, errors with file and line | Inspector (Script component) and Scripting dock | Scene; attach | 27; 31; 45 | SCR-3, EDT-17 |
| Writing Lua | VS Code, with lua-language-server and annotations generated from the bindings | — | 27 | SCR-3 |
| AI: live tree, memory, intents, state layer | AI editor (imgui-node-editor) | Attach | 60; 61 | EDT-11, EDT-12, AI-7 |
| Server view: log, metrics and debug render | Editor panel, detachable | Attach, local or remote | 31 | NET-7, EDT-13 |
| Platform area: environments, services, facts, data, simulations, fleets, metrics and deploy | Editor, through the plugin | Control API | 51; 52a; 69 | PDEV-1 |
| Operations: many servers, fleets, Nakama, dashboards, the review queue | The Platform's web console, with Grafana plugged in | Control API, Prometheus | 69; 69a; 69b | PBND-3, PINF-2, PCON-1 |

### What comes with Godot's code

Tools that exist in the code copied from Godot 4.7.2 and only need a screen ([[Godot-derived code (Engine)]]):

| Tool | Where it comes from | Where it shows | Slice |
| :---- | :---- | :---- | :---- |
| 28 view modes: unshaded, lighting only, overdraw, wireframe, normals, shadow atlas, SSAO, SSIL, GI, light clusters, occluders, motion vectors, LOD off and others | The RenderingServer's debug-draw enum, implemented in the renderer | The viewport menu and an overlay page | 5; 18 |
| GPU time per pass | RenderingDevice's capture\_timestamp | Metrics dock and overlay | 18 |
| GPU names and labels | set\_resource\_name and draw\_command\_begin\_label | Readable RenderDoc captures and Vulkan validation layers | 2 |
| Draw counters: objects, primitives and draw calls per pass | The renderer's RenderInfo | Overlay | 5 |
| Shader errors with their line | Godot's shader compiler | The Problems panel and the material editor | 3 |
| Volume meters per bus | The AudioServer keeps each bus's peak | Audio dock | 21 |
| Animation graph state and weights | The AnimationTree | Animation dock | 23 |
| The behavior of the animation editors | Godot's editors (7,019 lines of UI), as a reference | The graph editor in ImGui | 23 |

### Tools added on 8 December 2026

Gaps no earlier plan had, with the owner's adjustments of 8 December 2026:

| Tool | Why it was missing | What it is | Slice |
| :---- | :---- | :---- | :---- |
| CPU timeline per thread | The Metrics dock showed numbers (p50, p99), not what each thread did in each frame; with a queue per flow, that is how waiting and contention are found | A trace window per thread in the Metrics dock, with zones from Runic macros; Tracy (BSD license, used as released) for detailed captures, development builds only | 6; 16 |
| Memory per module | No screen showed who allocates what | Counters per module in the Metrics dock; Tracy shows allocations | 16 |
| Controls editor | Actions and interactions were data with no screen | A screen like Godot's InputMap editor: named actions, the WASD, space, shift and E defaults and each key's local name (EDT-24) | 15 |
| Material editor | Materials use Godot's shading language, but nothing edited and previewed a material | The material inspector, a preview sphere and compiler errors with their line; the shader text stays in the IDE (EDT-25) | 18 |
| Clip events | Animations come from Blender; footsteps, sounds and sparks need marks on the clip's timeline | A clip timeline with marks that become cues, on the model of Godot's method tracks (EDT-23) | 23 |
| Simulate on the open scene | No way to see the open scene running with a server and clients without building a play configuration by hand | Simulate starts the server with the open scene, turns the attach on and launches clients, through the menus or straight into the game (PLAY-2) | 32 |
| Crash reports of play processes | With Play in separate processes, a crash must reach the editor | The Problems panel shows the stack of the process that fell (PLAY-2) | 32 |
| Effect editor | Particle generators come from Godot, with no screen to make an effect | A particle-effect inspector with curves and a preview (EDT-26) | 40 |
| Terrain brushes | Terrain3D arrives without its brushes; terrain comes from GIMP and the AI step, but touch-ups need a brush | Terrain3D's brush logic (height, texture, holes) with an ImGui interface (EDT-27) | 45 |
| Cutscene timeline | Camera shots and GameplayFlow exist, but timing a cutscene without a timeline is writing numbers | A sequence editor: shots, animations, sounds and lines in time (EDT-28) | 56 |
| Examples project | The test project proves the Engine, but people who download the Engine need examples | The test project becomes the Examples project in the Engine's distribution (EDT-29) | 77+ |

### Engine test project

* **Content only.** Engine/TestProject/ holds scenes, prefabs, data, scenarios and fixtures, and tests that call public Engine APIs. It has no editor library and no tools of its own: anything a test needs from the editor first becomes an Engine editor feature ([[Engine, Platform and the game project (Engine, Platform, Game)#Engine and game boundary|Engine and game boundary]]).
* **Named scenarios (BUILD-3).** RunicClient and RunicServer start a scenario by name (--scenario=engine:walk). Each check of slices 0 to 14 is a scenario, and a scenario that needs a server and clients starts them together. CTest runs the same scenarios headless, so an automated check and its manual run are the same code.
* **Scenarios are play configurations.** A scenario is a play configuration plus a test world plus checks, run from the RunicEditor's Play menu in any project; there is no "Run this scene" anywhere (decided 8 December 2026).
* **Later, the Examples project.** When the Engine is distributed, the test project's content becomes its examples (EDT-29).

### Authoring path for every system

Every system ships with the tools to create its content, and creating content for it must be easy. The path has two levels, both on the same Runic API (see [[Simulation core Flecs and Jolt (Engine)#The Runic API over Flecs and Jolt|The Runic API over Flecs and Jolt]]):

* **Base, in the slice that adds the system:** its items registered with their metadata, a data format for its content and validation in the Cooker. Content is written as data files from day one, and the Cooker reports unknown IDs, a trigger on a state that is not observable and a write to a state the content does not own.
* **Visual, later:** a dock in the RunicEditor (a quest editor with a palette of triggers, conditions and actions, for example) that writes the same data files through the same API. It comes when the amount of content justifies it.
* **One registration, many consumers.** The registry that the runtime uses also fills the editor's palettes and the Cooker's checks. (Proposal: the same registry generates a reference page of the vocabulary for RunicDocs.)
* **Assistants** create new vocabulary items (a state, a condition, a trigger, a volume kind): the C++ registration, a test and the entry in the reference.
* **Obsidian notes are for the creative process only.** Quest and other content definitions live in the project's data format (the versioned schemas of CNT-2), not in the notes.

### Cooker

Turns the project's scenes, imported assets and data into runtime formats: server packages (collision, nav tiles, cells, volumes, spawn areas, water fragments, rules, PCG output) and client packages (cell visual lists, meshes, textures, materials, shaders, UI, audio, client-safe data, nearby collision), with manifests, labels and catalogs. It reads the Importer's output and the Runic scenes, splits server and client data by profile (the ServerOnly and ClientOnly tags), runs inside the RunicEditor in the background with progress, so a long cook never freezes the editor, and headless as runic-cook on build machines. See [[World authoring and cooking (Engine, Game)]].

### Debug drawing

Debug drawing is the eyes of the RunicEditor and of development clients; its design is in [[Debug drawing (Engine)]].

### Testing at scale

Because the client runtime is separated from the renderer by the RenderFrame, a bot is the client without the drawing part. Scale is tested in three layers.

| Layer | What it is | What it measures | Realistic scale |
| :---- | :---- | :---- | :---- |
| 1\. Agents inside the server | Fake players created directly in the simulation, no network | Simulation CPU: combat, AI, physics, snapshot building | 500 in one region, on one machine |
| 2\. Network bots without rendering | RunicBot: the client runtime with a simple brain (walk, fight, follow a quest), many bots per process | Transport, replication, interest, handoff, services | Hundreds per process; thousands need several machines |
| 3\. Real clients | The development client joining in | Rendering, UI and game feel | One or a few |

A real client receives only what interest sends: by the v3 budget, the roughly 100 most relevant at 20 Hz, the rest at 5 Hz, and Hidden players never. A crowd rendering test is therefore up to about 500 visible in a battle, never 10,000 on screen. At about 50 KB/s per player in battle, 1,000 bots in one fight make the bot machine receive 50 MB/s, about 400 Mbit/s; outside battle each bot drops to a few KB/s. Ten thousand players is a distributed test with several simulations (the v3 target is 5,000 per world) and bots spread over a few cloud machines; locally, layer 1 plus a few hundred layer 2 bots cover almost everything. Play configurations start these setups from one button ([[Engine systems from Unity and Unreal (Engine)#Multiplayer play mode|Multiplayer play mode]]).

### Metrics every process exports

* **Per simulation tick:** time per clock domain and per major system (p50, p95, p99), backlog, Jolt counts, queries, events, worker utilization, time per layer, the dilation rate.
* **Per client:** replication bytes, entities per visibility tier, snapshot age, presenter time and instance count, GPU time per pass.
* **Per simulation:** CPU, players, bandwidth, handoffs, ghosts, load per cell for the coordinator.

Development builds show these metrics in the client's development overlay and in the editor's Metrics dock (see [[#Development screens]]); operations read them in the Platform's console and in Grafana from slice 69.
