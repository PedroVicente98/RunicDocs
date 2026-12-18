---
title: "Engine systems from Unity and Unreal (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
created: "2026-12-09"
modified: "2026-12-18"
---

Ten systems added on 3 December 2026 from the comparison with Unity and Unreal, plus PCG, each a slice of its own, placed where its dependencies allow ([[Vertical-slice roadmap]]; since 18 December 2026 the play configurations, game modules and the camera come before Godot parity). Each section follows the same order: what it is, what was already planned, what is added, who owns what, how it connects and a worked example. The examples use neutral test content; RunicGame's versions are slices of the Game track.

| System | What it is | Slices |
| :---- | :---- | :---- |
| [[#Multiplayer play mode]] | One button starts simulations, clients and bots from a saved configuration, with a network conditioner per client; two simulations sharing a border in one click | 29, 32, 66 |
| [[#Content delivery]] | IDs and labels, one catalog per build, patches with only changed packages, Prefetch(label), on-demand packs and pack unlocks through the Platform, with signed links that expire | 54 |
| [[#Data assets and authoring tools]] | The table view, curves as a field type, find references; gameplay never writes a definition | 44 |
| [[#Prediction of other entities and generic rollback]] | A mode per entity (interpolated, predicted, owner-predicted), switched at run time (a grab, a ship's deck), and automatic rollback of marked components | 34 |
| [[#Camera system and in-game cutscenes]] | Shots as definitions, a brain that picks and blends by priority, a shot per movement mode, two-target framing, collision, impulses and cutscene shots that never pause the server | 28, 56 |
| [[#Data layers]] | Content sets that come and go when a world-state value changes (a festival, a burned village), in three states, with a dock; no per-player phasing | 46 |
| [[#PCG for world dressing]] | A graph as data run by the Cooker, an override layer with stable IDs (edits survive regeneration) and grass grown on the client | 48 |
| [[#AI state layer and smart-object slots]] | States (routine, alert, combat, flee, return) over the behavior trees; slots on objects (sit, sell, watch) with the same reservation as players' interactions; only in active cells | 61, 62 |
| [[#Gameplay tags and cues]] | Tag requirements as data, renames with a redirect, persistent cues that follow replicated state (zero extra bytes) and one ID per predicted action | 36, 40 |
| [[#Abilities the GAS additions]] | Tag rules on abilities, one effect definition, prediction keys only where the UI predicts, and waits as data instead of Ability Tasks: a phase that ends on a condition and hands off as data | 36 to 40 |

### Multiplayer play mode

One button starts a whole local MMO from a saved play configuration: several simulations, clients and bots. It is an Engine feature every project gets, and the test project uses it like any game.

**What it is.** Unity's Multiplayer Play Mode starts up to three extra players from the editor as separate processes, with no build, each with a role. Unreal's Play In Editor does the same with server modes and network emulation.

**Already planned:**

- The development attach (NET-7, EDT-13, slice 19): the editor attaches to the server and to each client and edits them live.
- BUILD-3 (slice 16): named scenarios start servers and clients together, and CTest runs them headless.
- The v4 Run button: compile what changed, cook what changed, keep the local services up, connect a development client with a development ticket.
- Live attach (NET-7) and staging attach (NET-11), RunicBot, and simulated lag as a test condition of NET-3.

**Added:**

- **Play configurations as project data.** Each names its simulations (count and how the region splits between them), clients (character, spawn, role), bots (count and brain), services (stubs or the local stack), a network preset per client, the window layout and the docks to open.
- **Two simulations sharing a border, from the editor.** Handoff, ghosts and cross-border combat become one click, the case Unity's single-server tool cannot do.
- **A network conditioner in front of the transport interface.** Latency, jitter, loss and bandwidth per client, so it works with any transport.
- **Scenarios are play configurations.** A scenario is a configuration plus a test world plus checks. Running a scenario lives in the RunicEditor for every project; there is no "Run this scene" anywhere ([[Engine, Platform and the game project (Engine, Platform, Game)#Engine and game boundary|Engine and game boundary]]).

**How it connects.** It drives the incremental cook and build ([[Standalone runtime and editor (Engine)#From creating a project to shipping a patch|the pipeline]]), the development tickets, RunicBot, the attach docks and the prediction work: a preset with 150 ms is how prediction and rollback get tested.

**Example: "Border fight".** Two simulations split a test region at x = 0. Client 1 (dev1) starts in A with no added lag; client 2 (dev2) starts in B with 150 ± 20 ms and 1% loss. One RunicBot process runs 20 bots fighting on the border, with stub services. Play recooks the changed cells, then starts five processes: two simulations, two client windows and the bot process. The attach docks open on both simulations.

### Content delivery

Content is found by ID and label, listed in a catalog and downloaded when needed. A patch ships only changed packages, a boss arena loads before the fight, and hidden content stays off players' disks until it is unlocked.

**In plain terms.** Content delivery moves files, never simulation state: replication (NET-2) and handoff (DSIM) carry the world between server and clients. Delivery decides which cooked files a player has and how new ones reach them:

1. **Cook.** The Cooker packs cooked content into packages, grouped by label, such as boss:kraken or region:greenvale.
2. **Catalog.** Each build writes one catalog: for every content ID, its package, hash, size and URL.
3. **Install and patch.** The launcher downloads the catalog first, then only the packages whose hash changed. A content-only patch ships no new executable.
4. **Play.** The client resolves every ID through the catalog. Streaming asks for each cell's packages, and Prefetch(label) loads a boss arena before the fight.
5. **On-demand packs.** A pack marked on-demand is left out of the install; the client downloads it when the server says it is needed.
6. **Pack unlocks, formerly "gated packs".** For a gated pack, the Platform first checks that the account unlocked that content, then signs a download link that expires. Without the unlock there is no link, so the files never reach that player's disk.

**What it is.** In Unity's Addressables every asset gets an address and labels. A build packs them into bundles plus a catalog that maps each address to its bundle, hash and URL. The game loads by address or label, and a content update ships a new catalog and the changed bundles, with no new executable.

**Already planned:**

- ContentId with engine: and game: namespaces (CNT-1): this is already the address.
- AssetId, handles and cache (ASSET-1); random-access packages with manifests, client and server package selection and asynchronous reads (ASSET-2).
- Cooked manifests, region headers and cell files (COOK-3), signed with per-file hashes; incremental cooking (COOK-8).
- The launcher that verifies and repairs (GAME-3), and the rule that unreleased content never ships in a client build (COOK-4).

**Added:**

- **Labels.** Definitions and assets carry labels such as boss:kraken, event:winter or region:greenvale. The Cooker groups packages by label, and the runtime offers Prefetch(label), IsReady(label) and Release(label).
- **A catalog per build.** The cooked index from ID to package, hash, size and URL. The client loads it at login and resolves every ID through it; a content-only update is a new catalog plus the changed packages.
- **On-demand packs.** A pack marked on-demand is not in the base install. The client downloads it when the server says it is needed, and the Platform serves it only to accounts that unlocked it, through signed URLs that expire.
- **A duplicate report.** The Cooker lists any asset packed into two packages, with the bytes it wastes.

**Who owns what.** Engine: labels, catalogs, on-demand loading. Platform: gated delivery and the CDN. Game: which content carries which labels and which packs are gated.

**How it connects.** Streaming asks the catalog for each cell's packages. A data layer's content can be its own pack, prefetched before the event starts. PCG output and cooked cells are packages like any other. In play configurations the client reads loose cooked folders; packaged builds use the catalog.

**Example: the hidden island.** [[Security (Engine, Platform, Game)|Security]] already assumes everything shipped in the client gets datamined. Make region:hidden_isle an on-demand, gated pack of, say, 200 MB. When a party heads into the fog toward it, the server marks the pack as needed for their accounts; at 50 Mbps it arrives in about 32 s, while the crossing plays. Anyone who never unlocked it never received it, so there is nothing to datamine.

### Data assets and authoring tools

Runic definitions already behave like Unity's ScriptableObjects: data files outside scenes, shared by many entities. The additions are three tools and one rule, and none of them changes a file format or runtime behaviour.

**What it is.** A ScriptableObject is a data asset saved as a file, edited in the inspector and referenced by many objects: an item, a skill, a loot table. Its classic trap is that a change made while playing leaks into the asset. Unreal's equivalents are Data Assets, Data Tables and Curve Tables.

**Already planned:**

- Definitions are Flecs prefabs, so an instance inherits from its definition through IsA and can override fields.
- Schema-backed files in Data/ with inspectors generated from schemas (EDT-6, slice 43).
- ContentIds and registries that report duplicate and unknown IDs with their source (CNT-1); versioned schemas, validation and live reload (CNT-2).
- One field vocabulary for components, schemas and inspection (CORE-9), and one registration feeding the runtime, the editor's palettes and the Cooker's checks.

**Added:**

- **Table view.** Every definition of one schema as rows, fields as columns: sort, filter, edit many rows at once, paste from a spreadsheet. It writes the same Data/ files through the same API and validates each cell.
- **Curves as a field type.** Keys plus interpolation, drawn in a curve editor: XP per level, damage by level, drop rates. Content bakes each curve to a table at load, so evaluating one costs a lookup.
- **Find references.** Which quests, loot tables, spawn rules and Lua scripts use this item, read from the Cooker's dependency graph. It also warns before a rename or delete.
- **Rule: gameplay never writes a definition.** Live reload may replace one; live state lives only in components.

**How it connects.** Tag requirements, effect definitions, camera profiles, PCG rules and data layers are all definitions, so they get the table view and find references for free. Labels for content delivery are fields of definitions too.

**Example: rebalancing tier-3 swords.** Filter the table view to weapon:sword (40 rows) and select the 12 tier-3 rows. Set their damage curve to curves:sword_t3, then shape it in the curve editor from level 1 to 50. Saving writes 12 Data/ files and one curve file; the running server reloads them in under a second. Find references on the curve then lists the 12 swords and the two quest rewards that grant them.

### Prediction of other entities and generic rollback

Today only your own character, its skill timelines and nearby collision are predicted. The additions let any entity be predicted while you interact with it, and make rollback automatic for every component declared as predicted.

**What it is.** In Unity's Netcode for Entities you mark fields as replicated, with quantization and smoothing, and choose per entity: interpolated, predicted or owner-predicted. Each frame the client rolls predicted entities back to the last server snapshot and re-simulates up to the present; generated code does the saving and restoring. Prediction switching moves an entity between interpolated and predicted at runtime.

**Already planned, and stronger than Unity's for an MMO:**

- The replication registry (SIM-6) and state declarations: replication, handoff and persistence come from one declaration.
- Snapshots with quantization and deltas against the last acknowledged state (NET-2); prediction and reconciliation with input history, replay, and blend or snap (NET-3); interest and budgets (NET-4).
- The prediction subset running the game's Shared module, the same code as the server (SIM-4, CLI-3, slice 33); attributes that declare a prediction flag (GPL-2).
- Adaptive interpolation delay, about 70 ms by default, a setting ([[Ping resolution (Engine, Game)#Adaptive interpolation delay|Ping resolution]]); handoff, ghosts and authority epochs across simulations, which Unity's single server never needs.

**Added:**

- **A prediction mode per entity:** interpolated (the default for remote entities), predicted, or owner-predicted (predicted only for its owner: your projectile, your summon, the ship you steer).
- **Prediction switching:** an entity becomes predicted while the local player interacts with it (a grab, the deck you stand on, a crate you push) and goes back to interpolated with a short blend.
- **Generic rollback:** a component flagged predicted in its declaration is saved every tick in a ring buffer and restored before replay. A new predicted system needs no hand-written reconciliation; blend or snap stays a per-component choice.
- **The ship case, missing today.** Your character runs about half a round trip ahead and remote entities about 70 ms behind. At 100 ms ping, a ship at 5 m/s is about 0.6 m from where your predicted feet expect the deck; the ship you are on becomes predicted.

**Cost, estimated.** A ring buffer of 32 ticks holds about one second at 30 Hz; a 64-byte movement state then needs 2 KB per predicted entity, so 20 entities need 40 KB. A correction at 100 ms ping replays 3 ticks, and 6 at 200 ms.

**How it connects.** Network presets in play configurations are how it gets tested. The camera follows the predicted position, so switching never shakes it. Abilities keep cosmetic predicted starts, and predicted cues use the action ID to play once (tags and cues, below).

**Example: a grab.** You grab an enemy player. On your screen the enemy switches to predicted, so both bodies move with your input at once. If the server refuses because the enemy dodged first, your client restores the enemy's state from the server and blends over about 0.1 s. On release the enemy returns to interpolated.

### Camera system and in-game cutscenes

Cameras become data: many virtual cameras, each one shot with a priority, and one brain on the client that shows the best shot and blends between them. Gameplay, mounts, ships and cutscenes all use the same system, on the client only, at no server or network cost.

**What it is.** In Unity's Cinemachine you place virtual cameras, each describing a shot: how it follows, where it looks, its lens and its noise. The brain on the real camera shows the highest-priority live shot and blends to the next with a cut, an ease or a curve. Extensions add collision avoidance, bounds and impulses (shake fired by events), and cutscenes sequence shots on a timeline.

**Already planned:**

- A camera in Runic::Client (CLI-1) and "camera rules" in RunicGame::Client; Open questions lists camera rules as having no package yet.
- Client-only hitstop and camera shake on predicted hits (Ping resolution).
- Cutscenes as server sequences with client presentation: the server runs the sequence and emits presentation cues; the client plays camera, animation, dialogue, music and UI.
- A camera kept close to the character with no distant zoom, and a photo mode only out of combat (proposal).

**Added:**

- **Shots as definitions:** targets, body (follow, orbit, fixed, rail), aim (look-at, composer, group framing), lens, noise, priority, and blends in and out.
- **The brain:** each frame it picks the active shot by priority and condition, blends, and hands the result to extraction as the RenderFrame camera.
- **A shot per movement mode:** walk, sprint, glide, flight, mount, swim, climb and ship, switched by the mode the client already knows.
- **Two-target combat framing:** your action target and your Ward kept in view (Game data).
- **Collision and bounds:** the camera pulls in around cliffs, cave walls and interiors using the client's nearby collision; bounds keep it inside boss rooms.
- **Impulses:** shake as data with distance falloff, fired by cues: hits, explosions, an earthquake.
- **Cutscene shots:** rails, dollies and look-ats placed in the world and played by a GameplayFlow cutscene, blending out of each player's camera and back, like Red Dead Redemption 2's in-engine scenes. The world keeps running for everyone else.

**Who owns what.** Engine: shots, brain, blends, collision, bounds, impulses, cutscene playback. Game: the shot definitions, the camera rules per mode, combat framing and cutscene content.

**How it connects.** It follows the predicted position, so prediction never shakes it. GameplayFlow cutscenes and cues trigger it. Shots are definitions, edited in the table view. Long rides and voyages could get an automatic cinematic camera, a Game rule built from the same pieces.

**Example: the kraken intro.** The raid crosses the arena trigger; the server's sequence locks the arena and emits the cue cutscene:kraken_intro. Each client blends from its own camera over 0.8 s into a dolly along the hull, cuts to a low shot as the kraken breaches with an impulse shake, and blends back over 1 s as combat starts. The server never pauses.

### Data layers

A data layer is a named set of world content that loads or unloads as a whole when a world-state value flips. Whole scenes switch, a festival, a burned village, a siege camp, without touching the cells around them.

**What it is.** Unreal's World Partition splits one map into a grid of cells streamed around players. Data Layers group actors into sets that are unloaded, loaded (in memory, hidden) or activated at runtime, and shown or hidden in the editor.

**Already planned:**

- Regions, sectors and sparse 3D cells of 64 m, cooked per cell, with a world manifest (COOK-3).
- Per-player activation volumes with hysteresis (WORLD-3) and budgeted streaming at the TickBoundary (STREAM-2); streaming kept separate from authority.
- World-state values: GameplayFlow can set one, the replication registry carries them (SIM-6), and an earthquake already flips a cave entrance between its closed and open models.

**Added:**

- **Layers in the editor.** Any placed entity can belong to one or more layers. A layer file in World/Layers/ gives its name, scope (the world or one region), default state and content labels.
- **Cooked per layer.** Each cell cooks into a base part plus one part per layer present in it; server and client load a layer part only while its layer is active.
- **Driven by world-state values.** A layer binds to a value, a flag or an enum such as village = intact, burning, ruined or rebuilt. When the server changes the value, it replicates in a few bytes, and server and clients load and unload the parts within their streaming budgets.
- **Three states:** unloaded, loaded (prefetched, hidden) and active, so a switch never pops.
- **A Layers dock:** show, hide or lock layers while editing, and preview the world in any state.

**Not added:** per-player phasing, where two players in one place see different worlds. Layers are the same for everyone in their scope.

**Who owns what.** Engine: layers, cooking, streaming and the dock. Game: which layers exist, the values that drive them and when they flip.

**How it connects.** A layer's content can ship as a labeled pack and be prefetched before its event. A layer can bring entities with NPC slots, so routines find a new market without new AI. PCG rules can target a layer, and cutscene shots can belong to one.

**Example: the winter festival in Greenvale.** The layer event:winter_festival holds 300 lanterns, 12 stalls and snow decals, bound to the flag festival.winter. Two hours before the start, clients near Greenvale prefetch its pack. At the start the server flips the flag; the stalls arrive with their Sell and Browse slots and vendors start using them. Flipping it back unloads the parts.

### PCG for world dressing

PCG places the world's dressing, trees, rocks, bushes and grass, from rules instead of a stored list. Your AI step keeps making the geography from the GIMP layers, the Cooker runs the rules, the client grows the grass, and your hand edits survive every regeneration.

**What it is.** Unreal's PCG is a node graph: sample points on a surface, spline or volume; filter them by density, slope, height, tags or distance; transform them; spawn meshes. The same inputs and seed give the same result, in the editor or at runtime. It is plain deterministic code, not AI, so it brings no AI into the editor.

**Already planned:**

- Spawn areas: a painted mask or volume points at a rule; the Cooker keeps candidate points on the ground, at an acceptable slope, clear of rocks and reachable on the navmesh (COOK-6); the runtime spawns from them (GPL-6). That is already a small PCG for interactive resources.
- Cooked vegetation, wetness and shoreline masks, and decorative vegetation drawn as MultiMesh at 48 bytes per instance (about 10 MB for a detailed region of 200,000 trees and rocks).
- In v4, a GDScript tool scatters vegetation and saves the result as ordinary content.
- Your own pipeline: GIMP layers (terrain type, elevation, biome, fauna, flora) feed an AI step that builds the terrain and places trees; hand-made places are marked; regions are regenerated in more detail and edited afterwards.

**Added, as decided:**

- **Three kinds of content, three makers.** Geography (terrain, cliffs, caves, rivers, roads) from the AI step; dressing from PCG rules; hand-made places from you, as markers and prefabs.
- **The graph is data.** Sample nodes (a jittered grid per cell, splines, volumes), filter nodes (a GIMP mask, slope, height, distance to roads, rivers and markers, noise), transform nodes, spawn nodes (MultiMesh sets, collision proxies, prefabs) and exclusions around hand-made places.
- **It runs in the Cooker.** The source of truth is rules plus masks plus your edits; the editor previews with the same code.
- **The override layer.** Each generated item has a stable ID: graph, node, cell and grid slot. Your edits are stored as overrides (delete, move, replace, add) and reapplied after every regeneration; an override whose item is gone is listed for review.
- **Grass on the client.** Grass, flowers, pebbles and debris are generated around the camera from seed and masks, never cooked and never on the server.
- **Split by consumer.** Anything with collision or gameplay meaning is cooked, so server and client agree; visual-only detail is the client's. Interactive resources stay spawn areas.

**Cost, estimated.** Placements stored as source would rewrite about 10 MB per detailed region at every regeneration; the rules are a few KB and each override tens of bytes. Grass cannot be cooked: one clump per m² over 600 km² is 600 million instances, about 29 GB at 48 bytes each.

**How it connects.** The same masks feed the AI step and PCG. Spawn-area candidate points reuse its sample and filter nodes. A rule can target a data layer (snow, festival). Collision proxies feed the server, the navmesh and camera collision. Cooked dressing ships in each cell's package.

**Example: north-facing pines.** The graph pcg:north_pines samples a 4 m jittered grid, 256 slots per 64 m cell. It keeps slots where the flora mask says conifer, slope is 10–35°, height is over 600 m and roads and markers are at least 10 m away; noise keeps about 40%. It spawns three pine variants with random yaw and 0.8–1.2 scale, plus trunk collision for the server. You delete three pines for a path and move one rock: four overrides. Next week density goes to 50% and the region regenerates: new pines appear, the three stay deleted and the rock stays where you put it.

### AI state layer and smart-object slots

Two additions on top of the behavior trees. A small state layer decides what an NPC is doing (routine, alert, combat, flee), and slots on interactable objects tell any NPC how to use them, so a new bench, stall or cart works for every NPC type without touching their behaviors.

**What it is.** Unreal's StateTree is a hierarchical state machine: states run tasks while active and change on events or conditions, and children are picked like a behavior-tree selector. Smart Objects put behavior in the object: a bench declares slots, and an NPC finds a free one, claims it, uses it and releases it.

**Already planned:**

- Runic::AI on BehaviorTree.CPP with working memory, wake, sleep and leash, intents turned into commands, utility choice and reactive combat (AI-1 to AI-6); decisions at 20 Hz; the AI editor with a live debugger (slice 60).
- GameplayFlow, already state-machine-like for encounters: trigger, conditions, actions, state transition, nested sequences.
- The Interactions API: interaction volumes, reach and permission checks, reservation and several options per interactable, for players.
- World routines, positions computed from world time, with player-caused exceptions stored by the Game's services.
- Your ambient plan: reactions written once for every relevant NPC type, and incidents that belong to an entity type (a broken wheel on any cart) and happen with no player nearby.

**Added:**

- **The state layer.** Per NPC, a few states such as Routine, Alert, Combat, Flee and Return, each running one tree, with transitions on events (a threat perceived, damage taken, leash distance). Claims, restrictions and timers belong to a state and are released when it exits. Authored as data in the AI editor and inspected live.
- **Slots on interactables.** A prefab declares slots: position and facing, an activity tag (Sit, Sell, Browse, Repair, Watch, Steer, Cook), who may use it as a tag requirement, the behavior played there and its duration. NPCs query free slots by activity and distance, claim one, walk to it, play it and release it.
- **One reservation for everyone.** Slots share the Interactions API's reservation, so a player and an NPC never take the same seat.
- **Active cells only.** Slots run only in cells active for players. Off-screen, routines stay functions of time plus exceptions; when a cell activates, NPCs appear where the routine says, already in their slots with the time left.

**Cost, estimated.** Slot definitions live in prefabs, so 10,000 benches share one definition; each bench stores only its claims, a few bytes each. A slot search is a lookup in the cell's spatial index, run when a state asks, not every tick. Claims are not replicated: clients just see the NPC sit.

**How it connects.** Activities and requirements are tags. A data layer can bring stalls with their slots. Perception drives the Alert transition, navigation walks the NPC to the slot, and the slot's behavior becomes an animation intent.

**Example: the broken-wheel cart.**

1. The incident puts the cart in its Broken state: the Drive slot turns off, Repair wheel turns on for the driver (60–180 s) and three Watch slots appear.
2. Bystanders run one reaction written once: find free Watch slots within 15 m, claim one, watch.
3. Players see a "Help repair" option on the same cart; helping shortens the repair.
4. With no player nearby, nothing runs: the routine adds the delay. A player who arrives finds the driver already in the Repair slot.
5. If a fight breaks out, the bystanders switch from Routine to Flee and their Watch slots are released automatically.

### Gameplay tags and cues

Tags already exist. The additions turn them into a requirement language every system shares, and make lasting cosmetic effects follow state, so a burning aura is right for every viewer at no extra network cost.

**What it is.** Unreal's Gameplay Tags are hierarchical names such as Status.Debuff.Stun, interned to integers and checked with queries (any, all, none, with parent matching); renames go through redirects. Gameplay Cues are cosmetic events named by tags: a handler plays effects and sound, once or for as long as something lasts, and a cue the client predicted is not played again when the server's copy arrives.

**Already planned:**

- The Tags API: hierarchical, interned tags on abilities, statuses and entities, with the vocabulary owned by the Game.
- Status queries by tag, hit filters by tag, invulnerability as a restriction that ignores hits by tag; GameplayFlow can set a tag.
- Presentation cues: server signals for camera, animation, dialogue and audio, with no authority; semantic audio events (AUD-1); predicted impact effects on the client.
- Status storage that replicates each status with its source, start and duration.

**Added:**

- **Tag requirements as data:** a block of required, blocked and any-of tags, usable by abilities, statuses, interactions, slots, spawn rules, camera shots and data layers.
- **Renames with redirects, and a tag picker** in the editor, so renaming Status.Stun never breaks data.
- **Cue fallback by hierarchy:** a handler for Cue.Hit.Fire also covers Cue.Hit.Fire.Big until a specific one exists.
- **Persistent cues derived from replicated state** (explained below).
- **One ID per predicted action,** so a cue the client predicted plays once.

**Persistent cues, explained.** Effects come in two kinds. Moments, like a hit spark, happen once, so an event is right. Durations, like flames while Burning, have a start, a loop and an end, and sending them as events ("start flames", "stop flames") breaks in four ways:

1. A player who walks into view after the burn started never got "start", so a burning enemy shows no flames.
2. A lost "stop" leaves flames on forever.
3. After a handoff, the new simulation has to know which effects are on.
4. It repeats what the client already has: the status replicates with its start and duration.

So durations follow state. One line of data, "status Burning → Cue.Status.Burning", and the client does the rest: when the status appears it plays the start and the loop; when it disappears, the end. A late joiner gets Burning in the snapshot and sees flames at once, nothing can drift out of sync, a handoff needs nothing, and a status the client may not see cannot show a cue by mistake.

**Cost.** Zero extra bytes, because the status already replicates. As events it would be, say, 100 start and stop messages per second in a big fight at about 10 bytes each: about 1 KB/s per viewer, 2% of the ~50 KB/s battle budget, plus resends for late joiners.

**How it connects.** Abilities and effects use tag requirements; slots use activity tags; camera impulses and audio events are cue handlers; predicted cues use the action ID from prediction. Movement modes, world-state values and ship damage can drive persistent cues the same way.

**Example: Burning.** A mage sets an 8-second Burning on a bandit. Every client with the bandit in interest plays the start and the flames. A player arriving 5 seconds later sees the flames at once, without the start burst, because the status began long ago. At 8 seconds the status ends and every client plays the smoke puff.

### Abilities: the GAS additions

Runic's gameplay APIs are already Unreal's Gameplay Ability System split into mechanism (Engine) and policy (Game). The additions are tag rules on abilities, one effect definition, prediction keys only when needed, and a deliberate refusal: no Ability Tasks.

**What it is.** GAS has abilities with activation rules, costs and cooldowns; effects as data (instant, timed or infinite, periodic, with modifiers, granted tags, stacking and immunity); attribute sets; Ability Tasks; cues; and prediction keys that let the client predict an activation and undo it if the server refuses.

**Already planned:**

- The ability toolkit (CMB-1): timelines of named phases in ticks, phase lengths set by a Game hook, phase events, cancels, phase-time adjustment, a release input routed to the active ability; cooldowns with shared groups and charges, and costs.
- The input buffer, targeting, hit timing on server time with capped rewind, and hit detection.
- Status storage with a Game-registered application policy; attributes with modifier stacks and replaceable aggregation (GPL-2); resource pools.
- The rule pipeline, hit resolution stages, control primitives, source-owned restrictions, the threat table, and starter templates written into the game's code.

**Added:**

- **Tag rules on abilities:** required, blocked, cancels and blocks, as tag requirements ("while Rooted, block Ability.Movement").
- **One effect definition** bundling modifiers, granted tags, duration, period and stacking, if status definitions don't already cover it.
- **Prediction keys only when the UI predicts cooldowns or costs.** Today a predicted skill start is cosmetic, which keeps it simple.
- **Waits as data, not Ability Tasks** (explained below), with a registry of wait conditions: input released, target confirmed, event received, area entered, attribute threshold, landed.
- **Rule: Lua reacts to phase events but never pauses across ticks.**

**Ability Tasks, explained.** In GAS an ability is code, and many abilities wait partway through: for a button release, an animation frame, a confirmed ground target, something stepping into a trap. An Ability Task is a "wait for X, then continue" step, so the ability reads as one script with pauses. While it waits, its progress lives inside the paused code: the step it stopped at and its local variables. Unreal can afford that because one server keeps an actor for its whole life.

**Why not copy them:**

1. **Handoff.** Moving an entity to another simulation means copying its state as plain data. "Paused at step 3 with these locals" is not plain data, and a Lua coroutine cannot be saved natively either. GameplayFlow already avoids this: a Transferable sequence travels with its step and timers, and PinAuthority, which delays a transfer, only suits short sequences.
2. **Ping resolution.** Telegraph fast-forward starts an attack's animation partway in. That only works when "where the ability is" is data: a phase and its start tick.
3. **Tools.** A timeline can be drawn, inspected live and validated by the Cooker; a paused script cannot.

**The same power, the Runic way.** A wait is a phase that ends on a condition stored as data. A charged shot at 30 Hz:

| Phase | Ends when | Ticks (time) |
| :---- | :---- | :---- |
| Windup | its length runs out | 10 (0.33 s) |
| Charge | the button is released, or at most | 90 (3 s); the charge is the ticks spent |
| Release | its length runs out; fires with that charge | 6 (0.2 s) |
| Recovery | its length runs out; the cancel window sits inside | 12 (0.4 s) |

If the player crosses a border mid-charge, the new simulation receives {ChargedShot, Charge, started at tick 1234, 40 ticks charged} and continues.

**How it connects.** Tag rules use tag requirements; effects drive persistent cues; effect magnitudes use curves and the table view; NPCs use the same abilities through AI intents; impacts fire camera impulses.

### How it all works together: one evening in the world

One player's evening touches every system above, in this order; the system doing the work is named in each step.

1. **Launch.** The launcher compares catalogs and downloads only the three packages that changed (content delivery). The client opens a GLFW window and draws the login screen in RmlUi through the Runic renderer.
2. **Enter the world.** The ticket admits the player to Greenvale's simulation. The activation volume streams the cells around them; each cell's packages come through the catalog, with the PCG dressing already cooked in, and the client grows the grass around the camera (PCG).
3. **The festival is on.** The flag festival.winter is set, so the event:winter_festival layer is active; its pack was prefetched two hours ago (data layers, content delivery).
4. **The market lives.** Vendors in their Routine state hold Sell slots, customers Browse. A cart's wheel breaks; bystanders take its Watch slots, and the player picks "Help repair" through the same reservation (state layer, slots, interactions).
5. **Moving around.** Walk, sprint, then mount: each mode has its own shot, and the brain blends between them (camera system).
6. **A bandit attacks.** Its state goes from Routine to Alert to Combat. The player starts a charged shot: it starts at once on screen (prediction), waits for the release as data (abilities), and the camera frames both targets.
7. **The hit.** The shot sets Burning. Every client sees flames, including a friend who arrives five seconds later, because the cue follows the replicated status; the impact fires a camera impulse (tags and cues).
8. **The grab.** The player grabs the bandit, who switches to predicted on their screen until the server confirms (prediction of other entities).
9. **Across the border.** The fight drifts into the next region, owned by another simulation. A second charged shot, mid-charge, hands off as plain data, and ghosts keep both sides consistent (abilities, handoff).
10. **The ship.** The player boards a ship; its deck becomes predicted, so they stand still on it, and the camera switches to its ship shot (prediction, camera system).
11. **The kraken.** The raid crosses the arena trigger. The boss's assets were prefetched by the label boss:kraken; the server's sequence plays the intro shots on every client and blends back into combat (content delivery, cutscene shots).
12. **The hidden island.** A cartographer's clue leads the party into the fog, and the gated island pack downloads during the crossing (content delivery).

**Meanwhile, on the developer's side.** A bug report says a charged shot was lost at a border. You open the "Border fight" play configuration: two simulations and 150 ms on one client (multiplayer play mode). The attach docks show the ability's phase on both sides. You fix a value in the table view and the servers reload it in under a second (data tools). You regenerate the dressing of a region you widened, and your edits survive (PCG). Then you ship a content-only patch: a new catalog and the changed packages.
