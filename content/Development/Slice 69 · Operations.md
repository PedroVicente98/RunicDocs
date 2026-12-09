---
title: "Slice 69 · Operations"
aliases:
  - "Slice 69"
tags:
  - "development"
  - "slice"
  - "progress/not-started"
slice: "69"
status: "Not started"
owners: "Engine, Platform"
created: "2026-12-09"
modified: "2026-12-09"
---

**Slice:** 69 · **Status:** Not started · **Packages done:** 0 of 8 · **Owners:** Engine, Platform

← [[Slice 68a · Dynamic channels]] · [[RunicGame — Development|All slices]] · [[Slice 69a · Nakama and session fleets]] →

**Runnable result:** Fleets on Agones, the Platform's web console with Grafana plugged in, staging attach and the remote environment with live coding; the local cluster with kind or k3d

**Proves:** Staging attach, the plugin's lifecycle, metrics export, infrastructure, the console

**Was (v4 number):** 39

**Kind:** Changed

### Packages

- [ ] **NET-11** · Staging attach: the attach channel authenticated for staging servers (credentials, encryption, a record of who did what) and a list of many servers to pick from; never compiled into production · no issue · not started
    - Staging attach: the attach channel authenticated for staging servers (credentials, encryption, a record of who did what) and a list of many servers to pick from; never compiled into production
    - **Done when:** Attaching to a staging server succeeds with credentials and fails without them; a production build has no endpoint
    - **Needs:** [[Slice 31 · Replication and attach|NET-7]]
- [ ] **PBND-2** · The plugin's lifecycle layer: Agones SDK ready, health and shutdown, plus a local stub mode for development without Agones · no issue · not started
    - The plugin's lifecycle layer: Agones SDK ready, health and shutdown, plus a local stub mode for development without Agones
    - **Done when:** Against the Agones local SDK server the layer reports Ready, sends health pings and drains on shutdown; the stub mode runs with no Agones
    - **Needs:** [[Slice 51 · Service foundation and the plugin|PPLG-1]]
- [ ] **PBND-3** · Prometheus endpoint for the Core metrics registry (tick-domain timings, and the network metrics the attach channel records); it works without the Platform, and the plugin registers it with the cluster's scraping · no issue · not started
    - Prometheus endpoint for the Core metrics registry (tick-domain timings, and the network metrics the attach channel records); it works without the Platform, and the plugin registers it with the cluster's scraping
    - **Done when:** A scrape returns time per tick domain in Prometheus format
    - **Needs:** [[Slice 6 · Fixed-step clock|CORE-2]], [[Slice 6 · Fixed-step clock|SIM-1]]
- [ ] **PINF-2** · Agones fleets, Kubernetes manifests, Prometheus and Grafana dashboards; the local cluster profile (kind or k3d) and the remote environment profile · no issue · not started
    - Agones fleets, Kubernetes manifests, Prometheus and Grafana dashboards; the local cluster profile (kind or k3d) and the remote environment profile
    - **Done when:** A fleet runs in a development cluster, servers report Ready, and Grafana shows time per tick domain; the same profile starts on kind
    - **Needs:** PBND-2, PBND-3
- [ ] **EDT-19** · Staging attach docks: credentials and a server picker over many staging servers · no issue · not started
    - Staging attach docks: credentials and a server picker over many staging servers
    - **Done when:** The editor attaches to a staging server with credentials and is refused without them
    - **Needs:** [[Slice 31 · Replication and attach|EDT-13]], NET-11
- [ ] **SIM-7** · Behavior counters: modules and the project register small per-player counters (histograms, counts, route fingerprints). The Simulation keeps them in fixed memory and flushes one compact summary per player per interval through the service port. Enqueue only; when the queue is full the oldest summaries are dropped and counted. · no issue · not started
    - Behavior counters: modules and the project register small per-player counters (histograms, counts, route fingerprints). The Simulation keeps them in fixed memory and flushes one compact summary per player per interval through the service port. Enqueue only; when the queue is full the oldest summaries are dropped and counted.
    - **Done when:** Summaries flush on the interval with no measurable tick cost, and a RunicBot session shows in them
    - **Needs:** [[Slice 52 · Accounts|SIM-5]], [[Slice 68 · Battle scale|CLI-9]]
- [ ] **PBND-5** · Behavior summaries from the service port published to NATS on a lossy stream; never blocks a tick; drops under backpressure and counts the drops. · no issue · not started
    - Behavior summaries from the service port published to NATS on a lossy stream; never blocks a tick; drops under backpressure and counts the drops.
    - **Done when:** Summaries from a simulation reach a test subscriber, and a stalled subscriber never slows the simulation
    - **Needs:** [[Slice 57 · Quests|PBND-4]], SIM-7
- [ ] **PCON-1** · The Platform's web console: servers, simulations, fleets, services and the review queue over the Control API, with Nakama, Agones and Grafana plugged in as panels · no issue · not started
    - The Platform's web console: servers, simulations, fleets, services and the review queue over the Control API, with Nakama, Agones and Grafana plugged in as panels
    - **Done when:** An operator sees a fleet's servers and a simulation's load and acts through an audited directive
    - **Needs:** [[Slice 52a · Platform area and Control API|PCTL-1]], PINF-2

*Generated by `tools/sync_development.py` from the [[Vertical-slice roadmap]], the work packages and the GitHub issues. Change those, then run it again.*
