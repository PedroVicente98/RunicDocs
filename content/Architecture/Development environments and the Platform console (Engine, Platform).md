---
title: "Development environments and the Platform console (Engine, Platform)"
tags:
  - "architecture"
  - "repo/engine"
  - "repo/platform"
source: "RunicEngine — Technical Architecture"
created: "2026-12-09"
modified: "2026-12-09"
---

One editor reaches four environments, from the Engine alone to a remote cluster with live coding, and the Platform has a web console of its own. Both use one Control API. Decided on 9 December 2026.

### Four environments

| Environment | What runs | What for | Live |
| :---- | :---- | :---- | :---- |
| Engine only | RunicServer, RunicClient and local bots; the Local backend | Gameplay, network, tools | Lua, data and scenes; C++ restarts the processes |
| Local Platform, processes | Platform and game services as processes; local NATS and PostgreSQL; the coordinator with the process driver | Services, facts, parts and handoff on one PC | Also the Go services, which restart when their code changes |
| Local Platform, cluster | kind or k3d with Agones and the Platform's charts | Fleets, allocation, failures and scaling, as in production | As in production, slower |
| Remote environment | The Platform on a development or staging cluster | Testing with other people, real load, live coding on the server | Content pushed live; server C++ replaced by handoff; a Go service by deploy or by a local process plugged in |

The runic-platform CLI starts and stops the local environments from profiles in the Platform's infra/, deploys builds and shows state; the editor calls it, so the same commands work from a terminal and in CI.

### The Platform area in the editor

It exists only when the RunicPlatform plugin is enabled; without it the editor is complete for games without the Platform.

| Panel | What it shows | Actions |
| :---- | :---- | :---- |
| Environments | The four environments and the version of each | Start, stop, connect |
| Services | State, health, logs and version of each service | Restart, rebuild, see errors |
| Facts | Live NATS subjects, with a filter | Replay from JetStream |
| Data | Each service's tables, read only | Audited test actions: give an item, reset a character, create an account |
| Simulations | The world map with its parts, load per cell and live handoffs; channels per region | Split, merge, drain, force a handoff, open the server view |
| Fleets | Session fleets, allocations, instances | Request a test session |
| Metrics | The main charts | Open Grafana |
| Deploy | The build of each environment | Push the current build |

This is the role Nakama's built-in console plays (players, storage, modules), but inside the editor and connected to the simulations. A Session of a play configuration includes the Go services in the processes environment, each with its own log ([[Standalone runtime and editor (Engine)#Play configurations and Simulate|Play configurations]]).

### Live coding on the server

* **Lua and data:** the editor pushes them, and the simulations reload at the TickBoundary.
* **Scenes:** the editor recooks the changed cells and pushes them; Streaming swaps the cells live.
* **Server C++:** the new build becomes an image; the coordinator starts new simulations and moves the parts to them by handoff, dropping nobody.
* **Go services:** a rolling deploy, or the service runs on the developer's machine plugged into the remote environment, receiving its traffic as if it were there, with breakpoints. mirrord does this for any process; Agones can register a local server in a cluster, and its SDK in local mode tests the lifecycle without Kubernetes.
* **Security:** an authenticated attach that records who did what (NET-11), a Control API with roles, and no attach in production.

### The Platform console and the Control API

The Platform's web console plugs in everything an operator needs: Nakama, Agones, the Grafana dashboards, servers and simulations, services, and the review queue of suspected cheaters ([[Security (Engine, Platform, Game)#Bots and scripts|Security]]). It replaces "one Grafana panel" as the operations screen; Grafana stays the charts inside it.

* **One Control API** (gRPC), formerly called the Developer API. The web console sees everything; the editor's Platform area uses the development part and live coding.
* **Roles** separate dev, ops and GM, and every write is audited: who, when, what and the result.
* **Panels plug in.** Each Platform plugin (Nakama, the allocator on Agones, the integrity mechanism) adds its panels and actions to the console through the Control API, without changing the console itself.
* **GM actions** go out as directives: kick, restriction or ban, with the reason recorded.

Packages: the Control API (PCTL-1) and the editor's Platform area (PDEV-1) in slice 52a; the console (PCON-1) with operations in slice 69 ([[Vertical-slice roadmap]]).
