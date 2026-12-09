---
title: "RunicGame — Development"
tags:
  - "development"
created: "2026-11-03"
modified: "2026-12-09"
---

The development plan: the slices of the [[Vertical-slice roadmap]] and the packages of [[Modules, work packages and the implementation contract (Engine, Platform, Game)|Modules and work packages]], with their status from the GitHub issues of RunicEngine, RunicPlatform and RunicGame ([GitHub Project](https://github.com/users/PedroVicente98/projects/7)). A slice is small, ends in something runnable and testable, and is done when its packages are merged and its result passes. Each slice note lists its packages; [[Development overview]] shows them all on one page.

**Progress:** 0 of 107 slices done · 0 of 296 packages done (no issue 0 of 296) · 0 packages ready to start: none.

**Slices**

- [ ] [[Slice 0 · Build without Godot]] · 0/3 packages · Engine
- [ ] [[Slice 1 · Window and layers]] · 0/3 packages · Engine
- [ ] [[Slice 2 · Render device]] · 0/1 packages · Engine
- [ ] [[Slice 3 · Shaders]] · 0/1 packages · Engine
- [ ] [[Slice 4 · First lit scene]] · 0/1 packages · Engine
- [ ] [[Slice 5 · Debug drawing and the overlay]] · 0/3 packages · Engine
- [ ] [[Slice 6 · Fixed-step clock]] · 0/4 packages · Engine
- [ ] [[Slice 7 · ECS and world coordinates]] · 0/4 packages · Engine
- [ ] [[Slice 8 · Moving entities]] · 0/3 packages · Engine
- [ ] [[Slice 9 · Editor shell]] · 0/3 packages · Engine
- [ ] [[Slice 10 · Physics]] · 0/4 packages · Engine
- [ ] [[Slice 11 · Physics view]] · 0/2 packages · Engine
- [ ] [[Slice 12 · Import and first cook]] · 0/4 packages · Engine
- [ ] [[Slice 13 · Worker pool]] · 0/2 packages · Engine
- [ ] [[Slice 14 · Spatial index]] · 0/1 packages · Engine
- [ ] [[Slice 15 · Scenarios]] · 0/5 packages · Engine
- [ ] [[Slice 16 · Live inspection and editing]] · 0/7 packages · Engine
- [ ] [[Slice 17 · Editor essentials]] · 0/1 packages · Engine
- [ ] [[Slice 18 · Lighting and effects]] · 0/2 packages · Engine
- [ ] [[Slice 19 · 2D canvas, text and UI]] · 0/3 packages · Engine
- [ ] [[Slice 20 · World UI]] · 0/3 packages · Engine
- [ ] [[Slice 21 · Sound and music]] · 0/3 packages · Engine
- [ ] [[Slice 22 · Meshes and terrain]] · 0/1 packages · Engine
- [ ] [[Slice 23 · Animated characters]] · 0/6 packages · Engine
- [ ] [[Slice 24 · Cells in the simulation]] · 0/3 packages · Engine
- [ ] [[Slice 25 · Volumes and queries]] · 0/5 packages · Engine
- [ ] [[Slice 26 · Entity API]] · 0/1 packages · Engine
- [ ] [[Slice 27 · Lua scripting]] · 0/3 packages · Engine
- [ ] [[Slice 28 · Camera system]] · 0/2 packages · Engine
- [ ] [[Slice 29 · Play configurations and game modules]] · 0/2 packages · Engine
- [ ] [[Slice 30 · Transport and online interfaces]] · 0/6 packages · Engine
- [ ] [[Slice 31 · Replication and attach]] · 0/4 packages · Engine
- [ ] [[Slice 32 · Multiplayer play mode]] · 0/1 packages · Engine
- [ ] [[Slice 33 · Prediction]] · 0/4 packages · Engine
- [ ] [[Slice 34 · Prediction of other entities and rollback]] · 0/1 packages · Engine
- [ ] [[Slice 35 · Character state]] · 0/1 packages · Engine
- [ ] [[Slice 36 · Tag requirements]] · 0/1 packages · Engine
- [ ] [[Slice 37 · Ability toolkit]] · 0/2 packages · Engine
- [ ] [[Slice 38 · Ability waits]] · 0/1 packages · Engine
- [ ] [[Slice 39 · Statuses and effects]] · 0/3 packages · Engine
- [ ] [[Slice 40 · Effect definitions and cues]] · 0/3 packages · Engine
- [ ] [[Slice 41 · Defense primitives]] · 0/2 packages · Engine
- [ ] [[Slice 42 · Control and threat]] · 0/2 packages · Engine
- [ ] [[Slice 43 · Data-driven content]] · 0/5 packages · Engine
- [ ] [[Slice 44 · Data assets and tools]] · 0/1 packages · Engine
- [ ] [[Slice 45 · World partitions]] · 0/8 packages · Engine
- [ ] [[Slice 46 · Data layers]] · 0/1 packages · Engine
- [ ] [[Slice 47 · Streamed world on screen]] · 0/3 packages · Engine
- [ ] [[Slice 48 · PCG and the override layer]] · 0/3 packages · Engine
- [ ] [[Slice 49 · Interest]] · 0/4 packages · Engine
- [ ] [[Slice 50 · Night on screen]] · 0/3 packages · Engine
- [ ] [[Slice 51 · Service foundation and the plugin]] · 0/5 packages · Engine, Platform
- [ ] [[Slice 52 · Accounts]] · 0/3 packages · Engine, Platform
- [ ] [[Slice 52a · Platform area and Control API]] · 0/2 packages · Engine, Platform
- [ ] [[Slice 53 · Persistence]] · 0/2 packages · Engine, Platform
- [ ] [[Slice 54 · Content delivery]] · 0/3 packages · Engine, Platform
- [ ] [[Slice 55 · Scripted sequences]] · 0/3 packages · Engine
- [ ] [[Slice 56 · Cutscene shots]] · 0/2 packages · Engine
- [ ] [[Slice 57 · Quests]] · 0/5 packages · Engine, Platform
- [ ] [[Slice 58 · Navigation and spawning]] · 0/3 packages · Engine
- [ ] [[Slice 59 · AI brains]] · 0/2 packages · Engine
- [ ] [[Slice 60 · AI editor]] · 0/2 packages · Engine
- [ ] [[Slice 61 · AI state layer]] · 0/1 packages · Engine
- [ ] [[Slice 62 · Smart-object slots]] · 0/2 packages · Engine
- [ ] [[Slice 63 · Perception at night]] · 0/2 packages · Engine
- [ ] [[Slice 64 · Reactive combat]] · 0/2 packages · Engine
- [ ] [[Slice 65 · Multiple simulations]] · 0/7 packages · Engine, Platform
- [ ] [[Slice 65a · Parts by load]] · 0/2 packages · Platform
- [ ] [[Slice 66 · Play configurations across simulations]] · 0/1 packages · Engine
- [ ] [[Slice 67 · Cross-border combat]] · 0/4 packages · Engine
- [ ] [[Slice 68 · Battle scale]] · 0/5 packages · Engine
- [ ] [[Slice 68a · Dynamic channels]] · 0/2 packages · Engine, Platform
- [ ] [[Slice 69 · Operations]] · 0/8 packages · Engine, Platform
- [ ] [[Slice 69a · Nakama and session fleets]] · 0/2 packages · Platform
- [ ] [[Slice 69b · Integrity]] · 0/2 packages · Engine, Platform
- [ ] [[Slice 70 · Water bodies]] · 0/4 packages · Engine
- [ ] [[Slice 71 · Floating and swimming]] · 0/2 packages · Engine
- [ ] [[Slice 72 · Ships, wind and currents]] · 0/4 packages · Engine
- [ ] [[Slice 73 · Water and currents on screen]] · 0/3 packages · Engine
- [ ] [[Slice 74 · Ships across borders]] · 0/1 packages · Engine
- [ ] [[Slice 75 · Tides, waves and weather]] · 0/3 packages · Engine, Platform
- [ ] [[Slice 76 · Living world]] · 0/2 packages · Engine
- [ ] [[Slice 77+ · Expansion]] · 0/27 packages · All
- [ ] [[Slice G1 · RunicGame on the Engine]] · 0/1 packages · Game
- [ ] [[Slice G2 · RunicGame as a project]] · 0/1 packages · Game
- [ ] [[Slice G3 · RunicGame's movement and prediction]] · 0/1 packages · Game
- [ ] [[Slice G4 · Character attributes]] · 0/1 packages · Game
- [ ] [[Slice G5 · First skills and relations]] · 0/2 packages · Game
- [ ] [[Slice G6 · Damage types and conditions]] · 0/1 packages · Game
- [ ] [[Slice G7 · Defense]] · 0/1 packages · Game
- [ ] [[Slice G8 · Combat prototype]] · 0/2 packages · Game
- [ ] [[Slice G9 · Skills, items and effects as data]] · 0/1 packages · Game
- [ ] [[Slice G10 · Arena prototype]] · 0/1 packages · Game
- [ ] [[Slice G11 · Camera rules]] · 0/1 packages · Game
- [ ] [[Slice G12 · First world UI]] · 0/1 packages · Game
- [ ] [[Slice G13 · Soundtrack and audio content]] · 0/1 packages · Game
- [ ] [[Slice G14 · Visibility rules]] · 0/1 packages · Game
- [ ] [[Slice G15 · Characters, inventory and loot]] · 0/3 packages · Game
- [ ] [[Slice G16 · First encounter]] · 0/1 packages · Game
- [ ] [[Slice G17 · First quests]] · 0/2 packages · Game
- [ ] [[Slice G18 · Mob profiles]] · 0/1 packages · Game
- [ ] [[Slice G19 · Exploration prototype]] · 0/5 packages · Platform, Game
- [ ] [[Slice G20 · Ambient reactions]] · 0/1 packages · Game
- [ ] [[Slice G21 · Ships and naval rules]] · 0/1 packages · Game
- [ ] [[Slice G22 · Weather and world events]] · 0/1 packages · Game
- [ ] [[Slice G23 · World routines]] · 0/1 packages · Game
- [ ] [[Slice G24 · Services in operation]] · 0/1 packages · Game

*Generated by `tools/sync_development.py`: a package is done when its issue is closed, a slice when its issue is closed. Close the issues on GitHub, then run the script again.*
