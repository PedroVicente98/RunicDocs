---
title: "Engine, Platform and the game project (Engine, Platform, Game)"
tags:
  - "architecture"
  - "repo/engine"
  - "repo/platform"
  - "repo/game"
source: "RunicEngine — Technical Architecture"
created: "2026-12-09"
modified: "2026-12-18"
---

Three products with clear owners: the RunicEngine runs any online game on its own, the RunicPlatform puts a game at scale, and a game is a project that the engine's editor opens. Decided on 8 and 9 December 2026, when the Engine became standalone (see [[Standalone runtime and editor (Engine)]]); it replaces the v4 wiring in which RunicGame was a superproject and the Platform implemented Engine interfaces.

```mermaid
flowchart LR
  subgraph Engine["RunicEngine (C++, MIT)"]
    ED["RunicEditor, programs, tools"]
    RT["Runtime: simulation, network, presentation"]
    ON["Online interfaces + Local backend"]
    PL["RunicPlatform plugin (optional)"]
  end
  subgraph Platform["RunicPlatform (Go and infrastructure, MIT)"]
    SV["Accounts, directory, coordinator, allocator"]
    NK["Nakama plugin: matchmaking, social"]
    SDK["Go SDK, C++ client SDK, Control API, CLI"]
  end
  subgraph Game["A game project (RunicGame, closed)"]
    SRC["C++ modules and Lua"]
    GSV["Go services in Services/"]
  end
  SRC -->|"C++ and Lua API"| RT
  GSV -->|"Go SDK"| SDK
  PL -->|"implements"| ON
  PL -->|"gRPC, NATS"| SV
  ED -->|"Control API"| SDK
```

*The project uses the Engine's C++ and Lua API and, if it wants, the Platform's Go SDK. The Engine reaches the Platform through an optional plugin, and the Platform includes nothing from the Engine.*

### Three products

* **RunicEngine** (C++) is the editor, the runtime and the tools. It runs any online game by itself: client and server in separate processes; a local, dedicated or in-client server; one or more simulations on one machine. For that it owns the production transport (GameNetworkingSockets) and the links between simulations (see [[Online interfaces, game shapes and services (Engine, Platform)]]).
* **RunicPlatform** (Go and infrastructure) is the online backend that puts a game at scale: accounts, the directory, a coordinator that creates and splits simulations by load, the allocator on Agones, Nakama as a plugin for matchmaking, durable Go services and the infrastructure. It depends on no Engine header, so programs that are not Runic games can use it too.
* **A game** is a project: a folder that the editor opens, as in Godot and Unreal. RunicGame is one such project and is no longer the superproject that pins the other two.
* **They fit through Engine interfaces.** The Engine defines the online interfaces (accounts, directory, matchmaking, tickets, the service port, the coordinator link) and ships a Local implementation. The RunicPlatform plugin, inside the Engine, is the other implementation: the shape of Unreal's Online Services, with its Null plugin on one side and EOS on the other.
* **The editor is the panel of the whole MMO.** Play starts servers, clients and bots; the Platform area starts the Platform locally (as processes or on a cluster), connects to a remote environment, shows services, facts, data and simulations, and allows live coding on remote simulations (see [[Development environments and the Platform console (Engine, Platform)]]).
* **Simulations are automatic.** The developer declares each world's shape and a few hints; the coordinator splits and merges parts by load, and a crowded region gets channels (see [[Automatic simulations and channels (Engine, Platform)]]).

### Open core, paid tools and the marketplace

