---
title: "Slice 21 · World partitions"
aliases:
  - "Slice 21"
tags:
  - "development"
  - "slice"
  - "progress/not-started"
slice: "21"
status: "Not started"
owners: "Engine"
issue: "https://github.com/PedroVicente98/RunicEngine/issues/164"
created: "2026-11-03"
modified: "2026-12-01"
---

**Slice:** 21 · **Status:** Not started · **Packages done:** 0 of 8 · **Owners:** Engine · **Issue:** [RunicEngine#164](https://github.com/PedroVicente98/RunicEngine/issues/164)

← [[Slice 20a · Arena prototype]] · [[RunicGame — Development|All slices]] · [[Slice 22 · World rendering]] →

**Runnable result:** Walk across regions authored as scenes, down into a cave volume and up a cliff with activation-volume streaming

**Proves:** World cooking from region scenes, packages, activation streaming, region tools, marker nodes, GDScript locks

**Godot:** Region scenes, marker nodes and spawn areas cooked into cells; GDScript enabled in the editor with its locks; scripts and their parameters on marker nodes

### Packages

- [ ] **WORLD-3** · Activation · [RunicEngine#64](https://github.com/PedroVicente98/RunicEngine/issues/64) · not started
    - Activation: per-player asymmetric ellipsoid activation volumes, their union, prepare, commit and release hysteresis, load and unload requests per cell
    - **Done when:** Walking back and forth on an edge never thrashes loads; a cell far above or below the player stays unloaded until approached
    - **Needs:** [[Slice 11 · Spatial index|WORLD-2]]
- [ ] **ASSET-2** · Random-access packages and manifests with Zstandard decompression,… · [RunicEngine#59](https://github.com/PedroVicente98/RunicEngine/issues/59) · not started
    - Random-access packages and manifests with Zstandard decompression, client and server package selection, asynchronous reads on I/O threads for Runic::Streaming
    - **Done when:** Cells load from a package without stalling a tick or a frame
    - **Needs:** [[Slice 9 · First cooker proof|ASSET-1]]
- [ ] **STREAM-2** · Activation streaming: load and unload requests from WORLD-3’s activation volumes, packages read asynchronously through ASSET-2, cells applied at safe ticks within a per-tick budget, server and client content · no issue · not started
    - Activation streaming: load and unload requests from WORLD-3’s activation volumes, packages read asynchronously through ASSET-2, cells applied at safe ticks within a per-tick budget, server and client content
    - **Done when:** Walking across cells loads and unloads them without stalling a tick; a burst of cells spreads over several ticks within the budget; a re-cooked cell replaces its loaded version in a running server at a safe tick
    - **Needs:** [[Slice 11c · Cells in the simulation|STREAM-1]], WORLD-3, ASSET-2
- [ ] **COOK-3** · World cooking from scenes · [RunicEngine#60](https://github.com/PedroVicente98/RunicEngine/issues/60) · not started
    - World cooking from scenes: regions, sectors, sparse 3D cells, authored volumes, spawn areas, manifests, packages, Zstandard; client cell visual lists
    - **Done when:** Two region scenes and a cave volume cook into random-access packages
    - **Needs:** [[Slice 9 · First cooker proof|COOK-1]], [[Slice 11 · Spatial index|WORLD-2]]
- [ ] **GDT-7** · Marker nodes and world cooking from scenes · [RunicEngine#62](https://github.com/PedroVicente98/RunicEngine/issues/62) · not started
    - Marker nodes and world cooking from scenes: volume markers by category (trigger, blocking, rule area, presentation) with their authored IDs, RunicSpawnArea3D, RunicInteractable3D, RunicRoute3D, RunicCollider3D; incremental cooking of the touched cells; spawn-area preview of candidate points
    - **Done when:** A region scene with a cave volume and a spawn area cooks into cells; moving a rock re-cooks only its cells
    - **Needs:** [[Slice 9 · First cooker proof|GDT-4]], COOK-3, [[Slice 11d · Volumes and queries|WORLD-4]]
- [ ] **GDT-8** · Region tools · [RunicEngine#63](https://github.com/PedroVicente98/RunicEngine/issues/63) · not started
    - Region tools: World.tscn with RunicRegion3D proxies, New region from layout, read-only neighbor proxies with a border band, 64-bit region origins
    - **Done when:** Opening a 100 km² world loads only proxies; a region opens with its neighbors as proxies
    - **Needs:** GDT-7
- [ ] **GDT-14** · GDScript for editor tools · [RunicEngine#61](https://github.com/PedroVicente98/RunicEngine/issues/61) · not started
    - GDScript for editor tools: the module in the editor target, the export lock, the development-client check, Run-scene interception, script templates and the problems dock
    - **Done when:** A scripted node in a content scene fails export with a teaching message; an @tool script in Tools/ runs in the editor
    - **Needs:** GDT-7
- [ ] **GDT-17** · Scripts in the editor: the RunicScript resource and its import, a script property with the parameters the script declares on RunicInteractable3D and marker nodes, an inspector for those parameters, the New Lua action or condition assistant · no issue · not started
    - Scripts in the editor: the RunicScript resource and its import, a script property with the parameters the script declares on RunicInteractable3D and marker nodes, an inspector for those parameters, the New Lua action or condition assistant
    - **Done when:** A script assigned in the inspector cooks into a ScriptBinding component; the assistant writes a script that registers and opens in the IDE
    - **Needs:** GDT-7, [[Slice 20 · Data-driven content|GDT-10]], [[Slice 20 · Data-driven content|SCR-4]]

*Generated by `tools/sync_development.py` from the [[Vertical-slice roadmap]], the work packages and the GitHub issues. Change those, then run it again.*
