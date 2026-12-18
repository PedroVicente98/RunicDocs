---
title: "Standalone runtime and editor (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
created: "2026-12-09"
modified: "2026-12-18"
---

RunicEngine is a standalone engine: no Godot runtime, editor, project format or build. Godot's code is copied once, from 4.7.2-stable (commit ed1daf0b), and rewritten in Runic types where it saves work ([[Godot-derived code (Engine)]]). Decided between 3 and 9 December 2026; the v4 design, in which Godot rendered, owned the window and was the editor, is in the archived [[Godot integration (Engine)]].

The server is untouched: it never linked Godot. The RenderFrame stays the only door into presentation, with the presenter, the camera-relative frame and the RenderInstanceId; only what stands behind the door changes, from LibGodot to Runic::Renderer. The origin rebase goes, because the renderer keeps 64-bit positions per cell.

### What Godot did, and what replaces it

In v4 Godot did 22 jobs for the Engine. In the standalone engine, 8 become code derived from Godot (7) or Terrain3D (1), rewritten in Runic types; 4 go to libraries; 9 become native Runic code; one, Godot's plugin ecosystem, is dropped.

| Job | In v4 | Standalone | Comes from | Godot code, lines |
| :---- | :---- | :---- | :---- | :---- |
| Window, input, frame loop | Godot's DisplayServer, paced by LibGodot | Runic::Window on GLFW: windows, input, gamepads, cursors, the Vulkan surface; ApplicationHost owns the loop again | Library (GLFW 3.4) | — |
| 3D and 2D rendering, shader compiler | RenderingServer, Forward+, RenderingDevice, Vulkan | Runic::Renderer: Godot's renderer, RenderingDevice and Vulkan driver in Runic types, without the RenderingServer's RID API; the 2D canvas renderer comes along | Derived from Godot | 136,854 C++ and 28,188 GLSL |
| Materials and particles | StandardMaterial3D, GPUParticles3D | The shader generators lifted out of BaseMaterial3D and ParticleProcessMaterial into Runic material and effect types | Derived from Godot | Parts of 4,103 and 2,846 |
| Terrain | The Terrain3D GDExtension node | Terrain3D's clipmap mesher and shader on the renderer, without the node; the server's heightfield keeps coming from the same cooked heightmap | Derived from Terrain3D (MIT) | Not measured |
| Audio | AudioServer behind the Runic::Audio backend | AudioServer, buses, 17 effects, drivers and the WAV, Ogg Vorbis and MP3 streams; 3D attenuation lifted out of AudioStreamPlayer3D | Derived from Godot | 11,489 + 9,567 drivers + streams |
| Text and fonts | TextServer Advanced | TextServer with HarfBuzz, ICU, FreeType and MSDF; also RmlUi's font engine | Derived from Godot | 9,870 |
| Player UI | Control scenes and the GodotBridge binder | Runic::UI over RmlUi, with batched drawing and fonts from the TextServer ([[UI, input and animation (Engine)]]) | Library + Runic layer | — |
| World UI | SubViewport, Label3D, Sprite3D, MultiMesh | RmlUi panels in render targets; labels from Label3D and Sprite3D code in an instanced draw | Derived from Godot + RmlUi | Parts of 2,678 |
| Development overlay | A Godot UI panel | ImGui, the editor's widgets, development builds only | Library (ImGui) | — |
| Debug drawing | GodotBridge debug layers | The same layers on the Runic renderer, plus Godot's 28 view modes | Native + Godot | — |
| Animation | An open decision | The AnimationTree ported: the graph as data, evaluation in ECS systems ([[UI, input and animation (Engine)#Animation|Animation]]) | Derived from Godot | 9,207 + parts of 6,558 |
| Asset import | Godot's importers | The Runic Importer: glTF (fastgltf, meshoptimizer), images with Godot's Image code and GPU compressors, fonts, audio; settings in a .runicmeta per asset | Mixed | Image 4,804; the gltf module is not taken |
| Scenes, prefabs, markers | World.tscn, region scenes, marker nodes | .runicscene and .runicprefab with a Flecs Script section; a marker is an entity with components ([[Scenes, prefabs and the project file (Engine)]]) | Native (Scene) | — |
| Inspector, reflection, undo | ClassDB, the inspector, UndoRedo | Field descriptions (ECS-3) and schemas (CNT-2) generate ImGui inspectors; a command-based undo | Native | — |
| Editor and project manager | The Godot editor through LibGodot | The RunicEditor in ImGui, with a theme, docking and multi-viewport | Native + ImGui | — |
| The game's editor library | A GDExtension | Game modules that the editor and the programs load, with reload ([[Engine, Platform and the game project (Engine, Platform, Game)#The game project|The game project]]) | Native | — |
| Project format | project.godot, runic.project.json, .gdignore | One .runicproject that declares each folder's role | Native | — |
| Client packages | Godot's export to .pck | The Cooker's Runic packages (ASSET-2), with labels and catalogs | Native | — |
| Build | Godot from source with SCons, two targets | Derived code compiles inside its modules with CMake; no Godot target exists | Native | — |
| GDScript editor tools | Scattering, import fixes, batch jobs, map checks | PCG graphs, Importer rules, C++ assistants and validators | Native | — |
| Localization | TranslationServer | The same server, rewritten, for UI strings | Derived from Godot | 787 |
| Plugins | Godot's asset library | None: Engine modules, Engine plugins and game modules only | — | — |

Line counts are from 4.7.2-stable, without the libraries Godot bundles (HarfBuzz, msdfgen and others), which come from their own releases.

### The Engine repository

Engine/ holds everything the Engine builds, one folder per group and then per module, with the editor and the programs inside it. A module is Engine/<Group>/<Module>/ with README.md, ARCHITECTURE.md, CMakeLists.txt, Public/, Source/ and Tests/; a module with code derived from Godot adds Source/Boundary/ ([[Godot-derived code (Engine)#The boundary of every derived module|The boundary]]).

```text
RunicEngine/
  Engine/
    Foundation/       Math (new), Core, Application, Events, Content, Assets
    SimulationCore/   Simulation, ECS (+ ECSNative), Spatial (formerly World), Physics, Streaming, Scene (new)
    GameplayAPI/      Gameplay, Combat, GameplayFlow, Quest
    Scripting/        Scripting (Lua)
    WorldSystems/     Environment, Perception, Navigation, AI, Water
    Networking/       Network (+ NetworkTransport, GameNetworkingSockets), Online (interfaces
                      and the Local backend), DistributedSimulation
    Presentation/     Window, Renderer, Text, UI, Audio, Animation, Camera, Client, DevOverlay
    Tools/            Importer, Cooker, PCG: used by the editor and runic-cook, never shipped
    Editor/           EditorUI, ProjectManager, Viewport, Inspector, AssetBrowser, Play, WorldTools,
                      DataTools, AITools, AnimationTools, AttachDocks
    Programs/         RunicServer, RunicClient, RunicEditor, RunicBot, runic-cook
    Plugins/          RunicPlatform: the online plugin, with the C++ client SDK and the Go SDK pinned
    Templates/        new projects and the Launcher
    Tests/            tests across modules and programs
    TestProject/      the Engine test project: content and scenarios only
  cmake/              build helpers, the module catalog, Dependencies.cmake (pins with SHA-256)
  external/           pinned libraries: Flecs, Jolt, GLM, GLFW, ImGui (docking), volk, VMA, glslang,
                      SPIRV-Reflect, HarfBuzz, FreeType, ICU, msdfgen, RmlUi, fastgltf,
                      meshoptimizer, GameNetworkingSockets, Tracy (development only)
  preview/  scripts/
  CMakeLists.txt  CMakePresets.json  README.md  LICENSE  THIRD_PARTY_NOTICES.md
```

Leaving the repository with Godot: GodotBridge, GodotTools, external/godot and godot-cpp, cmake/RunicGodot.cmake, scripts/godot/ and tests/godot/. Third-party libraries are used as released: pinned, never modified, integrated through their own interfaces; only Godot's code is copied and rewritten, with credit (decided 5 December 2026).

### Editor, server and client: separate processes

Decided on 6 December 2026. The editor never runs the game's rules in its own process. Multiplayer Play starts N servers and M clients, each client in its own GLFW window, and windowless bots, in an inspected mode (attached) or a real-game mode identical to the export. Embedding a client window in an editor tab, still in another process as Godot does since 4.4, comes later.

* **How engines do it.** Unreal's Play In Editor runs inside the editor process by default; with "Run Under One Process" off, each player gets its own instance, which loads slower but represents the real environment better. Unity's Play Mode runs in the editor process, and Multiplayer Play Mode adds up to three players as child processes. Godot always runs the game in a separate process, even when its window is embedded, so a crash never takes the editor down.
* **What the editor runs.** Layers of editor over the same Engine modules: the open scene (a local ECS world), the viewports' renderer, the Importer and the Cooker. Exporting the game is building `<Game>Client` and `<Game>Server` without the editor layers.
* **Why separate processes.** A crash in the game never takes the editor down. What you test is what ships: the same binaries, the real network and the real threads. An MMO needs several processes anyway: two simulations sharing a border, a bot process, a client with 150 ms of simulated lag. The cost is starting processes: data, scenes and Lua reload with the processes running (data in under a second, a v4 estimate); only C++ restarts them, and one game .cpp costs 10 to 40 s, mostly linking (also a v4 estimate).
* **The server stays headless but visible.** The same server binary runs on the fleet without a GPU. The server view is an editor panel, detachable into its own window, that reads the process through the attach channel and shows its log, metrics and a debug render with capsules, bodies, terrain and water, without textures. The same panel serves a remote server ([[Tools (Engine)#Development screens|Development screens]]).
* **The Network** is the layer of everything that leaves the process: client and server traffic, the links between simulations, the online backend, the attach channel and the local development transport. Single-player (`RunicClient --local`) uses its loopback transport inside the process.

### The editor

The RunicEditor is an ImGui application that owns its window, viewports and docks. It keeps every v4 tool and rebuilds what Godot's editor gave for free.

* **Shell and styling.** ImGui's docking branch, pinned like the other libraries, under a thin Runic::EditorUI layer: theme tokens (colors, rounding, spacing, borders, fonts, sizes), an icon font and a panel API. A panel declares its title, icon, menu entries and contents; the shell lays it out and saves the layout. The theme is applied to every panel, always, in the code every panel shares, so no panel styles itself.
* **Theme.** A JSON theme file with the tokens; fonts are ImGui's default or TTF and OTF files named in the theme. The default since 18 December 2026 is **Stone**, the colors of Bearded Theme Monokai Stone (the owner's VS Code theme: the base #2A2D33 and the Monokai accents), flat and lightly rounded like VS Code; ImGui's dark style and a light one stay, and more themes follow. A screen to edit the theme comes before the Engine is distributed.
* **Usability rules** (the owner, 18 December 2026). Information text (logs, values, paths, IDs) can be selected and copied with the mouse and Ctrl+C, as in the editors on the market; button, menu and tab labels cannot. Paths are picked in the system's file dialogs, and typing one stays possible. A setting has a sensible default and sits under Advanced instead of being asked up front (a new project's game namespace is "game"). No window draws past its edges: the shell keeps a growing window inside the screen. Something opened by mistake says what it is and offers the right action (a template opened as a project offers New from it).
* **Windows, docking and multi-viewport,** on by default (decided 5 and 8 December 2026). A panel dragged out of the main window becomes an OS window created by ImGui's GLFW backend; the main window alone has the menus and the custom title bar. Every OS window has its own swapchain, as Godot's RenderingDevice already presents to several windows. A dock-space API gives named layouts saved per user, "open in a new window" on any panel and one layout per workflow (scene, animation, AI, data).
* **Viewports.** Each scene viewport is a render target with its own camera shown as an ImGui image; the scene can be open in several windows and viewports at once. Each extra view draws the scene again on the GPU, so unfocused views may run at a lower rate or resolution (a proposal).
* **On Linux,** ImGui's GLFW backend turns multi-viewport off on native Wayland. XWayland decides only that: with it, GLFW runs on X11 and ImGui turns viewports on; without it, panels dock but stay inside the main window.
* **Title bar look** (18 December 2026). Fixed and flat, in VS Code's and Godot's shape: the Runic mark on the left (a green R until a designed mark exists, also the OS window's icon), the menus, the open project's name in the middle, and the minimize, maximize and close buttons on the right, flat until hovered (close turns red). It is drawn with ImGui in the theme's title color until Runic::UI exists (slice 28); whether it moves to Runic::UI then is open.
* **Title bar.** Our own code in Runic::Window, one implementation per OS chosen by the preprocessor (Windows, Linux on Wayland or X11, macOS), through GLFW's native accessors (glfwGetWin32Window and the others), using the technique of TheCherno's GLFW fork in our code instead of the fork. On native Wayland it reads GLFW's internals at the pinned version, or a patch is applied only if unavoidable, to be analyzed. If nothing works, the system title bar stays: the editor never breaks.

| Part | What it does | Built with |
| :---- | :---- | :---- |
| Menu bar and toolbar | File, Edit, View, World, Play, Tools, Window, Help; the play configuration picker with Play, Pause, Step and Stop (Play, Pause and Step drive the local world since 18 December 2026) | ImGui |
| Viewport | A render target in a dock; fly and orbit cameras; gizmos with snapping; picking; view modes | Runic renderer, ImGuizmo |
| Outliner and Inspector | The open scene's entities; fields from field descriptions (ECS-3), editable with undo | Native |
| Assets | Content/ with thumbnails, import settings and reimport | Native |
| Data | Schema inspectors, the table view, curves, find references | Native |
| World | Regions, cells, data layers, PCG graphs with preview, "see what the server sees" | Native |
| AI | Behavior trees and the state layer, with live debugging | imgui-node-editor |
| Animation | State machine, blend tree, blend spaces, the live graph, clip events | imgui-node-editor |
| Play | Play configurations: simulations, clients, bots, network presets, environment | Native |
| Attach docks | World, physics, network, streams, scripting, AI, from any development process | Native (NET-7, EDT-13) |
| Server view | Log, metrics and debug render of a process, local or remote; detachable | Native, through the attach |
| Platform area | Environments, services, facts, data, simulations, fleets, metrics and deploy; live coding on remote simulations | The RunicPlatform plugin, through the Control API ([[Development environments and the Platform console (Engine, Platform)]]) |
| Console, Metrics, Problems | Commands, metrics, validation on save, crashes of play processes | Native |
| Help and About | Documentation links, version and every license: Godot's, Terrain3D's and the libraries' | Native |

**Rebuilt because Godot gave it:** undo and redo, multi-select, gizmos, snapping, thumbnails, saved layouts, editor settings, a shortcut editor, native file dialogs, drag and drop between docks and per-module settings panels. Godot's inventory (1,048 menu actions, 480 editor settings) is the checklist: each item is rebuilt or marked as not needed. No editor tool scripts for now; they come when the same need appears twice.

**Never:** AI or MCP integrated in the editor.

### Play configurations and Simulate

Decided on 8 December 2026: there is no "Run this scene" anywhere. A play configuration is a named set of processes that every project has, kept in Data/Play/: servers, clients, bots, the environment ([[Development environments and the Platform console (Engine, Platform)#Four environments|Four environments]]), the starting world, the checks and the option to skip the menus. A scenario is a play configuration plus a test world plus checks; CTest runs scenarios headless by name ([[Engine systems from Unity and Unreal (Engine)#Multiplayer play mode|Multiplayer play mode]]).

* **Simulate** starts the server with the open scene, turns the attach on and launches clients. The client goes through the title screen, menus and character creation, with an option to jump straight into the game.
* **A Session** gathers everything one run starts, the Go services of the processes environment included, each with its log. The editor lists them with their state (starting, running, paused, stopped, crashed) and stops any of them (PLAY-1): a running server or client is never invisible.
* **Play, Pause and Step** (owner, 18 December 2026) are the toolbar's controls. They drive the editor's local world today: it opens paused after its first tick, so its bodies exist and nothing moves until Play, and Step runs one tick. With PLAY-2 they drive a session's server and clients together, as development commands through the attach (NET-7); each process's attach dock pauses and steps it alone (EDT-13). Only development builds can pause: a shipping server has no attach.
* **Crashes** of play processes reach the editor: the Problems panel shows the stack of the process that fell.

### From creating a project to shipping a patch

1. **Create.** The project manager copies a template (runic-mmo) and writes the .runicproject, the folders, CMakeLists.txt, go.work and the IDE files; Open loads an existing project.
2. **Author.** Worlds, regions and prefabs as Runic scenes; data in inspectors and the table view; UI as RmlUi documents with a live preview; Lua and C++ in the IDE.
3. **Import.** The Importer watches Content/ and turns glTF into meshes, skeletons, clips and materials, images into GPU-compressed textures, and fonts and audio into runtime data, in Build/Cache, keyed by AssetId and a hash of the import settings.
4. **Cook.** The Cooker writes server packages (collision, navigation, cells, volumes, spawn, water, rules, PCG output) and client packages (visual lists, meshes, textures, materials, shaders, UI, audio), with manifests, labels and catalogs, and recooks only what changed.
5. **Build.** CMake presets build the game's modules (Shared, Server, Client and Editor), which the editor and the programs load in development, and the shipping executables, with the Engine and the modules linked together; there is no SCons and no second build. Go services build with the project's go and the Go SDK the plugin carries.
6. **Play.** A play configuration rebuilds and recooks what changed and starts the simulations, clients and bots it names.
7. **Package.** Per platform: a client folder (executable, packages, catalog, licenses, Godot's included) and a server image; the packages go to the CDN and the manifest is signed.
8. **Update.** The Launcher compares catalogs and downloads only changed packages; the executable changes only when the code does.

Iteration times stay the v4 estimates: data reloads in under a second, a moved rock recooks its cells in seconds, and one game .cpp costs 10 to 40 s, mostly linking.
