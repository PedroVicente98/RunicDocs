---
title: "Slice 77+ · Expansion"
aliases:
  - "Slice 77+"
tags:
  - "development"
  - "slice"
  - "progress/not-started"
  - "phase/k"
slice: "77+"
status: "Not started"
owners: "All"
phase: "K"
issue: "https://github.com/PedroVicente98/RunicEngine/issues/190"
created: "2026-12-09"
modified: "2026-12-26"
---

**Slice:** 77+ · **Phase:** [[Vertical-slice roadmap#Phase K · Expansion (77+)|K · Expansion (77+)]] · **Status:** Not started · **Packages done:** 0 of 28 · **Owners:** All · **Issue:** [RunicEngine#190](https://github.com/PedroVicente98/RunicEngine/issues/190)

← [[Slice 76 · Living world]] · [[RunicGame — Development|All slices]] · [[Slice G1 · RunicGame on the Engine]] →

**Runnable result:** Housing, economy, instances, the shop island, the sky world and world transitions, busy-area partitions, crafting, labor and professions, exploration XP, castles, collections, rankings, flight, aerial combat and climbing, launch phases; the production look on the Runic renderer, with Godot's shader baker and lightmapper rewritten when needed; macOS on Metal and Windows on Direct3D 12; ray-traced GI; the edge layer with relays against DDoS, re-evaluated before launch; the Launcher template and the Examples project

**Proves:** The same boundaries, reused

**Was (v4 number):** 44+

**Kind:** Expansion

### Packages

- [ ] **DSIM-5** · Authority partitions inside one region · [RunicEngine#137](https://github.com/PedroVicente98/RunicEngine/issues/137) · not started
    - Authority partitions inside one region (busy areas such as a city) that never cut an indivisible volume (an island, a castle, a docked ship)
    - **Done when:** Two simulations share a city, each entity has one owner, and no indivisible volume is split
    - **Needs:** [[Slice 65 · Multiple simulations|DSIM-3]]
- [ ] **NAV-2** · Flight navigation · [RunicEngine#141](https://github.com/PedroVicente98/RunicEngine/issues/141) · not started
    - Flight navigation: 3D paths through free space over the sparse cells for flying actors, respecting volumes and altitude ceilings
    - **Done when:** A flying NPC reaches a target behind an obstacle without entering a forbidden volume
    - **Needs:** [[Slice 58 · Navigation and spawning|NAV-1]], [[Slice 14 · Spatial index|WORLD-2]]
- [ ] **NET-8** · World transitions · [RunicEngine#142](https://github.com/PedroVicente98/RunicEngine/issues/142) · not started
    - World transitions: the session leaves one world’s simulation after a checkpoint and joins another world’s simulation with a new connect ticket; no handoff or ghosts across worlds
    - **Done when:** A character moves between two worlds with its checkpointed state, and the old simulation keeps no copy
    - **Needs:** [[Slice 30 · Transport and online interfaces|NET-1]], [[Slice 52 · Accounts|SIM-5]], [[Slice 52 · Accounts|PCS-1]]
- [ ] **REN-12** · Production look on the Runic renderer · [RunicEngine#265](https://github.com/PedroVicente98/RunicEngine/issues/265) · not started
    - Production look on the Runic renderer: the Game's materials, terrain look, water shading, VFX and decals fed by RenderData (the decals and particles themselves are ported in REN-6); Godot's shader baker and lightmapper rewritten when needed; Game render features as materials and presenter hooks
    - **Done when:** Defined when a substantial game slice justifies it
    - **Needs:** [[Slice 22 · Meshes and terrain|REN-8]]
- [ ] **REN-13** · More platforms · [RunicEngine#266](https://github.com/PedroVicente98/RunicEngine/issues/266) · not started
    - More platforms: macOS on Metal and Windows on Direct3D 12, from Godot's drivers
    - **Done when:** Defined when the platforms are planned
    - **Needs:** [[Slice 2 · Render device|REN-1]]
- [ ] **REN-18** · Ray-traced GI as an optional Ultra setting, on the device's ray tracing ported in REN-6 · no issue · not started
    - Ray-traced GI as an optional Ultra setting, on the device's ray tracing ported in REN-6
    - **Done when:** Defined when it is planned
    - **Needs:** [[Slice 47a · Graphics beyond Godot|REN-15]]
- [ ] **CORE-7** · RenderData effect kinds · [RunicEngine#136](https://github.com/PedroVicente98/RunicEngine/issues/136) · not started
    - RenderData effect kinds: particles, decals, trails
    - **Done when:** Defined when the production look is planned
    - **Needs:** [[Slice 5 · Debug drawing and the overlay|CORE-3]]
- [ ] **COOK-8** · Incremental cooking at scale · [RunicEngine#135](https://github.com/PedroVicente98/RunicEngine/issues/135) · not started
    - Incremental cooking at scale
    - **Done when:** Only changed inputs cook again across a continent
    - **Needs:** [[Slice 45 · World partitions|COOK-3]]
- [ ] **GPL-7** · Flight and climbing movement modes · [RunicEngine#140](https://github.com/PedroVicente98/RunicEngine/issues/140) · not started
    - Flight and climbing movement modes: flight, glide and climbing as separate modes, the modes each mount or vehicle can use set by data, flying vehicles, climbing mounts; mode permission through restrictions and Game rules
    - **Done when:** A Game rule that forbids flight hands over to gliding; a restriction blocks both; a mount climbs a marked wall
    - **Needs:** [[Slice 33 · Prediction|GPL-1]], [[Slice 41 · Defense primitives|GPL-3]], [[Slice 14 · Spatial index|WORLD-2]], [[Slice 72 · Ships, wind and currents|ENV-2]]
- [ ] **PBB-3** · One-transaction transfers that move ledger items and wallet currency… · [RunicPlatform#24](https://github.com/PedroVicente98/RunicPlatform/issues/24) · not started
    - One-transaction transfers that move ledger items and wallet currency together; mechanisms only
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice 53 · Persistence|PBB-1]], [[Slice G19 · Exploration prototype|PBB-2]]
- [ ] **PCS-5** · Chat and party groups · [RunicPlatform#26](https://github.com/PedroVicente98/RunicPlatform/issues/26) · not started
    - Chat and party groups
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice 57 · Quests|PSDK-3]]
- [ ] **PCS-6** · Admission · [RunicPlatform#27](https://github.com/PedroVicente98/RunicPlatform/issues/27) · not started
    - Admission: per-world capacity limits, login queue and cohort waves for the launch phases
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice 52 · Accounts|PCS-1]]
- [ ] **GSH-7** · Context kits · [RunicGame#32](https://github.com/PedroVicente98/RunicGame/issues/32) · not started
    - Context kits: mount and aerial skill trees per named class with their own points; mount, glider and wing kit swaps and modifications; flight zones and the altitude ceiling as movement-mode permissions
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice G10 · Arena prototype|GSH-6]], GPL-7
- [ ] **GSVC-4** · Economy, trade, the global auction house, guild, mail and housing services · [RunicGame#36](https://github.com/PedroVicente98/RunicGame/issues/36) · not started
    - Economy, trade, the global auction house, guild, mail and housing services
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice G19 · Exploration prototype|PBB-2]], PBB-3
- [ ] **GSVC-6** · Account-wide collections · [RunicGame#37](https://github.com/PedroVicente98/RunicGame/issues/37) · not started
    - Account-wide collections: transmog wardrobe, mounts, pets
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice G15 · Characters, inventory and loot|GSVC-1]]
- [ ] **GSVC-7** · Labor: spending and regeneration · [RunicGame#38](https://github.com/PedroVicente98/RunicGame/issues/38) · not started
    - Labor: spending and regeneration, offline regeneration for subscribers checked through entitlements
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice G15 · Characters, inventory and loot|GSVC-1]], [[Slice 52 · Accounts|PCS-1]]
- [ ] **GSVC-8** · Rankings service · [RunicGame#39](https://github.com/PedroVicente98/RunicGame/issues/39) · not started
    - Rankings service: region-boss contribution, PvP honor and ranking
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice 57 · Quests|PSDK-3]]
- [ ] **GSVC-10** · Exploration XP, the exploration shop and profession proficiency in the… · [RunicGame#35](https://github.com/PedroVicente98/RunicGame/issues/35) · not started
    - Exploration XP, the exploration shop and profession proficiency in the Character service
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice G15 · Characters, inventory and loot|GSVC-1]]
- [ ] **GSRV-7** · Gathering, crafting, farming and trade-pack production · [RunicGame#33](https://github.com/PedroVicente98/RunicGame/issues/33) · not started
    - Gathering, crafting, farming and trade-pack production
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice G15 · Characters, inventory and loot|GSVC-2]], GSVC-7
- [ ] **GSRV-8** · Castles (neutral continent only): one per region in a designated zone · [RunicGame#34](https://github.com/PedroVicente98/RunicGame/issues/34) · not started
    - Castles (neutral continent only): one per region in a designated zone, built by the ruling guild, fixed once placed, an indivisible volume
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** GSVC-4, [[Slice 14 · Spatial index|WORLD-2]]
- [ ] **NET-10** · Occlusion-aware interest against wallhacks · [RunicEngine#194](https://github.com/PedroVicente98/RunicEngine/issues/194) · not started
    - Occlusion-aware interest: a hostile player is sent only when it could become visible to the client soon (precomputed visibility per cell plus a short margin), so wallhacks have nothing to draw.
    - **Done when:** Defined when PvP measurements show wallhack ESP is a real problem
    - **Needs:** [[Slice 49 · Interest|NET-4]]
- [ ] **PINF-3** · Edge and DDoS protection, re-evaluated before launch · [RunicPlatform#34](https://github.com/PedroVicente98/RunicPlatform/issues/34) · not started
    - Edge and DDoS protection, re-evaluated before launch: the directory can hand out an edge's address (a filtering provider, an anycast accelerator or own relays) instead of a simulation's; login, website and APIs behind a CDN with rate limits; a kernel-level filter (eBPF or XDP) that drops non-handshake packets at scale; the same edge carries relay routing for latency; a flooded node is handled as a lost node
    - **Done when:** Defined when the launch plan is made; provider to be chosen
    - **Needs:** [[Slice 69 · Operations|PINF-2]]
- [ ] **GSRV-9** · Reports with evidence and in-world sanctions · [RunicGame#43](https://github.com/PedroVicente98/RunicGame/issues/43) · not started
    - Reports and in-world sanctions: a report command that attaches the last 60 seconds (example) of facts and positions around the reported player; mute, trade lock and kick enforced in the simulation from moderation decisions.
    - **Done when:** A report reaches the moderation service with its evidence, and a trade lock stops a trade at once
    - **Needs:** GSVC-12, [[Slice 52 · Accounts|PBND-1]]
- [ ] **GSVC-12** · Moderation service · [RunicGame#42](https://github.com/PedroVicente98/RunicGame/issues/42) · not started
    - Moderation service: a review queue fed by reports and the scoring service; reports weighted by the reporter's history; a sanction ladder (warning, mute, trade lock, temporary ban, permanent ban; bots and real-money trading go straight to a ban); appeals; ban waves; an audit log of every GM action.
    - **Done when:** Defined when the launch plan is made
    - **Needs:** [[Slice 51 · Service foundation and the plugin|PSDK-2]], [[Slice G24 · Services in operation|GSVC-11]]
- [ ] **GAME-2** · Client anti-cheat integration · [RunicGame#44](https://github.com/PedroVicente98/RunicGame/issues/44) · not started
    - Client anti-cheat: Easy Anti-Cheat through Epic Online Services in RunicGameClient, with its server counterpart in RunicGameServer over the Engine integrity channel (NET-9). Kernel driver on Windows; user mode only on Linux and Steam Deck. RunicGameServer stays headless.
    - **Done when:** Defined when the launch plan is made; a client that fails the provider's checks is disconnected
    - **Needs:** [[Slice 30 · Transport and online interfaces|NET-9]]
- [ ] **GAME-3** · Signed releases, launcher and file integrity · [RunicGame#45](https://github.com/PedroVicente98/RunicGame/issues/45) · not started
    - Signed releases and the launcher: builds and patch manifests signed with an offline key that never touches CI; the launcher verifies signatures before running anything and repairs changed files; the client does not connect after a failed integrity check (there is no mod support, so any change is tampering or damage); Windows code signing. Player soundtrack files live outside the checked files.
    - **Done when:** A changed byte in an installed file is repaired by the launcher, and an unsigned patch is refused
    - **Needs:** [[Slice 45 · World partitions|ASSET-2]], [[Slice 47 · Streamed world on screen|COOK-4]]
- [ ] **SCR-6** · Script ECS views · [RunicEngine#247](https://github.com/PedroVicente98/RunicEngine/issues/247) · not started
    - Script ECS views: components declared from Lua (typed data fields, storage chosen by ECS-2 from the declared usage), observers on add, set and remove, low-rate script systems with an interval, a time budget and a warning on large matches; predicted script hooks on the client if the open question allows them
    - **Done when:** Defined when the expansion slices are planned
    - **Needs:** [[Slice 57 · Quests|SCR-5]], [[Slice 7 · ECS and world coordinates|ECS-2]]
- [ ] **EDT-29** · The Examples project and the Launcher template · [RunicEngine#302](https://github.com/PedroVicente98/RunicEngine/issues/302) · not started
    - The Examples project and the Launcher template in the Engine's distribution: the test project's content turned into examples, and a Launcher template with login and patch
    - **Done when:** Defined when the Engine's distribution is planned
    - **Needs:** [[Slice 15 · Scenarios|BUILD-3]]

*Generated by `tools/sync_development.py` from the [[Vertical-slice roadmap]], the work packages and the GitHub issues. Change those, then run it again.*
