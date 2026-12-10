---
title: "Architecture overview"
tags:
  - "architecture"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-10"
---

The Engine runs any online game on its own and is the editor that opens a game's project; the Platform puts a game at scale; a game composes the Engine's mechanisms with its own rules and, when it uses the Platform, its own Go services. Ownership and the reasons behind it are in [[Engine, Platform and the game project (Engine, Platform, Game)]].

```mermaid
flowchart LR
  subgraph Game["Game project (RunicGame)"]
    GM["C++ modules: Shared, Server, Client, Editor"]
    GL["Lua, scenes, content, data"]
    GS["Go services (Services/)"]
  end
  subgraph Engine["RunicEngine"]
    ED["RunicEditor and tools"]
    RT["Runtime: simulation, network, presentation"]
    ON["Online interfaces + Local backend"]
    PL["RunicPlatform plugin"]
  end
  subgraph Platform["RunicPlatform"]
    PS["Services: accounts, directory, coordinator, allocator, Nakama"]
    SDK["Go SDK, C++ client SDK, Control API, CLI"]
  end
  GM --> RT
  GL --> RT
  ED --> GM
  GS --> SDK
  PL --> ON
  PL --> PS
  ED -- "Control API" --> PS
```

*Arrows point from a part to what it builds on or calls: the game's modules use the Engine's API, the editor loads the game's modules, the game's services use the Platform's Go SDK, and the Engine reaches the Platform only through its optional plugin. The Platform includes nothing from the Engine.*

### Layered view

```mermaid
flowchart TB
  G["Game: modules, content, Go services"]
  T["Engine tools (never shipped): RunicEditor, Importer, Cooker, PCG, Play, attach docks"]
  P["Presentation (client only): Window, Renderer, Text, UI, Audio, Animation, Camera, Client, DevOverlay"]
  N["Networking: Network (GameNetworkingSockets, links), Online, DistributedSimulation"]
  S["Systems: Gameplay, Combat, GameplayFlow, Quest, Scripting, AI, Navigation, Perception, Environment, Water"]
  C["Simulation core: Simulation, ECS, Spatial, Physics, Streaming, Scene"]
  F["Foundation: Math, Core, Application, Events, Content, Assets"]
  PL["RunicPlatform plugin (optional)"]
  PF["RunicPlatform: services, SDKs, Control API, console"]
  I["Infrastructure: Kubernetes, Agones, NATS, PostgreSQL, Prometheus, Grafana"]
  G --> T --> P --> N --> S --> C --> F
  PL --> N
  PL -. "C++ client SDK, gRPC, NATS" .-> PF
  PF -. "runtime" .-> I
```

*Read it as build dependencies: each band links only the bands below it, and nothing points up. The plugin is the only Engine part that knows the Platform, and the Platform includes no Engine header; infrastructure is not a build dependency at all, but what the Platform reaches at run time. Code derived from Godot lives inside the presentation modules, rewritten in Runic types ([[Godot-derived code (Engine)]]); the server never links presentation.*

### Ownership map

| Area | Engine | Game | Platform |
| :---- | :---- | :---- | :---- |
| Executables | Entry point, Application, ApplicationHost, reusable layers; the RunicEditor in ImGui with the Importer and the Cooker inside; RunicServer, RunicClient, RunicBot and runic-cook; the Launcher template | `<Game>Client` and `<Game>Server` link the Engine and the game's modules; the Launcher | — |
| Online | Online interfaces and the Local backend; the RunicPlatform plugin | Which backend, its queues and rules as data | Accounts, directory, coordinator, allocator, Nakama, the Control API |
| Simulation | Scheduler, threads, Flecs, Jolt, world space, cell streaming, scenes | Which systems run and their rules | Parts and channels by load (the coordinator) |
| Skills and combat | GameplayAPI group (Gameplay and Combat modules): ability toolkit, waits, input buffer, targeting, hit timing, tags and their requirements, cues, effect definitions, attribute API and pools, lifecycle, relation hook, status storage, rule pipeline, hit resolution, control primitives | Skill definitions, attributes (Health, Stamina, Mana…) and the death rule, status policies, crowd control, Stagger, Resolve and Tolerance, damage types and formula, resolver order, relations and factions | — |
| Defense and threat | Invulnerability restrictions, hit-resolution stages, threat table | Evasion charges, Guard modes, armor effects, taunt, Challenge | — |
| Custom code | Behavior registries, hooks, context and output buffers; the Lua runtime and its bindings (Runic::Scripting) | The behaviors, in C++ or Lua | — |
| Movement | CharacterVirtual, movement modes (walk, sprint, glide, flight, climbing, mount), mode permission, prediction of the player and of other entities, validation | Speeds, dashes, mount, glider and wing stats; flight zones and the altitude ceiling | — |
| Light, perception, AI | The APIs, computation, behavior-tree framework, state layer, smart-object slots and the AI editor | Values, mob profiles, trees, custom nodes, ambient reactions | — |
| Items and inventory | Runtime item and container mirrors | Item definitions, grades, upgrade rules; Inventory service rules (stacking, binding, trade limits) | Item ledger and currency wallets as mechanisms, with no game rules |
| Quests, economy, housing, factions | Interaction framework, GameplayFlow sequences, Quest runtime with its quest-creation API | Quest definitions and encounter scripts; Go services that store quest progress and character state (including faction and crime) and run economy and housing | Go SDK they are built on |
| Scripted sequences and restrictions | GameplayFlow runtime, source-owned restrictions, presentation cues, cutscene shots | Boss phases, cutscenes, dungeon and world-event scripts | — |
| Networking | GameNetworkingSockets and loopback transports, connect tickets, simulation links, replication, interest, prediction, handoff, the attach channel | Game messages | Protobuf contracts, gRPC and NATS wiring of the services |
| Accounts, world control, instances | The online interfaces | Configuration; guild and mail services | Core services: accounts, entitlements, the coordinator (parts and channels by load), session fleets, Nakama for matchmaking, chat and groups |
| Bots and cheating | Server authority, command validation, live bot and macro measures, an extension point for a client anticheat | The detection rules and weights, secret and server-side; the choice of a client anticheat | The integrity mechanism and the review queue |
| Infrastructure and monitoring | Metrics recorded in every process, with a Prometheus endpoint | Dashboards for game metrics | Agones, Kubernetes, Prometheus, Grafana, the web console |
| Presentation | Client runtime and extraction; the renderer, text, audio and animation from Godot's code in Runic types; Runic::UI over RmlUi; the window on SDL3; the ImGui development overlay | Game UI documents, view models, game extraction, art | — |
| Tools and authoring | The RunicEditor: scenes, markers as components, schema inspectors, region tools, docks, assistants, play configurations, the Platform area; the Importer, the Cooker and PCG; the project template | The game's Editor module; world and region scenes; spawn rules | The Control API the editor's Platform area uses |
| Water and environment | WaterSystem, buoyancy, water movement, wind, tides, waves, weather evaluation, wind and current routines, world routines | Water content, profiles, ship rules, weather patterns, wind and current routines and events, nautical charts | Weather, wind and current event directives with a duration; the Go SDK persistence that Game services use for durable water state |
