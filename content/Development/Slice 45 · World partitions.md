---
title: "Slice 45 · World partitions"
aliases:
  - "Slice 45"
tags:
  - "development"
  - "slice"
  - "progress/not-started"
slice: "45"
status: "Not started"
owners: "Engine"
created: "2026-12-09"
modified: "2026-12-09"
---

**Slice:** 45 · **Status:** Not started · **Packages done:** 0 of 8 · **Owners:** Engine

← [[Slice 44 · Data assets and tools]] · [[RunicGame — Development|All slices]] · [[Slice 46 · Data layers]] →

**Runnable result:** Walk across regions authored as Runic scenes, into a cave and up a cliff; terrain brushes retouch the terrain

**Proves:** World cooking from region scenes, packages, activation streaming, region tools, the Script component, terrain brushes

**Was (v4 number):** 21

**Kind:** Godot replaced

### Packages

- [ ] **WORLD-3** · Activation: per-player asymmetric ellipsoid activation volumes, their union, prepare, commit and release hysteresis, load and unload requests per cell · no issue · not started
    - Activation: per-player asymmetric ellipsoid activation volumes, their union, prepare, commit and release hysteresis, load and unload requests per cell
    - **Done when:** Walking back and forth on an edge never thrashes loads; a cell far above or below the player stays unloaded until approached
    - **Needs:** [[Slice 14 · Spatial index|WORLD-2]]
- [ ] **ASSET-2** · Random-access packages and manifests with Zstandard decompression, client and server package selection, asynchronous reads on I/O threads for Runic::Streaming · no issue · not started
    - Random-access packages and manifests with Zstandard decompression, client and server package selection, asynchronous reads on I/O threads for Runic::Streaming
    - **Done when:** Cells load from a package without stalling a tick or a frame
    - **Needs:** [[Slice 12 · Import and first cook|ASSET-1]]
- [ ] **STREAM-2** · Activation streaming: load and unload requests from WORLD-3’s activation volumes, packages read asynchronously through ASSET-2, cells applied at the TickBoundary within a per-tick budget, server and client content · no issue · not started
    - Activation streaming: load and unload requests from WORLD-3’s activation volumes, packages read asynchronously through ASSET-2, cells applied at the TickBoundary within a per-tick budget, server and client content
    - **Done when:** Walking across cells loads and unloads them without stalling a tick; a burst of cells spreads over several ticks within the budget; a re-cooked cell replaces its loaded version in a running server at the TickBoundary
    - **Needs:** [[Slice 24 · Cells in the simulation|STREAM-1]], WORLD-3, ASSET-2
- [ ] **COOK-3** · World cooking from scenes: regions, sectors, sparse 3D cells, authored volumes, spawn areas, manifests, packages, Zstandard; client cell visual lists · no issue · not started
    - World cooking from scenes: regions, sectors, sparse 3D cells, authored volumes, spawn areas, manifests, packages, Zstandard; client cell visual lists
    - **Done when:** Two region scenes and a cave volume cook into random-access packages
    - **Needs:** [[Slice 12 · Import and first cook|COOK-1]], [[Slice 14 · Spatial index|WORLD-2]]
- [ ] **EDT-7** · Markers as components and world cooking from scenes: volumes by category (trigger, blocking, rule area, presentation) with their authored IDs, spawn areas, interactables, routes and colliders as components in a scene's entities section, placed with the editor's tools; incremental cooking of the touched cells; spawn-area preview of candidate points · no issue · not started
    - Markers as components and world cooking from scenes: volumes by category (trigger, blocking, rule area, presentation) with their authored IDs, spawn areas, interactables, routes and colliders as components in a scene's entities section, placed with the editor's tools; incremental cooking of the touched cells; spawn-area preview of candidate points
    - **Done when:** A region scene with a cave volume and a spawn area cooks into cells; moving a rock re-cooks only its cells
    - **Needs:** [[Slice 12 · Import and first cook|IMP-1]], COOK-3, [[Slice 25 · Volumes and queries|WORLD-4]], [[Slice 9 · Editor shell|SCENE-1]]
- [ ] **EDT-8** · Region tools: the world scene with region proxies, New region from layout, read-only neighbor proxies with a border band, 64-bit region origins · no issue · not started
    - Region tools: the world scene with region proxies, New region from layout, read-only neighbor proxies with a border band, 64-bit region origins
    - **Done when:** Opening a 100 km² world loads only proxies; a region opens with its neighbors as proxies
    - **Needs:** EDT-7
- [ ] **EDT-17** · Scripts in the editor: the Script component with the parameters the script declares, an inspector for them, the New Lua action or condition assistant · no issue · not started
    - Scripts in the editor: the Script component with the parameters the script declares, an inspector for them, the New Lua action or condition assistant
    - **Done when:** A script assigned in the inspector cooks into a ScriptBinding component; the assistant writes a script that registers and opens in the IDE
    - **Needs:** EDT-7, [[Slice 43 · Data-driven content|EDT-10]], [[Slice 43 · Data-driven content|SCR-4]]
- [ ] **EDT-27** · Terrain brushes: Terrain3D's brush logic (height, texture, holes) with an ImGui interface, writing the terrain sources the Cooker reads · no issue · not started
    - Terrain brushes: Terrain3D's brush logic (height, texture, holes) with an ImGui interface, writing the terrain sources the Cooker reads
    - **Done when:** A brushed hill cooks into the server's heightfield and the client's terrain
    - **Needs:** [[Slice 22 · Meshes and terrain|REN-8]], EDT-7

*Generated by `tools/sync_development.py` from the [[Vertical-slice roadmap]], the work packages and the GitHub issues. Change those, then run it again.*
