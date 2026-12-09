---
title: "Render data, extraction and world UI (Engine, Game)"
tags:
  - "architecture"
  - "repo/engine"
  - "repo/game"
  - "appendix/rendering-lighting-visibility"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-09"
---

The renderer and the player UI never read Flecs, Jolt or the domain modules. Each frame the Client extracts what must be shown into plain RenderData structs that live in Core, and only presentation consumes them: the presenter, the debug layers and the world UI turn them into renderer work. The same RenderData feeds the debug layers, built first, and the production look (materials, shaders, lighting), built once a game slice justifies it. The RenderFrame stayed the only door into presentation when Godot left; only what stands behind it changed, from LibGodot to Runic::Renderer ([[Standalone runtime and editor (Engine)]]).

```mermaid
flowchart TB
  W["Client world: Flecs, Animation, Water, Perception, Environment"] --> X["Extractors (Engine and Game), on the worker pool"]
  X --> F["RenderFrame: plain RenderData, camera-relative per cell, double-buffered"]
  F --> P["Presenter: change lists into the renderer's storage"]
  F --> D["Debug layers"]
  F --> U["World UI: RmlUi panels and labels"]
  P --> R["Runic::Renderer"]
  D --> R
  U --> R
```

*Read top to bottom: the client world feeds extractors, extractors write one RenderFrame of plain data, and only presentation reads that frame and talks to the renderer.*

| Part | Owner | Contains |
| :---- | :---- | :---- |
| RenderData (Core) | Engine | Plain structs: the frame packet, debug geometry, mesh and skinned instances, world anchors, lights, environment frame, volumes, field grids, water surface state, effects |
| Extractors (Runic::Client) | Engine | The extractor registry and the Engine extractors for meshes, skinned instances, anchors, lights, environment, volumes, water and fields |
| Game extractors (RunicGame::Client) | Game | Game-specific visuals: spell effects, chart overlays, faction markers |
| Debug layers (Runic::Renderer) | Engine | One layer per kind of render data, drawn simply and toggled on or off |
| Presenter and production look (Runic::Renderer) | Engine; the look later | RenderFrame changes into the renderer's storage; later materials, shaders, lighting and shadows, terrain, water shading, VFX and decals |
| Render features (RunicGame::Client) | Game, later | Custom materials, shaders and presenter hooks |
| World UI mechanism (Runic::UI) | Engine | Diegetic RmlUi panels in render targets, anchored labels, the batched fallback, budgets and input routing |
| World UI content (RunicGame::Client) | Game | Name plates, prompts, boards, ship panels; their RmlUi documents, styles and view models |

### RenderData in Core

RenderData is a separate folder and namespace inside Runic::Core (Core/Public/RenderData/, Runic::RenderData). It is shared by the Client's extractors, the renderer (presenter, debug layers), the UI and the debug tools, and the headless server uses its debug geometry for the RunicEditor's live attach.

