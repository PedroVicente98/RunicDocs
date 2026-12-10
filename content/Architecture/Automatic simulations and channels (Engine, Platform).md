---
title: "Automatic simulations and channels (Engine, Platform)"
tags:
  - "architecture"
  - "repo/engine"
  - "repo/platform"
source: "RunicEngine — Technical Architecture"
created: "2026-12-09"
modified: "2026-12-10"
---

Nobody draws a server map. The developer declares each world's shape and a few hints; the coordinator splits and merges the world into parts by load, without cutting indivisible volumes, and the Engine does the handoff. When a region gets crowded, it gets channels: copies of the region opened and closed by load. Decided on 8 and 9 December 2026. The world partition (regions, sectors, cells) stays content, never a server: who owns which cells is an operational decision ([[World space coordinates, cells and activation (Engine)]], [[Networking replication, interest and handoff (Engine)#Simulations, handoff and ghosts|Simulations, handoff and ghosts]]). What changed from v4 is that dynamic splitting is the default, replacing "one region per pod" with authority partitions only for busy areas.

```mermaid
flowchart LR
  DEV["Developer: worlds block in the .runicproject,<br/>indivisible volumes in the editor"] --> COOK["Cooker: world manifest<br/>(cells, fixed cost, neighbors, indivisible groups)"]
  COOK --> CO["Coordinator: PartitionPlanner"]
  CO -- "start or stop simulations" --> AL["Allocator: Agones or local processes"]
  AL --> SIM["Simulations"]
  SIM -- "load per cell, every few seconds" --> CO
  CO -- "assignments with an epoch" --> SIM
  SIM <-- "handoff through links" --> SIM
  CO --> DIR["Directory: where each client connects"]
```

### What the developer writes

