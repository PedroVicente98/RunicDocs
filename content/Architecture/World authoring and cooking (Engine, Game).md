---
title: "World authoring and cooking (Engine, Game)"
tags:
  - "architecture"
  - "repo/engine"
  - "repo/game"
  - "appendix/design-compile"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-09"
---

The world is assembled in the RunicEditor as one low-detail world scene plus detailed region scenes, all Runic scenes ([[Scenes, prefabs and the project file (Engine)]]); Blender makes the assets, the Importer brings them in, and the Cooker turns the scenes into Runic-native server and client packages. The shipping client and server never read an editor scene or a Blender file.

### Ownership

| Part | Owner | Contains |
| :---- | :---- | :---- |
| RunicEditor world tools (WorldTools) | Engine (tool) | World and region scenes, region proxies, New region from layout, neighbor proxies, markers as components, validation, the "see what the server sees" layer, cook launch, PCG graphs and terrain brushes |
| Importer | Engine (tool) | Meshes, skeletons, clips, textures and materials imported into Build/Cache, with the AssetId and import settings in a .runicmeta per asset |
| Cooker | Engine (tool) | Orchestration, Runic format writers, collision, nav and water cooking, incremental builds, validation, client and server packages |
| Runtime formats | Engine | World manifest, region headers, cell files, packages, collision, nav tiles, water fragments, spawn areas |
| Blender export helper | Engine (optional tool) | Collision and LOD naming conventions and glTF export presets |
| World content | Game | The world scene, region scenes, terrain, shared assets, marker components, spawn rules, water and wind maps, metadata values |
| Platform | Platform | Nothing in authoring or cooking |

### The editor and Blender

Blender makes assets; the RunicEditor assembles the world. The border is glTF (plus the terrain heightmap): nothing from a .blend reaches the editor or the Cooker, Blender never knows a game rule, and the editor never edits a mesh.

| Task | Where | Leaves as |
| :---- | :---- | :---- |
| Modeling rocks, buildings, props, weapons and characters | Blender | glTF |
| UVs and texture baking (normals, occlusion) | Blender or a texturing tool | Textures |
| Simplified collision meshes and hand-made LODs | Blender | glTF, with the naming convention |
| Rigs, skinning and animations | Blender | glTF with its clips |
| Large-scale terrain sculpting | Blender or a terrain tool | Heightmap (.exr) and masks |
| Asset import: default collision, LOD, compression | The Importer | Import settings in the asset's .runicmeta |
| Final materials and shaders | The RunicEditor's material editor | The project's materials, in Godot's shading language |
| World layout: regions, each region's origin, asset placement | The RunicEditor | World and region scenes (.runicscene) |
| Runic markers: spawn areas, volumes, interactables, routes, colliders | The RunicEditor | Components on entities in the scene |
| Water: rivers, lakes, ocean | The RunicEditor | Water-body components (rivers on splines) |
| Decorative vegetation and scattering | The RunicEditor, through PCG graphs | Instanced placements; interactive resources spawn by rule |
| Terrain painting and fine shaping | The RunicEditor, through the terrain brushes | Terrain layers |
| Lighting, sky, environment and post-processing | The RunicEditor | The environment section of a region scene |
| Player UI | RmlUi documents, with a live preview | UI documents and styles |
| Data: skills, items, AI, quests, spawn rules | The RunicEditor, through schema inspectors and the table view | Runic data files |
| Cooking and packaging | The RunicEditor, or runic-cook on build machines | Server and client packages |

* **One path:** meshes and animation enter through glTF; when an asset is re-exported, the Importer re-imports it and the scenes that use it update.
* **Units and axes:** meters and scale 1. glTF is Y-up; Blender's exporter converts from Blender's Z-up, and the Engine is Y-up.
* **Identity:** an asset gets a stable AssetId in its .runicmeta, kept across re-imports and renames.
* **Collision:** the naming convention is decided once and documented in the project template, so the artist in Blender and the Importer speak the same language: Godot's suffixes (-col, -colonly, -convcolonly), with -rcol kept as an alias.

### World scene and region scenes

The v3 model stays: one low-detail map with the layout and one file per region with the detail, together one world. In the RunicEditor both levels are Runic scenes.

