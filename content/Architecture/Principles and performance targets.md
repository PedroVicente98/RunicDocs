---
title: "Principles and performance targets"
tags:
  - "architecture"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-09"
---

The C++ simulation is the single authority for the world, and every other choice in this document serves two goals: hold a 500-player battle in one region, and never block the 30 Hz tick.

### Non-negotiable principles

1. The C++ simulation is authoritative for everything happening in the world. Clients send intentions; they never decide position, hits, damage, loot or quest completion.

2. The simulation runs headless and never depends on rendering, UI or tools.

3. The engine provides mechanisms; the game provides data and rules. Anything game-specific lives in RunicGame as data or as registered C++ behaviors.

4. Data first: skills, items, effects, AI, light values and balance are data with stable namespaced IDs and versioned schemas, reloadable without recompiling.

5. Nothing blocks the tick: network, service and database work is queued and applied at defined points.

6. Spatial partitions are indexes, not servers. Which process owns what is a separate, explicit assignment.

7. Every feature is built as a vertical slice first, generalized second, hardened third.

8. Performance is measured, not assumed: every clock domain and major system reports its cost per tick.

9. Presentation and tools never run a game rule: the renderer, UI, audio and the editor read extracted data and send commands, and the server never links them. Since 9 December 2026 the Engine is standalone; Godot's code lives only inside presentation modules, rewritten in Runic types, behind each module's Source/Boundary/ and using Runic::Math ([[Godot-derived code (Engine)]]).

10. Quality before speed; tools before content. The Engine, its APIs and its development tools (inspectors, live editing, scripting, metrics) come first, and game slices exercise them until they are solid, because iterating on the game is the slowest part of the work. Development time never buys a shortcut in quality; adding slices is acceptable.

11. Fix it when you find it. A conflict, a gap or a missing prerequisite found at any moment is fixed before the work continues, so nothing is left to break later.

12. The Engine runs any online game on its own; the Platform puts a game at scale. What a two-player co-op on a local network needs is Engine; what only makes sense with a database, a cluster or many machines is Platform; a rule of one game belongs to its project. The Engine defines the interfaces of everything a game uses, online included, and the Platform is one implementation of them (decided 9 December 2026; see [[Engine, Platform and the game project (Engine, Platform, Game)#Where each thing lives|Where each thing lives]]).

13. Third-party libraries are used as released: pinned, never modified, integrated through their own interfaces. Only Godot's code is copied and rewritten, with credit (decided 5 December 2026).

14. Names say what they hold, and whatever crosses threads says so in its name ([[Concurrency and names (Engine)]]).

15. No globals and no nodes: objects own their registries and settings, every setting file is JSON with a schema, and nothing reads configuration from environment variables.

### Targets

| Target | Value |
| :---- | :---- |
| Players per world | Up to 5,000 concurrent |
| Battle that must feel perfect | 100 vs 100 in one region |
| Largest battle that must still work | 500 players in one region, with graceful degradation |
| Combat and physics rate | 30 Hz |
| Scheduler master clock | 60 Hz |
| World coordinates | 64-bit doubles with a real Y axis; 1 cm minimum unit |
| First world size | 51.2 × 51.2 km per map (about 2,621 km²), with about 600 km² of land as a baseline (see [[Open world]]); underground spaces and floating islands live inside the main world, and the Game’s sky world matches its size |
| Expansion | New continents and regions added to a live world by patch and streamed in seamlessly |
| Engine ceiling | Continent-scale worlds for other teams without architectural change |

### Planning budgets

| Budget | Planning value | Why |
| :---- | :---- | :---- |
| Simulation work per 30 Hz tick | ≤ 25 ms of the 33 ms window at p99 | Headroom for spikes and I/O |
| Download per player in a 500-player battle | ≈ 50 KB/s | Fits any broadband connection |
| Upload per simulation in a 500-player battle | ≈ 25 MB/s | Fits a standard server network card |
| Input to visible action | Immediate on the client; server confirmation within one round trip | Combat feels responsive at any ping |