The worlds block of the .runicproject ([[Scenes, prefabs and the project file (Engine)#The project file|The project file]]) and the indivisible volumes already drawn in the editor: a castle, an island, a docked ship. Nothing else: no server list and no map of regions to machines.

### What the Engine does

* **The world manifest.** The Cooker writes, per world: the cells, each cell's fixed cost (collision, navigation, spawns, volumes), its neighbors, the indivisible groups and the instance entrances.
* **Load reports.** Every simulation reports load per cell every few seconds (players, entities, tick time per domain) through the CoordinatorLink.
* **Assignments.** On a new assignment, which carries an epoch, the simulation loads the cells, hands entities off through the links and drops what is no longer its own, all at the TickBoundary.
* **Without the Platform** the same Engine path runs from a fixed split read from configuration, for tests and simple servers ([[Online interfaces, game shapes and services (Engine, Platform)#Without the Platform|Without the Platform]]).

### What the Platform does

* **Initial parts.** The coordinator reads the manifest and creates the initial parts. An empty world fits in one simulation.
* **Split, merge and move.** It splits a hot part along a cell border that cuts no indivisible group, merges cold neighboring parts and moves a part to another machine by handoff. Hysteresis and per-machine limits stop it from splitting and merging all the time.
* **Interaction first.** It keeps interacting players together: a border runs where there is least interaction, and players are never spread round-robin.
* **Allocation.** The allocator requests the simulations: Agones on the cluster, RunicServer processes on the developer's machine, through one Driver interface. The directory and the tickets follow every change.
* **Session fleets.** The matchmaker forms the group, the allocator hands over a ready simulation and the players receive tickets; at the end, the simulation returns to the fleet.
* **The PartitionPlanner** inside the coordinator holds the split and merge logic. It is testable on its own, with recorded manifests and loads (PPLN-1, slice 65a), and the same coordinator opens a crowded region's channels (PCHN-1, slice 68a).

**An example.** Part A passes its player target; the coordinator splits it along a cell border that leaves the castle whole in A2. Parts B and C don't change.

```mermaid
flowchart LR
  subgraph Before
    A["Part A: 340 players, castle inside"]
    B1["Part B"]
    C1["Part C"]
  end
  subgraph After
    A1["Part A1: 170 players"]
    A2["Part A2: 170 players, castle whole"]
    B2["Part B (unchanged)"]
    C2["Part C (unchanged)"]
  end
  A -- "split along a cell border" --> A1
  A --> A2
```

### Channels per region

Decided on 9 December 2026, and made each game's choice on 10 December. A channel is a copy of one region, with its own players and its own parts. Channels are a Platform mechanism that a game sets up per world; what every game needs is the parts by load above, and channels sit on top of them. How RunicGame would use them is an idea of the Vision, a work in progress ([[Open world#Crowded regions and channels|Open world]]).

```mermaid
flowchart LR
  subgraph R["Region in dynamic mode"]
    C1["Channel 1: above cost X"]
    C2["Channel 2: new, lighter"]
  end
  F["A fight and everyone linked to it"] --- C1
  C1 -- "movable players, by the game's policy, with a notice" --> C2
  P["Manual switch, if the game allows it"] --> C2
```

* **Three modes, set per world by the game:** no channels, so a region is never copied and only its parts split by load; a fixed number of channels per region; or dynamic channels, opened above cost X and closed when empty.
* **A channel belongs to the region, never to a server.** Each region counts its own channels, and inside each channel the parts keep splitting by load.
* **Who moves is the game's policy.** The simulation reports each player's links: taking part in a fight, or a visible link to someone who does, through the relations a game setting names (a friend, a guild member, the party, the party of a guild member, someone interacting with them and proximity are the Engine's defaults). The coordinator moves only the players the policy calls movable, with a notice to their client, and can force the move at a limit.
* **Switching by hand is an option.** The directory lists each region's channels; the game decides whether its client shows the list and with what limits.
* **When a fight passes a simulation's limit,** the game's overload policy decides what happens: everyone not linked to the fight moves to another channel, the channel's tick slows like EVE Online's time dilation (SIM-15), new entries are refused, or a mix of these (PCHN-1 with SIM-15, slice 68a).
* **The numbers are data.** Cost X, the fixed count, the forced-move limit and the lowest dilation rate live in settings, with placeholder values until the tests.
* **Realms,** whole copies of a world, fit the same model: each copy is a world in the directory, with its own mesh and coordinator.
* **A game's own questions,** such as RunicGame's channel hopping to hunt a rare spawn, are decided by the game; RunicGame's are in the Vision ([[Recorded decisions and next steps#Being defined (Open)|Being defined]]).

### Two meanings of "dynamic"

In the realm-sharding article of gameng.io (28 April 2026), dynamic sharding creates copies of one zone, and players in one copy don't see those in another. Runic's parts are the other meaning: borders between parts move with load, and everyone stays in the same world. Runic does both: parts by load inside each channel, and channels per region when it is crowded.

| In the article | In Runic | Status |
| :---- | :---- | :---- |
| Three layers: gateway, simulation, persistence | The client connects directly to its simulation with a ticket; the simulations are the parts; persistence is the services with an outbox, never holding the tick | The same, without the gateway: direct connection ([[Online interfaces, game shapes and services (Engine, Platform)#Direct connection and gateways|Direct connection]]) |
| Each entity has one authoritative server | Each cell has one owner, with an epoch on assignments | The same |
| Handoff with ghosts and a preloaded destination | Links between neighbors, ghosts and candidate connections near the border | The same |
| Dynamic sharding: copies of a zone, as in World of Warcraft | Channels per region, in the mode a game sets (none, fixed or dynamic) | Decided |
| Deng and Lau's heat diffusion (2014) | The load of hot channels flows into lighter ones | Decided |
| EVE Online's time dilation | The last resort when a fight itself passes the limit | Decided |
| Cells whose authority migrates, as in SpatialOS | Parts by load | The same |

### References

SpatialOS allocated workers dynamically, following the simulation's load. coherence splits a large world between several simulators, which it calls spatial load balancing. Unreal's experimental multi-server plugin only routes RPCs between servers and leaves the topology to each project. Runic wants the promise of SpatialOS inside its own Engine and Platform. Photon reaches the same conclusion: a fixed realm or a fluid world is a design choice on top of one architecture.