Decided by the owner on 18 December 2026, with every detail still open ([[Open questions#Business model of the Engine and the Platform|Open questions]]). It changes how the Engine and the Platform are sold, not what RunicGame sells to players ([[Business model, launch, visuals and audio]] stays the game's).

* **Open core.** The Engine and the Platform stay open source (MIT) with everything a game needs to run: the runtime, the editor, the Importer and the Cooker, the SDKs, the services and their tools. Nothing a game needs to ship is behind a payment.
* **Paid tools.** A subscription unlocks the more complex tools, which add to the open ones instead of replacing them. Examples the owner gave: in the Engine, a **bot swarm** (the open Engine starts bots, several client instances; the paid tool sends many, measures them and shows them in one screen: the list of bots, any bot's view rendered on click, its metrics and finer control, instead of many client windows); in the Platform, **dashboards and panels** with finer control of the infrastructure, richer user metrics, automated deploys and other automation and visualization.
* **Subscriptions.** One for the Engine, one for the Platform, a bundle of both (the ecosystem), and team plans later. Prices are to be set, below the market: these are entry tools, and each paid tool is one already built for the project, packaged as a module.
* **Paid modules plug in, they are not a fork.** The paid tools live in a private repository that plugs into the Engine (or the Platform) at build time, the way the RunicPlatform plugin does: the open code never depends on them, and they are never a copy of the open code that would have to be kept in step. How the build finds them and how a licence is checked are open.
* **The marketplace.** Game systems are sold as templates and game modules that plug straight into the Engine: for example a combat system, a quest system, navigation, or advanced water (rivers, waves and navigation over them, kept apart from the Engine's base water API if the water system grows too complex). The Engine's test project shows the basic features working, and doubles as the example of how to build with them; complex systems are not given as examples, they are sold.
* **Services and a website.** The subscriptions map onto Platform services; a website, separate from the Platform but using its backend, sells and manages them. Open: its design, the services involved and how entitlements reach the editor and the build.

### Where each thing lives

**The placement rule.** If a two-player cooperative game on a local network needs it, it is Engine. If it only makes sense with a database, a cluster or many machines, it is Platform. If it fixes a rule of one game, it belongs to the project.

**The interface rule.** The Engine defines the interface of everything a game uses, the online parts included. The Platform is one implementation of those interfaces, delivered as an Engine plugin plus its services, so a game can change backend without changing its code and the Engine never needs the Platform to work.

| Capability | Owner | Change from v4 |
| :---- | :---- | :---- |
| Editor, project manager, Play, inspectors, attach | Engine | The editor is the Engine's executable and opens projects |
| Simulation: ECS, physics, scheduler, scenes, streaming | Engine | None |
| GameNetworkingSockets and loopback transports, sessions, ticket verification | Engine | Moves from the Platform (PTR-1, PTR-2) |
| Replication, interest, prediction | Engine | None |
| Links between simulations, handoff, ghosts, authority parts | Engine | The links move from the Platform (PTR-3, PTR-4) |
| Online interfaces and the Local backend | Engine | New module, Runic::Online (ONL-1) |
| RunicPlatform plugin: the online interfaces over the Platform, the Agones lifecycle, the editor's Platform area | Engine, optional plugin | The services bridge and lifecycle leave the Platform (PBND) |
| Process metrics | Engine | The registry is Core's; the endpoint Prometheus reads goes with it |
| Accounts, entitlements, real tickets | Platform | None |
| Directory, coordinator, allocator | Platform | The coordinator gains the partition planner and channels; the allocator gains a local process driver |
| Matchmaking and session fleets | Platform | Nakama as a plugin; queues and rules are project data |
| Item ledger, wallets, directives, chat, admission | Platform | None |
| Go SDK, C++ client SDK, Control API, CLI, local profiles, charts | Platform | The C++ client SDK, the Control API and the profiles are new |
| Game rules in C++ and Lua | Project | None |
| Game services in Go (Services/) | Project | Exist only when the game uses the Platform |
| Saving a local game | Project | The Engine gives the serializer with stable IDs; the game decides when and where it saves (decided 8 December 2026: no save module) |
| World, fleet and environment configuration (Deploy/) | Project | Against the Platform's schema |
| Launcher | Project, from an Engine template | Login and the patch service are the Platform's |
| Client anticheat channel | Engine (NET-9) | The provider is the project's choice (see [[Security (Engine, Platform, Game)#Bots and scripts|Security]]) |

### The game project

The RunicEditor is the Engine's executable. It opens without a project and offers New and Open. A project is a folder with a `.runicproject` file (JSON, see [[Scenes, prefabs and the project file (Engine)]]): the editor reads it, builds and loads the game's code and opens its scenes. The Engine is never inside the project, and the project is never inside the Engine.

```text
RunicGame/
  RunicGame.runicproject   Engine version and path, modules, plugins, worlds, export
  Source/                  Shared/ Server/ Client/ Editor/   the game's C++
  Scripts/                 Lua: behaviors, quests, events
  World/                   .runicscene and .runicprefab files; Layers/, PCG/, Overrides/
  Content/                 source assets, each with a .runicmeta sidecar
  Data/                    schema-backed definitions, play configurations, input maps
  UI/                      RmlUi documents and styles
  Settings/                one JSON file per module
  Services/                the game's Go services, with go.mod (only with the Platform)
  Deploy/                  worlds, fleets and environments (only with the Platform)
  Tests/
  Build/                   cache, cooked output and binaries (never committed)
  CMakeLists.txt  go.work
```

* **No submodules.** The project names the Engine version it wants and, for a source build, the Engine's path, like the engine association of Unreal's `.uproject`. `Services/go.mod` names the version of the Platform's Go SDK the game services use; the RunicPlatform plugin carries a pinned copy of it and the editor keeps go.mod current. When the editor connects to an environment, it checks that the plugin matches that environment's Platform version.
* **Four module roles,** as Unreal's Game, Client, Server and Editor targets: Shared runs on server and client, because prediction runs the same code; Server only on the server, Client only on the client, Editor only in the editor. This is the Source/ RunicGame already has.
* **Development builds load modules.** Each module is a shared library built against the Engine SDK. The RunicEditor loads all of them, because it must know every game component to edit scenes; RunicServer loads Shared and Server; RunicClient loads Shared and Client. A module registers its components, systems, handlers and tools through one entry (GameModule) and unregisters before a reload (GMOD-1). This replaces the narrow C interface of the game's editor library (formerly GDT-20), which existed because the editor was Godot.
* **Shipping builds link.** Export builds one executable per target, with the Engine and the modules linked together: `<Game>Server`, headless and without art, and `<Game>Client`, with the cooked packages. The code is the same; only the linking changes. Godot's dedicated-server export does something similar when it strips textures and materials.
* **Reload.** Lua and data reload at the TickBoundary without a restart. A C++ change rebuilds the module: the editor saves the open world through the scene serializer, reloads the library and restores the world by stable IDs. Play processes restart and, once checkpoints exist, come back in the same state.

### Programs and names

| Process | Owner | Runs | Shipped |
| :---- | :---- | :---- | :---- |
| RunicEditor | Engine | The editor with every game module, Play, the attach and the Platform area | Never |
| RunicServer | Engine | The development server: loads Shared and Server; one or more simulations | Never; the shipping server is `<Game>Server` |
| RunicClient | Engine | The development client: Shared and Client, with the development overlay | Never; the shipping client is `<Game>Client` |
| RunicBot | Engine | Many headless clients, for load tests | Never |
| runic-cook | Engine | Headless cooking on build machines | Never |
| `<Game>Server` | Project | The game's server, headless; in RunicGame, RunicGameServer | Yes |
| `<Game>Client` | Project | The game; in RunicGame, RunicGameClient | Yes |
| Launcher | Project, from an Engine template | Login, updates and the Play button; starts `<Game>Client` with a token | Yes |
| Platform services | Platform | Accounts, directory, coordinator, allocator, ledger, wallets, directives, admission; Nakama for matchmaking, chat and social | Yes |
| Game services | Project | Go on the Platform SDK | Yes, when the game uses the Platform |
| runic-platform | Platform | The CLI that starts and stops environments, deploys and shows state; the editor calls it | A tool |

**Names.** "Client" with no adjective is the game process. The updater is the Launcher. In code, the client of an API is named after the service plus Api (AccountsApi), so it never becomes one more "client" (decided 9 December 2026).

### Who talks to whom

Each pair has one channel and one owner. The last column is what never happens, because that is where the design would break.

| Between | Through | Owner | Examples | Never |
| :---- | :---- | :---- | :---- | :---- |
| Client and simulation | GameNetworkingSockets (UDP) or loopback; messages encoded by the Network | Engine | Inputs, snapshots, facts | Through a service or a broker |
| Simulation and neighbor | A link chosen by locality: in-memory queue, local socket, shared memory or GameNetworkingSockets | Engine | Ghosts, transfers, hits from another part | NATS or gRPC on the hot path |
| Simulation to services | The service port: operations with IDs; gRPC through the plugin | Engine and plugin | GrantLoot, Checkpoint, quest facts | Waiting for the answer inside the tick |
| Simulation to NATS | The port's outbox, published by the plugin | Plugin | Death and kill facts for Rankings | Publishing without a stable ID |
| Services to simulation | Results and directives on the inbound queue, applied at the TickBoundary | Plugin | Granted loot, a storm | Touching Flecs outside the tick |
| Simulation and coordinator | CoordinatorLink: load per cell; assignments with an epoch | Plugin | Split part A | Two owners for one cell |
| Launcher and client with the Platform | HTTPS or gRPC: login, directory, matchmaking, patch | Plugin and Launcher | Join a queue, pick a world | Game traffic |
| Editor and processes | The attach channel: a local socket; authenticated in a remote environment | Engine | Inspection, commands, debug streams | Existing in a shipping build |
| Editor and Platform | The Control API (gRPC), logs, fact subscriptions | Platform (API) and plugin (panels) | Service state, data, test actions | Writing without an audit record |
| Web console and Platform | The Control API, with roles | Platform | Servers, fleets, Nakama, dashboards, the review queue | Writing without an audit record |
| Service and service | gRPC and NATS | Platform | Inventory asks the ledger | Reading another service's tables |
| Service and database | PostgreSQL, one schema per service | Platform | Writing the loot | Holding the tick |

### Repositories and versions

| Repository | Holds | Delivers | Depends on |
| :---- | :---- | :---- | :---- |
| RunicEngine | Engine/ (modules, editor, programs, tools), Plugins/RunicPlatform, Templates/ (new projects and the Launcher), the test project | The editor, the programs, the C++ SDK (headers, libraries and a CMake package) and the templates | Pinned third-party libraries; the plugin uses the Platform's C++ client SDK as a pinned package |
| RunicPlatform | proto/, go/ (services, Go SDK, Control API, CLI), cpp/client, infra/ (charts, Agones, local profiles, monitoring) | The runic-platform CLI, the service images, the Go SDK, the C++ client SDK and the charts | Nothing from the Engine |
| RunicGame | The project, in the folder above | `<Game>Client`, `<Game>Server`, the game's service images and the cooked packages | The Engine, by the version in the .runicproject; the Go SDK, by go.mod |

**Where the Platform lives.** It keeps its own repository and versions, and the RunicPlatform plugin lives in the Engine and always ships with it, enabled per project, the way Unreal's online plugins ship with the engine. The plugin carries the C++ client SDK and a pinned copy of the Go SDK, so a project holds the whole game in one place; the Go SDK's source is born in the Platform, so the dependency never inverts. The Engine never runs Go: the editor calls the project's `go build`, the runic-platform CLI and the Control API. The plugin's version matches a Platform API version, and the editor checks it on connect.

| Option considered | For | Against |
| :---- | :---- | :---- |
| Separate repository, plugin in the Engine (chosen) | The build enforces the direction: the Platform never sees the Engine. An Engine-only user downloads no Go or infrastructure, and another engine can use the Platform | Two versions to match, the plugin's and the Platform API's; a contract change takes a commit in each repository |
| The Platform inside the Engine repository | One commit changes both sides of a contract | Every Engine clone and CI carries Go, protos, charts and infrastructure; only discipline keeps the Platform from including Engine headers again |
| The Platform as an Engine submodule | The Engine always comes with a matching Platform | The same weight for Engine-only users, plus a submodule pointer to bump; the Engine only needs the C++ client SDK, which the chosen option pins as a package |
| The Go SDK inside the Engine | One download for a game developer | The SDK depends on the Platform's protos, ledger and outbox: the Engine would depend on the Platform, today's inversion in the other direction |

**Daily work across the three repositories.** Sibling checkouts; the Engine built from source and registered, like an Unreal source build; the project pointing at it through the `path` field; the Platform's CLI from its own checkout. A CMake option makes the plugin use the C++ client SDK of the sibling Platform checkout instead of the pinned package (as the debug-siblings preset does today), and a `go.work` makes the project's Services/ use the sibling Go SDK. A contract change becomes three steps: the proto in the Platform, the plugin in the Engine, the service in the project; the editor warns when versions don't match. Someone who downloads the Engine later gets a package with the editor, the programs, the templates and the Platform CLI.

**Until slice 0.** The module tables in [[Repositories, build targets and processes]] are the catalogs the three repositories' CI compares with RunicDocs (`checks.catalog_sync`). They keep describing today's code, with Godot, until slice 0 (and G1 and G2 in RunicGame) move the catalogs to this layout in the same change.

### Engine and game boundary

The Engine test project (Engine/TestProject/) holds content only: scenes, prefabs, data, scenarios and fixtures, plus tests that call public Engine APIs. It has no editor library and no tools of its own; anything a test needs from the editor first becomes an Engine editor feature. The audit of 4 December 2026 found six places where Engine and Game were mixed:

| # | What mixed Engine and Game | Correction |
| :---- | :---- | :---- |
| 1 | The test project shipped its own editor library with "Run this scene" | Running a scenario is a play configuration of the RunicEditor; there is no "Run this scene" anywhere (decided 8 December 2026) |
| 2 | SIM-4 ran "RunicGame::Shared" on the client, and the prediction slice needed the Game's GSH-1 | SIM-4 runs any game's Shared module; the Engine proves it with a test module; GSH-1 moves to the Game track |
| 3 | Engine slices stated their Done when in Game content (Health, Bleed, Dodge…) | Test content (test:health, test:dot); the Game's version is a Game-track slice right after |
| 4 | An Engine note carried RunicGame rules and numbers | The mechanism stays in the Engine note; rules and numbers move to a Game note |
| 5 | Engine programs had no network without the Platform | GameNetworkingSockets and the online interfaces in the Engine, with the Local backend |
| 6 | Netcode numbers (150 ms, a 20 ms margin, 70 ms of interpolation) as constants | Settings with Engine defaults; RunicGame's values live in its settings |

### From Godot to Runic, with the MMO parts

| In Godot | In Runic | What the MMO adds |
| :---- | :---- | :---- |
| The editor is the engine binary and opens the project folder | The RunicEditor, the same | The Platform area and environments |
| project.godot | The .runicproject in JSON | Worlds with a shape, plugins, export profiles |
| GDScript and GDExtension | Lua and C++ modules, on Unreal's model | Separate Shared, Server and Client modules |
| Export templates and .pck; a dedicated-server export without visuals | One executable per target and cooked packages; a server without art | Service images |
| MultiplayerAPI on ENet: one server and its clients | The Network with GameNetworkingSockets, replication, interest and prediction | Many simulations, handoff, ghosts |
| Remote debugger, Remote tree, syncing scene and script changes | The attach channel, docks, live Lua and scenes | Authenticated attach in remote environments |
| Customize Run Instances: several instances with arguments | Play configurations: servers, clients, bots, environment | The local and remote Platform in the same menu |
| No online backend | Online interfaces with the Local backend | The Platform as a plugin and services |
| No server mesh | — | Coordinator, parts by load, fleets |

### How other engines and platforms do it

| Who | Project and editor | Dedicated server | Online | Local testing | Many simulations |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Godot | The editor is the engine; a project folder | An export that strips visuals and runs with --headless | Network peers only | Several instances with their own arguments | No |
| Unreal | The engine opens the .uproject; game modules | A Server target without client code | Online Services with the Null plugin to start, and EOS, Steam and others | Player count, net mode, one process or several | An experimental plugin that only routes RPCs |
| Roblox | Studio is the editor; the platform's servers | The platform's | DataStore and MessagingService | Server and Clients, up to eight clients | Separate servers that exchange messages |
| SpatialOS (historical) | Unity or Unreal as workers | Workers | Its own platform | A local deployment from the editor | Dynamic allocation by load |
| Nakama | A separate Go server | — | A runtime in Go, Lua and TypeScript, with a built-in console | Docker Compose | — |
| Agones, GameLift, PlayFab | — | Server orchestration | — | A local SDK, a local server in the cluster, local agents | Fleets, not a mesh |

What Runic takes from each: from Godot, the editor that opens a folder and the server without visuals; from Unreal, modules per target, Online Services with a null backend and Play with servers and clients; from Roblox, testing with a server and clients and a platform that creates servers by itself; from SpatialOS, splitting the world by load; from Nakama and Agones, a Go backend with a console and local development without a cluster.
