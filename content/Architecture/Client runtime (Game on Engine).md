---
title: "Client runtime (Game on Engine)"
tags:
  - "architecture"
  - "repo/game"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-10"
---

`<Game>Client` (RunicGameClient) is the Engine's client with the game's modules linked in: it predicts with the shared game code, presents an interpolated world through the Runic renderer, and runs the player UI the server never has. In development, RunicClient loads the same modules ([[Engine, Platform and the game project (Engine, Platform, Game)#The game project|The game project]]). The v3 layer stack stays; presentation is the Engine's own: an SDL3 window, the renderer and text from Godot's code in Runic types, RmlUi for the UI and Godot's AudioServer behind the audio backend ([[Standalone runtime and editor (Engine)]]).

```text
<Game>Client: the Engine's main, the client's loop
  LayerStack (bottom to top)
    Window         SDL3: events, input and text input as AppEvents
    Network        ingress and egress
    Prediction     the game's Shared module in double precision, reconciliation
    Presentation   interpolation, camera, extraction → RenderFrame, audio and VFX cues
    Renderer, UI and Audio   presenter, debug layers, RmlUi screens and world UI, the audio backend
  Overlay (development builds only): DevOverlay in ImGui
```

* **Prediction:** the game's Shared module on a subset of systems, and other entities while the player interacts with them; see [[Networking stack, sessions and responsiveness|Networking]] and [[Engine systems from Unity and Unreal (Engine)#Prediction of other entities and generic rollback|Prediction of other entities]]. Presentation never computes a gameplay position.
* **Interpolation:** other entities are drawn slightly in the past between snapshots, with a short buffer kept small for nearby enemies.
* **Render extraction:** each frame the Presentation layer reads the client world and fills a RenderFrame of plain RenderData (meshes, transforms, lights, anchors, debug geometry) and the change lists since the last frame. Only presentation reads that frame (see [[Render data, extraction and world UI (Engine, Game)|Render data, extraction and world UI]]).
* **The renderer (Engine):** the presenter hands the change lists straight to the renderer's storage; the render thread reads frames through a latest-value exchange, and culling and command recording run on Core's worker pool. Prediction and extraction stay on Runic workers.
* **Animation (Engine):** Godot's AnimationTree ported into the ECS: the graph is data, its parameters come from components, and a system evaluates poses on the client, which reach the renderer's skeletons through the change lists ([[UI, input and animation (Engine)#Animation|Animation]]). The server never evaluates animation; gameplay timing comes from ability timelines.
* **Precision:** positions stay 64-bit per cell; each frame the renderer receives one camera-relative offset per visible cell, so precision is full at any distance and no rebase exists. The Game's camera stays close to the character with no distant zoom; Proposal: a photo mode only out of combat.
* **Streaming:** cells inside the client's activation volume, with levels of detail and simplified proxies at distance; cell visual lists come from the client cook, meshes and textures from loose cooked files (development) or the client packages through the catalog (shipping). Runic::Streaming puts the client's cells in (visual lists for the presenter, nearby collision for prediction) through the same content handlers as the server.
* **Input:** SDL3 scancodes (key positions) with each key's local name shown, mapped to the Game's actions through input contexts, with chords, modifiers and the standard interactions (press, release, hold, hold and release with the time held, tap, N taps, pulse, combo; CLI-2, CLI-10); their parameters live in the Game's presets, and Lua reads the same actions ([[UI, input and animation (Engine)#Input|Input]]). Text fields take typed text from SDL3, including an input method's composition for Chinese.
* **Light:** rendered from the same emitters and ambient profiles the server uses, so what the server treats as lit matches what the player sees.
* **GameUI (Game):** RmlUi documents, one per client state (Boot, Login, server and character select, loading, World HUD), bound to view models in C++ through Runic::UI; the map with fog of war is one of them, and the HUD's widgets move in the layout mode. Most UI lives in the world as diegetic panels, anchored elements and batched name plates. The UI never reads Flecs.
* **Audio (client only):** sound effects play through semantic audio events on the audio backend (Godot's AudioServer in Runic types), and players customize only the soundtrack (see [[Audio (Engine, Game)|Audio]]).
* **Channels:** when the game allows switching by hand, the client shows the region's channels from the directory and lets the player pick one; a move made by the coordinator shows a notice (RunicGame's idea: the channel symbol blinks) ([[Automatic simulations and channels (Engine, Platform)#Channels per region|Channels]]).
* **Development builds:** the ImGui overlay shows layer toggles, view modes, a metrics page, an input page and a command console (DEV-1, DEV-2, DEV-3); it never ships. The editor attaches to a client the way it attaches to a server (see [[Tools (Engine)#Inspection and live editing|Inspection and live editing]]).
* **Single-player:** `RunicClient --local` (and a game's single-player mode) runs the simulation inside the client process over the loopback transport, with the same code as the server.