* **World/Main.runicscene** is the master plan (the old WorldLayout.blend): region boundaries, low-resolution macro terrain, major routes, large rivers and landmarks. Each region appears in it as an entity with a RegionProxy component that shows only a lightweight proxy of the region; a double click opens the detailed scene.
* **World/Regions/Greenvale.runicscene** is the region with all its detail, edited near its local origin. Its root entity carries the RegionId, the boundary polygon and the global origin.
* **Neighbors and borders:** while a region is edited, its neighbors show as read-only proxies, placed by the difference between origins (computed in double and only then converted), with an overlap band on the border to match terrain and assets.
* **New region from layout** is v3's "Create Region From Layout": from a boundary drawn in the world scene it creates the region scene with its origin, the cut of the macro terrain and the neighbor references. It is a one-time step; afterwards the region owns its detail.
* **64-bit origins:** a float vector 712 km from the origin moves in 6.25 cm steps, so a region origin is a 64-bit WorldPosition (doubles, or integer centimeters in the file), never a float vector.

```text
// Illustrative: in World/Main.runicscene, entities section (Flecs Script)
greenvale : engine.region_proxy {
  RegionProxy: {scene: "World/Regions/Greenvale.runicscene",   // never loaded here
                origin: [10240.0, 0.0, -2048.0]}                // global origin in double
}
```

**Gameplay regions are not terrain tiles.** A designer-facing region can have any polygon that follows geography, politics, biome or content, while terrain and streaming subdivisions stay a regular grid.

### Large worlds in the editor

The world scene never loads the detail: it holds references to the regions and a proxy of each. A region proxy is not a scene instance, so opening the world never loads a region.

1. Opening the world scene shows every region as a proxy, plus the macro terrain.

2. A double click on a region opens its scene in another tab; only then is its detail loaded.

3. Neighbors appear as proxies, not as full scenes.

4. When a region is saved, a Runic tool simplifies its content and rebuilds its proxy in the world.

Estimate for a 100 km² world (10 by 10 km in 25 regions of 2 by 2 km):

| What is loaded | Size |
| :---- | :---- |
| World macro terrain at 8 m resolution | 1,250 × 1,250 \= 1.6 million 16-bit samples, about 3 MB |
| 25 proxies of about 20,000 triangles | 500,000 triangles; a common GPU draws millions per frame |
| **Total when opening the world** | **A few MB** |
| One detailed region: terrain at 0.5 m | 4,000 × 4,000 \= 16 million samples, about 32 MB |
| One detailed region: 200,000 decorative trees and rocks, instanced | 48 bytes per instance, about 10 MB |
| **Total when opening a region** | **Tens of MB, plus the meshes** |
| All 25 detailed regions at once | Over 1 GB and millions of entities; what the model avoids |

* **Decorative vegetation is instanced:** placed by PCG graphs or the editor and drawn in instanced batches, never an entity per tree; grass grows on the client.

* **Precision:** detail is edited only inside a region, near its local origin; the world scene is at layout scale.

* **The Cooker never loads everything either:** it cooks region by region (open, write cells, unload) and re-cooks only changed cells, so its memory is one region plus its neighbors’ borders.

* **Larger worlds:** at 1,000 km² or more the model is the same; only the proxies grow, and the world scene can use coarser proxies or split by continent.

### Seamless terrain and borders

* **One continuous terrain truth.** Region terrain derives from one canonical continuous source or canonical shared edge samples; neighboring artists never invent the same border twice.

* **Canonical sample grid.** For large natural terrain, canonical height samples are the truth rather than one arbitrary mesh. Regions own ranges of the global grid and share border samples exactly: if region A covers X 0 to 1024 and region B covers 1024 to 2048, both read the same sample at X \= 1024\. Artists sculpt in Blender or a terrain tool; import samples the result into the grid.

* **Aprons.** Each region and cell cooks slightly past its official boundary so derived data sees neighbor context; a border that matches positions but not normals, masks or LODs still shows a seam.

Aprons keep these continuous across a boundary:

* Geometry and height.

* Normals and tangents.

* Terrain material and biome masks.

* River and road splines.

* LOD and HLOD edges.

* Collision.

* Navmesh boundaries.

* Vegetation distribution, wetness and shoreline masks.

* Lighting and probe data where relevant.

**Region borders are technically boring:** crossing one never implies a terrain, renderer, physics or navmesh seam, a server boundary or a loading screen. Streaming and ownership are separate concerns.

### Markers and what they cook into

