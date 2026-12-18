---
title: "Online interfaces, game shapes and services (Engine, Platform)"
tags:
  - "architecture"
  - "repo/engine"
  - "repo/platform"
source: "RunicEngine — Technical Architecture"
created: "2026-12-09"
modified: "2026-12-18"
---

The difference between an online game and an MMO is how many simulations exist and whether they talk to each other. The Engine supports three shapes natively through interfaces it owns, with a Local backend that needs nothing else; the Platform is the backend that adds accounts, persistence, matchmaking and scale. Decided on 8 and 9 December 2026 (see [[Engine, Platform and the game project (Engine, Platform, Game)]]).

### Online interfaces

Runic::Online (ONL-1, slice 22a) defines what a game uses online, as interfaces with no transport or database behind them:

| Interface | What it does | Local backend | RunicPlatform plugin |
| :---- | :---- | :---- | :---- |
| Identity | Who the player is | A local profile, or open connections on a local network | Platform accounts, through the Launcher's token |
| Directory | Where to connect | A fixed list from a file, a direct address or local-network discovery | The Platform directory, which follows parts and channels |
| Matchmaking | Forming groups for sessions | The game's own handler, or none | Nakama (see [[Online interfaces, game shapes and services (Engine, Platform)#Matchmaking with Nakama|Matchmaking with Nakama]]) |
| Tickets | Issuing and verifying connect tickets | Signed with a local key | Issued by the Platform; verified by the simulation itself, with no service call |
| Service port backend | Delivering durable operations and returning results | Handlers the game registers, run outside the tick | gRPC to the services, an outbox to NATS |
| CoordinatorLink | Reporting load and receiving assignments | A fixed split read from configuration | The Platform coordinator |

* **One backend per process.** The Application holds one OnlineBackend; every simulation in the process uses it. The plugin is enabled per project in the .runicproject; without it, the Local backend runs.
* **Any backend.** A developer with their own backend, in any language, writes an online plugin for it; the Engine does not change. This is Unreal's Online Services design, with the Null plugin on one side and EOS on the other.
* **The connect-ticket format moves to the Engine** with the transport, so the Local backend and the Platform issue the same tickets (PTR-2 in the Network). The Platform keeps the protobuf service APIs and published facts (PCT-1).

### Three shapes of game, one server build

The project declares each world's shape in its .runicproject ([[Scenes, prefabs and the project file (Engine)#The project file|The project file]]); every simulation still runs the same server build and differs only in the data it receives ([[Principles and performance targets]]).

| Shape | Examples | Platform? | Who creates the simulations | Persistence |
| :---- | :---- | :---- | :---- | :---- |
| One simulation | Co-op, survival, a community dedicated server, single-player with a local server in the client | No | The player or host starts the server; in single-player the client starts the simulation inside itself | The game's own: a save when it decides |
| Session fleet | Matches like League of Legends', arenas, an MMO's dungeons and raids | Yes | The matchmaker forms the group and the allocator hands over a ready simulation from the fleet | Services: match results, rewards |
| Spatial mesh | The MMO's open world | Yes | The coordinator, by load ([[Automatic simulations and channels (Engine, Platform)]]) | Services, all the time, with no manual save |

An MMO uses the last two at once: a mesh for the open world and fleets for instances.

### Without the Platform

The game stays online, with a server and clients; there is no distributed backend.

```mermaid
flowchart LR
  C["Client process"] -- "UDP (GameNetworkingSockets)" --> S["Server process: rules in C++ and Lua"]
  S -- "operations" --> H["Game handlers (outside the tick)"]
  H -- "results at the TickBoundary" --> S
  H -. "the game decides" .-> F[("Save file, SQLite...")]
```

* **Server.** `<Game>Server` runs the game's rules in C++ and Lua and talks to clients over GameNetworkingSockets. It runs anywhere: the host's PC, a VPS or a container.
* **Connection.** A direct address, a server list in a file or local-network discovery. The Local backend issues and verifies tickets with a local key, or accepts open connections on a local network.
* **Systems.** Everything lives in the game's code. Facts are consumed inside the simulation. A durable consequence, such as loot or XP, goes through the same service port: the Local backend hands the operation to a handler the game registered, outside the tick, and the result returns at the TickBoundary.
* **Saving** belongs to the game. The Engine provides the serializer with stable IDs; the game saves at a bonfire, on F5 or on a timer, to a file, to SQLite or to anything else.
* **No Go.** A developer may have their own backend in any language and write an online plugin for it.
* **Single-player.** `<Game>Client` starts the simulation inside its own process and connects over loopback, running the server's code.
* **Several simulations without the Platform** exist only for tests and simple servers, with a fixed split read from configuration, such as two parts cut along one axis. Splitting by load is the Platform's.

### With the Platform

