---
title: "Slice 30 · Transport and online interfaces"
aliases:
  - "Slice 30"
tags:
  - "development"
  - "slice"
  - "progress/not-started"
slice: "30"
status: "Not started"
owners: "Engine"
created: "2026-12-09"
modified: "2026-12-09"
---

**Slice:** 30 · **Status:** Not started · **Packages done:** 0 of 6 · **Owners:** Engine

← [[Slice 29 · Play configurations and game modules]] · [[RunicGame — Development|All slices]] · [[Slice 31 · Replication and attach]] →

**Runnable result:** RunicClient reaches RunicServer over GameNetworkingSockets, now in the Engine's Network, with the network conditioner; the online interfaces start with the Local backend, which issues and verifies local tickets; the integrity channel is ready for an optional client anticheat

**Proves:** Transport interface, the GameNetworkingSockets transport, the connect-ticket format, OnlineBackend and the Local backend

**Was (v4 number):** 12

**Kind:** Changed

### Packages

- [ ] **NET-1** · Transport interface, tick-safe ingress and egress queues, connect-ticket hook, the Network layer; the interface and hook ship as the header-only Runic::NetworkTransport target (Core types only) · no issue · not started
    - Transport interface, tick-safe ingress and egress queues, connect-ticket hook, the Network layer; the interface and hook ship as the header-only Runic::NetworkTransport target (Core types only)
    - **Done when:** A loopback transport passes ping and echo tests
    - **Needs:** [[Slice 6 · Fixed-step clock|SIM-1]]
- [ ] **NET-12** · Network conditioner in front of the transport interface: latency, jitter, loss and bandwidth per connection, set from play configurations, for any transport · no issue · not started
    - Network conditioner in front of the transport interface: latency, jitter, loss and bandwidth per connection, set from play configurations, for any transport
    - **Done when:** A preset of 150 ± 20 ms with 1% loss measures within tolerance over loopback and GameNetworkingSockets
    - **Needs:** NET-1
- [ ] **PTR-1** · GameNetworkingSockets transport in Runic::Network, behind the transport interface: the production transport between processes (moved from the Platform on 9 December 2026) · no issue · not started
    - GameNetworkingSockets transport in Runic::Network, behind the transport interface: the production transport between processes (moved from the Platform on 9 December 2026)
    - **Done when:** A client and a local server exchange reliable and unreliable messages in separate processes
    - **Needs:** NET-1
- [ ] **PTR-2** · Connect tickets in the Engine: the ticket format and its verification inside the simulation (signature, expiry, key ID) against a configured set of public keys; the Local backend signs with a local key, the Platform with its own · no issue · not started
    - Connect tickets in the Engine: the ticket format and its verification inside the simulation (signature, expiry, key ID) against a configured set of public keys; the Local backend signs with a local key, the Platform with its own
    - **Done when:** Bad or expired tickets are rejected with no service call; a ticket from either issuer is accepted when its key is configured
    - **Needs:** PTR-1
- [ ] **ONL-1** · Runic::Online: the OnlineBackend interfaces (Identity, Directory, Matchmaking, Tickets, the service port's backend, CoordinatorLink) and the Local backend: local tickets signed with a local key or open connections on a local network, a directory from a file, a direct address or local-network discovery; its service-port handlers and fixed split are wired when SIM-5 and DSIM-3 arrive · no issue · not started
    - Runic::Online: the OnlineBackend interfaces (Identity, Directory, Matchmaking, Tickets, the service port's backend, CoordinatorLink) and the Local backend: local tickets signed with a local key or open connections on a local network, a directory from a file, a direct address or local-network discovery; its service-port handlers and fixed split are wired when SIM-5 and DSIM-3 arrive
    - **Done when:** A client connects with a local ticket and is refused with a forged one; a client finds a server through the file and through local-network discovery
    - **Needs:** NET-1, PTR-2
- [ ] **NET-9** · Client-integrity channel: opaque messages between a client-side and a server-side integrity provider (a client anticheat the developer chooses; the Engine ships none), on their own lane with a budget; a server hook lets the provider close a connection. No provider types in public headers. · no issue · not started
    - Client-integrity channel: opaque messages between a client-side and a server-side integrity provider (a client anticheat the developer chooses; the Engine ships none), on their own lane with a budget; a server hook lets the provider close a connection. No provider types in public headers.
    - **Done when:** A test provider exchanges messages through the channel and closes a connection it rejects
    - **Needs:** NET-1

*Generated by `tools/sync_development.py` from the [[Vertical-slice roadmap]], the work packages and the GitHub issues. Change those, then run it again.*
