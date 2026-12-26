---
title: "Slice 14b · The Godot port"
aliases:
  - "Slice 14b"
tags:
  - "development"
  - "slice"
  - "progress/not-started"
  - "phase/b"
slice: "14b"
status: "Not started"
owners: "Engine"
phase: "B"
issue: "https://github.com/PedroVicente98/RunicEngine/issues/363"
created: "2026-12-26"
modified: "2026-12-26"
---

**Slice:** 14b · **Phase:** [[Vertical-slice roadmap#Phase B · Godot parity (14a–23)|B · Godot parity (14a–23)]] · **Status:** Not started · **Packages done:** 0 of 6 · **Owners:** Engine · **Issue:** [RunicEngine#363](https://github.com/PedroVicente98/RunicEngine/issues/363)

← [[Slice 14a · New Godot base]] · [[RunicGame — Development|All slices]] · [[Slice 15 · Scenarios]] →

**Runnable result:** Godot 4.8's renderer, canvas, TextServer, AudioServer and animation graph run whole in Runic types, one to one: the reference scenes match 4.8, the parity table has no unexplained gap, and culling and frame time at 50,000 instances are recorded beside Godot's

**Proves:** Whole-module parity: scene culling with the BVH and occlusion, every light, effect and GI method, particles, streaming; 2D; text; audio; the animation graph

**Kind:** New

### Packages

- [ ] **REN-6** · The 3D renderer whole · [RunicEngine#259](https://github.com/PedroVicente98/RunicEngine/issues/259) · not started
    - The 3D renderer whole: everything of Godot 4.8's Forward+ renderer that slices 2 to 5 left out, one to one in Runic types. The rest of the device and storage; RendererSceneCull with DynamicBVH (one pair, geometry and volumes, per cell, positions local to the cell), threaded culling on Core's pool, occlusion culling on Embree, visibility ranges, mesh LOD selection, repeat instancing and multimesh, the light culler; the cluster builder, every light and shadow mode; sky, fog, volumetric fog, GI; every effect, MSAA, SMAA, TAA and FSR; decals, reflection probes, particles, skeletons and trails; texture streaming, contact shadows and multi-bounce AO; ubershaders and background pipeline compiles. World-snapped effects receive the camera's cell; GPU time per pass; all of Godot's view modes. Internal checkpoints in [[Godot-derived code (Engine)#The port in one slice]]
    - **Done when:** Every renderer row of the [[Godot parity table (Engine)]] is ported or excluded by the owner; each checkpoint's reference scenes match Godot 4.8's images within the tolerance, and the visible sets match in the culling scenes; GI and shadows stay stable while the camera crosses cells; culling and frame time at 50,000 instances are recorded beside Godot 4.8's; the overlay shows the GPU time of each pass
    - **Needs:** [[Slice 14a · New Godot base|REN-14]], [[Slice 6 · Fixed-step clock|CORE-2]]
- [ ] **REN-7** · 2D canvas · [RunicEngine#260](https://github.com/PedroVicente98/RunicEngine/issues/260) · not started
    - 2D canvas: Godot 4.8's canvas culling and renderer whole in Runic types (batching, 2D lights and shadows, SDF), which later draws RmlUi's geometry and 2D shapes
    - **Done when:** A test canvas of sprites, shapes, 2D lights and text matches Godot 4.8's image of the same canvas
    - **Needs:** REN-6, TXT-1
- [ ] **TXT-1** · Runic::Text · [RunicEngine#267](https://github.com/PedroVicente98/RunicEngine/issues/267) · not started
    - Runic::Text: Godot 4.8's TextServer Advanced whole in Runic types, with HarfBuzz, ICU, FreeType and MSDF from their own releases; the TranslationServer for UI strings
    - **Done when:** Mixed-script text shapes with fallback fonts, with the same glyphs and positions as Godot 4.8's; a translated string switches language at run time
    - **Needs:** [[Slice 14a · New Godot base|MATH-2]]
- [ ] **AUD-3** · The audio port: server, effects, drivers and streams · [RunicEngine#274](https://github.com/PedroVicente98/RunicEngine/issues/274) · not started
    - The audio port: Godot 4.8's AudioServer, its 17 effects, the OS drivers (PulseAudio, ALSA, WASAPI, CoreAudio), the WAV, Ogg Vorbis and MP3 streams and AudioStreamPlayer3D's attenuation, whole in Runic types
    - **Done when:** The same streams, buses and effects mix to the samples Godot 4.8 mixes, within the tolerance; each driver plays on its system
    - **Needs:** [[Slice 12 · Import and first cook|ASSET-1]], [[Slice 6 · Fixed-step clock|CORE-2]]
- [ ] **ANIM-1** · The animation port: graph, mixer and tracks · [RunicEngine#69](https://github.com/PedroVicente98/RunicEngine/issues/69) · not started
    - Runic::Animation, the port: Godot 4.8's AnimationTree, state machine, blend tree, blend spaces, AnimationMixer and Animation tracks whole in Runic types; the graph as data, with no node and no ECS binding yet
    - **Done when:** A test graph played with scripted parameters gives the poses Godot 4.8 gives for the same graph, clip and times, within the tolerance
    - **Needs:** [[Slice 12 · Import and first cook|ASSET-1]], [[Slice 14a · New Godot base|MATH-2]]
- [ ] **IMP-4** · Mesh LODs and shadow meshes at import · [RunicEngine#356](https://github.com/PedroVicente98/RunicEngine/issues/356) · not started
    - Mesh LODs and shadow meshes at import, as Godot 4.8's ImporterMesh makes them with meshoptimizer
    - **Done when:** An imported test mesh gets the LOD levels and screen errors Godot 4.8 gives it, and the renderer picks among them
    - **Needs:** [[Slice 14a · New Godot base|IMP-3]]

*Generated by `tools/sync_development.py` from the [[Vertical-slice roadmap]], the work packages and the GitHub issues. Change those, then run it again.*
