---
title: "Platform and operations"
tags:
  - "architecture"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-09"
---

The Platform puts a game at scale: the services every MMORPG needs, SDKs for building more, and the infrastructure on which the coordinator creates, splits and merges simulations by load; game-specific services live in the game's project on that SDK. Its mechanisms (accounts and tickets, the directory, the spatial coordinator with its parts and channels, session fleets, ledgers and wallets, time-boxed directives, admission) serve any large-scale online simulation or program, games being one use (decided 1 December 2026); the game words in these notes, such as players and characters, are examples of sessions and participants. Since 9 December 2026 the Platform includes no Engine header: the Engine reaches it through its RunicPlatform plugin, and the transport, tickets and links between simulations moved into the Engine ([[Engine, Platform and the game project (Engine, Platform, Game)]]).

### Services

| Service | Owner | Owns |
| :---- | :---- | :---- |
| Auth and accounts | Platform | Login, entitlements (early access, subscription, free), connect tickets issued in the Engine's ticket format |
| Directory | Platform | Where each client connects: the simulation that owns the part where the player stands, in the player's channel; the channel list of each region |
| Coordinator | Platform | Parts per world and channel from the world manifest, the PartitionPlanner (split, merge and move by load and interaction), channels per crowded region, handoff candidates, drains, placement by load, memory and inter-simulation traffic, through the allocator ([[Automatic simulations and channels (Engine, Platform)]]) |
| Allocator | Platform | Simulations from Agones on a cluster or RunicServer processes on a developer's machine, through one Driver interface |
| Session fleets | Platform | Dungeons, raids, naval raids, the shop island and matches from fleets through the allocator (PCS-4) |
| Nakama (plugin) | Platform | Matchmaking and social services (groups, chat); its matchmaker requests simulations through Runic's FleetManager over the allocator, and its login is the Platform's accounts through custom authentication (PNKM-1) |
| Chat and party groups | Platform | Through Nakama's social services; group rules come from game data |
| World directives | Platform | Weather, wind and current events and other world-wide directives with an effective world time and a duration |
| Admission | Platform | Per-world capacity limits, login queue and cohort waves for the launch phases (PCS-6) |
| Item ledger | Platform | Item instances, containers, slots, atomic transfers, operation IDs; mechanisms only, with no game rules |
| Currency wallets | Platform | Balances, atomic transfers, and one-transaction transfers together with the item ledger; mechanisms only |
| Integrity | Platform | Each account's history of suspicion facts and behavior summaries across sessions, days and accounts, scored by the game's rules and weights; the review queue (PINT-1, see [[Security (Engine, Platform, Game)#Bots and scripts|Security]]) |
| Control API and console | Platform | One gRPC API with roles (dev, ops, GM) and an audit of every write; the web console and the editor's Platform area use it ([[Development environments and the Platform console (Engine, Platform)]]) |
| Character | Game | Characters, build (loadout, Discipline, skill points and level choices; class and role are derived), exploration XP and professions, faction and crime state, map knowledge (per Lineage), discovered Altars (per character), labor (per Lineage); account-wide collections (wardrobe, mounts, pets) |
| Inventory | Game | Stacking, binding, equip and trade limits, loot grants, duplication checks; applied through the item ledger |
| Economy | Game | Upgrades (item level, grades, RNG and guarantees), a global auction house, the auction tax, land fund |
| Trade | Game | Two-party trade rules and confirmations; atomic item and currency transfers through the ledger and wallets |
| Guild | Game | Guild membership, roles, progression and rules |
| Mail | Game | Mail delivery and claim rules; item and currency attachments through the ledger and wallets |
| Housing and land | Game | Grid slots, deeds (Escrituras), freezing and relocation |
| Quest | Game | Stores quest progress, deduplicates quest facts and commits rewards; quest logic runs inside the simulation on the Quest runtime |
| Rankings | Game | Region-boss contribution, PvP honor and rankings |
| World events | Game | Decides storms and other world-wide overrides, including wind and current events scheduled from an operator panel; delivers them as Platform world directives with a duration |
| World routines | Game | Player-caused exceptions to world routines (a delayed escort, a sunk caravan) and how they fade back into the routine |

Every service is built on the Platform Go SDK. Persistence is PostgreSQL only, with JSONB for document-like data (decided 9 December 2026). Every durable change is an operation with an ID, so retries are safe. The simulation never waits for the database; durable writes happen at explicit boundaries (logout, trade, upgrade, periodic checkpoint).

### Simulation placement

* **Parts by load, not one region per pod** (decided 9 December 2026, replacing "one region per simulation pod by default"). A part is a set of cells the coordinator assigns; an empty world fits in one simulation, a hot part splits along a cell border that cuts no indivisible group, cold neighbors merge, and several simulations may share one process to save cost. Regions are content only ([[Automatic simulations and channels (Engine, Platform)]]).

* Pods request whole vCPUs, and the simulation sizes its worker pool from them.

* **Growing in place:** Kubernetes in-place pod resize (stable since Kubernetes 1.35) raises a running pod’s CPU without a restart; the simulation picks up the new worker count at the TickBoundary.

* **Pinned cores:** exclusive cores (the static CPU manager) give the steadiest tick, but Kubernetes does not allow in-place resize with them. Use them only for hot fleets after profiling; those pods grow by moving.

* **Moving to a bigger machine:** Kubernetes never moves a running process. The coordinator starts a new pod on a bigger node, transfers the part's entities with the handoff protocol and retires the old pod, with no loading screen for players.

* **Busy areas and crowded regions:** a busy area such as a city becomes its own part by load, using the same border handoff, and a part never cuts an indivisible volume. A region whose load passes cost X gets channels, copies of the region opened and closed by load, with nobody linked to a fight ever moved.

* A new open-world simulation is never allocated inside a handoff’s critical path; neighbors already exist.

* **Placement by load and traffic (decided).** The coordinator, a Platform Go service on top of the allocator, places simulations by load, memory and traffic. The distance between simulations comes from their regions’ global coordinates; pairs that exchange much traffic move onto the same node by move-by-handoff, up to a per-node cap (PCS-7).

* **Links by locality (decided).** Simulation links use the cheapest channel for where the peers run: an in-memory queue in one process, a local socket or shared memory on one machine, GameNetworkingSockets between machines (PTR-4, in the Engine's Network since 9 December 2026). DistributedSimulation semantics do not change with the channel.

### Instances and geography

* Instances are simulations from session fleets, allocated through the allocator (Agones in production); the client preloads while the player approaches the entrance. Matchmaking runs on Nakama.

* Worlds are hosted in datacenters near their players (for example South America, North America, Europe), each with its own Kubernetes cluster and Agones. Accounts are global.

### Launch phases

| Phase | Mechanism |
| :---- | :---- |
| Early access for subscribers | Entitlement check at login |
| Pay-to-play launch (a month or more) | Entitlements plus per-world capacity limits |
| Gradual free access (open: depends on the base business model, still undecided) | Admission waves by account cohort and a login queue per world, paced by server metrics |

### Monitoring and the console (decided)

* **The Platform's web console is the operations screen** (decided 9 December 2026, replacing "Grafana is the single operations panel"). It plugs in Nakama, Agones, the Grafana dashboards, servers and simulations, services and the review queue, through the Control API with roles and audit ([[Development environments and the Platform console (Engine, Platform)#The Platform console and the Control API|The Platform console]]).
* **Grafana stays the charts.** Agones exports its metrics (fleets, allocations, game server states) to Prometheus and ships Grafana dashboards for them. Each server records its metrics in the Core metrics registry (the Network adds network metrics), and the Prometheus endpoint (PBND-3) publishes the registry: time per clock domain and system, tick backlog, the dilation rate, players, entities, bandwidth per client, handoffs, ghosts, load per cell. Go services export theirs through the SDK. Logs join the same panel.
* **Live inspection is the RunicEditor's job, not the server's.** In development and staging, the RunicEditor attaches to a running server through the attach channel: Inspectors, live behavior trees, resolver traces, and a stream of debug shapes the editor draws in its viewport and server view. Production builds compile the attach channel out, and servers never link presentation code.

### Local development

Gameplay work never needs Kubernetes: play configurations run RunicServer and RunicClient with the Local backend. When a feature needs services, the runic-platform CLI starts the Platform as processes on the developer's machine (PostgreSQL, NATS, the services and the coordinator with its process driver), or a local cluster with kind or k3d, and the editor connects to a remote environment with live coding; the four environments and the editor's Platform area are in [[Development environments and the Platform console (Engine, Platform)]].
