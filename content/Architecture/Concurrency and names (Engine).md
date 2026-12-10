---
title: "Concurrency and names (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
created: "2026-12-09"
modified: "2026-12-10"
---

How work crosses threads, how every name is chosen, and the glossary of the names the API uses. Decided on 5, 8 and 9 December 2026. Each name of the API also gets a short definition in its header comment, and each module's README a glossary of its own names. The threading model itself is in [[Simulation core clock and threads (Engine)]].

### Queues between threads

Every large flow gets its own queue between two fixed threads; the main thread's queue is for occasional work only; deferred lists stay on one thread and use no synchronization.

* **PostToMainThread.** `ApplicationHost::PostToMainThread(task)` puts a task into the MainThreadQueue (bounded, many producers, one consumer). The main thread drains it at the EndOfFrame. It replaces Hazel's SubmitToMainThread and the earlier proposal PostToSafePoint, which did not say a thread or a queue was involved.
* **"Safe point" is gone.** It becomes three names that say when: EndOfFrame (the end of the Application's frame), TickBoundary (between two ticks of the simulation) and SyncPoint (inside a tick, between system phases, in Flecs' vocabulary). Decided on 8 December 2026.

| Kind of communication | When | In Runic | Cost |
| :---- | :---- | :---- | :---- |
| Queue to the main thread (MPSC, bounded) | Occasional work from another thread that needs the main thread | An asset finished loading; the editor's file watcher | One uncontended lock per frame, tens of ns (estimate) |
| A flow's own queue (SPSC) | A continuous flow between two fixed threads | Network to the tick; I/O to Streaming, applied in the tick | Per item, lock-free |
| Latest-value exchange (three slots) | Different rhythms where only the latest value matters | Presenter to renderer: already three slots and an atomic exchange | One atomic exchange per frame |
| Deferred list on one thread | A change asked for now and applied in another phase or tick | The simulation's command queue (the Commands phase); layer changes at the EndOfFrame | No synchronization |
| Immutable shared read | Data that never changes after it is published | Cooked cells, settings, definitions | Zero on read; a pointer swap on publish |
| Parallel work in a phase | Splitting one system into chunks | The worker pool, chunks of 256, merged in a fixed order | Measured in slice 13 |

Slice 1 creates the MainThreadQueue and writes this table as Core's concurrency note, with a ThreadSanitizer test for every primitive; the "safe point" renames go with slice 0's. The detailed threading design (architecture, code, every game operation and the directional diagram) comes before the MainThreadQueue's contract ([[Open questions#Engine|Open questions]]).

### Naming rules

Decided on 5 December 2026, with a name review in slice 0 while the rewrite already touches the code that uses the names.

* **A name says what the thing holds or does,** in domain words: Spatial (space), not World; attach channel, not Diagnostics.
* **Everything that crosses threads says how:** ...Queue, with producers and consumers in the type name (SpscQueue, MpscQueue), ...Exchange (only the latest value) or Atomic.... It says whose it is: MainThreadQueue, NetworkInbox.
* **Methods say the direction:** Post (from any thread to the owner), Drain (only the owner), Publish and AcquireLatest (on an exchange).
* **A deferred list on one thread never uses concurrency words:** CommandList, DeferredChanges. It is processed later, in another phase or tick, on the same thread.
* **Read-only shared data says so:** ...Snapshot, immutable once published.
* **Vague suffixes** (Manager, Helper, Util, Hub, Data) only with a qualifier, or replaced.
* **Engine jargon** (ECS, presenter, extraction, cooking) is fine when it is an industry term and sits in the module's glossary.

### First rename list

| Today | Becomes | Why |
| :---- | :---- | :---- |
| Runic::World (module) | Runic::Spatial | It holds space: coordinates, cells, the index, volumes (234 uses in 54 files on the preview branch) |
| PostToSafePoint (a proposal) | PostToMainThread and MainThreadQueue | Names the thread and the queue |
| "safe point" (LayerStack, threading model) | EndOfFrame, TickBoundary, SyncPoint | Says when |
| Diagnostics layer (Network) | AttachChannel | Says what it is |
| Inspection providers; WorldInspector, PhysicsInspector | Inspector for the data, in the module, and Panel for the screen, in the editor, both registered in Core: EntityWorldInspector and PhysicsInspector, EntityWorldPanel and PhysicsPanel; "Provider" goes (decided 9 December 2026) | Data and screen are different things with different owners |
| EventHub | Kept (owner, 10 December 2026) | `Runic::Events::EventHub`, in the Events module: one per simulation, holding its event buffers and the sequence their IDs come from; the Simulation flushes it at its barriers |

**They stay:** ECS::EntityWorld (Flecs' world), WorldRegistry and WorldInfo (they register worlds, which are spaces with a Core ID) and PhysicsBridge (bridge is the industry's word). The preview branch's headers declare 339 types, counted at d6f7e8e, GodotBridge's and GodotTools' included, which leave with Godot.

### Glossary of names

| Name | What it is |
| :---- | :---- |
| EndOfFrame | The point at the end of each Application frame where the main thread drains the MainThreadQueue and applies what is pending: layers, windows, reloaded assets |
| TickBoundary | The point between two ticks of a simulation. Service results, Lua and data reloads, assignments and handoffs enter here; none of them runs in the middle of a tick |
| SyncPoint | A point inside a tick, between system phases, where the ECS applies deferred commands; the name Flecs and Unity use |
| PostToMainThread | The method that schedules a function on the main thread; it runs at the next EndOfFrame |
| MainThreadQueue | The object that holds those functions until the EndOfFrame |
| AttachChannel | The channel between the editor and a development process, for inspection, commands and debug streams; never present in a shipping build |
| Inspector | The inspection data a module registers in Core: what can be read and edited in it, with no screen |
| Panel | The editor screen that shows an Inspector, in ImGui, in an editor module |
| Runic::Spatial | The former Runic::World: the spatial index, cells, volumes and queries |
| Fact | What happened in a simulation, such as Death or ItemPicked, with a stable ID. Always emitted and consumed in the same tick; it leaves the process only if something listens |
| Operation | A durable request with an ID, such as GrantLoot. It leaves through the service port and its result returns at the TickBoundary; repeating it duplicates nothing |
| ServicePort | A simulation's service port: the outbound queue of operations and the inbound queue of results |
| OnlineBackend | The Engine's interface for what is online: identity, directory, matchmaking, tickets, the service port and the coordinator. It has the Local backend and the RunicPlatform plugin's |
| CoordinatorLink | A simulation's channel to the coordinator: it sends load per cell and receives assignments with an epoch |
| Part | The set of cells one simulation owns; the coordinator splits and merges parts by load |
| Channel | A copy of one region, opened and closed by load; nobody linked to a fight changes channel |
| Control API | The Platform's control API, with roles and audit; the web console and the editor's Platform area use the same one |
| Launcher | The login and update program. "Client" is only the game |
| `<Game>Server`, `<Game>Client` | A game's shipping executables, with the Engine and the game's modules linked together; in RunicGame, RunicGameServer and RunicGameClient |
| Source/Boundary/ | The part of each module derived from Godot that talks to the rest of the Engine, in Runic types; where studying the module starts |
