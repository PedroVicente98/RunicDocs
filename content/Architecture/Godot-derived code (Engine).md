---
title: "Godot-derived code (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
created: "2026-12-09"
modified: "2026-12-09"
---

RunicEngine takes Godot's renderer, text, audio, animation graph and a few pieces of node code once, from Godot 4.7.2-stable (commit ed1daf0b), and rewrites each file in Runic types as it comes in. Algorithms, logic and structure stay; everything that talks to the rest of the Engine is in Runic types, in one well-delimited part of the module. No Godot core, translation layer or sync tool exists at any point. Decided between 3 and 8 December 2026 ([[Standalone runtime and editor (Engine)]]).

### The boundary of every derived module

Decided on 5 December 2026. Every module that holds code from Godot has the same shape, so the module can be studied from one entry point:

```text
Engine/Presentation/Audio/
  Public/          the API the rest of the Engine calls, in Runic types only
  Source/
    Boundary/      start here: everything that enters and leaves the module
    Server/        the code from Godot, rewritten: mixing, buses, effects
    Drivers/       PulseAudio, ALSA, WASAPI, CoreAudio
  Tests/
  README.md        reading order and the Origin table (Runic file ← Godot file, commit)
```

* **Not a translation layer.** Inside the module everything is already a Runic type, and nothing is converted at run time. The boundary only gathers in one place the inputs (commands, the presenter's change lists, settings) and the outputs (events, metrics, Inspectors).
* **A rule a check enforces.** Only files in Public/ and Source/Boundary/ include headers of other modules; any file may use Core and Math. An include check in CI fails if derived code includes another module, so the boundary does not dissolve over time.
* **It applies to all code from Godot:** the renderer's rungs (Device, Shaders, Storage, Scene, Effects, Canvas), Text, Audio, Animation, the pieces of input that come over, the Importer's Image, the TranslationServer and Terrain3D.

### Runic::Math

Decided on 5 December 2026: a new module in Foundation, below Core (MATH-1, slice 0). It holds GLM's types under Runic names (vectors, matrices, quaternions) and Runic geometry: AABB, Plane, Frustum, Ray, Rect and a Basis whose row or column convention is written in the type itself, because Godot's Basis stores rows and GLM stores columns. Geometry algorithms may come from Godot, with their origin marked. No other module has math of its own. The cost doesn't change: in the benchmark below, a GLM matrix costs what Godot's costs. Slice 0 moves the math types that live in Core today into it, together with the renames, which is mechanical work; slice 2, the renderer's first rung, is born using only Runic::Math.

### What we take

| From Godot 4.7.2 | What it does | Lands in | C++ lines |
| :---- | :---- | :---- | :---- |
| RenderingDevice, its render graph and the Vulkan driver | GPU buffers, textures, pipelines, barriers and submission | Renderer › Device | 31,474 |
| Shader language, preprocessor and compiler | Godot's shading language compiled to SPIR-V; materials keep Godot's shader syntax | Renderer › Shaders | 20,624 |
| Scene renderer | Culling, occlusion, clustered lights, the Forward+ and mobile paths | Renderer › Scene | 30,254 |
| Storage | Meshes, materials, textures, lights, decals, particles, render targets | Renderer › Storage | 26,715 |
| Environment and effects | Sky, fog, volumetric fog, GI, SSAO, SSIL, SSR, glow, tonemap, TAA, FSR, depth of field | Renderer › Effects | 18,380 |
| 2D canvas renderer | Sprites, shapes and text in 2D | Renderer › Canvas | 8,093 |
| Built-in shaders, 102 GLSL files | The GPU side of everything above | Renderer › Shaders, code unchanged | 28,188 GLSL |
| TextServer Advanced | Shaping, bidirectional text, fallback fonts, MSDF glyphs | Text | 9,870 |
| AudioServer and its OS drivers | Mixing, buses, 17 effects; PulseAudio, ALSA, WASAPI, CoreAudio | Audio | 11,489 + 9,567 |
| Audio streams | WAV, Ogg Vorbis, MP3 and the stream base | Audio | 1,257 + 743 + 366 + 878 |
| Animation graph and mixer | AnimationTree, state machine, blend tree, blend spaces, AnimationMixer | Animation | 6,588 + 2,619 |
| Code lifted out of nodes | Material and particle shader generators; Label3D and Sprite3D meshes; 3D attenuation; animation tracks | Renderer, world UI, Audio, Animation | Parts of 4,103, 2,846, 2,678, 983 and 6,558 |
| TranslationServer and Image | UI string translation; image formats and mipmaps for the Importer | UI, Importer | 787 + 4,804 |
| Terrain3D (MIT, not Godot) | Clipmap terrain mesher and shader | Renderer › Terrain | Not measured |

**Left behind:** Godot's core (Object, ClassDB, Variant, its containers, strings and math), scenes and nodes, the editor, GDScript, physics, navigation, the display server and export; from input, only the InputMap's design and useful pieces. In the renderer folder, the RenderingServer's public RID API, its command wrapper, script bindings and dummy renderer stay out: 24 files, 10,201 lines. The libraries Godot bundles (glslang, SPIRV-Reflect, VMA, volk, HarfBuzz, FreeType, ICU, msdfgen) come from their own releases, pinned in external/.

### Translating versus rewriting: the run-time cost

Measured on a 2-core 2.3 GHz Xeon VM; a current desktop probably takes half the time. A thin translation onto Godot's types costs little: about a nanosecond per object, 20 to 30 µs per frame with 10,000 instances changing (0.1 to 0.2% of a 16.7 ms frame), about 16 µs for 1,000 material parameters. The large costs sit in the shape of Godot's API, and only owning the code removes them.

| What happens | Cost | Measured where |
| :---- | :---- | :---- |
| Rotation, scale and position to the 3×4 matrix the GPU wants; any renderer does this | 4.55 ns per object | A benchmark of 10,000 objects, -O2 |
| Copying that matrix into Godot's Transform3D: the translation | +1.2 ns per object in the same loop; +2.2 ns as a separate pass | The same benchmark |
| One instance update through Godot's RenderingServer: RID lookup, dirty list, culling structure, instance data | 0.8 to 1.1 µs | Slice 5 of the preview branch: 500 moves in 0.56 ms |
| Runic's extraction per entity: camera, query, cull, change detection, write | 30 to 36 ns | The same, Release build |
| A rebase: every instance sent again when the camera passes 4 km | 39 ms at 50,000 instances, one hitch | The same |

| Design change | Effect | Gain |
| :---- | :---- | :---- |
| Instances keep 64-bit positions per cell; each frame the GPU gets one camera-relative offset per visible cell | No rebase, and full precision at any distance | Removes the 39 ms hitch; costs a few µs per frame |
| The presenter's change lists go straight into storage | No per-call dispatch, RID lookup or command queue | Estimated 0.1 to 0.2 µs per changed instance instead of 0.8 to 1.1 µs; measured in slice 8 |
| One worker pool: Core's pool runs culling and command recording | No second thread pool competing for cores | Fewer threads than cores |
| A renderer context passed in, instead of Godot's RSG globals (542 uses) | No hidden global state | Correctness, not speed |

**The condition of the rewrite** is keeping what makes Godot fast: its copy-on-write Vector becomes pass-by-reference, spans or moves; RID_Owner becomes a chunked handle pool with generations; StringName becomes an interned name. Done naively, the rewrite gets slower: copying 1.2 MB into a std::vector cost 56 µs. Effects that snap to the world grid, such as GI cascades and shadow texels, receive the camera's cell as well as its offset; that is the hardest part of the change, so slice 18 carries it with its own reference scenes.

### The rewrite, by kind of reference

The renderer keeps 170 files and 136,854 lines of C++, which use Godot's own types about 22,150 times:

| Godot | Uses | Becomes | Work |
| :---- | :---- | :---- | :---- |
| RID, RID_Owner | 7,376 | Typed handles with a generation, in chunked pools as fast as RID_Owner | Mechanical |
| ERR_FAIL, CRASH and WARN macros | 3,385 | Core's checks and log | Mechanical |
| ClassDB, binds, GDCLASS | 900 | Deleted | Mechanical |
| RSG globals | 542 | The renderer context | Mechanical |
| memnew, print, Mutex, Thread, GLOBAL_GET | 782 | new and unique_ptr, Core's log, threads and pool, typed settings | Mechanical |
| Math: Vector3, Transform3D, Basis, Projection, AABB, Plane, Color | 3,309 | Runic::Math | Careful: Godot's Basis stores rows, GLM stores columns |
| Containers: Vector, LocalVector, HashMap, PagedAllocator | 2,705 | Runic containers with the same costs: shared or moved buffers, pools | Careful |
| String, StringName, Variant, Array, Dictionary | 3,152 | UTF-8 strings, interned Runic names, a typed shader value for uniforms | Careful |

About 13,000 uses follow a fixed pattern and are rewritten by rule, then reviewed; about 9,200 need judgment file by file.

### How the rewrite proceeds

1. **Lowest layer first:** the device, then shaders, then storage and the scene renderer, then effects, then the canvas. Each file enters the Engine already in Runic types; nothing ever includes Godot's core.
2. **Godot itself is the reference.** Each rung has reference scenes built twice, in RunicEngine and in the official Godot 4.7.2 binary, with the same meshes, lights and camera. The images must match within a small tolerance; a mismatch points at the files just rewritten.
3. **The design changes ride the rewrite:** cells relative to the camera, change lists, no command queue and the shared pool land in their rungs, each with a benchmark.
4. **Shaders stay Godot's.** The GLSL keeps its code; only includes and the C++ that loads it change. Materials keep Godot's shading language, so Godot's shader knowledge and samples still apply.

The rungs are slices 2 to 5, 8, 18 and 19 of the [[Vertical-slice roadmap]].

### Credit and license

Godot's MIT license asks that its copyright and permission notice be included in all copies or substantial portions of the software; a README mention alone does not meet that. Decided on 5 December 2026: use the license properly, with credit in the code.

1. **Every derived file keeps Godot's whole header,** with both copyrights and the MIT permission, plus one origin line: `// Runic: derived from Godot Engine 4.7.2-stable (ed1daf0b), servers/audio/audio_server.cpp; modified.`
2. **THIRD_PARTY_NOTICES.md** at the root holds Godot's full notice, the COPYRIGHT.txt entries for the parts used, and the licenses of Terrain3D and every library.
3. **Each module's README has an Origin table:** Runic file, Godot file, version and commit. A manual port starts from it.
4. **The root README gets a "Third-party code" section** naming Godot 4.7.2-stable, what was taken and why.
5. **What ships carries the notices:** a licenses file next to every executable, the editor's Help › About, and the game's credits or legal screen.
6. **Godot's name and logo are trademarks.** "Contains code derived from the Godot Engine" is fine; naming the product after Godot or using its logo is not.

### Later Godot versions

Nothing follows Godot automatically, and nothing is a scheduled slice. Decided on 8 December 2026: when a Godot stable release comes out, in any slice, the changes in the modules we brought over (renderer, audio and the others) are listed and the owner chooses what comes in.

* **Godot 4.8.** RC1 came out on 27 November 2026 with features frozen. Measured between 4.7.2-stable and Godot's master of 2 December 2026, which already called itself 4.8 rc, in the areas we copy: the renderer (servers/rendering and drivers/vulkan) changed in 134 files, +4,139 and −1,837 lines, about 4% of the 136,854 lines we take; audio, TextServer and animation in 55 files, +1,991 and −2,496. The final 4.8 may differ slightly.
* **How a version comes in.** When the stable tag exists: list the diff of the files in each module's Origin table; sort each change into fix, performance, new feature or refactor; port in Runic types, smallest first, each rung with its reference scenes rendered again in the official binary; update the Origin tables and the files' origin lines to the new version and commit. New features (4.8's RC1 notes mention texture streaming by mip level and Trail3D) are planned like any slice.