Runic markers are entities with components in a scene's entities section, placed with the editor's tools (EDT-7): spawn areas, volumes, interactables, water bodies, routes and colliders. Cooking turns them into placements and volumes, and on load the Engine creates Flecs entities by its own rules. The game adds its own marker components through its modules.

| In the editor | The server receives | The client receives |
| :---- | :---- | :---- |
| Scenery mesh (rock, building) | Cooked Jolt collision | Mesh ID and transform per cell; the same collision near the player, for prediction |
| Terrain | Jolt heightfield | Terrain mesh and materials; the heightfield near the player |
| Spawn area (trees, crops, ores, mobs) | The area, its rule and candidate points | Nothing fixed; each spawned entity arrives replicated |
| Volume (cave, PvP zone, flight zone) | AuthoredVolume | Only if it has a visible effect, such as fog |
| Interactable (door, chest) | A placement that becomes a Flecs entity and a kinematic body | The visual; its state arrives replicated |
| Rivers and water bodies | Water fragments and flow fields | The water surface |
| (derived from collision) | Recast nav tiles | Nothing |
| Textures, materials, shaders | Nothing | The client packages |

Collision goes to both sides: the server needs it for authority and the client, near the player, for prediction. Both copies are the same Cooker output, in Runic’s Jolt in 64-bit, which is why prediction agrees with the server.

**How collision is marked:**

1. **Asset default:** in the asset's .runicmeta import settings, each mesh says which collision it generates: the mesh itself, a convex hull, a simplified mesh or none.

2. **Collision mesh in the glTF:** the artist models the simple version and exports it alongside, under the naming convention.

3. **Collider components:** a box, sphere, capsule or convex shape placed in the map for invisible walls, stairs and similar cases.

**Why server and client agree:**

* **Same ID:** every cooked thing has a stable ID (cell plus placement), so “door 4812 opened” names the same object on both sides.

* **Same coordinates:** the editor saves the local position in float, near the region origin; the Cooker writes the global one in double, region origin plus local.

* **Same version:** each cell carries a hash and the world a build ID. On connect the server states its build; a client with another one updates before entering. In development both read the same output folder.

### Resources by spawn area (decided)

Interactive resources (trees that can be cut or harvested, crops such as potatoes and carrots, ores, herbs) are never placed one by one. They spawn by rules inside spawn areas; the map only says where they may appear. Decorative vegetation stays instanced with no entity.

| Stage | What happens |
| :---- | :---- |
| Authoring | A spawn-area component (volume, polygon or painted mask) points at a rule in Data/, such as game:greenvale\_apples |
| Rule | A schema-backed file that says what, how many, when and where inside the area; complexity grows by levels |
| Cooking | The server receives the area and a list of valid candidate points (on the ground, acceptable slope, clear of rocks, reachable); the client receives nothing |
| Runtime | In the maintenance phase the spawn system evaluates the rules of active areas, picks points and queues commands; each resource becomes a Flecs entity with a static Jolt body |
| Replication | A resource reaches a client when it enters interest (about 20 bytes) and then only on state changes; 300 resources in view cost about 6 KB once |

* **Simple rules:** maximum alive, respawn time, minimum spacing.

* **Weighted rules:** weights by altitude, slope, surface, biome, season and time of day (from the Environment).

* **Complex rules:** a C++ behavior the Game registers (world events, depletion and migration, player activity), on the v3 custom-behavior model.

id: game:greenvale\_apples  
spawns: game:apple\_tree  
max\_alive: 40              \# per area  
respawn\_s: 900  
respawn\_at: new\_point      \# or same\_point: regrows in place  
placement:  
  min\_spacing\_m: 6  
  max\_slope\_deg: 25  
  surface: \[grass, dirt\]  
weights:                   \# optional  
  altitude\_m: { 0-300: 1.0, 300-600: 0.4 }  
  season:     { summer: 1.0, winter: 0.0 }  
custom: game:orchard\_event\_boost   \# optional

```yaml
id: game:apple_tree
kind: resource_node
states:
  full:   { visual: { mesh: game:apple_tree, show: [trunk, leaves, apples] }, collision: trunk }
  picked: { visual: { mesh: game:apple_tree, show: [trunk, leaves] },         collision: trunk }
  stump:  { visual: { mesh: game:apple_tree_stump },                           collision: stump }
interactions:
  pick: { from: full, to: picked, yields: { game:apple: 3-5 }, regrow_s: 600 }
  chop: { from: [full, picked], to: stump, requires: game:axe, yields: { game:wood: 4 }, regrow_s: 3600 }
```

