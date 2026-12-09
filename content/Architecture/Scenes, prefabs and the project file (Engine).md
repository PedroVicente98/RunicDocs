---
title: "Scenes, prefabs and the project file (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
created: "2026-12-09"
modified: "2026-12-09"
---

Runic scenes replace Godot's .tscn worlds and marker nodes, and one JSON project file replaces project.godot. Decided on 5 and 8 December 2026. Worlds, regions and prefabs were already Flecs Script in v4 (world.flecs, Regions/*.flecs, Prefabs/*.flecs) and the Cooker already turned regions into cells; what is new is a scene file that is more than Flecs Script, and a module that owns it.

### The Scene module

* **Where:** Engine/SimulationCore/Scene, depending on Core, Content and ECS (SCENE-1, slice 9: the editor opens and saves a scene with its entities section).
* **What it does:** reads and writes scene files, keeps a registry of sections (each module registers the sections it owns, as it registers Inspectors and streaming handlers), instantiates a scene into an ECS world (the editor, tests, prefabs at run time) and validates.
* **Kinds of scene, one format:** world (lists the regions and the world's settings), region (a part of the map, cooked into cells), prefab (a template; instances inherit through IsA), test scene (in the test project) and menu scene (a menu with a 3D background).
* **Extensions:** .runicscene for worlds, regions, tests and menus; .runicprefab for prefabs, in the same format, so the asset browser can tell them apart; plus .runicproject and .runicmeta.
* **The shipped game reads no text scene.** The Cooker turns regions into binary cells and prefabs into binary prefabs (it reads scenes from slice 12); the editor and tests read the text. Each module brings its section in the slice where it arrives.

### What goes where

* **An entity's data** is a component in the entities section, in Flecs Script: a physics body, a script reference, an AI behavior, a UI panel, a data layer.
* **Scene data that belongs to a module** goes in that module's section: the region's environment (sky, fog, ambience), physics joints between entities, navigation links.
* **Editor-only data** (outliner folders, camera bookmarks, locked or hidden items) goes in the editor section, which the Cooker drops.
* **Large or binary data** (heightmaps, PCG overrides, generated data) lives in its own file, referenced by AssetId. Generated output never goes into a scene.
* **An unknown section** (from a module that is not loaded) is kept as it is on save and listed in the warnings. A file never loses data.

### Flecs Script and Lua

Both, each in its role (decided 5 December 2026). Flecs Script describes what exists: entities, components, prefabs and values; it is Flecs' own format, with inheritance and templates, read by Flecs' parser. Lua describes what happens. Lua scripts live in .lua files in Scripts/, because the IDE, lua-language-server and live reload work per file, and an entity points at its script through a component. Lua inside a scene file is not allowed.

### The scene file

Text, so that git diffs stay readable: each section in its own syntax, with no Flecs Script escaped inside JSON. Illustrative; the final form comes from SCENE-1's contract.

```text
runic-scene 1
kind = "region"
id = "region:greenvale/harbor"

=== entities (flecs) ===
using engine, game

harbor_gate_03 : game.prefabs.gate {
  WorldTransform: {position: [1204.5, 12.0, -380.25]}
  Script: {path: "Scripts/harbor_gate.lua"}
}

=== environment (json) ===
{ "fog": "env:harbor_fog", "ambience": "audio:harbor_day" }

=== editor (json) ===
{ "folders": { "Docks": ["harbor_gate_03"] } }
```

**Six additions** decided on 8 December 2026, part of SCENE-1's contract:

1. **A stable ID per entity,** kept across saves, renames and regeneration; the save serializer and overrides use it.
2. **Scene instances** with a transform and overrides by ID: a scene placed inside another keeps its link, and only the changed fields are stored.
3. **Server and client sides,** from the component's schema and the ServerOnly and ClientOnly tags; the Cooker splits by profile, so secret server data never reaches a client package.
4. **Script parameters** in the Script component, typed and edited in the inspector.
5. **Versions per section and per schema,** with migrations, so an old scene opens in a new Engine.
6. **A streaming policy** for what position alone does not decide (always loaded, with its region, on demand).

**The completeness test:** loading and saving returns the same file, and simulating from the copy gives the same result as simulating from the original.

### The project file

Decided on 5 December 2026 and updated on 9 December with the architecture. RunicGame.runicproject is JSON; renamed to .json it opens in any JSON editor, as Unreal's .uproject does. The CORE-8 reader moves from key = value lines to JSON in slice 6.

```json
{
  "runic": 2,
  "engine": { "version": "0.6.0", "path": "../RunicEngine" },
  "game": { "name": "RunicGame", "namespace": "game" },
  "modules": ["Shared", "Server", "Client", "Editor"],
  "plugins": { "RunicPlatform": true },
  "folders": { "content": "Content", "world": "World", "data": "Data", "ui": "UI",
               "scripts": "Scripts", "settings": "Settings", "source": "Source",
               "services": "Services", "deploy": "Deploy", "build": "Build" },
  "worlds": {
    "main": { "scene": "World/Main.runicscene", "topology": "mesh", "targetPlayersPerSimulation": 300 },
    "sky": { "scene": "World/Sky.runicscene", "topology": "mesh" },
    "dungeons": { "scenes": "World/Dungeons/", "topology": "sessions", "maxPlayers": 5 }
  },
  "export": { "server": "RunicGameServer", "client": "RunicGameClient",
              "platforms": ["linux-x64", "windows-x64"] },
  "cook": { "cellSizeM": 64 }
}
```

The numbers are illustrative; the final format comes from the project file's contract. The Engine version and path, the module list (replacing the game's editor library), the plugins enabled per project and each world's shape ([[Online interfaces, game shapes and services (Engine, Platform)#Three shapes of game, one server build|Three shapes]]) came with the architecture of 9 December.

**Not in the project file:** each module's settings (one file per module in Settings/, with a schema), play configurations (Data/Play/), input maps (Data/Input/) and each user's editor layout (outside git). Godot keeps all of this in one global table; here every file is typed and has one owner.

### Settings and configuration files

Decided on 8 December 2026: JSON with a schema for every file written by hand or by the editor (the project, settings, play configurations, scene sections); `--key=value` only on the command line; no environment variables.

* **No globals.** Each module declares its settings in a schema (CNT-2); its file lives in Settings/, and the module receives a typed struct at startup. No module reads another module's setting by name.
* **What disappears with Godot's format:** res:// paths become project paths plus AssetIds; the .godot cache becomes Build/Cache; .gdignore becomes each folder's role in the project file.
* **Saving a game** is not a scene concern: the Engine has no save module, and a game writes its own saves with the serializer of stable IDs (decided 8 December 2026).
