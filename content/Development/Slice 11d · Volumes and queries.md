---
title: "Slice 11d · Volumes and queries"
aliases:
  - "Slice 11d"
tags:
  - "development"
  - "slice"
  - "progress/not-started"
slice: "11d"
status: "Not started"
owners: "Engine"
created: "2026-12-01"
modified: "2026-12-01"
---

**Slice:** 11d · **Status:** Not started · **Packages done:** 0 of 5 · **Owners:** Engine

← [[Slice 11c · Cells in the simulation]] · [[RunicGame — Development|All slices]] · [[Slice 11e · Lua scripting]] →

**Runnable result:** A capsule walks into a trigger volume and its entry and exit facts fire; a blocking volume stops it; a sensor on a moving platform reports its riders; rays and shape casts hit bodies and characters; the World dock lists volumes and who is inside them

**Proves:** Volume categories and authored IDs, volume bodies and volume facts, the runtime spatial index, gameplay queries, characters seen by sensors

**Godot:** Volumes drawn by category; queries visualized

### Packages

- [ ] **WORLD-4** · Volume categories and authored IDs: each volume kind belongs to a category that decides what the Engine does with it and which marker the editor shows (trigger, blocking, rule area, spawn area, presentation; the Game names its kinds inside each), and each placed volume has a stable authored ID (a Core plain ID the Cooker derives from its content name) that data and scripts refer to; entries and exits answered for a point moving between two positions · no issue · not started
    - Volume categories and authored IDs: each volume kind belongs to a category that decides what the Engine does with it and which marker the editor shows (trigger, blocking, rule area, spawn area, presentation; the Game names its kinds inside each), and each placed volume has a stable authored ID (a Core plain ID the Cooker derives from its content name) that data and scripts refer to; entries and exits answered for a point moving between two positions
    - **Done when:** A point moving through a trigger volume enters and leaves it exactly once each; a volume is found by its authored ID; two volumes with one ID fail to load
    - **Needs:** [[Slice 11 · Spatial index|WORLD-2]]
- [ ] **SIM-12** · The runtime spatial index of entities: the simulation keeps World’s spatial index of its entities, updated from their WorldTransform after movement on the worker pool, with the entities that moved this tick; targeting, hit detection, interest, perception and volume membership query it · no issue · not started
    - The runtime spatial index of entities: the simulation keeps World’s spatial index of its entities, updated from their WorldTransform after movement on the worker pool, with the entities that moved this tick; targeting, hit detection, interest, perception and volume membership query it
    - **Done when:** Query results match brute force after a thousand entities move; the update’s cost per tick is in the metrics registry
    - **Needs:** [[Slice 10 · Worker pool|SIM-3]], [[Slice 11 · Spatial index|WORLD-2]]
- [ ] **PHYS-5** · Gameplay queries · [RunicEngine#44](https://github.com/PedroVicente98/RunicEngine/issues/44) · not started
    - Gameplay queries: ray, shape cast, overlap, per-worker query queues
    - **Done when:** Results are identical for a fixed scene with any worker count
    - **Needs:** [[Slice 7 · Physics|PHYS-1]], [[Slice 10 · Worker pool|SIM-3]]
- [ ] **PHYS-6** · Characters visible to sensors and queries: each CharacterVirtual gets an inner body (or Jolt’s equivalent) in the character layer, so sensors report characters and queries hit them · no issue · not started
    - Characters visible to sensors and queries: each CharacterVirtual gets an inner body (or Jolt’s equivalent) in the character layer, so sensors report characters and queries hit them
    - **Done when:** A sensor reports a character entering it; a ray hits a character
    - **Needs:** [[Slice 7 · Physics|PHYS-2]]
- [ ] **SIM-11** · Volume bodies and volume facts: World’s blocking volumes become static bodies and its moving volumes sensor bodies that follow their entities; VolumeEntered and VolumeExited facts for every trigger, from the runtime spatial index for static triggers and from sensor overlaps for moving ones; removing a volume removes its body at the next barrier; a volume that follows an entity travels with it as the entity’s component · no issue · not started
    - Volume bodies and volume facts: World’s blocking volumes become static bodies and its moving volumes sensor bodies that follow their entities; VolumeEntered and VolumeExited facts for every trigger, from the runtime spatial index for static triggers and from sensor overlaps for moving ones; removing a volume removes its body at the next barrier; a volume that follows an entity travels with it as the entity’s component
    - **Done when:** A blocking volume stops the walking capsule; a capsule entering and leaving a trigger emits one VolumeEntered and one VolumeExited; a sensor on a moving platform moves with it and reports its riders
    - **Needs:** [[Slice 7 · Physics|SIM-8]], SIM-12, WORLD-4, PHYS-6

*Generated by `tools/sync_development.py` from the [[Vertical-slice roadmap]], the work packages and the GitHub issues. Change those, then run it again.*