* **Plain data only.** Header-only structs with trivial helpers; no Flecs, Jolt, renderer or RmlUi types; nothing that allocates on its own.
* **Camera-relative per cell.** Each frame carries the camera's 64-bit position and cell; every position inside it is a 32-bit float relative to its cell, and the renderer applies one camera-relative offset per visible cell, so no rebase exists.
* **Stable references.** Meshes, materials and textures are AssetIds; entities are GlobalEntityIds; every mesh or skinned instance carries a RenderInstanceId (the GlobalEntityId for entities, the cooked PlacementId for static objects), so the presenter updates an instance instead of recreating it; nothing points into Flecs memory.
* **Double-buffered.** Extraction writes frame N+1 while presentation reads frame N, through a three-slot latest-value exchange, so the two never lock each other ([[Concurrency and names (Engine)#Queues between threads|Queues between threads]]).
* **Grown by packages.** A kind is added by the package that first needs it (CORE-3 to CORE-7), so the folder never holds unused types.

| Kind | Example | Filled from | Debug layers draw it as | Package |
| :---- | :---- | :---- | :---- | :---- |
| Debug geometry | Collision shapes, paths, cells, volumes, telegraphs | Physics, AI, any system; also the server | Lines, triangles, text, cached debug meshes | CORE-3 |
| Mesh instance | Buildings, props, ships, terrain pieces | Flecs Transform and RenderMesh | Flat-shaded meshes | CORE-4 |
| Skinned instance | Characters, creatures | Flecs and Animation poses | Flat-shaded skinned meshes | CORE-4 |
| World anchor | Where a name plate, prompt or panel belongs | Flecs Transform, visibility tier, distance | Markers; used by the world UI | CORE-4 |
| Light | Torches, spells, lanterns | Perception's emitters, the same ones the server uses | Gizmos and simple lighting | CORE-5 |
| Environment frame | Sun, skylight, darkness, fog, wind, rain | Environment clock and weather state | Global shading values | CORE-5 |
| Volume | Darkness zones, fog banks, magic areas | Flecs components, Perception | Tinted boxes and spheres | CORE-5 |
| Field grid | Ocean current, wind map, darkness map, fog of war | Water current fields, Environment wind | Arrows, streaks or heatmaps from a small texture | CORE-6 |
| Water surface state | Tide level, wave strength, flow scale per water body | Water and Environment; surfaces themselves are cooked assets | Flat water surfaces | CORE-6 |
| Effect and decal | Spell impacts, footprints, ground telegraphs | Flecs, ability timelines | Production look only | CORE-7 |

```cpp
// Illustrative: Core/Public/RenderData/RenderFrame.hpp
namespace Runic::RenderData {
struct MeshInstance      { RenderInstanceId id; AssetId mesh; AssetId material; CellKey cell; Mat4 transform;
                           uint8_t lod; uint32_t flags; };
struct SkinnedInstance   { MeshInstance base; uint32_t poseOffset; uint16_t boneCount; };   // poses from Runic::Animation
struct WorldAnchor       { GlobalEntityId entity; CellKey cell; Vec3 position; float distance;
                           uint8_t visibilityTier; uint8_t priority; WidgetId widget; };
struct Light             { LightType type; CellKey cell; Vec3 position; Vec3 direction; Color color;
                           float intensity; float radius; float coneAngle; };
struct EnvironmentFrame  { Vec3 sunDirection; float skylight; float darkness;
                           Color fogColor; float fogDensity; Vec2 wind; float rain; };
struct Volume            { VolumeShape shape; CellKey cell; Mat4 transform; VolumeKind kind; float density; Color tint; };
struct FieldGrid         { FieldId id; WorldPosition origin; float cellSize; uint16_t width, height;
                           FieldFormat format; uint32_t version; std::span<const std::byte> texels; };
struct WaterSurfaceState { WaterBodyId body; float level; float waveAmplitude;
                           Vec2 waveDirection; Vec2 flowScale; uint32_t version; };

struct RenderFrame {
    WorldPosition cameraPosition;          // 64-bit, with its cell; positions below are per cell
    Camera camera;
    EnvironmentFrame environment;
    std::span<const MeshInstance> meshes;
    std::span<const SkinnedInstance> skinned;
    std::span<const Mat4> poses;
    std::span<const WorldAnchor> anchors;
    std::span<const Light> lights;
    std::span<const Volume> volumes;
    std::span<const FieldGrid> fields;
    std::span<const WaterSurfaceState> water;
    DebugGeometry debug;                   // lines, triangles, text, cached debug meshes
};
}
```

### Extraction

Extraction runs in the client's Presentation layer once per frame, after the latest simulation results are applied. Extractors read Flecs and the domain APIs (Water, Perception, Environment, Animation) read-only and write RenderData; they never change the simulation.

* **A registry of extractors.** Each extractor fills one or more kinds. The Engine registers its own under engine: IDs; the game's Client module registers its own under game: IDs.
* **Parallel.** Independent extractors run on the worker pool into per-worker arenas that are merged into the frame packet in a fixed order.
* **Change-driven when the source is slow.** Field grids, water state and the environment re-extract only when their source version changes (currents and weather update at 10 Hz), and the renderer re-uploads a texture only when its version changes.
* **Change lists for the presenter.** Extraction also records which instances appeared, moved or left since the last frame; the presenter hands those lists straight to the renderer's storage, with no per-call dispatch or lookup (REN-5).
* **Culled and capped at the source.** Each extractor culls by frustum and distance and respects a per-kind cap (lights, anchors), so the renderer never receives work it will throw away.
* **Interpolation and precision here.** Remote entities are interpolated between snapshots and positions converted to floats relative to their cell once, during extraction.

```cpp
// Illustrative
extraction.Register("engine:meshes",  MeshExtractor{});                 // Flecs Transform + RenderMesh
extraction.Register("engine:skinned", SkinnedExtractor{animation});      // poses from Runic::Animation
extraction.Register("engine:anchors", AnchorExtractor{perception});      // carries the visibility tier
extraction.Register("engine:lights",  LightExtractor{perception});       // the server's emitters
extraction.Register("engine:fields",  FieldExtractor{water, environment}, ExtractRate::OnChange);

// The game's Client module
extraction.Register("game:chart_overlay", ChartOverlayExtractor{});
```

**Example: showing an ocean current.** The Water module holds the cooked current field and the Environment modulates it over time. The field extractor samples the area around the camera into a 64 by 64 field grid only when the current's version changes. The debug layers draw it as arrows or animated streaks; later, the production look uses the same grid to animate the water surface or a nautical-chart overlay. Neither Water nor the renderer knows about the other.

### Debug layers first, the production look later

Both the debug layers and the final look read the same RenderFrame, so moving from one to the other, or showing both side by side, needs no gameplay change.

**Debug layers come first.** One layer per kind of render data, each drawn simply by the renderer and toggled from the development overlay or the RunicEditor, so a developer chooses exactly what to see. They are built layer by layer, starting with debug shapes and adding a layer whenever a slice needs it. They run in development builds of the client and in the RunicEditor's viewports; the RunicEditor also draws debug geometry streamed from development and staging servers, in its viewport and in the server view ([[Debug drawing (Engine)]]).

| Debug layer | Draws | Slice | Package |
| :---- | :---- | :---- | :---- |
| Debug shapes | Lines, shapes and text issued by any system | 5 | REN-4 |
| Physics geometry | Collision bodies and shapes extracted by Physics, with cached debug meshes for large shapes | 11 | EDT-3, CLI-11 |
| Meshes and terrain | Cooked mesh instances and Terrain3D's clipmaps | 22 | REN-8 |
| Skinned meshes | Characters with their animation | 23 | REN-9 |
| Lights, environment, volumes | Lights, skylight and darkness, fog, darkness zones | 50 | REN-10 |
| Water and fields | Water surfaces; currents and wind as arrows, streaks or heatmaps | 73 | REN-11 |

**The production look comes later.** Materials, shaders, lighting and shadows, terrain, water shading, VFX and decals on the Runic renderer, fed by RenderData, built once a substantial game slice justifies the investment (slice 77 onward, REN-12). Game render features register then, as materials and presenter hooks. Until that point every slice is proven with Godot's default materials in Runic types and the debug layers, which already show the true state of the world.

**The presenter.** The renderer keeps instances between frames, so the presenter creates an instance once (by its RenderInstanceId), moves it only when its transform changes and frees it when it leaves interest; repeated static meshes of a cell are drawn instanced. Positions stay 64-bit per cell, so no rebase ever happens ([[Client runtime (Game on Engine)|Client runtime]]).

### World UI: diegetic first, with fallbacks

Most UI lives in the world. Every world widget is authored once by the Game as an RmlUi document with its RCSS style, and the Engine decides how it is drawn from distance, on-screen count and frame budget ([[UI, input and animation (Engine)#Player UI on RmlUi|Player UI on RmlUi]]). A widget declares its preferred mode and its fallbacks, so the same name plate can be a live document up close and one instance in a batched draw across a battlefield. UI documents never hold game state.

| Mode | How | Typical use | Cost |
| :---- | :---- | :---- | :---- |
| Diegetic panel | An RmlUi document rendered into a render target on a quad or a mesh surface; input by ray, converted into document coordinates | Notice boards, ship helm, crafting stations, shop signs, spell tomes | One offscreen render per visible panel, only when its content changes |
| Live anchored element | An RmlUi document anchored to the object, facing the camera or fixed to it | The target's name plate up close, the interaction prompt, a mount's saddle, speech bubbles | A position update each frame; layout only when content changes |
| Atlas plate | The RmlUi plate rendered into an atlas when its content changes and drawn batched; bars as instanced quads | Name plates at middle distance, crowds | One draw for many; the atlas changes only when a name or a style changes |
| MSDF label | MSDF text in the style of Godot's Label3D, without a node, in an instanced draw | Far name plates and damage numbers | One draw call for all |
| Screen HUD | RmlUi documents, movable in the HUD layout mode | Skill bar, inventory, map, chat | Batched by the UI backend |

A diegetic panel at 512 by 512 in RGBA8 is 1 MB of video memory, so 20 active panels cost about 20 MB; a panel's render target redraws only when its content changes. RmlUi brings declarative data binding to view models, RCSS styling and live document reload; text shaping, fallback fonts and MSDF come from the TextServer as RmlUi's font engine.

```cpp
// Illustrative: a view model bound to an RmlUi document through Runic::UI
auto hud = ui.Open("ui/hud.rml", viewModels.Get<PlayerHud>());   // data-model bindings in the document
viewModels.Get<PlayerHud>().health = 0.73f;                        // only changed fields dirty the document
```

* **Visibility follows gameplay.** Anchors carry the visibility tier, so in RunicGame a Hidden entity never reaches the client and a contact silhouette shows no name plate.
* **Input reaches the UI first.** A click on a diegetic panel becomes a ray, the ray hits the panel's quad, the hit becomes document coordinates, and that document receives the event. Any action becomes a normal command that the server validates.
* **The UI never reads Flecs.** Positions come from world anchors in the frame packet; content comes from view models.
* **Budgets protect the frame.** Each widget type has a cap per mode; beyond it, widgets fall back to the next mode, and battle mode lowers the caps.

```yaml
# Example values; the Game sets its own.
WorldWidget: game:nameplate
  Document:  ui/nameplate.rml        Style: ui/world.rcss
  Modes:     Live (targeted or within 30 m) -> Atlas (within 120 m) -> MSDF (within 250 m) -> Hidden
  Budget:    40 live, 500 atlas; battle mode: 10 live
  Binds:     name, guild, health, visibilityTier

WorldWidget: game:notice_board
  Document:  ui/notice_board.rml
  Modes:     Diegetic (within 12 m) -> Hidden
  Surface:   mesh socket board_face, 1024 by 768 texels
```