* **No simulation of empty areas:** only areas in active cells spawn. When a cell loads, the area fills up to the count its rule expects for the time since the last visit, seeded, instead of having been simulated meanwhile: the same principle as world routines.

* **Engine and Game:** the Engine provides the volume, candidate sampling at cook time, the spawn API and rule primitives (engine:); the Game writes the rules and registers its own conditions (game:).

* **Persistence:** a common resource is ephemeral; after a restart the area refills by its rule. A rare resource that must survive restarts uses the durable path of the services.

* **States and visuals:** the resource definition maps each state to its visual and its collision; the asset comes from Blender with its states as parts or separate meshes. Falling when chopped is a client presentation cue; the server only records the state change.

* **In the editor:** the area previews its candidate points and expected density so the designer can adjust before running.

### Housing zones and basements

The rules are in the Vision: [[Economy, housing and land]] › Houses and Basements.

* **The tray:**
  * A housing zone is authored on the 8x8 slot grid.
  * The cook cuts a hole in the terrain heightfield under each zone, with the hole masks terrain sources already carry.
  * A cooked tray takes its place: a bottom at the deepest basement level, retaining edges, and one sheltered volume over the whole hollow. Like a cave volume, it has no wind or weather, and light comes only from emitters.
  * The cook rejects a zone whose tray meets a cave, rock, water body or Underground cell.
* **The cells:** the hollow is a grid of cells, 4x4 m wide and 3.5 m high per level.
* **The lids:** over each cell sits a 4x4 m lid, and the lids are the zone's ground.
  * Over earth, a lid is ordinary ground in the zone's material, so an empty plot looks like terrain.
  * Over a dug cell, the lid is the basement's ceiling and the floor of whatever is above.
* **The building grid:** the 4 m module is the plot's grid, and house designs snap to it. Sloped zones are built as terraces with retaining walls.
* **The tray's depth:** it is the basement's vertical limit, so that limit has to be set before housing zones are cooked.
* **Engine and Game:**
  * Hole masks, sheltered volumes and runtime building pieces with collision are generic Engine mechanisms.
  * The housing zone, the cell size and every housing rule are Game.
  * No runtime terrain edit and no runtime volume are needed.

### Interchange: glTF and terrain sources

glTF 2.0 and GLB are the mesh and scene interchange from Blender, imported by the Runic Importer (fastgltf and meshoptimizer). glTF is a source format, never the runtime world representation, and the Cooker reads geometry from the Importer's output instead of running a second importer.

```text
.blend -> .glb/.gltf + terrain sources -> Importer (Build/Cache) -> scenes in the RunicEditor -> Cooker -> server and client packages
```

Large terrain is never forced into one glTF triangle mesh. Heightfield-like land uses a terrain source (for example a high-precision height.exr plus biome, material and hole or cave masks), while cliffs, caves, arches, overhangs, buildings, ruins, bridges and floating islands stay general meshes.

### Cooker

The Cooker is Runic code: the orchestration layer and native-format writer. It runs inside the RunicEditor in the background, and build machines run it headless as runic-cook.

