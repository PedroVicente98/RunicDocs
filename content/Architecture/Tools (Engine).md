---
title: "Tools (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-01"
---

The RunicEditor is the Godot editor run through LibGodot with the Runic tools inside; the Cooker runs in it, or in the same binary headless on build machines. Neither is ever distributed to players.

### RunicEditor

* **Godot’s editor, unchanged at its core:** scenes, viewport, inspector, importers, undo and redo, the project manager with New and Open.

* **Runic tools (GodotTools):** marker nodes (volumes, spawn areas, interactables, routes, colliders, water bodies, regions), inspectors generated from schemas for Runic data files, region tools, the “see what the server sees” layer, assistants that generate code, the Run button.

* **Docks:** world, ECS and physics inspectors with editable component fields and states, a metrics dock and a command console; the behavior-tree editor on GraphEdit with a live NPC debugger; a resolver debugger that shows which rules applied to a hit and why it landed or missed.

* **Live attach** to any development process, servers and clients alike (a local socket, from slice 13: NET-7, GDT-13), and to staging servers (authenticated, slice 39: NET-11, GDT-19), through the process’s Diagnostics layer: the editor lists the inspection providers the process offers, opens docks for them, draws the server’s debug shapes in the viewport and sends edits back as development commands (see Inspection and live editing below).

* **The project’s editor library** adds the game’s own marker nodes and docks and reloads with the editor open. It links no Engine library: it reaches the editor through the editor extension interface (GDT-20) and extends it mostly through data (see [[Godot integration (Engine)|Godot integration]]).

* **Editor UI that fits the editor.** Runic tools add UI only through the editor’s own extension points (docks, the bottom panel, a main-screen tab, inspector plugins, Project › Tools and context menus) and take their colors, fonts, icons and sizes from the editor theme and the editor scale, so they look like the rest of the editor. They never insert controls into a container whose layout they do not own: the slice 0 spike’s toolbar button sat at the far right of the top bar and broke it. Player UI follows the same rule with the project’s own Theme resources.

### Inspection and live editing

Decided on 1 December 2026, so that the tools exist before the systems they inspect ([[Principles and performance targets]], principle 10).

* **Inspection providers (CORE-9, SIM-10).** Each module describes its own state through providers registered in a registry in Core, next to the debug-stream registry. The Simulation registers the world (entities with their components and states, queries, command queues) and physics (bodies, their properties, the “see what the server sees” geometry); later modules add their own (replication, the resolver, scripts, AI brains, streamed cells). A provider answers with self-describing records: named, typed fields with their values and whether they can be edited. The docks read providers directly in the editor’s own local world and through the attach in any other process, so a module that adds a provider needs no change in Network or in the editor. Adopted provisionally: the owner confirms the design after reading the code (see [[Open questions]]).

* **Field descriptions (ECS-3).** A component describes its fields once, when it is registered: name, type, place in the struct, unit, range and flags (editable in development, read only, hidden). From that one description the docks show and edit the fields, development commands parse values, the attach encodes them, Lua reads them by the same names and data schemas reuse them.

* **Development commands (SIM-9).** A dock edit becomes a command (set a component field; set, toggle, clear, give a value to or retarget a state), applied in the Commands phase like any other command, so only the simulation’s phases change the world. The same commands come from the client overlay’s console, the editor’s console, tests and Lua. They exist only in development builds, and each write is logged as a development command, the one exception to a state’s single owner. Nothing is saved: a value to keep goes to data or code, and changing a component’s layout is a code change and a rebuild.

* **Development screens.** Metrics and inspectors are Godot UI only: the client’s development overlay and the editor’s docks. The server has no UI; it serves its data through the attach. Grafana stays the operations panel for many servers.

| Screen | Where | Data from | Package, slice |
| :---- | :---- | :---- | :---- |
| Debug layer toggles | Client overlay | The client | GDB-2, slice 2 |
| Client metrics (frame, presenter, extractors; later replication and prediction) | Client overlay | The client’s metrics registry | GDB-14, slice 11a |
| Input (held actions, fired interactions and their times) | Client overlay | The input map | GDB-14, slice 11a |
| Command console | Client overlay and editor | Any process | GDB-15 and GDT-18, slice 11b |
| World and ECS (entities, editable fields, states) | World dock | The local world; servers and clients through the attach | GDT-18, slice 11b; GDT-13, slice 13 |
| Physics (bodies, properties, what the server sees) | Physics dock and viewport | The same | GDT-3, slice 8; GDT-13, slice 13 |
| Process metrics (clock domains, backlog, systems) | Metrics dock | The same | GDT-18, slice 11b; GDT-13, slice 13 |
| Debug streams and the server’s debug shapes | Streams dock and viewport | The attach | NET-7, GDT-13, slice 13 |
| Network (connections, bandwidth, snapshot sizes, loss) | Network dock and client overlay | Servers and clients | Network’s provider, slice 13 |
| Prediction (corrections, predicted against authoritative) | Client overlay and dock | The client | The Client’s provider, slice 14 |
| Volumes and who is inside them | World dock and debug layer | Servers and clients | SIM-11, slice 11d |
| Streamed cells (loaded, loading, activation volumes) | Dock and debug layer | Servers and clients | Streaming’s provider, slices 11c and 21 |
| Resolver debugger | Dock | Servers, through the attach | GDT-5, slice 17 |
| Runic data (inspectors generated from schemas) | Godot’s inspector | Data/ files | GDT-6, slice 20 |
| Scripts on nodes (RunicScript and its parameters) | Godot’s inspector | The scene | GDT-17, slice 21 |
| Live scripting (VMs, memory, budgets, errors with file and line, reloads) | Scripting dock | The local world and the attach | SCR-3, slice 11e |
| AI (live tree, memory, intents) | AI dock | The attach | AI-5, GDT-12, slices 34 and 35 |
| Operations across many servers | Grafana | Prometheus | PBND-3, PINF-2, slice 39 |

