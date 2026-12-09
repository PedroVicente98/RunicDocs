---
title: "Slice 16 · Live inspection and editing"
aliases:
  - "Slice 16"
tags:
  - "development"
  - "slice"
  - "progress/not-started"
slice: "16"
status: "Not started"
owners: "Engine"
created: "2026-12-09"
modified: "2026-12-09"
---

**Slice:** 16 · **Status:** Not started · **Packages done:** 0 of 7 · **Owners:** Engine

← [[Slice 15 · Scenarios]] · [[RunicGame — Development|All slices]] · [[Slice 17 · Editor essentials]] →

**Runnable result:** A component field or a state edited in the local world's World dock changes at the next tick; the metrics dock shows the local simulation and memory per module; a command typed in the console applies; tick rates come from the project's settings

**Proves:** Component field descriptions, state listing, development commands, Inspectors and Panels, a configurable clock

**Was (v4 number):** 11b

**Kind:** Godot replaced

### Packages

- [ ] **CORE-9** · Inspectors and the field vocabulary: plain field descriptions (name, type, place, unit, range, flags) that component descriptions (ECS-3), data schemas (CNT-2) and inspection records share; a registry where modules register Inspectors that describe their state as self-describing records of those fields with their values, read by the editor's Panels in the same process or through the attach channel · no issue · not started
    - Inspectors and the field vocabulary: plain field descriptions (name, type, place, unit, range, flags) that component descriptions (ECS-3), data schemas (CNT-2) and inspection records share; a registry where modules register Inspectors that describe their state as self-describing records of those fields with their values, read by the editor's Panels in the same process or through the attach channel
    - **Done when:** A reader that knows only the registry lists a test Inspector's records with their typed fields; an Inspector nobody reads costs nothing per tick
    - **Needs:** [[Slice 6 · Fixed-step clock|CORE-2]]
- [ ] **ECS-3** · Component field descriptions given once at registration (name, type, place in the struct, unit, range, and flags such as editable in development or hidden), from which ECS reads, writes, formats and parses a value by name; a listing of the declared states · no issue · not started
    - Component field descriptions given once at registration (name, type, place in the struct, unit, range, and flags such as editable in development or hidden), from which ECS reads, writes, formats and parses a value by name; a listing of the declared states
    - **Done when:** A component’s fields are read and written by name; a value round-trips through text; every declared state is listed with its category
    - **Needs:** [[Slice 7 · ECS and world coordinates|ECS-1]], [[Slice 7 · ECS and world coordinates|ECS-2]], CORE-9
- [ ] **SIM-9** · Development command queue: commands that set a component field by name, or set, toggle, clear, give a value to or retarget a state, applied in the Commands phase; compiled only into development builds; each write logged as a development command, the one exception to a state’s single owner · no issue · not started
    - Development command queue: commands that set a component field by name, or set, toggle, clear, give a value to or retarget a state, applied in the Commands phase; compiled only into development builds; each write logged as a development command, the one exception to a state’s single owner
    - **Done when:** A field set by a command reads back at the next tick; a state toggled by a command emits its facts once; a shipping build has no queue
    - **Needs:** [[Slice 8 · Moving entities|SIM-2]], ECS-3
- [ ] **SIM-10** · The simulation's Inspectors: the world summary, entities with their components and states, queries, command queues, physics bodies and the "see what the server sees" geometry, registered in Core's registry (EntityWorldInspector, PhysicsInspector) · no issue · not started
    - The simulation's Inspectors: the world summary, entities with their components and states, queries, command queues, physics bodies and the "see what the server sees" geometry, registered in Core's registry (EntityWorldInspector, PhysicsInspector)
    - **Done when:** The editor's World and Physics Panels show the same entities and bodies through the Inspectors as the simulation holds
    - **Needs:** CORE-9, ECS-3
- [ ] **SIM-13** · A configurable clock: the master rate and each domain’s rate come from the project’s configuration (the defaults are 60, 30, 20 and 10 Hz), and domains are named by their role (realtime, perception, slow) so gameplay counts ticks of a role, not of a fixed rate · no issue · not started
    - A configurable clock: the master rate and each domain’s rate come from the project’s configuration (the defaults are 60, 30, 20 and 10 Hz), and domains are named by their role (realtime, perception, slow) so gameplay counts ticks of a role, not of a fixed rate
    - **Done when:** A project that sets 64 Hz realtime runs its realtime phases 64 times a second with exact counts over a long run; no Engine code names a rate
    - **Needs:** [[Slice 6 · Fixed-step clock|SIM-1]]
- [ ] **EDT-18** · Live editing docks on the editor's local world: editable component fields and states (an edit becomes a development command), a metrics dock and a command console; the World and Physics Panels read Inspectors · no issue · not started
    - Live editing docks on the editor's local world: editable component fields and states (an edit becomes a development command), a metrics dock and a command console; the World and Physics Panels read Inspectors
    - **Done when:** A field edited in the World dock changes the local world at the next tick; a state toggles from the dock; the metrics dock shows the local simulation’s domains
    - **Needs:** [[Slice 11 · Physics view|EDT-3]], SIM-9, SIM-10
- [ ] **DEV-3** · Development console in the client overlay: development commands typed and applied to the client's own simulation (the editor's console reaches servers through the attach); memory counters per module in the overlay and the Metrics dock · no issue · not started
    - Development console in the client overlay: development commands typed and applied to the client's own simulation (the editor's console reaches servers through the attach); memory counters per module in the overlay and the Metrics dock
    - **Done when:** A typed command changes the client's local world at the next tick; the memory page lists each module's allocations
    - **Needs:** [[Slice 15 · Scenarios|DEV-2]], SIM-9

*Generated by `tools/sync_development.py` from the [[Vertical-slice roadmap]], the work packages and the GitHub issues. Change those, then run it again.*