```mermaid
flowchart LR
  L["Launcher"] -- "login" --> A["Accounts"]
  C["Client"] -- "where to connect?" --> D["Directory"]
  D -- "signed ticket, address" --> C
  C -- "UDP, direct" --> S1["Simulation A"]
  S1 <-- "link: ghosts, transfers" --> S2["Simulation B"]
  S1 -- "load per cell" --> CO["Coordinator"]
  CO -- "assignments with an epoch" --> S1
  S1 -- "operations (gRPC)" --> GS["Go services"]
  S1 -- "facts (outbox)" --> N[("NATS JetStream")]
  GS --> PG[("PostgreSQL")]
```

* **Accounts and real tickets.** The Launcher logs in and receives a token. The client asks the directory where to connect and receives a signed ticket. The simulation verifies the ticket itself, calling no service.
* **Simulations that create and split themselves.** The coordinator plans the parts, the allocator starts the simulations (Agones on the cluster, processes on the developer's machine) and the directory points each player at the simulation that owns the part they stand in.
* **Durable Go services.** Operations with IDs, idempotent transactions and an outbox to NATS. The game's services live in the project, in Services/, on the Go SDK.
* **Facts outward.** What a simulation publishes reaches its subscribers, such as Quest and Rankings, with JetStream replay where needed.
* **Matchmaking and instances.** Nakama, as a plugin, forms groups, and session fleets run matches and dungeons.
* **Infrastructure and operations.** Kubernetes, Agones, NATS, PostgreSQL, Prometheus and Grafana, plus the Control API that the editor and the web console use ([[Development environments and the Platform console (Engine, Platform)]]).

**Where Go lives.** In the Platform's services and in the game's services, in the project's Services/. The plugin carries the pinned Go SDK, and the editor's Platform area builds, tests, starts and shows those services; the Engine itself never runs Go. Testing a database or inventory system written in Go needs the Platform running, locally or remotely.

### Facts and the service port

A simulation always emits facts; what changes is who consumes them.

* **A fact** is what happened: Death, Kill, ItemPicked. It is always emitted, with a stable ID, into the simulation's event buffers, and the simulation's systems consume it in the same tick. It leaves the process only if something listens.
* **An operation** is a durable request: GrantLoot, Transfer, Checkpoint, always with an ID. It enters the port's outbound queue, the backend delivers it, and the result returns to the inbound queue and is applied at the TickBoundary. Repeating an operation duplicates nothing.
* **In an MMO the consequence is decided outside the simulation.** The simulation says the mob died; the Inventory service decides the loot and records it in the ledger. Without the Platform, the game's handler plays the same role inside the server process.
* **The Local backend is not a save system.** It only hands operations to the game's handlers and returns their results; saving is the game's, as decided on 8 December 2026.

```mermaid
sequenceDiagram
  participant Sim as Simulation (tick N)
  participant Port as ServicePort
  participant Back as Backend (game handler or Inventory service)
  participant Cl as Client
  Sim->>Sim: Death and Kill facts, consumed in the same tick
  Sim->>Port: GrantLoot(operation id)
  Port->>Back: deliver (outside the tick)
  Back-->>Port: result (loot granted)
  Port->>Sim: applied at the TickBoundary (tick N+k)
  Sim->>Cl: the loot arrives by replication
```

### Direct connection and gateways

Decided on 9 December 2026: the client connects directly to its simulation, with a ticket and candidate connections near a border. It is the more complete design, and putting a gateway or a relay in front later is easier than rewriting the logic on top of a gateway. [[Security (Engine, Platform, Game)#DDoS|Security]] already plans relays against DDoS at launch, and the directory can hand out a relay's address instead of the simulation's.

| Game or service | How the client connects |
| :---- | :---- |
| New World | Each world has four remote entry points; the simulation hubs stay hidden behind them |
| EVE Online | Proxies in front of the simulation nodes |
| Star Citizen | Clients connect to the replication layer, and the game server becomes one more client of it, with authority |
| Steam Datagram Relay and GameLift's player gateway | Relays in front of dedicated servers that hide the address and filter DDoS; AWS describes the added latency as negligible, and Valve warns that the route can be worse far from the relays |

### Matchmaking with Nakama

Decided on 9 December 2026: Nakama joins the Platform as a plugin, for matchmaking and social services (groups, chat). Its matchmaker already calls a FleetManager interface to request dedicated servers, with existing integrations for GameLift, Edgegap and i3D.net; Runic writes a FleetManager over the allocator's Driver, so Nakama requests simulations from the same allocator as the coordinator (PNKM-1, slice 69a). Login stays with the Platform's accounts, through Nakama's custom authentication, which links its user to an outside ID. Queues and rules are project data. One caution: open-source Nakama runs as a single node, and clustering is Nakama Enterprise; the world doesn't stop if it falls, because Nakama stays off the tick's path.

### Databases: PostgreSQL only

Decided on 9 December 2026: PostgreSQL is the only database, and MongoDB is out. A JSONB column holds a document whole, such as a house's furniture or a character's appearance, in the same transaction as the rest; one database keeps the idempotent transaction with the outbox, backups and migrations simple. Each service keeps its own schema ([[Database layout (Platform, Game)]]).
