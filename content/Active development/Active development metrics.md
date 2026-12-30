---
title: "Active development metrics"
tags:
  - "active-development"
created: "2026-12-28"
modified: "2026-12-30"
---

The run's numbers: how much of Godot is ported, what the checks found at each commit, and the measurements against Godot. Lines of Godot count the `.cpp` and `.h` (or `.glsl`) of Godot 4.8-stable together, comments included, as the port map counts them.

### Port progress

How much of slice 14b's Godot code is read whole and ported, by package. Files count a `.h` and its `.cpp` as one, as the port map does. A package counts as ported only when its commit builds and passes; a step in progress counts its lines read so far, in brackets.

| Package or step | Godot files | Godot lines | Ported | Runic lines written | Commit |
| :--- | ---: | ---: | ---: | ---: | :--- |
| IMP-4 · Mesh LODs at import | 1 | 1,725 | 1,725 | +1,853 −42 | 011df2a |
| REN-6 checkpoint 1, step 1 · The device's common types | 2 | 2,223 | 2,223 | +2,433 −284 | c77dc3e |
| REN-6 checkpoint 1, step 2 · The driver interface and the Vulkan driver | 8 | 12,886 | 12,886 | +14,170 −2,534 | 0d57f3b |
| REN-6 checkpoint 1, step 3 · The device and the graph whole, with the uniform set cache, the shader include database, `multi_uma_buffer` and the shader library interface | 6 | 17,498 | 17,498 | +23,204 −5,083 | 3e7d3e9 |
| REN-6 checkpoint 1, step 4 · The shader side: `shader_rd` whole on Godot's CryptoCore, and the shading language's editor side (`shader_preprocessor` whole) | 2 | 3,263 | 3,263 | +4,535 −670 | 61ced99, f653f78, e7b4661 |
| REN-6 checkpoint 1, step 5 (1 of 7) · The storage's foundations: the RenderingServer enums, the dependency tracker, the framebuffer and pipeline caches, the forward ids | 5 | 1,892 | 1,892 | +2343 −11 | 193e632 |
| REN-6 checkpoint 1, step 5 (2 of 7) · Godot's Image in Core with its codec hooks; Godot's bcdec and etcpak decompressors (rows the port map gained) and astcenc's | 2 | 636 | 636 | +2063 −208 | 02e97d5 |
| REN-6 checkpoint 1, step 5 (3 of 7) · Godot's texture storage: the textures, with its base (both files are shared with part 4 and later checkpoints, so they count when the last of them comes) | 2 | 6,682 | (6,682 read) | +5130 −310 | 03e0a72 |
| REN-6 checkpoint 1, step 5 (4 of 7) · Godot's render targets, in part 3's files, with RenderSceneBuffersRD's MSAA helpers (part 7's file, counted there) | — | — | (part 3's, read again) | +1905 −167 | 1e21e81 |
| REN-6 checkpoint 1, step 5 (5 of 7) · Godot's material storage with its base, `instance_uniforms`, `variant_converters`, `tex_blit.glsl` and `samplers_inc.glsl`; `shader_language` and `shader_compiler`, whose last functions read the material storage (`material_storage.cpp` is shared with checkpoint 6's texture streaming, so it counts then) | 7 (and 1 read) | 16,312 (and 3,337 read) | 16,312 | +8798 −972 | c40efbe |
| REN-6 checkpoint 1, step 5 (6 of 7) · Godot's mesh storage with its base and the RD utilities (all three shared with later checkpoints: the skeletons and mesh instances, and the storages the utilities name, so they count when the last of them comes); `rendering_server.cpp`'s surface packing and `transform_interpolator`, uncounted like the other core and server files | 3 | 4,651 | (4,651 read) | +8,081 −504 | 434a668 |
| REN-6 checkpoint 1, step 5 (7 of 7) · Godot's render scene buffers and scene data with their bases, and the custom data's base (`render_scene_buffers_rd` is shared with checkpoint 5's VRS and `render_scene_data_rd` with step 6's `update_ubo`, so they count then); `render_data_rd` and `storage/render_data`, read for [[Active development decisions#D118 · render_data_rd and its base go to step 6|D118]], stay in the rest | 5 (and 2 read) | 2,217 (and 190 read) | 336 (and 1,881 read) | +2,564 −50 | f7ea4fc |
| REN-6 checkpoint 1, step 6 (1 of 6) · The scene renderer in six parts ([[Active development decisions#D120 · Step 6 in four parts|D120]], [[Active development decisions#D125 · Step 6's scene renderer in three parts|D125]]); part 1, `scene_shader_forward_clustered` whole on Godot's pipeline hash map (checkpoint 7's file, brought forward, [[Active development decisions#D121 · Godot's pipeline hash map comes forward from checkpoint 7|D121]]) | 2 | 1,723 | 1,723 | +2,087 −560 | ecbf548 |
| REN-6 checkpoint 1, step 6 (2 of 6) · The scene renderer's interface and data: `renderer_scene_render` whole but `set_multiview_camera` (XR's, excluded), `renderer_geometry_instance` (checkpoint 2's), `storage/render_data` and `render_data_rd`, and the environment, camera attributes and compositor storages, brought forward from checkpoints 4 and 5 ([[Active development decisions#D126 · The scene renderer's data storages come forward|D126]]) | 7 | 3,354 | 3,354 | +4,386 −21 | f089b82 |
| REN-6 checkpoint 1, step 6 (3 of 6) · The forward renderer's geometry instances, pipelines compiled ahead, render lists and shadow passes (`render_forward_clustered` is shared with part 4, so it counts then); the light storage's format functions, brought forward ([[Active development decisions#D128 · The light storage's and the render buffer data's format functions come forward|D128]]; `light_storage` counts with checkpoint 3); `sort_array`, uncounted like the other core files | — | — | (`render_forward_clustered`, read in part 2) | +5,450 −822 | 11b3941 |
| REN-6 checkpoint 1, step 6 (4 of 6) · The frame: `renderer_scene_render_rd` and the rest of `render_forward_clustered` (both shared with the later checkpoints, which fill in what is named in place, so they count when the last of them comes), `update_ubo`, with which `render_scene_data_rd` counts (507 lines, among step 5's part 7's files), `best_fit_normal.glsl`, Godot's LTC tables with `make_ltc_lut.py` (a row the port map gained), and the tone mapper with `tonemap.glsl`, brought forward from checkpoint 5 ([[Active development decisions#D132 · Godot's tonemapper comes forward from checkpoint 5|D132]]) | 6 | 10,274 | 2,149 (and 8,632 read) | +5,887 −1,197 | 54f5c5b |
| REN-6 checkpoint 1, step 6 (5 of 6) · The compositor and the viewports: `renderer_compositor` whole; `renderer_compositor_rd` and `renderer_viewport`, shared with the later checkpoints and REN-7 (the canvas, the light storage, the particles, the fog, the occlusion culling's buffers and the shadow atlas, named in place), so they count when the last of them comes | 3 | 2,838 | 165 (and 2,673 read) | +4,084 −534 | 6109241 |
| REN-6 checkpoint 1, step 6 (6 of 6) · Godot's material resources: `scene/resources/material` and `scene/resources/shader`, shared with REN-7 (`_mark_initialized`), checkpoint 6 (texture streaming) and slice 18 (the editor's calls), named in place, so they count when the last of them comes; `scene/resources/shader_include`, whose place the include loader takes ([[Active development decisions#D141 · Godot's material resources come whole, with the Shader resource|D141]]); `shader` and `shader_include` are rows the port map gained | 3 | 5,653 | 0 (and 5,653 read) | +6,923 −137 (and the 12,962 lines Godot wrote as the reference) | 9f81f3e |
| REN-6 checkpoint 1, step 7 (3 of 3) · The checkpoint's last ten files, which Phase A ported and slice 14a moved to 4.8, checked whole ([[Active development decisions#D152 · The checkpoint's last ten files are checked in part 3|D152]]): the seven GLSL files, `shader_types` and `shader_warnings` are Godot's; `shader_expression` ported again on Godot's Expression ([[Active development problems#P95 · Phase A's shader conditions are not Godot's Expression|P95]]), which comes with it as a file taken along (the port map's last table) | 10 | 5,489 | 5,489 | +4462 −469 | f92fc1b |
| REN-6 checkpoint 1's `material_storage`, read in step 5's part 5: shared with checkpoint 6's texture streaming, it counts then | 1 | 3,337 | (3,337 read) | | |
| REN-6 checkpoint 2, step 1 (1 of 6) · The foundations ([[Active development decisions#D156 · Checkpoint 2 in six steps|D156]]): `dynamic_bvh` whole; `bin_sorted_array` and the math the culling calls come with it as files taken along (the port map's last table), bit for bit with Godot 4.8 ([[Active development decisions#D157 · The Renderer computes as Godot does, bit for bit|D157]]) | 1 | 922 | 922 | +2,934 −49 | fbfb742 |
| REN-6 checkpoint 2, step 2 (2 of 6) · The occlusion culling: `renderer_scene_occlusion_cull` and the raycast module's `raycast_occlusion_cull` whole, on Embree 4.4.0 built as Godot builds it ([[Active development decisions#D159 · Embree's scenes are built by Core's pool|D159]]) | 2 | 1,305 | 1,305 | +2,730 −52 | c01e694 |
| REN-6 checkpoint 2, step 3 (3 of 6) · The scene cull's state: `renderer_scene_cull` but its frame, on a pair of trees per render cell ([[Active development decisions#D160 · A query visits the cells whose trees can hold what meets it|D160]], [[Active development decisions#D161 · The occluders reach the occlusion culling in one float space|D161]], [[Active development decisions#D162 · The trees' optimization goes to one cell a frame|D162]]); the file is shared with step 5, so it counts when step 5 comes | 1 | 6,005 | (6,005 read) | +4,962 −9 | eb598da |
| REN-6 checkpoints 2 to 7 (but steps 1 to 3's files) | 110 | 52,180 | 0 | | |
| TXT-1, REN-7, AUD-3, ANIM-1 | 69 | 66,013 | 0 | | |
| **Slice 14b** | **258** | **229,078** | **71,713 (31.3%)** | | |

Slice 14a (MATH-2, REN-14, IMP-3) moved Phase A's ported files from Godot 4.7.2 to 4.8: its files are counted in the port map's slice 14a table, not here. Godot's core files that step 3 brought into Core and Math (`rid.h`, `rid_owner.h`, `paged_allocator.h`, `spin_lock.h`, three functions of `hashfuncs.h`, `rect2i.h`) and step 4 into Core and the Renderer (`crypto_core`, `editor_language.h`) are not in slice 14b's list and are not counted either; nor are `core/io/image`, which step 5 moved from the Importer into Core (a slice 14a file), and the decompressor of `modules/astcenc/image_compress_astcenc` (a slice 14a file, whose compressor IMP-3 took), nor the half floats of `core/math/math_funcs.h` and the `ClockDirection` of `core/math/math_defs.h`, which step 5 brought into Core, nor `Color::srgb_to_linear` of `core/math/color.h`, which Phase A brought into the Renderer and part 4 put in Godot's arithmetic. `shader_language` and `shader_compiler` count from step 5's part 5, which brought their last functions (they read the material storage). Part 5 also brought into the Renderer, uncounted like them, Godot's Variant as the typed shader value (`core/variant`), `Color` (`core/math/color`), `PropertyInfo` (`core/object/property_info.h`) and `SelfList` (`core/templates/self_list.h`), and into Math `Vector4i` as `IVec4`. Step 6's part 3 brought `sort_array` (`core/templates/sort_array.h`) into the Renderer, uncounted like them, and part 6 what the materials reach in Godot's core: `Object`'s and `ClassDB`'s property order, `can_convert` and `can_convert_strict`, `VariantCasterAndValidate`, `capitalize`, `floor_log2`, `get_num_bits` and `hash_djb2_buffer`; the port map lists each of these files in its section "Taken along" ([[Active development problems#P75 · Godot files taken along without a port map row|P75]]).

### Checks at each commit

Each package's commit passes the `debug`, `ci-gcc` and `ci-clang` presets with the GPU and the validation layer required and no warning; a slice's check runs all seven presets.

| When | Commit | What | Tests passed | Warnings |
| :--- | :--- | :--- | ---: | ---: |
| 28 December, 08:07 | 0881ea8 | The run's start: `debug` before any change | 753 of 753 (the editor's viewport test aside, P1) | 0 |
| 28 December, 09:07 | d48dd71 | Slice 14a's check: the seven presets | all | 0 |
| 28 December, 09:57 | c77dc3e | REN-6 checkpoint 1, step 1 | 781 of 781 on each of the three presets | 0 |
| 28 December, 15:03 | 0d57f3b | REN-6 checkpoint 1, step 2 | 781 of 781 on each of the three presets | 0 |
| 28 December, 20:34 | 3e7d3e9 | REN-6 checkpoint 1, step 3 | 803 of 803 on each of the three presets; Core's 181 tests under ThreadSanitizer with no report | 0 |
| 28 December, 20:41 | 7e6b826 | The license header scan (D77) | 805 of 805 on `debug`; `ci-gcc` and `ci-clang` build and pass their 18 checks | 0 |
| 28 December, 21:10 | 61ced99 | REN-6 checkpoint 1, step 4, 1 of 3 (CryptoCore) | Core's 193 on `debug`, CryptoCore's 12 on `ci-clang`, the 16 repository checks | 0 |
| 29 December, 00:24 | f653f78 | REN-6 checkpoint 1, step 4, 2 of 3 (ShaderRD) | 834 of 834 on each of the three presets | 0 |
| 29 December, 00:53 | e7b4661 | REN-6 checkpoint 1, step 4, 3 of 3 (the shading language's editor side) | 860 of 860 on each of the three presets; the shipping build's renderer tests, 136 of 136 | 0 |
| 29 December, 01:14 | 193e632 | REN-6 checkpoint 1, step 5, 1 of 7 (the storage's foundations) | 866 of 866 on each of the three presets | 0 |
| 29 December, 01:49 | 02e97d5 | REN-6 checkpoint 1, step 5, 2 of 7 (Godot's Image in Core, the decompressors) | 881 of 881 on each of the three presets; shipping and headless configure | 0 |
| 29 December, 04:58 | 03e0a72 | REN-6 checkpoint 1, step 5, 3 of 7 (the texture storage's textures) | 897 of 897 on `debug`, 896 of 896 on `ci-gcc` and `ci-clang`; the shipping build of Core and the Renderer; shipping and headless configure | 0 |
| 29 December, 05:33 | 1e21e81 | REN-6 checkpoint 1, step 5, 4 of 7 (the render targets) | 904 of 904 on `debug`, 903 of 903 on `ci-gcc` and `ci-clang`; the shipping build of the Renderer; shipping and headless configure | 0 |
| 29 December, 09:59 | c40efbe | REN-6 checkpoint 1, step 5, 5 of 7 (the material storage) | 913 of 913 on `debug`, 913 of 913 on `ci-gcc` and `ci-clang`; the shipping build of the Renderer; shipping and headless configure | 0 |
| 29 December, 11:24 | 434a668 | REN-6 checkpoint 1, step 5, 6 of 7 (the mesh storage and the utilities) | 934 of 934 on `debug`, 934 of 934 on `ci-gcc` and `ci-clang`; the shipping build of the Renderer; shipping and headless configure | 0 |
| 29 December, 11:52 | f7ea4fc | REN-6 checkpoint 1, step 5, 7 of 7 (the render scene buffers and data) | 945 of 945 on `debug`, 945 of 945 on `ci-gcc` and `ci-clang`; the shipping build of the Renderer | 0 |
| 29 December, 16:12 | ecbf548 | REN-6 checkpoint 1, step 6, 1 of 4 (the scene shader on Godot's pipeline hash map) | 952 of 952 on `debug`, `ci-gcc` and `ci-clang`; the shipping build of the Renderer | 0 |
| 29 December, 16:52 | f089b82 | REN-6 checkpoint 1, step 6, 2 of 6 (the scene renderer's interface and data) | 971 of 971 on `debug`, `ci-gcc` and `ci-clang`; the shipping build of the Renderer | 0 |
| 29 December, 21:06 | 11b3941 | REN-6 checkpoint 1, step 6, 3 of 6 (the forward renderer's instances, pipelines, lists and shadow passes) | 976 of 976 on `debug`, `ci-gcc` and `ci-clang`; the shipping build of the Renderer | 0 |
| 30 December, 01:57 | 54f5c5b | REN-6 checkpoint 1, step 6, 4 of 6 (the frame) | 984 of 984 on `debug`, `ci-gcc` and `ci-clang` (`ci-gcc`'s at the second run, [[Active development problems#P82 · A GPU test's device refused once by the driver|P82]]); the shipping build of the Renderer | 0 |
| 30 December, 03:19 | 6109241 | REN-6 checkpoint 1, step 6, 5 of 6 (the compositor and the viewports) | 1002 of 1002 on `debug`, `ci-gcc` and `ci-clang`; the shipping build of the Renderer | 0 |
| 30 December, 06:50 | 9f81f3e | REN-6 checkpoint 1, step 6, 6 of 6 (the material resources) | 1012 of 1012 on `debug`, `ci-gcc` and `ci-clang`; the shipping build of the Renderer | 0 |
| 30 December, 07:33 | 6044de8 | REN-6 checkpoint 1, step 7, 1 of 3 (the texture scene) | 1014 of 1014 on `debug`, `ci-gcc` and `ci-clang`; the shipping build of the Renderer | 0 |
| 30 December, 08:15 | b30d84e | REN-6 checkpoint 1, step 7, 2 of 3 (the material scene) | 1017 of 1017 on `debug`, `ci-gcc` and `ci-clang`; the shipping build of the Renderer | 0 |
| 30 December, 08:47 | f92fc1b | REN-6 checkpoint 1, step 7, 3 of 3 (the last ten files; the conditions on Godot's Expression): checkpoint 1 done | 1022 of 1022 on `debug`, `ci-gcc` and `ci-clang`; the shipping build of the Renderer | 0 |
| 30 December, 11:32 | fbfb742 | REN-6 checkpoint 2, step 1 of 6 (the foundations: DynamicBVH, BinSortedArray, the culling's math bit for bit) | 1038 of 1038 on `debug`, `ci-gcc` and `ci-clang`; the shipping build of the Renderer; the Renderer's GPU tests 320 of 320 in 395 s | 0 |
| 30 December, 12:44 | c01e694 | REN-6 checkpoint 2, step 2 of 6 (the occlusion culling whole, on Embree 4.4.0) | 1051 of 1051 on `debug`, `ci-gcc` and `ci-clang`; the shipping build of the Renderer; the Renderer's GPU tests 333 of 333 in 402 s | 0 |
| 30 December, 16:36 | eb598da | REN-6 checkpoint 2, step 3 of 6 (the scene cull's state, a pair of trees per render cell) | 1067 of 1067 on `debug`, `ci-gcc` and `ci-clang`, with no warning; the shipping build of the Renderer; the Renderer's GPU tests 349 of 349 in 419 s | 0 |

### Measurements against Godot

The run's state file keeps them; this is its table, as it is now.

![[Active development state#Measurements]]

### Time

| Slice or package | Run time | Note |
| :--- | :--- | :--- |
| Slice 14a (MATH-2, REN-14, IMP-3, the check) | 28 December, 07:56 to 09:07 | The plan and Godot's references were made on 26 December |
| IMP-4 | 28 December, 09:07 to 09:36 | |
| REN-6 checkpoint 1, step 1 | 28 December, 09:36 to 09:57 | |
| REN-6 checkpoint 1, step 2 | 28 December, 09:57 to 15:03 (stopped 10:43 to 13:52 by the usage limit) | |
| REN-6 checkpoint 1, step 3 | 28 December, 15:03 to 20:34 (stopped 16:23 to 18:52 by the usage limit) | |
| REN-6 checkpoint 1, step 4 | 28 December, 20:41 to 29 December, 00:53 (stopped 21:12 to 23:52 by the usage limit) | |
| REN-6 checkpoint 1, step 5 | 29 December, 00:53 to 11:52 (stopped 02:18 to 04:52 and 07:26 to 09:51 by the usage limit) | Seven parts |
| REN-6 checkpoint 1, step 6 | 29 December, 11:52 to 30 December, 06:50 (stopped 12:03 to 14:58, 21:51 to 00:51 and 03:30 to 05:51 by the usage limit) | Six parts ([[Active development decisions#D120 · Step 6 in four parts|D120]], [[Active development decisions#D125 · Step 6's scene renderer in three parts|D125]]): ecbf548, f089b82, 11b3941, 54f5c5b, 6109241, 9f81f3e |
| REN-6 checkpoint 1, step 7 | 30 December, 06:50 to 08:47 | Three parts ([[Active development decisions#D145 · Step 7 in three parts, the meshes with LODs in checkpoint 2|D145]]): 6044de8, b30d84e, f92fc1b; checkpoint 1 done |
| REN-6 checkpoint 2, step 1 | 30 December, 08:48 to 11:32 (stopped 09:02 to 10:52 by the usage limit) | Six steps ([[Active development decisions#D156 · Checkpoint 2 in six steps|D156]]): fbfb742 |
| REN-6 checkpoint 2, step 2 | 30 December, 11:32 to 12:44 | Six steps ([[Active development decisions#D156 · Checkpoint 2 in six steps|D156]], [[Active development decisions#D158 · The light culler after the scene cull's state|D158]]): c01e694 |
| REN-6 checkpoint 2, step 3 | 30 December, 12:44 to 16:36 (stopped 13:32 to 15:51 by the usage limit) | Six steps ([[Active development decisions#D156 · Checkpoint 2 in six steps|D156]], [[Active development decisions#D158 · The light culler after the scene cull's state|D158]]): eb598da |

### The 500-player battle

Not run yet: it comes on `phase/b` right after the port, before slice 15 ([[Active development decisions#D6 · The 500-player battle benchmark|D6]], [[Active development decisions#D122 · The work after the port stays on phase/b, up to World UI|D122]]). It will record, at 500 players and above: tick time per Flecs phase, query times, Jolt's step time, memory, and the number of entities and bodies.