### Engine test project

* **Named scenarios (BUILD-3).** RunicClient and RunicServer start a scenario by name (--scenario engine:walk). Each check of slices 1 to 11 is a scenario, and a scenario that needs a server and clients starts them together. CTest runs the same scenarios headless, so an automated check and its manual run are the same code.

* **One Godot test project** in the Engine’s tests/ holds a scene per scenario, marked with its name, and the fixtures. It has its own editor library, built only with the tests, that adds Project › Tools › Run this scene and starts what the open scene’s scenario needs. The RunicEditor itself has no such item, and no game project sees it. Godot’s own Play Scene button is intercepted for real projects later (GDT-14).

### Authoring path for every system

Every system ships with the tools to create its content, and creating content for it must be easy. The path has two levels, both on the same Runic API (see [[Simulation core Flecs and Jolt (Engine)#The Runic API over Flecs and Jolt|The Runic API over Flecs and Jolt]]):

* **Base, in the slice that adds the system:** its items registered with their metadata, a data format for its content and validation in the Cooker. Content is written as data files from day one, and the Cooker reports unknown IDs, a trigger on a state that is not observable and a write to a state the content does not own.

* **Visual, later:** a dock in the RunicEditor (a quest editor with a palette of triggers, conditions and actions, for example) that writes the same data files through the same API. It comes when the amount of content justifies it.

* **One registration, many consumers.** The registry that the runtime uses also fills the editor’s palettes and the Cooker’s checks. (Proposal: the same registry generates a reference page of the vocabulary for RunicDocs.)

* **Assistants** create new vocabulary items (a state, a condition, a trigger, a volume kind): the C++ registration, a test and the entry in the reference.

* **Obsidian notes are for the creative process only.** Quest and other content definitions live in the project’s data format (the versioned schemas of CNT-2), not in the notes.

### Cooker

Turns the project’s scenes, imported assets and data into runtime formats: server packages (collision, nav tiles, cells, volumes, spawn areas, water fragments, rules) and client packages (cell visual lists, client-safe data, nearby collision), next to the .pck that Godot’s export writes. It runs inside the RunicEditor from an export plugin, in the background with progress so a long cook never freezes the editor, and on build machines as the RunicEditor without a window. See World authoring and cooking.

### Debug drawing

Debug drawing is the eyes of the RunicEditor and of development clients; its design is in the Debug drawing section below.

### Testing at scale

Because the client runtime is separated from Godot by the RenderFrame, a bot is the client without the drawing part. Scale is tested in three layers.

| Layer | What it is | What it measures | Realistic scale |
| :---- | :---- | :---- | :---- |
| 1\. Agents inside the server | Fake players created directly in the simulation, no network | Simulation CPU: combat, AI, physics, snapshot building | 500 in one region, on one machine |
| 2\. Network bots without rendering | RunicBot: the client runtime with a simple brain (walk, fight, follow a quest), many bots per process | Transport, replication, interest, handoff, services | Hundreds per process; thousands need several machines |
| 3\. Real clients | The development client joining in | Rendering, UI and game feel | One or a few |

A real client receives only what interest sends: by the v3 budget, the roughly 100 most relevant at 20 Hz, the rest at 5 Hz, and Hidden players never. A crowd rendering test is therefore up to about 500 visible in a battle, never 10,000 on screen. At about 50 KB/s per player in battle, 1,000 bots in one fight make the bot machine receive 50 MB/s, about 400 Mbit/s; outside battle each bot drops to a few KB/s. Ten thousand players is a distributed test with several simulations (the v3 target is 5,000 per world) and bots spread over a few cloud machines; locally, layer 1 plus a few hundred layer 2 bots cover almost everything.

### Metrics every process exports

* **Per simulation tick:** time per clock domain and per major system (p50, p95, p99), backlog, Jolt counts, queries, events, worker utilization, time per layer.

* **Per client:** replication bytes, entities per visibility tier, snapshot age, presenter time and instance count.

* **Per simulation:** CPU, players, bandwidth, handoffs, ghosts.

Development builds show these metrics in the client’s development overlay and in the editor’s metrics dock (see Development screens above); operations read them in Grafana from slice 39.