| Pipeline stage | Technology | Where it runs |
| :---- | :---- | :---- |
| Asset modeling | Blender | External application |
| Interchange | glTF 2.0 and GLB | Source data |
| Import, textures, LODs and materials | The Runic Importer (fastgltf, meshoptimizer, Godot's Image code and GPU compressors) | RunicEditor or runic-cook |
| World assembly and markers | The RunicEditor's world tools | Editor |
| Collision cooking and runtime | Jolt Physics | Cooker, client and server |
| Collision simplification | meshoptimizer | Cooker |
| Navmesh cooking | Recast | Cooker |
| Navigation runtime | Detour and DetourTileCache | `<Game>Server` |
| Package compression | Zstandard | Cooker, plus runtime decompression |
| Client packages | The Cooker, with labels and catalogs | RunicEditor or runic-cook |
| Rendering | Runic::Renderer (Godot's renderer in Runic types) | `<Game>Client` |
| Gameplay and world ECS | Flecs | Runtime |

| Executable | Links |
| :---- | :---- |
| `<Game>Client` | The Window, Renderer, Text, UI (RmlUi) and Audio modules, Jolt (for prediction and local collision), Flecs, Zstandard, Engine runtime |
| `<Game>Server` | Jolt, Flecs, Detour, Zstandard, Engine runtime |
| RunicEditor | The editor modules (ImGui), the Importer, the Cooker (Jolt cooking, Recast, meshoptimizer, Zstandard, Runic writers), the renderer, Engine runtime |

**One authored truth, many runtime products.** From one castle, terrain patch or region the Cooker emits Jolt collision shapes, Recast and Detour nav tiles, terrain cells and masks, world placements and metadata, water fragments and flow fields, spawn areas with candidate points, server-only gameplay and spatial data, client cell visual lists and the client packages with textures, meshes and materials. The runtime never needs to understand an editor scene.

### Cooked world files and packages

No scene survives cooking. The Cooker reads the world scene and each region scene and writes the Runic format; at runtime there is no scene, only the manifest and the cells.

| In authoring | Becomes when cooked | Who uses it at runtime |
| :---- | :---- | :---- |
| World/Main.runicscene | MainWorld.runicworld: region registry (ID, global origin, bounds, neighbors), global ocean and environment, package index | Server and client, at load |
| World/Regions/Greenvale.runicscene | Greenvale/region.header plus 3D cells of 64 m, each as .server and .client | The server loads cells near players; the client near the camera |
| Meshes placed in the region | Visual list per cell (AssetId and transform relative to the cell); Jolt collision in the server cell | The presenter creates renderer instances; server and prediction use the collision |
| Marker components | Placements, volumes, spawn areas, routes, water and nav tiles in the server cells | The server creates Flecs entities when the cell loads |
| Meshes, textures and materials in Content/ | Client packages, listed in the build's catalog | The renderer inside the client |

The region is the unit of authoring and organization; the cell is the unit of loading; and who owns each part of the world at runtime is decided by the coordinator's parts and channels, never by the file ([[Automatic simulations and channels (Engine, Platform)]]). Every global position is the region origin (double) plus the position the editor saved, and inside a cell it is relative to the cell origin, small and precise in float again.

```text
MainWorld.runicworld
  WorldId and instance policy
  coordinate system and global-origin policy
  world bounds
  volume registry (caves, rule areas, indivisible volumes)
  continent registry
  region registry
  global ocean and environment references
  world transition and portal policies
  package and dependency indices
```

A logical region becomes a header, cells, terrain pages, collision pages, nav tiles and spawn areas, either as loose entries or packed into one .runicpak with an internal random-access table of contents. A continent is never compressed as one sequential stream; packages always allow independent random access so cells can stream.

| Client cook | Server cook |
| :---- | :---- |
| Cell visual lists (AssetId, transform, LOD and proxy references) | Jolt collision data |
| Client packages: meshes, textures, materials, shaders, UI, audio | Detour navigation tiles |
| Client-safe data definitions | Spawn areas, placements and spatial metadata |
| Client water render data | Region rules and server world objects |
| Collision near the player for prediction | Server water fragments and flow representation |

**Incremental cooking and the editor loop.** The Cooker tracks dependencies: moving one rock in Greenvale re-cooks only the cells it touches and their seam-dependent neighbors, and never unrelated continents. In development: you move a rock and save; the Cooker re-cooks its cells in seconds; the local server reloads those cells at the TickBoundary (unload and load, like streaming); the client reloads their visuals. The “see what the server sees” layer draws the cooked collision, volumes, spawn points and nav tiles over the viewport, so a rock that looks solid without collision shows up before the game runs. For a live preview of water or AI in the viewport, the editor can run a local headless Runic simulation.

### Authoring work per roadmap slice

The pipeline grows inside the [[Vertical-slice roadmap]]; gameplay never stops for a long "build the whole editor and cooker" phase.

| Roadmap slice | World and asset work |
| :---- | :---- |
| 0\. Build without Godot | Cooker target and module boundaries; no production cooking yet |
| 9\. Editor shell | The RunicEditor opens a project and a .runicscene; project template and layout |
| 12\. Import and first cook | Blender to GLB, imported by the Runic Importer, collision cooked by the Cooker; walk on it; mirrored placements cook their own collision |
| 22\. Meshes and terrain | Cooked meshes and Terrain3D's clipmaps drawn from loose cooked files |
| 23\. Animated characters | Skinned meshes, skeletons and clips imported and cooked |
| 24\. Cells in the simulation | One streaming path for server, client and editor |
| 31–32\. Replication and multiplayer play | Play configurations feed the clients and the headless server the same cooked data |
| 35–42\. Gameplay APIs | Only the collision and metadata real combat obstacles and queries need |
| 43–44\. Data-driven content and data tools | Runic data files through schemas, the table view and curves, stable asset IDs, live reload |
| 45\. World partitions | Major milestone: the world and region scenes, markers as components, region, sector, 3D cell, volume and spawn-area cooking, activation-volume streaming, Jolt cell collision, manifests, the server view layer, terrain brushes |
| 46\. Data layers | Layers authored in World/Layers/ |
| 47\. Streamed world on screen | Client packages for meshes and terrain |
| 48\. PCG and the override layer | Dressing from graphs in the Cooker; edits survive regeneration |
| 49\. Interest | Network relevance uses the same spatial vocabulary without coupling replication to presentation |
| 53–57\. Persistence, sequences and quests | Persistent world-object IDs and authored gameplay markers in cooked regions |
| 58\. Navigation and spawning | Recast cooking, Detour runtime, spawn-area candidate points checked against the navmesh |
| 65\. Multiple simulations | Packages stay unchanged while different simulations own adjacent space and players transfer |
| 70–75\. Water and environment | Water bodies, river curves, current and wind maps authored in the editor |
| 77+\. Production world | HLOD, advanced terrain materials, light baking and probes, incremental cooking at scale, large-world validation |

**First cooker proof:** test\_region.glb imported by the Importer into a test scene, its collision cooked into test.jolt and its placement into a test cell; the client draws the mesh through the Runic renderer, client and server collision work, and a character walks on it. Recast, HLOD, terrain splatmaps, world manifests, spawn areas, compression and region tools all wait until after this proof — complexity is earned one slice at a time.

**Graphics quality grows independently.** The full MMO architecture can run on programmer art and default materials. Textured meshes, PBR materials, shadows, terrain shaders, sky, fog and water rendering, vegetation, baked lighting, post-processing and polish mature without redesigning the world-file architecture: the pipeline provides data, the renderer decides final quality.

### Project layout and schemas

```text
RunicGame/                          (a RunicEngine project)
  RunicGame.runicproject
  World/
    Main.runicscene                 world scene: layout, macro terrain, region proxies
    Regions/West/Greenvale.runicscene   region scenes with detail and markers
    Regions/West/Highland.runicscene
    FloatingIslands/IslandChain_01.runicscene
    Volumes/DeepCaves.runicscene
    Prefabs/  Layers/  PCG/  Overrides/
    Sky.runicscene                  the sky world's scene (a separate WorldId)
  Content/                          source assets, each with a .runicmeta: Buildings/ Rocks/ Vegetation/ Materials/
  UI/                               RmlUi documents and styles
  Data/                             skills, items, AI, quests, spawn rules
  Build/Cooked/MainWorld/           (cooked output)
    MainWorld.runicworld
    SpatialIndex.bin
    Regions/Greenvale/region.header
    Regions/Greenvale/Sector_x_z/Cell_x_y_z.client
    Regions/Greenvale/Sector_x_z/Cell_x_y_z.server
    Volumes/...  HLOD/...  Packages/...

RegionSource (read from the region scene)
  id:               game:greenvale
  world:            MainWorld
  volumes:          (caves, rule areas)
  global_origin:    (...)          stored in double
  authored_polygon: (...)
  neighbor_regions: (...)
  terrain_source:   ...
  object_sources:   ...
  roads/rivers:     ...
  gameplay_markers: ...            spawn areas, interactables, routes, colliders
```

The Cooker derives the automatic sectors and cells and the runtime package dependencies.

**Contract:** one logical world is authored in the RunicEditor as a low-detail world scene plus detailed region scenes; Blender makes assets and glTF is the border. Region is an authored concept; sector and cell are automatic runtime structures; simulation ownership is separate. Terrain borders derive from canonical shared data and cook with neighbor aprons. Artists work in region-local coordinates with 64-bit global origins and read-only neighbor proxies. The Cooker reads the scenes and the Importer's output and emits Runic-native server and client packages; no scene survives cooking. The world is indexed by sparse 3D cells and authored volumes; activation volumes around players decide what loads and simulates, and separate maps are separate worlds.
