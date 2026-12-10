---
title: "Networking: stack, sessions and responsiveness"
tags:
  - "architecture"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-10"
---

Clients talk directly to their simulation through the Engine's transport interface, implemented in the Engine's Network on GameNetworkingSockets (decided 9 December 2026: the transport, tickets and links moved from the Platform, so the Engine runs any online game on its own); the player's own actions feel instant through prediction that runs the game's shared code, plus an input queue.

### Stack (decided)

| Piece | Owner | Used for |
| :---- | :---- | :---- |
| Transport interface | Engine | The only door between a process and the network; tick-safe ingress and egress queues |
| GameNetworkingSockets transport | Engine (Network, PTR-1) | Real-time UDP, client ↔ simulation and simulation ↔ simulation: reliable and unreliable messages, encryption, congestion control |
| Loopback and local transports | Engine | Single-player inside the client process; links between simulations in one process or on one machine |
| Connect tickets | Engine (format and verification, PTR-2); the issuer is the online backend | Local tickets from the Local backend, real ones from the Platform |
| Network conditioner | Engine (NET-12) | Latency, jitter, loss and bandwidth per connection, for any transport, set from play configurations |
| Replication, interest, prediction, handoff roles | Engine | What to send, to whom, and how clients correct themselves |
| Realtime message encoding | Engine | Every message on the realtime connection, envelope included: inputs, snapshots, deltas, simulation-link messages |
| Protobuf contracts | Platform (games add messages) | Service APIs and published facts; never per-tick traffic |
| gRPC | Platform SDK | Calls that need an answer: load character, consume item, commit trade, allocate instance |
| NATS | Platform SDK | Publish and subscribe without an answer; JetStream only where replay is required |
| Go services | Platform and Game | Core services and game services |
| Agones and Kubernetes | Platform | Simulation lifecycle, placement, fleets, configuration |

Runic::Network encodes every message on the realtime connection, envelope included; high-frequency payloads are bit-packed and quantized. Protobuf (Platform Contracts) defines service APIs and published facts, never per-tick traffic.

### Sessions

1. The client gets a signed, short-lived connect ticket for its simulation from the online backend: with the Platform, the Launcher logs in and the directory hands out the ticket and the simulation's address; with the Local backend, the ticket is signed with a local key, or a local network accepts open connections ([[Online interfaces, game shapes and services (Engine, Platform)]]).

2. The client opens a transport connection directly to the simulation and presents the ticket first. There is no gateway; an edge relay can be put in front later, with the directory handing out the relay's address (decided 9 December 2026, [[Online interfaces, game shapes and services (Engine, Platform)#Direct connection and gateways|Direct connection and gateways]]).

3. The simulation checks the ticket locally (signature, expiry and key ID against the configured public keys), with no service call in the hot path.

4. The WorldSession survives handoffs: one authoritative connection plus up to three candidate connections near borders. A move to another channel of the region, when the game uses channels, is a transfer like a handoff, announced to the player ([[Automatic simulations and channels (Engine, Platform)#Channels per region|Channels]]).

| Traffic | Delivery |
| :---- | :---- |
| Movement input and transform state | Unreliable, sequenced; the latest wins |
| Skill and interaction commands | Reliable or acknowledged per command type |
| Facts (damage, death, skill result) | Reliable |
| Snapshots | Unreliable deltas against the last acknowledged state |
| Handoff and authority control | Reliable, ordered, with authority epochs |

### Client prediction and reconciliation (decided)

* Prediction runs the game's Shared module (RunicGame::Shared in RunicGame), the same code the server runs, with only a subset of systems enabled: the local player's movement, its own skill timelines and nearby collision, plus other entities while the player interacts with them (NET-13). There is no separate copy to keep in sync.

* The client applies its own input immediately and keeps a short history of numbered inputs; the server returns authoritative state with the last input it processed, and the client replays the inputs after it.

* Any disagreement — collision with another player, knockback, CC, a failed speed check — is corrected: small errors blend, large ones snap.

* Skill starts are predicted cosmetically and cancelled in the rare case the server refuses.

* Speed and teleport hacks are stopped by server validation of every movement, independent of prediction.

### Input queue (decided)

* The buffer lives in Runic::Combat, which knows each ability’s phases and cancel requests; Network only carries the inputs. Its depth, window and priority classes come from the Game. The client may send the next action before the current one ends, inside the window (e.g., 200–400 ms).

* RunicGame uses one slot: the server keeps at most one buffered action per character and starts it on the first tick it is legal, so at most 33 ms late.

* A buffered action is validated when it starts, not when it arrives; a restriction in between (in RunicGame, a stun) cancels it.

* Priority inputs the Game names (in RunicGame, Dodge and Guard) skip the buffer when the current ability allows the cancel.

* Regional datacenters keep typical latency low, which is what makes ServerTime hit timing comfortable.
