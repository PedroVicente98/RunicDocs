---
title: "Active development problems"
tags:
  - "active-development"
created: "2026-12-28"
modified: "2026-12-30"
---

What went wrong or got in the way, numbered (P1, P2…): problems in the work, conflicts between the plan and what was found, bugs found in Godot, and the code the run rewrote. Each says what happened, what was done and where it stands. Decisions (D1, D2…) are in [[Active development decisions]].

### Open

#### P1 · The editor's viewport test needs an unlocked desktop

*28 December 2026.* `programs.runic_editor_viewports` timed out on the run's first check: the session was locked, so the compositor presented no frames to the editor's X11 window. It passed in Phase A. While presentation blocks, the editor also ignores SIGTERM (only SIGKILL stops it). **Where it stands:** recorded in the state's Open items; the run's checks pass with the desktop unlocked; the SIGTERM part is looked at with the render thread.

#### P14 · Origin notes on two lines in files outside the step

*28 December 2026, step 2.* Every Godot-derived file says where it comes from in one comment line; 40 of the 88 derived files on `phase/b` had theirs wrapped onto two lines by the formatter in earlier commits. The 12 files of step 2 are joined; the other 28 are joined when their package next touches them (one package, one module). **Where it stands:** step 3 joined the 9 it touched. A recount by origin lines that do not end on their own line found 9 left in the Renderer after step 3, not 27: step 4 joined one in f653f78 and the last 8 in e7b4661. 4 remain, in the Importer, joined when its package next touches it. The header scan accepts them until then ([[Active development decisions#D77 · A scan keeps Godot's license headers whole|D77]]).

#### P82 · A GPU test's device refused once by the driver

*30 December 2026, REN-6 checkpoint 1, step 6, part 4.* In part 4's second full check, `BakedShader.EveryBuiltInVariantCreatesAShader` failed on `ci-gcc`: NVIDIA's driver refused `vkCreateDevice` ("Failed to create device chain") while six GPU tests started at once, part 4's new ones among them. It passed alone, and `ci-gcc`'s 984 tests passed at the next run, the GPU's memory peaking at 986 MiB of 6,144; no earlier check of the run had a device refused. **Where it stands:** watched; if it comes back, the GPU tests get a ctest resource so that fewer of them start at once.

#### P99 · Math rounds otherwise than Godot in four places

*30 December 2026, REN-6 checkpoint 2, step 1 (RunicEngine fbfb742).* Comparing the culling's math with Godot 4.8's bits showed four places where Math, which MATH-2 brought to 4.8, computes otherwise than Godot: `AABB::Grown` adds the amount to the size twice (two roundings) where Godot's `grow_by` adds twice the amount; `Basis::Orthonormalized` and the normalizations use GLM's inverse square root where Godot divides by the length; `Basis::Inverse` lacks Godot's check of a zero determinant (`MATH_CHECKS`); and Math builds with fused multiply-adds, where Godot builds without ([[Active development decisions#D157 · The Renderer computes as Godot does, bit for bit|D157]]). **Where it stands:** reported to Math (its package changes it, not the Renderer's); the Renderer's SceneMath has Godot's own of each the culling calls meanwhile.

#### P103 · Flush-to-zero stays on the thread that first builds an occluder scene

*30 December 2026, REN-6 checkpoint 2, step 2 (RunicEngine c01e694).* Godot's `_init_embree` turns flush-to-zero and denormals-are-zero on (`_MM_SET_FLUSH_ZERO_MODE`, `_MM_SET_DENORMALS_ZERO_MODE`) for the thread that makes Embree's device, the one that first builds an occluder scene (the render thread), and never turns them off: from then on that thread's other work gets zero where a result would be denormal. In Runic that thread is the device's, which on the client may run other work. **Where it stands:** ported as Godot does (provisional); saving and restoring the control word around Embree's calls is the other way (a guard in two functions).

### Bugs found in Godot

The rule ([[Godot-derived code (Engine)]]): a bug found in Godot is ported as it is and noted here, unless it breaks a test.

#### P3 · Godot leaks re-spirv's shader modules when a pipeline fails

*28 December 2026, REN-6 checkpoint 1, step 2.* In `render_pipeline_create`, the shader modules re-spirv makes for a specialized pipeline are destroyed only after a successful `vkCreateGraphicsPipelines`; both early returns (the Adreno 660 workaround and the error) skip it, and the next call clears the list, so those modules are never destroyed. The port first destroyed them on every path; it was put back as Godot has it, with a comment at the place. **Where it stands:** ported as it is. If a test ever creates a pipeline that fails, the validation layer reports the modules at device destruction; the fix is three lines.

#### P15 · Godot reads a uniform set's callback after freeing it

*28 December 2026, REN-6 checkpoint 1, step 3.* In `_free_internal`, Godot frees the uniform set's RID, then reads `invalidated_callback` from the element it just destroyed (its pool keeps the memory, so it reads the old values). **Done:** the port reads the callback and its data before freeing the RID and calls it at the same point: the same values, without reading a destroyed element.

#### P16 · Godot returns error codes as values

*28 December 2026, REN-6 checkpoint 1, step 3.* Four functions return an error code where their caller expects a value: `screen_get_pre_rotation_degrees` returns `ERR_CANT_CREATE` (20) as degrees when the window has no swap chain, `hit_sbt_range_alloc` returns `ERR_UNAVAILABLE` (2) as a range, and `draw_list_begin_for_screen` and `framebuffer_format_create_empty` return 0 instead of `INVALID_ID` on failure. **Kept as Godot has them**, by the rule.

#### P17 · Two of Godot's cache keys ignore a field

*28 December 2026, REN-6 checkpoint 1, step 3.* The vertex format cache's key compares and hashes the attributes without their `binding`, and the framebuffer format cache's order ignores `depth_resolve_attachment`: two formats that differ only there share an entry. **Kept as Godot has them.**

#### P18 · Godot's render pass creation and unremapped attachments

*28 December 2026, REN-6 checkpoint 1, step 3.* `_render_pass_create` sets a resolve attachment's load operation by its unremapped index before checking whether it is unused (an unused one indexes past the list: Godot's `LocalVector` crashes, and so does the port, with the same check), and pushes the preserve attachments and the fragment density map reference without remapping them. **Kept as Godot has them.**

#### P19 · Ray tracing and compute read the bound uniform set without a check

*28 December 2026, REN-6 checkpoint 1, step 3.* `raytracing_list_trace_rays` and `compute_list_dispatch` read each bound uniform set from its owner and use it without checking that it still exists (it was checked when it was bound). **Kept as Godot has them.**

#### P26 · Godot 4.8's graph still has the gap EDT-1 fixed

*28 December 2026, REN-6 checkpoint 1, step 3.* Godot gives a write's memory dependency to the first reader only; a later reader that depends on less sorts into an earlier level, ahead of the barrier. Phase A found it in slice 9 (EDT-1) on the editor's two screens, and Godot 4.8's graph, ported whole, has it again: `RenderGraphTest.EveryReaderOfAWriteWaitsForItEvenWhenReorderedFirst` failed. It breaks a test, so the port keeps Runic's fix ([[Active development decisions#D69 · The graph keeps EDT-1's fix and leaves REN-4's out|D69]]); it is a candidate for a report to Godot.

#### P31 · Godot's default depth texture holds a half float in a unorm format

*28 December 2026, REN-6 checkpoint 1, step 3.* Godot's `TextureStorage` writes `Math::make_half_float(1.0f)` (`0x3C00`) into each texel of its default depth texture, whose format is `D16_UNORM`, so the texture reads about 0.234, not 1.0. No test reads it; it is kept, as Godot has it ([[Active development decisions#D78 · The default depth texture's value is a constant|D78]]).

#### P33 · Godot's /dev/urandom fallback rereads into the buffer's start and never closes its file

*28 December 2026, REN-6 checkpoint 1, step 4.* Godot's `OS_Unix::get_entropy`, where `getentropy` is missing (glibc older than 2.26 and some systems), opens `/dev/urandom` and loops `read(fd, r_buffer, left)`: every read writes at the start of the buffer, not after what it read, and the descriptor is never closed. Runic's `Entropy.cpp` keeps the loop as Godot has it; it is not compiled on the systems Runic builds on (glibc 2.26 or newer, the BSDs, Windows and macOS have their own sources). Separately, Godot's String hash texts hex-encode an uninitialized array when the hash fails; Runic's start zeroed, which changes nothing for a hash that succeeds (and none fails: TF-PSA-Crypto hashes even before initialization, as a test checks).

#### P34 · Godot's ShaderRD: a call without its lock, a cache it never reads, a failed group that frees the others

*29 December 2026, REN-6 checkpoint 1, step 4. Ported as they are (the rule for Godot's bugs) and noted in the Renderer's `ARCHITECTURE.md`.*

* `version_set_raytracing_code` neither takes the version's lock nor waits for its running compiles, as `version_set_code` and `version_set_compute_code` do.
* `_initialize_cache` returns at once without a user folder, so a cache in the resource folder alone is never read; the second `initialize` (the one with groups) sets the cache up only with a user folder; a folder that cannot be made ends the loop over the groups (`ERR_FAIL_MSG`), and the later groups get no SHA-256.
* `_compile_version_end`: a group whose variants did not all compile frees every group's variants and clears their arrays while other groups' tasks may still be writing into them.
* `compile_stages` names only the compute, vertex and fragment stages in its error ("Compute " with a trailing space; every other stage reads as "Fragment").
* Two are avoided without changing what Godot does: `version_free` unlocks and deletes the version's mutex through the freed version (Godot's pool keeps the memory; Runic reads the pointer first), and `group_loaded_from_cache` is written by several tasks at once (an atomic here).

#### P35 · Godot's build reads the line after an #include without looking at it

*29 December 2026, REN-6 checkpoint 1, step 4.*

* `glsl_builders.py`'s include loop reads the next line inside the loop: that line is neither cut at a `//` comment nor checked for a section header, so a `#[fragment]` right after an `#include` stays text of the stage being read. Ported as is, with a test (`ShaderTemplate.TheLineAfterAnIncludeIsReadAsGodotsBuildReadsIt`); none of Godot's or Runic's shaders has such a line.

#### P38 · Godot's editor preprocessing: a function nothing calls, and options added without a check

*29 December 2026, REN-6 checkpoint 1, step 4. Ported as they are and noted in the Renderer's `ARCHITECTURE.md`.*

* `create_define` is declared and defined, but nothing in Godot calls it (`CreateDefine` here).
* `preprocess_for_editor` adds the defines to the completion options when the cursor stands where a define fits, without checking that the caller asked for options; only code with the editor's cursor sets that flag, and Godot's editor asks for options with such code.

#### P40 · Godot's caches: input attachments not hashed, specialization constants dropped

*29 December 2026, REN-6 checkpoint 1, step 5. Ported as they are and noted in the Renderer's `ARCHITECTURE.md`.*

* `FramebufferCacheRD::_hash_pass` and `_compare_pass` skip a pass's input attachments, so two multipass framebuffers whose passes differ only there are one cache entry: the second request gets the first's framebuffer.
* `PipelineCacheRD::update_shader` calls `setup` without the base specialization constants, whose default is an empty list, so a shader update drops the constants that `setup` or `update_specialization_constants` gave.

#### P43 · Godot's texture storage: native images, debug usage, 3D layers

*29 December 2026, REN-6 checkpoint 1, step 5, part 3. Ported as they are and noted in the Renderer's `ARCHITECTURE.md` (RunicEngine 03e0a72).*

* `texture_create_from_native_handle` maps `FORMAT_RGBAF` to `DATA_FORMAT_R32G32B32_SFLOAT`, a three-channel format, where `FORMAT_RGBF` maps to the same.
* It wraps the native image in a device texture that nothing frees: the texture keeps only the views made over it, and `texture_free` frees those. The device reports the texture when it ends.
* Over an image whose format has an sRGB view, the sRGB view hands Vulkan an image view usage of 0, which the validation layer reports ([[Active development decisions#D100 · A Godot bug the validation layer reports on wrapped native images is kept|D100]]).
* `texture_debug_usage` never sets each `TextureInfo`'s `texture`.
* `texture_3d_initialize` never sets the texture's `layers` (a 3D texture reports 0 layers where Godot's other initializers set 1).

#### P46 · Godot's render targets: an unset view count, a kept override, an unchecked free

*29 December 2026, REN-6 checkpoint 1, step 5, part 4. Ported as they are and noted in the Renderer's `ARCHITECTURE.md` (RunicEngine 1e21e81).*

* `RenderTarget::view_count` has no initial value and `render_target_create` sets none: a new render target's view count is undefined until `render_target_set_size` sets it (whose comparison reads it only when the size is unchanged).
* `_clear_render_target` clears the color, depth and velocity overrides and the cached slices, not the velocity depth override.
* `render_target_free` uses its render target without checking that it exists (only `free()` calls it, after `owns_render_target`).

#### P49 · Godot reads a bvec default's flags from bytes the parser leaves unset

*29 December 2026, REN-6 checkpoint 1, step 5, part 5 (RunicEngine c40efbe).* `constant_value_to_variant` builds a `bvec2`, `bvec3` or `bvec4` default's flags from its scalars' `sint`, but the parser writes only a boolean scalar's `boolean` member: the union's other three bytes are whatever was there, and the read is undefined in C++. **Done:** the port reads the booleans, Godot's intent; Godot's result is the same whenever those bytes are zero.

#### P50 · Godot transposes mat2 and mat3 defaults that pass through a Variant

*29 December 2026, REN-6 checkpoint 1, step 5, part 5 (RunicEngine c40efbe).* `constant_value_to_variant` makes a `mat2` default a `Transform2D(v0, v2, v1, v3, 0, 0)`, whose columns are the matrix's rows, and fills a `mat3` default's `Basis` rows with the matrix's columns: a default that passes through a Variant (the editor's defaults, an instance uniform's default) comes out transposed. **Kept as Godot has it**, with a comment at each place.

#### P51 · Godot's roughness detection takes every hint

*29 December 2026, REN-6 checkpoint 1, step 5, part 5 (RunicEngine c40efbe).* In `update_uniform_set`'s editor path, the roughness detection's condition `hint >= HINT_ROUGHNESS_R || hint <= HINT_ROUGHNESS_GRAY` holds for every hint, so any texture with the detection callback is taken as the roughness texture. **Kept as Godot has it** (development builds only).

#### P52 · Godot's global uniform buffer: the last region of a size that is not a multiple of 1024

*29 December 2026, REN-6 checkpoint 1, step 5, part 5 (RunicEngine c40efbe).* The global shader uniforms' buffer is updated by regions of 1,024 slots, and the project setting allows any size from 1,024 to 1,048,576. When the size is not a multiple of 1,024 and fewer than a quarter of the regions are dirty, the last region's update runs past the buffer; the device refuses it, and that region's values wait for an update of the whole buffer. **Kept as Godot has it**; the default size (65,536) is a multiple.

#### P53 · Godot's material_casts_shadows is true for a shader that casts none

*29 December 2026, REN-6 checkpoint 1, step 5, part 5 (RunicEngine c40efbe).* `material_casts_shadows` returns true when the shader casts shadows, recurses into the next pass when it does not, and otherwise falls through to "by default everything casts shadows": a material whose shader casts none and that has no next pass still casts. The scene's culling then keeps such instances as shadow casters; the forward renderer's shadow pass still leaves their surfaces out. **Kept as Godot has it**; a test of the storage says so.

#### P54 · Godot's graph names a texture's stale access after its slice took the previous frame's stages

*29 December 2026, REN-6 checkpoint 1, step 5, part 5 (RunicEngine c40efbe).* A drawable texture blitted (drawn through its mipmap's slice), read back, blitted and read back again: the second blit's slice takes its parent's previous-frame stages (the first readback's copy), but the parent keeps the access it recorded then (a transfer read), and the second readback's barrier of the whole texture names that access with only the draw's stages. The validation layer reports it (VUID-vkCmdPipelineBarrier-pImageMemoryBarriers-02819). It breaks the new storage tests, so **Done:** when a slice takes its parent's previous-frame stages, the parent's access is cleared, and a later barrier of the whole texture takes Godot's own failsafe for an unknown access across slices (the generic memory write); `DeviceResources.ASliceDrawnAfterAReadbackKeepsItsBarriersValid` fails without the change. A candidate for a report to Godot.

#### P57 · Godot's high-quality multimesh interpolation reads and writes past a 2D multimesh's instances

*29 December 2026, REN-6 checkpoint 1, step 5, part 6 (RunicEngine 434a668).* `RendererMeshStorage::update_interpolation_frame` (`storage/mesh_storage.cpp`) runs its high quality's swizzle for every multimesh, though a 2D one has eight floats of transform per instance, not twelve: it reads twelve floats from the previous and current ticks and writes twelve, four into the next instance (or its color and custom data), and for the last instance of a multimesh without color or custom data four past the end of both arrays and the result. The interpolated basis is built from the next instance's floats. **Done:** a 2D multimesh lerps at either quality, as its eight floats are lerped at the fast one; a test interpolates two 2D instances at high quality.

#### P58 · Godot's _test_basis takes its normalize flag by value

*29 December 2026, REN-6 checkpoint 1, step 5, part 6 (RunicEngine 434a668).* `TransformInterpolator::_test_basis` takes `r_needed_normalize` by value, so `find_method` never learns that the first basis needed normalizing: a scaled first basis and an unscaled second one give slerp, the reverse gives scaled slerp. **Kept as Godot has it**, with a comment in place and a test.

#### P59 · Godot's shadow meshes keep the owners they reset

*29 December 2026, REN-6 checkpoint 1, step 5, part 6 (RunicEngine 434a668).* When a shadow mesh gains or loses a surface (`mesh_add_surface`, `mesh_clear`, `mesh_surface_remove`), Godot resets the shadow mesh of each of its owners but keeps them in its `shadow_owners`. An owner freed afterwards does not leave the set (its shadow mesh is already reset), so the shadow mesh's next change writes through a freed owner's pointer; an owner that took another shadow mesh loses it at the old one's next change. The storage tests free in that order, so **Done:** the set is cleared with the reset (each place marked); a test checks that an owner keeps the shadow mesh it takes after a reset.

#### P60 · Godot's uv compression reads a converted array after freeing it

*29 December 2026, REN-6 checkpoint 1, step 5, part 6 (RunicEngine 434a668).* `_surface_set_data`'s uv preprocessing for compression takes a pointer into a `Vector<Vector2>` copy that ends with its block. Shared with the caller's array when the uvs are Vector2, it is freed when they were Vector3 and had to be converted, and the loop that follows reads freed memory. **Done:** the converted arrays live as long as their pointers; a test packs Vector3 uvs with compression.

#### P61 · Godot's mesh_add_surface leaks a surface it refuses

*29 December 2026, REN-6 checkpoint 1, step 5, part 6 (RunicEngine 434a668).* `mesh_add_surface` makes its `Surface` with `memnew` and its buffers, then refuses a surface with neither vertices nor indices with an error that returns: the surface leaks. **Done:** the surface is a `std::unique_ptr` and is freed; what Godot does otherwise is unchanged.

#### P64 · Godot's create_texture_view sizes the viewed texture instead of the view

*29 December 2026, REN-6 checkpoint 1, step 5, part 7 (RunicEngine f7ea4fc).* `RenderSceneBuffersRD::create_texture_view` makes a view of a named texture and records it under its own name, then calls `update_sizes` on the texture it views, not on the view: the view's list of mipmap sizes stays empty, and `get_texture_slice_size` on the view indexes an empty `Vector`, which Godot's bounds check refuses with an error. **Done:** the view's sizes are made (marked in place); a test asks a view's size.

#### P65 · Godot frees a render buffers' texture view twice

*29 December 2026, REN-6 checkpoint 1, step 5, part 7 (RunicEngine f7ea4fc).* `cleanup` and `clear_context` free the named textures in their order: a viewed texture comes before its view, and freeing it frees its views on the device (they depend on it), then the loop frees the view's RID again, which the device reports as "Attempted to free invalid ID". Only extensions make views (`create_texture_view` has no caller in Godot's renderers), so the message is all that happens. **Kept as Godot has it**, with a test that expects the message.

#### P68 · Godot's pipeline hash map drops a compilation task without waiting for it

*29 December 2026, REN-6 checkpoint 1, step 6, part 1.* `PipelineHashMapRD::_add_new_pipelines_to_map` moves the pipelines its tasks made into the map and removes those tasks' ids from `compilation_tasks` without waiting for them. Godot's `WorkerThreadPool` frees a task that is not part of a group only in `wait_for_task_completion`, or at exit in `finish`, and its documentation says every task must be waited for so that what it allocated can be cleaned up: each pipeline compiled in the background and picked up without a wait leaves its task's record in the pool until the engine exits. In the port a task owns its job group on Core's pool, and freeing it while its job returns would free memory the job still uses. **Where it stands:** the port waits for such a task before freeing it (its pipeline is made, so its job is returning). Part 1 brings it (RunicEngine ecbf548): `SceneShader.APipelineCompiledInTheBackgroundArrivesInTheMap` takes a pipeline compiled in the background into the map, and clears the map while another compiles, on a four-thread pool.

#### P73 · Godot's update_ubo writes the previous frame's views from this frame's projections

*29 December 2026, REN-6 checkpoint 1, step 6, part 3 (RunicEngine 11b3941).* `RenderSceneDataRD::update_ubo` fills the previous frame's per-view projections from `view_projection[v]`, this frame's (`render_scene_data_rd.cpp`, line 298), where `prev_view_projection[v]` is meant. It shows only with more than one view (XR, which Runic excludes), where the motion vectors of each eye would come from this frame's projection. **Kept as Godot has it**, in part 3's stand-in and in part 4's `update_ubo` whole.

#### P85 · Godot declares two viewport functions it never defines

*30 December 2026, REN-6 checkpoint 1, step 6, part 5.* `renderer_viewport.h` declares `viewport_set_vflip` and `_resize_occlusion_culling_buffer`, and no file of Godot 4.8 defines them; nothing calls them. The port leaves both out and names them in place ([[Active development decisions#D140 · What the viewports wait for|D140]]). **Where it stands:** as Godot.

#### P87 · StandardMaterial3D's _set reports an unknown name as set

*30 December 2026, REN-6 checkpoint 1, step 6, part 6 (RunicEngine 9f81f3e).* `StandardMaterial3D::_set` remaps Godot 3.x's SpatialMaterial names; a name with no remap warns "Godot 3.x SpatialMaterial remapped parameter not found" and still returns true, so `Object::set` reports any unknown name as set on a StandardMaterial3D (ORMMaterial3D, without the remap, does not). **Kept** as Godot's, with a test that shows it.

#### P91 · Godot cannot decompress three ETC2 formats

*30 December 2026, REN-6 checkpoint 1, step 7, part 1 (RunicEngine 6044de8).* Godot 4.8's etcpak decoders (`modules/etcpak/image_decompress_etcpak.cpp`) take neither ETC2_R11S, ETC2_RG11S nor ETC2_RGB8A1. On a device that cannot sample ETC2 (lavapipe, which renders the references, and the desktop GPUs), the texture storage decompresses what the device cannot sample: for those three the decoder refuses, the conversion fails and `texture_2d_initialize` refuses the image, the RenderingServer leaves the RID uninitialized (reported leaked at exit) and the material draws the default white texture. Godot's own run of the scene logs the same errors. **Kept** as Godot's: the texture scene expects exactly those three refused on such a device, and none on one that samples them.

#### P96 · Godot's condition tokenizer loses the bitwise XOR and NOT

*30 December 2026, REN-6 checkpoint 1, step 7, part 3 (RunicEngine f92fc1b).* `ShaderExpression::_get_token` sets the token's type for `^` and `~` and then breaks out of its switch instead of returning, so its loop reads the next token over it: the operator is lost. `6 ^ 3` reads as `6 3`, and since what follows a whole expression is ignored, it is 6; `0 ^ 1` is 0 and `~0` is 0. Phase A had fixed it. **Kept** as Godot's since part 3, with a test that shows it (`ShaderExpression.LosesCaretAndTildeAsGodotDoes`).

#### P97 · Godot's to_int lets a 19-digit number wrap

*30 December 2026, REN-6 checkpoint 1, step 7, part 3 (RunicEngine f92fc1b).* `String::to_int` (`_to_int` in `core/string/ustring.cpp`) checks for overflow only once more than 18 digits are read: the 20th digit is checked, and 20 digits give INT64_MAX with an error, but a 19-digit number past int64's range (`9999999999999999999`) is accumulated unchecked and wraps to a negative number. A condition reaches it through the tokenizer's decimal numbers. **Kept** as Godot's (`ShaderExpression.ReadsNumbersAsGodotsStringDoes`).

#### P98 · Godot's DynamicBVH clear keeps its leaf count

*30 December 2026, REN-6 checkpoint 2, step 1 (RunicEngine fbfb742).* `DynamicBVH::clear()` frees every node and resets the root, the lookahead, the optimization path and the index, but not `total_leaves`, so `get_leaf_count()` still counts the leaves that are gone. Godot's scene cull never reads the count after a clear. **Kept** as Godot's (`DynamicBvh.ClearEmptiesTheTreeButKeepsGodotsLeafCountAndTheIndexIsSetOnlyEmpty`).

#### P100 · Godot's occlusion test starts its rectangle at FLT_MIN

*30 December 2026, REN-6 checkpoint 2, step 2 (RunicEngine c01e694).* `HZBuffer::_is_occluded` starts the screen rectangle's maximum at `FLT_MIN`, the smallest positive float, where the lowest float is meant (its minimum starts at `FLT_MAX`). For a box whose corners all project left of or below the view, the maximum stays at that tiny positive value and the box is tested against the view's edge pixels instead of being found off it. The scene cull tests only boxes inside the frustum, so no frame shows it. **Kept** as Godot's.

#### P101 · A removed occlusion buffer keeps its debug texture

*30 December 2026, REN-6 checkpoint 2, step 2 (RunicEngine c01e694).* Godot frees a buffer's debug texture only in `HZBuffer::clear()` and `resize()`. Removing a buffer (a viewport's occlusion culling turned off, or the viewport freed) destroys it without either, so its debug texture, made when the occluders' debug draw asked for it, stays in the texture storage until the server ends. `clear()` also frees it without forgetting its id, which the next `resize()` frees a second time (an id the texture storage no longer owns: nothing happens). **Kept** as Godot's (`RendererViewport.AViewportCullingOcclusionHasAnOcclusionBuffer` frees the texture itself).

#### P102 · Godot's commit_done is a data race

*30 December 2026, REN-6 checkpoint 2, step 2 (RunicEngine c01e694).* The raycast culling's commit thread sets `Scenario::commit_done`, a plain `bool`, when the scene is built, while the render thread reads it every frame: a data race, undefined behavior in C++, which x86 happens to forgive. The port reads the commit jobs' group instead ([[Active development decisions#D159 · Embree's scenes are built by Core's pool|D159]]), whose count is atomic, so the race is gone. **Fixed** by the port, as memory-safety bugs are.

#### P104 · Godot's jitter cuts the frame count to 32 bits

*30 December 2026, REN-6 checkpoint 2, step 2 (RunicEngine c01e694).* `RaycastOcclusionCull::_get_jitter` puts the frame count (`uint64_t`) into an `int32_t` before taking it modulo 9, so past 2^31 frames (414 days at 60 frames a second) the count is negative, its remainder too, and eight frames in nine fall to the switch's default: no jitter, until 2^32 frames bring it back. **Kept** as Godot's (`RaycastOcclusionCull.TheJitterCyclesGodotsNinePhases`).

#### P106 · Godot casts any instance as a lightmap

*30 December 2026, REN-6 checkpoint 2, step 3 (RunicEngine eb598da).* `RendererSceneCull::instance_geometry_set_lightmap` releases the instance's old lightmap and then, given any instance's RID, `static_cast`s its `base_data` to `InstanceLightmapData` and adds the geometry to its users, without checking that the instance is a lightmap: an instance of a mesh, a light or a probe given there has the memory of its base data written as a lightmap's, and an instance with no base dereferences null. Runic looks the lightmap instance up first and refuses one that is not a lightmap before anything changes (`RendererSceneCull.FreeingABaseOrAScenarioTakesItFromItsInstances`). **Fixed** by the port, as memory-safety bugs are.

#### P107 · A refused visibility parent leaves the depths its walk raised

*30 December 2026, REN-6 checkpoint 2, step 3 (RunicEngine eb598da).* `instance_set_visibility_parent` links the instance to its new parent and walks the depths up from the parent (`_update_instance_visibility_depth`); when the walk finds a cycle, Godot undoes the link but does not walk again, so the depths the walk raised stay (a parent and child made each other's parent: the child at 2, the parent at 3, where 0 and 1 are right), and the visibility array keeps the entries in the bins those depths gave. A depth too high only sorts an entry earlier, so the parents still come before their children. **Kept** as Godot's (`RendererSceneCull.VisibilityRangesAndParentsKeepTheirCells`).

#### P108 · A skeleton on a multimesh's instance asks about a mesh

*30 December 2026, REN-6 checkpoint 2, step 3 (RunicEngine eb598da).* `instance_attach_skeleton` calls `_instance_update_mesh_instance` on every geometry instance, which asks `mesh_needs_instance` about the instance's base; for a multimesh's instance the base is a multimesh, not a mesh, so the mesh storage prints its "Parameter "mesh" is null." error and answers no. Godot's nodes never attach a skeleton to a multimesh, so only the server's API reaches it. **Kept** as Godot's (`RendererSceneCull.TheCullQueriesFindInstancesAcrossCells`).

### Conflicts between the plan and what was found

#### P2 · The owner's unpushed work and the plan of 26 December

*28 December 2026, at the run's start.* The owner's local commits of 10 to 18 December, never pushed, met the plan of 26 December in two places: RunicDocs c6ffe6f (the Window row) against the SDL3 branch, and the re-plan of 18 December (9ab1be6) against the plan's order for slices 15 to 23. **Done:** the plan's wording won for the Window row and the order; the module tables came in ([[Active development decisions#D1 · What came into phase/b|D1]]).

#### P4 · Five branches held Phase A, none of them all of it

*28 December 2026.* `phase/a` (dbcaa4f) lacked Phase A's slices 10 to 14; `stage-a-part-2` held them, with six commits never pushed; RunicEngine's local `main` was 87 commits ahead of GitHub; RunicDocs' local `main` held ten Phase A commits never pushed; `layout` had four commits no other branch held. **Done:** every branch was checked commit by commit against `phase/a` and `phase/b` before any deletion ([[Active development decisions#D3 · Three branches per repository|D3]], [[Active development branches]]).

#### P5 · A step of the port that cannot build in pieces

*28 December 2026, REN-6 checkpoint 1, step 2.* The driver interface and Godot's Vulkan driver (7,605 lines) only build together: an interface method needs its driver in the same commit. So the step builds only once the whole driver is written, and its work spends hours unbuilt. **Done:** the driver is written in parts in Godot's order, each part checked against Godot's section before the next; the unbuilt parts are committed where no build reads them ([[Active development decisions#D4 · Unbuilt work is committed where no build reads it|D4]]).

#### P21 · The plan puts the uniform set cache in step 5; the device needs it in step 3

*28 December 2026, REN-6 checkpoint 1, step 3.* Step 5 (storage) lists the uniform-set, framebuffer and pipeline caches, but Godot's `texture_replace_rid` in the device calls the uniform set cache. **Done:** the cache comes in step 3 ([[Active development decisions#D62 · Godot's uniform set cache comes forward, without a singleton|D62]]); the framebuffer and pipeline caches stay in step 5.

#### P80 · Part 2's whole interface and the later modules

*30 December 2026, REN-6 checkpoint 1, step 6, part 4.* Part 2 ported `RendererSceneRender` whole, its calls pure virtuals. Implementing it, part 4 found 32 calls whose whole body is a later module's (GI, the sky, the fog, the screen-space and copy effects, the particles storage): the RD scene renderer could implement them only with empty stand-ins, or stay abstract until checkpoint 6. **Done:** they leave the interface until their modules come ([[Active development decisions#D131 · The interface's later-module calls go until their modules come|D131]]).

#### P81 · The plan kept Phase A's tonemapper until checkpoint 5

*30 December 2026, REN-6 checkpoint 1, step 6, part 4.* Part 4's plan (the state file's step 6) kept Phase A's tonemapper, the linear curve only, for Godot's until checkpoint 5. Godot's `_render_buffers_post_process_and_tonemap` calls the `ToneMapper`, which needs no other effect. **Done:** Godot's comes forward whole ([[Active development decisions#D132 · Godot's tonemapper comes forward from checkpoint 5|D132]]).

#### P94 · Godot's alpha hash is each GPU's own

*30 December 2026, REN-6 checkpoint 1, step 7, part 2 (RunicEngine b30d84e).* The references are rendered on lavapipe and the test runs on whatever GPU the machine has. In the material scene, Runic's image on NVIDIA had four cells under the tolerance: the alpha hash's cell (70.6% of its pixels) and three its hashed shadow fell into. Godot's own image of the scene on the same NVIDIA GPU differs from its lavapipe image in the same cells by the same amounts, and Runic's NVIDIA image equals Godot's NVIDIA image within 3/255: Godot's alpha hash (`hash_3d`) multiplies the sine of large numbers by 10^4, so the pattern is each GPU's own sine. **Where it stands:** the alpha hash's cell is the scene's last, where its shadow falls into no other cell, and it counts within the whole image only (64.5% of it within 8/255 between Godot's two images there); every other cell is compared on its own.

#### P105 · The port map missed three raycast module files

*30 December 2026, REN-6 checkpoint 2, step 2 (RunicEngine c01e694).* The port map listed only `raycast_occlusion_cull` of Godot's raycast module, which has three more files: its registration (`register_types`), the lightmapper's ray caster (`lightmap_raycaster_embree`) and `StaticRaycaster`'s (`static_raycaster_embree`), both built for the editor only, the second called by nothing in Godot 4.8. **Done:** RunicDocs' `phase/b` (536f407) lists the registration as not taken (the scene renderer makes the culling) and the two ray casters as later, with the lightmapper.

### Solved

#### P6 · Godot's anonymous struct and -Wpedantic

*28 December 2026, step 2.* Godot's `RenderPassClearValue` puts depth and stencil in an anonymous struct inside a union, which the build's `-Wpedantic` refuses. **Done:** named members, same layout ([[Active development decisions#D38 · RenderPassClearValue is a union with named members|D38]]).

#### P7 · Names in step 1's types that Godot's driver uses differently

*28 December 2026, step 2.* Writing the driver against step 1's types found two sets of names that did not follow Godot's: the shader stage bits and the shader version enums. **Done:** renamed to Godot's, in step 2's patch.

#### P8 · Libraries the driver needs that Runic did not fetch

*28 December 2026, step 2.* Godot's driver includes `vk_enum_string_helper.h` (Vulkan-Utility-Libraries), and re-spirv needs SPIRV-Headers. **Done:** a pinned recipe for Vulkan-Utility-Libraries; re-spirv takes SPIRV-Headers from the copy SPIRV-Reflect already brings, so no second copy is fetched ([[Active development decisions#D25 · Four new pinned libraries, at Godot 4.8's versions|D25]]).

#### P11 · The first run on Godot's driver: 47 of 781 tests failing

*28 December 2026, step 2.* With the driver, the device and the graph built, the `debug` tests with the GPU and the validation layer required failed 47 of 781. Four causes, each fixed as Godot does or recorded: the device asked for surface extensions without a window ([[Active development decisions#D48 · A device without a window asks for no surface extension|D48]]); buffers lacked the copy usages Godot's buffer functions give ([[Active development decisions#D49 · Every buffer is a copy source and destination|D49]]); the pipeline cache was saved without querying its size first, so Godot's driver serialized from an empty buffer and crashed ([[Active development decisions#D43 · The pipeline cache follows Godot|D43]]); and the device was destroyed while the last present was still queued, which the validation layer reported for the swap chain and a semaphore: the device now ends as Godot's `finalize` does, submitting the frame and waiting for it (`_flush_and_stall_for_all_frames`), and `Flush` is the same function. After: 781 of 781 on `debug`, `ci-gcc` and `ci-clang`, no warning.

#### P12 · Generated test stubs came out wrong in four places

*28 December 2026, step 2.* The recording driver of the graph's tests implements all 138 methods of Godot's driver interface; their stubs were generated from `DeviceDriver.hpp`, and the generator misread the declarations that follow a method with a body. Four stubs (`BufferGetDeviceAddress`, `SwapChainFree`, `UniformSetFree`, `CommandInsertBreadcrumb`) were written by hand.

#### P13 · A fix of origin notes touched committed files

*28 December 2026, step 2.* Joining the wrapped origin notes with one pattern also joined lines in 21 committed files it should not have touched (`ScreenBlit.cpp`, the shader headers…). They were restored from git before anything was committed, and only the step's files were joined, each checked by eye.

#### P20 · Step 3 builds only with every caller moved

*28 December 2026, REN-6 checkpoint 1, step 3.* Godot's device replaces Phase A's device and graph with Godot's API, so the Renderer's storage, scene and tests, the DevOverlay, the editor's ImGui renderer and the programs move to it in the same commit (as P5). **Done:** the unbuilt parts waited in `phase-b/wip-ren6-step3/` (RunicEngine 25a70c6); the public API, the callers and the tests followed, and the step is one commit, RunicEngine 3e7d3e9 ([[Active development decisions#D65 · The callers move to Godot's API in the same step|D65]]).

#### P23 · The debug layer drew a stream's first frame with the wrong primitive

*28 December 2026, REN-6 checkpoint 1, step 3.* Godot's draw checks refused the debug layer's first frame of each stream ("Vertex amount (998) must be a multiple of the amount of vertices required by the render primitive (3)", "Too few vertices (2)"): Phase A's `DebugLayerRenderer` set a surface's primitive, then uploaded it, and the upload freed the old surface, which reset the primitive, so lines were drawn as triangles for one frame. Phase A's device did not check. **Done:** the primitive is set after the upload.

#### P24 · Godot takes no initial data for a depth attachment

*28 December 2026, REN-6 checkpoint 1, step 3.* The texture storage made its default depth texture with its data, which Godot's device refuses ("Textures created as depth attachments can't be initialized with data directly"), so the debug layer, the presenter and the scene renderer failed to start. **Done:** the texture is made empty and then updated, as Godot's `TextureStorage` does ([[Active development decisions#D78 · The default depth texture's value is a constant|D78]]).

#### P25 · A specialization constant of the wrong type

*28 December 2026, REN-6 checkpoint 1, step 3.* Godot's device checks a specialization constant's type against the shader's; the scene shader's point-size constant was given as an integer, where Godot's `sc_emulate_point_size` is a boolean, and the device reported it 139 times in one run. **Done:** a boolean, as Godot gives it.

#### P27 · The graph's tests assumed Phase A's barriers

*28 December 2026, REN-6 checkpoint 1, step 3.* Godot 4.8's graph puts a barrier from no access before a resource's first use, which Phase A's graph left out, so the graph's tests that count levels and barriers failed. **Done:** they record a past frame first, and a new test shows the first use's barrier ([[Active development decisions#D70 · The graph's tests read the levels from Godot's labels|D70]]).

#### P28 · Godot counts the frames it flushes

*28 December 2026, REN-6 checkpoint 1, step 3.* Godot's frame count includes the frames the device begins when it flushes all frames, on a swap chain's creation and on a resize, so the screen tests, the editor's on-screen test and RunicClient's "60 frames drawn" check were one or two frames off. **Done:** the tests count Godot's flush frames, and the programs count the frames they present ([[Active development decisions#D72 · The programs count the frames they draw|D72]]); RunicClient's check also wanted the screen line Phase A's device printed, which RunicClient now prints itself.

#### P29 · A test's counter raced

*28 December 2026, REN-6 checkpoint 1, step 3.* The first run on the three presets failed 2 of 803 tests on each: RunicClient's frame check (P28) and `PagedAllocator.ThreadSafeAllocatorServesManyThreads`, whose count of live objects was a plain integer that many threads changed. The allocator was right; the test raced. **Done:** the counter is atomic; Core's tests pass under ThreadSanitizer with no report.

#### P30 · Godot license headers that lost a line

*28 December 2026, REN-6 checkpoint 1, step 3.* Before the step's commit, a scan of every derived file's license header found 8 of the step's new files without the header's first line and with a stray file name in it (a template slip), and MATH-2's `Approx.hpp` with a second file name; the scan written next found step 2's 14 driver files without the header's closing line and two files with a blank line before their line of origin. **Done:** all fixed (RunicEngine 3e7d3e9 and 7e6b826), and the scan is now a test ([[Active development decisions#D77 · A scan keeps Godot's license headers whole|D77]]).

#### P37 · Two of the new tests assumed what Godot does not do

*29 December 2026, REN-6 checkpoint 1, step 4.*

* `ShaderRd.AGroupCompilesWhenEnabledIntoItsPlaceholders` asked for a disabled group's placeholder first and got none: Godot's `version_get_shader` returns no shader until a group's compile has ended and the version is valid. The test asks for the enabled group's shader first, Godot's order.
* `MaterialShader.CompilesToSpirv` looked for the material's line as the shader writes it (`vec3(1.0, 0.0, 0.0)`); Godot's compiler writes its GLSL without spaces (`albedo=vec3(1.0,0.0,0.0);`).

#### P39 · Phase A's preprocessor read Godot's String size as its length

*29 December 2026, REN-6 checkpoint 1, step 4.* Godot's nine preprocessor tests, ported in the step, found `InvalidConcatenations` failing. Godot's `String::size()` counts the null that ends a text, and the preprocessor's tokenizer and comment remover read up to it, so the null ends a directive on a file's last line as a line feed does. Phase A used `std::string`'s size, the length: `#define X 1` on a last line without a line feed defined X as nothing, an `#if` there lost its condition, and `#define X ##` there was accepted. **Done:** `SizeWithTerminator` stands for Godot's `size()` where the preprocessor reads it (the tokenizer, the comment remover, the scan for `defined`, the concatenation's check), with a test (`ShaderPreprocessor.ADirectiveOnTheLastLineKeepsItsBody`); Godot's tests pass (RunicEngine e7b4661).

#### P41 · The pinned codec libraries differ from Godot's copies

*29 December 2026, REN-6 checkpoint 1, step 5, part 2.*

* etcpak: Godot's copy is the 2.1 release plus two files of Godot's own (`DecodeRGB.cpp`, `.hpp`, its decompressor's block decoders) and a patch that removes the BC7 encoder from `ProcessDxtc`; the pinned 2.1 archive has neither. **Done:** Godot's two files come pinned from Godot's repository ([[Active development decisions#D94 · Godot's own third-party files come as pinned files|D94]]); the patch concerns compression, which the Importer already does with the archive as it is.
* astc-encoder: Godot 4.8 ships 5.3.0, the Importer's pin is 5.7.1 (IMP-3), whose `astcenc_context_alloc` takes a fourth argument, a context to share tables with. **Done:** the decompressor passes none, as the Importer's compressor does: 5.3's behavior.
* bcdec: the archive at Godot's commit holds a `bcdec.h` identical to Godot's.

#### P44 · Part 3's first build and tests

*29 December 2026, REN-6 checkpoint 1, step 5, part 3.*

* The first build failed in five files: `RenderingDevice.hpp`'s default argument `ShaderLanguage::Glsl` named the public enum, which the class `Detail::ShaderLanguage` hides once the texture storage's header brings the device's header after the shader language's. **Done:** the argument names `Renderer::ShaderLanguage`.
* Three of the new tests assumed what Godot does not do. The default textures cannot be read back: Godot makes them to be sampled and updated only, so the test checks their formats, types and sizes, and the reference scenes check their colours. Godot's table reads a device's R8 texture as `FORMAT_L8` (red seen in every colour channel), not `FORMAT_R8`. A wrapped RGBA8 native image met Godot's bug of [[Active development decisions#D100 · A Godot bug the validation layer reports on wrapped native images is kept|D100]]; the test wraps an R8 image. **Done:** the twelve tests pass with the validation layer (RunicEngine 03e0a72).

#### P47 · Part 4's first build and tests

*29 December 2026, REN-6 checkpoint 1, step 5, part 4.*

* The first build failed on four lines: the texture storage's own `TextureType` (Godot's `TYPE_2D`, `TYPE_LAYERED`, `TYPE_3D`) hides the device's inside the storage. **Done:** `Renderer::TextureType`, as part 3 writes it.
* The scene renderer's tests that keep a texture to the end reported it leaked at exit, with its two device textures. Part 3's textures are Godot's RIDs, which Phase A's scene renderer used to free with itself; a leak report fails no test, and part 3's check missed it. **Done:** [[Active development decisions#D104 · The scene renderer frees what its users leave|D104]]; no test reports a leak now but the texture storage's, whose tests fail initializations on purpose (RunicEngine 1e21e81).

#### P55 · Part 5's first build and tests

*29 December 2026, REN-6 checkpoint 1, step 5, part 5.*

* The first build failed on the storage's constructor: a nested struct's default member initializers cannot make a default argument inside the enclosing class. **Done:** two constructors, the one without settings delegating with Godot's defaults. A test's `ShaderNode::Uniform` was ambiguous under two using-directives; it names `Detail::ShaderLanguage`.
* Seven scene renderer and debug layer tests failed: their `source_color` uniforms were given a `Vec4` or a `Vec3`, which the storage's property type (COLOR) refuses. **Done:** the callers give a `Color` ([[Active development decisions#D112 · The scene path runs on Godot's material storage|D112]]), RunicClient's colors included.
* Two of the new storage tests assumed what Godot does not do: a texture blit material without a next pass casts shadows ([[Active development problems#P53 · Godot's material_casts_shadows is true for a shader that casts none|P53]]), and an instance's uniforms are listed by their bare names (Godot's GeometryInstance3D adds its prefix). The blit tests met [[Active development problems#P54 · Godot's graph names a texture's stale access after its slice took the previous frame's stages|P54]]. **Done:** the 194 renderer tests pass with the validation layer (RunicEngine c40efbe).

#### P62 · Part 6's first build and tests

*29 December 2026, REN-6 checkpoint 1, step 5, part 6.*

* The tests called `MeshGetSurface(mesh, 0)`, which Godot's two overloads (the surface data by index, the surface pointer by unsigned index) make ambiguous for a literal. **Done:** the tests read the surface data through a const storage.
* One test expected a normal without a tangent from arrays; Godot adds the tangent whenever arrays carry a normal, and pads only a surface made without one (as ImmediateMesh makes it). **Done:** the test builds such a surface by hand and checks Godot's padding and its trim; another checks that arrays gain the tangent.
* `ci-clang` refused one line of the packing: in the double tangents' branch, `Vec3 src(float(p[i * 4]), …)` reads as a function declaration with variable-length array parameters (the most vexing parse), where GCC had taken the expression. **Done:** `static_cast`, and no other declaration in the module has that form.
* Multimeshes without a mesh printed Godot's "mesh is null" error when their bounds were recomputed. **Done:** the tests give them a mesh, so their logs show only the refusals they test; the 216 renderer tests pass with the validation layer (RunicEngine 434a668).

#### P66 · Part 7's first build

*29 December 2026, REN-6 checkpoint 1, step 5, part 7.*

* Godot's `hash_murmur3_one_32` and `hash_fmix32`, used by the named textures' keys, are Core's functions in `Runic::Core`; the storage's namespace does not reach them unqualified. **Done:** qualified.
* Godot tests a RID with `!rid` (`is_null`); Core's untyped `Rid` has no conversion to bool (the typed IDs have one). **Done:** `IsNull()`.
* The 11 new tests passed at their first run, and the 227 renderer tests with the GPU and the validation layer, with no validation message; the only errors in their log are the refusals they test (RunicEngine f7ea4fc).


#### P69 · The scene shader's compiler actions lack Godot's PI, TAU and E

*29 December 2026, REN-6 checkpoint 1, step 6, part 1.* Godot's `SceneShaderForwardClustered::init` renames the shading language's constants `PI`, `TAU` and `E` to their values (`String::num(Math::PI)` and the others); Runic's table of renames, from Phase A (REN-3), has Godot's other 92 but not these three. Without a rename the compiler writes such a name as a user identifier (`m_PI`), which the GLSL does not define, so a spatial material that uses one fails to build its GLSL. **Done:** part 1 adds the three renames as Godot writes them (Runic's `Rtos` is Godot's `String::num`); `SceneShader.AMaterialMayUseThePiTauAndEConstants` builds a material that uses them (RunicEngine ecbf548).

#### P70 · A parity row left Missing after its port

*29 December 2026, REN-6 checkpoint 1, step 6, part 1.* The Godot parity table's row "Global and per-instance shader uniforms" still said Missing, with no Runic file, though step 5, part 5 (RunicEngine c40efbe) ported the global and instance uniforms whole and the next row, the material storage's, says so. **Done:** the row says Ported (step 5, part 5) with its files (RunicDocs `phase/b` 430c28b).

#### P72 · Part 1's first build

*29 December 2026, REN-6 checkpoint 1, step 6, part 1.*

* The project settings `Init` reads were a struct inside the scene shader's class with default member initializers, and `Init` defaulted its argument to one: Clang refuses a default argument that needs an initializer the class has not finished parsing. **Done:** the struct is at namespace scope, `SceneShaderForwardClustered::Settings` its alias.
* The rewritten `.cpp` lost the error area the device's error macros print, and declared an `kXrEnabled` of its own next to the shading language's. **Done:** the area restored, the shared constant used.
* A test expected the overdraw material to draw no depth; its render modes (`blend_add, unshaded, fog_disabled`) leave Godot's default. **Done:** the test expects the default.
* The Renderer's tests passed at the first full run with the GPU and the validation layer, with no validation message; the background compile test, written after it, passed on three runs, then with the rest on the three presets, 952 tests each (RunicEngine ecbf548).

#### P74 · Part 3's first build

*29 December 2026, REN-6 checkpoint 1, step 6, part 3.*

* The debug layer's own `kHalf` clashed with the one `SceneMath.hpp` declares, now that the layer includes the forward renderer's header. **Done:** the layer's is `kHalfSpan`.
* The first build that passed had 13 warnings: three updates of a buffer whose result Godot ignores (Runic's device marks it as a result the caller must read), a variable `update_ubo` reads only with the camera attributes (part 4), a helper Godot's uniform set made unused, and the scene renderer's instances built with fields left out. **Done:** a failed update prints an error, as Godot's device does for it; the variable is marked for part 4; the helper is gone; the instances set each field.
* The Renderer's 253 tests passed at the first run with the GPU and the validation layer, and the five new ones at theirs; the first lit scene stayed at 99.997% within 8/255 through Godot's lists.

#### P75 · Godot files taken along without a port map row

*29 December 2026, REN-6 checkpoint 1, step 6, part 3.* The port map's rule says a Godot file found on the way gets a row; adding `sort_array` showed that 35 of the files the origin lines name had none: Godot's core templates, math, variants, errors and profiling, the platform files `get_entropy` and the device's windows come from, the tests that came with a port, and Godot's glue for Mbed TLS (steps 2 to 5, REN-14). **Done:** a section of the port map, "Taken along", lists each with the part taken and the package that brought it, and the RenderingServer types' row names the four types taken (RunicDocs `phase/b` 87af7ce).

#### P77 · Part 4's first build

*30 December 2026, REN-6 checkpoint 1, step 6, part 4.*

* The first lit scene's test failed on Godot's frame, 58.458% of the pixels within 8/255 and the largest difference 255/255, with images that looked alike. The background's alpha is now 0, as Godot's opaque pass clears it, while the reference image, Godot's, has 255: its capture converts a target that is not transparent to RGB8. **Done:** the test reads the image as Godot's capture does ([[Active development decisions#D135 · The scene renderer stands for the viewport until part 5|D135]]): 99.997% within 8/255, the largest difference 100/255, as before.
* GCC's `-Wextra` warned of an enum and an integer mixed in seven conditionals of `update_ubo`, in an object the iterative build had not rebuilt. **Done:** the flags are cast to `uint32_t`.
* Two new tests failed at their first run: the best fit normal texture is not made to be copied from (Godot's flags), so reading it back gave nothing, and the scene's uniform buffer cannot be a copy's source (the validation layer's VUID-vkCmdCopyBuffer-srcBuffer-00118). **Done:** the test runs Godot's best fit normal pipeline into a texture it can read, and hands `update_ubo` a storage buffer it can read back; Godot's flags stay.
* The first full check stopped on `ci-clang`: six constants the rewrite left unused (`-Wunused-const-variable`, which GCC does not report). **Done:** five named the glow's and the auto exposure's values in the post process, and the sixth `_process_sss`'s label; they come back with those effects (checkpoint 5).
* The Renderer's 266 tests passed with the GPU and the validation layer, in 304 s.

#### P78 · The slice's ported total missed part 2's lines

*30 December 2026, found while recording part 4.* The metrics' total for slice 14b stayed at 58,494 lines when part 2 (f089b82) counted its 3,354, so it read 25.6% where 27.1% was ported. **Done:** the total counts them, with part 4's ([[Active development metrics#Port progress]]).

#### P83 · The forward renderer's port had left out Godot's render timestamps

*30 December 2026, REN-6 checkpoint 1, step 6, part 5 (RunicEngine 6109241).* Reading `renderer_viewport.cpp`'s `RENDER_TIMESTAMP`s showed that parts 3 and 4 had left out all 55 of the forward renderer's and the RD scene renderer's (50 in `render_forward_clustered.cpp`, 5 in `renderer_scene_render_rd.cpp`), though the utilities' timestamps came in step 5. Part 5 adds them where the port has their code: 44 of the forward renderer's, with the FSR 2, TAA and sub-surface scattering labels their blocks begin, and the scene renderer's `Tonemap`, which now takes the utilities. The other ten sit in code that comes with checkpoints 3 and 5 (the omni lights' cube shadows, the depth for SSAO and SSIL, `_process_ssao`, `_ssil`, `_ssr` and `_sscs`; depth of field, auto exposure, glow and SMAA). **Fixed** when found, as the owner's pillar asks.

#### P84 · The texture storage's default clear color started unset

*30 December 2026, REN-6 checkpoint 1, step 6, part 5 (RunicEngine 6109241).* `RendererTextureStorage`'s default clear color had no initializer, where Godot's `Color default_clear_color` starts as `Color()`, opaque black. The viewports read it to clear each viewport, so a clear before anything set it read an unset value. It now starts as Godot's. **Fixed** (a memory-safety fix).

#### P88 · A material's texture RID can outlive its texture

*30 December 2026, REN-6 checkpoint 1, step 6, part 6 (RunicEngine 9f81f3e).* Godot's material holds a `Ref<Texture>`, which keeps the texture alive and knows its class; Runic's holds the texture storage's RID ([[Active development decisions#D143 · Godot's object model on property tables|D143]]), which the storage can free first, and the storage's `texture_get_type` answers `TYPE_2D` for a RID it does not own. A freed texture would have passed the setters' check and ShaderMaterial's class check as a 2D texture. Both ask the storage whether it owns the RID first: a freed one is no texture and of no class. The storage's getters never read a freed slot (its owner checks each RID). **Fixed** when written.

#### P90 · Part 6's first build and tests

*30 December 2026, REN-6 checkpoint 1, step 6, part 6.*

* The script that rewrote Godot's generator and setters into Runic's names turned the tabs inside Godot's string literals into four spaces, so the shaders differed from Godot's in their indentation. The comparison with Godot's shaders found it at its first run. **Done:** the 112 raw strings and 64 ordinary literals take Godot's text again, each checked to differ from Godot's only in those tabs; an audit of every Godot-derived file of RunicEngine found no other literal with Godot's tabs as spaces.
* Clang flagged an error area constant `Shader.cpp` did not use. **Done:** removed.
* The reference script: scripts cannot call `get_shader_rid` (Godot does not bind it), and Godot refuses a default value on a uniform array. **Done:** the script reaches each material's shader through `inspect_native_shader_code`, which hands the RID to the group Godot's shader source visualizer joins; the array has no default.
* The test read an `end` line too many after a next pass, and the physics layer (a second debug layer) missed the shared state in its constructor. **Done:** both, before the first full check.

#### P92 · A texture the storage refused left its RID allocated

*30 December 2026, REN-6 checkpoint 1, step 7, part 1 (RunicEngine 6044de8).* The facade allocates a texture's RID and has the storage initialize it; when the storage refused the image (`CreateTexture2D` since step 5, part 3), the RID stayed allocated and uninitialized, which the RID owner can neither free nor reuse, and the storage reported it leaked when the renderer went. Godot's RenderingServer leaves it so too ([[Active development problems#P91 · Godot cannot decompress three ETC2 formats|P91]]), but hands the RID to its caller; the facade returns no handle, so nothing could ever free it. **Fixed:** when the storage refuses an image, the facade gives the RID a placeholder of the same type (Godot's `texture_2d_placeholder_initialize`, or its layered or 3D kin) and frees it. A test refuses a cube map of five faces and a 3D texture short of a slice and finds nothing reported leaked; it fails without the fix.

#### P93 · The facade's material shaders cannot include files

*30 December 2026, REN-6 checkpoint 1, step 7, part 1 (found); part 2 (RunicEngine b30d84e, fixed).* `CreateMaterialShader` ran Godot's preprocessor with no include loader, so a shader's `#include` could not resolve: Godot loads an included file through its resource loader, and the facade was given only the shader's path and code. The texture scene's two cube map shaders first shared a function through an include; it is written in both. **Fixed:** the renderer takes a loader ([[Active development decisions#D150 · One include loader per renderer|D150]]); a test includes a file through it, and finds the include failing at its line without one.

### Rewritten

Code the run replaced, and code it wrote twice.

#### P9 · Phase A's Vulkan driver gives way to Godot's

*REN-6 checkpoint 1, step 2, done on 28 December 2026 (RunicEngine 0d57f3b).* Phase A's `VulkanDriver` (ported in slices 2 to 4 from parts of Godot 4.7.2) is replaced by Godot 4.8's whole `rendering_device_driver_vulkan`; `DeviceDriver.hpp` grows to Godot's whole `RenderingDeviceDriver` interface, the context to Godot's `RenderingContextDriverVulkan`, and the swap chain's extension goes back to Godot's "required" (Phase A had made it optional; a device without a window asks for none: [[Active development decisions#D48 · A device without a window asks for no surface extension|D48]]).

#### P10 · Two helpers written back as Godot has them

*28 December 2026, step 2.* The port first had a helper for binding uniform sets, shared by render and compute, and one for re-spirv's specialization, believed to be shared with `compute_pipeline_create`. Both were rewritten inline, as Godot has them: the two binding functions are separate in Godot, and Godot's compute pipeline has no re-spirv step at all (found when its section was read) ([[Active development decisions#D40 · Each Godot function keeps its own body|D40]]).

#### P22 · The driver's bookkeeping back on Godot's paged pool

*28 December 2026, REN-6 checkpoint 1, step 3.* Step 2 allocated the Vulkan driver's buffer, texture, shader and other infos with `new` and `delete` (D36), since Godot's `PagedAllocator` was not in Core. Step 3 brings it into Core (D59), so the driver goes back to Godot's pool ([[Active development decisions#D63 · The driver's bookkeeping goes back to Godot's paged pool|D63]]). **Done** in RunicEngine 3e7d3e9.

#### P32 · Phase A's device and graph give way to Godot's

*REN-6 checkpoint 1, step 3, done on 28 December 2026 (RunicEngine 3e7d3e9).* Phase A's `RenderDevice.cpp` (1,903 lines), `DeviceResources.hpp`, its public device header and `RenderGraph` (1,547 lines), ported in slices 2 to 4 from parts of Godot 4.7.2 and moved to 4.8 in REN-14, are replaced by Godot 4.8's whole `rendering_device` and `rendering_device_graph`, with Godot's public API (D55); Phase A's creation specs and `ShaderReflection` go (D75), and its handle pool moves to the storage until steps 5 and 6 (D73). Every caller and test moved with it (D65).

#### P36 · Phase A's template and material compile give way to Godot's ShaderRD

*29 December 2026, REN-6 checkpoint 1, step 4.*

* Phase A's `ShaderTemplate` read Godot's `.glsl` format with rules of its own and compiled a material's stages in one call (`CompileMaterialShader`). Godot's ShaderRD and build script replace both (D82, D83); the ten baked shader headers came out byte for byte the same, and every Renderer test passes on the new path. RunicEngine f653f78.

#### P42 · Godot's Image leaves the Importer for Core

*29 December 2026, REN-6 checkpoint 1, step 5, part 2 (RunicEngine 02e97d5).* IMP-1's and IMP-3's `Image.hpp`, `Image.cpp`, `ImageResize.cpp`, `ImageDetail.hpp` and `ImageTests.cpp` move from Runic::Importer to Runic::Core with git's history ([[Active development decisions#D91 · Godot's Image moves to Core|D91]]); `Compress` and `CompressFromChannels` take the codec table ([[Active development decisions#D93 · Godot's codec hooks become a table the caller passes|D93]]), and the Importer's compressors become the table `ImageCompressors()` returns. The compressors' destination levels now come from Godot's own `get_image_mipmap_offset_and_dimensions` (levels down to 1x1) instead of IMP-1's helper (levels down to a block): the same bytes, since every level is stored in whole blocks and ConvectionKernels clamps where the helper smeared. The Importer's 31 tests pass, 6 of them as `ImageCompress.*`.

#### P45 · Phase A's texture storage and Core's half floats give way to Godot's

*29 December 2026, REN-6 checkpoint 1, step 5, part 3 (RunicEngine 03e0a72).* Phase A's `TextureStorage` (REN-3: the default textures, RGBA8 2D textures with their sRGB view on its handle pool) is replaced by Godot's, its textures and defaults whole on Godot's RID owners; Phase A's render targets stay until part 4. The scene renderer, the material storage, the forward renderer and the debug layer moved to Godot's names (`texture_rd_get_default`, `DEFAULT_RD_TEXTURE_*`, `texture_get_rd_texture`). Core's own half-float conversions (Phase A's IMP-1, which rounded) give way to Godot's ([[Active development decisions#D98 · Godot's half floats and rotate_90 come into Core|D98]]).

#### P48 · Phase A's render targets give way to Godot's

*29 December 2026, REN-6 checkpoint 1, step 5, part 4 (RunicEngine 1e21e81).* Phase A's render targets (REN-3: an RGBA8 color texture and its framebuffer on the storage's handle pool) are replaced by Godot's. The scene renderer makes Godot's render target and sizes it for one view, as Godot's viewports do; the forward renderer keys its render buffers by the render target and makes them again when its size changes, as Godot configures its render buffers again, and its tonemapper writes the render target's framebuffer from the framebuffer cache. The color keeps its RGBA8 format, now with Godot's usage (storage and copy, no update) and its sRGB view possible. Phase A's `Color::srgb_to_linear` (`SceneMath.hpp`, which the lights, the environment and the materials use) computed in float; it now computes as Godot writes it (the offset's sum and scale in double, the power in float), which the HDR clear request needs, and the reference scenes still match.

#### P56 · Phase A's material path gives way to Godot's material storage

*29 December 2026, REN-6 checkpoint 1, step 5, part 5 (RunicEngine c40efbe).* Phase A's `MaterialShader` (REN-2: a material preprocessed, parsed and translated at run time) and Phase A's material storage (REN-3: the default samplers, the global buffer, the parameter check and the uniform buffer filling) give way to Godot's material storage whole; the scene shader's shader and material records leave its handle pools for the storage's RIDs, and the debug layer makes its materials through the storage. `MaterialShader`'s tests translate through Godot's compiler directly. The material parameters' `std::variant` gives way to the typed shader value ([[Active development decisions#D105 · Godot's Variant becomes a typed shader value|D105]]).

#### P63 · Phase A's mesh storage gives way to Godot's

*29 December 2026, REN-6 checkpoint 1, step 5, part 6 (RunicEngine 434a668).* Phase A's mesh storage (REN-3: Godot's packing of positions, normals, tangents, uvs and indices on handle-pool records, a vertex layout per surface) and its `VertexStreams` give way to Godot's mesh storage whole; meshes are its RIDs. The scene shader's pipeline key loses its primitive and constant-stream fields for the surface's vertex format and primitive, the forward renderer draws through the storage's vertex and index arrays, culling reads the storage's bounds, the facade's `CreateMesh` packs through the RenderingServer's packing ([[Active development decisions#D113 · Godot's surface arrays become typed vectors|D113]]), and the debug layer's per-frame vertex buffers become mesh surfaces packed as ImmediateMesh packs one. `Render` calls the utilities' `update_dirty_resources` whole.

#### P67 · Phase A's render buffers give way to Godot's render scene buffers

*29 December 2026, REN-6 checkpoint 1, step 5, part 7 (RunicEngine f7ea4fc).* Phase A's per-target buffers in the forward renderer (REN-3: a scene color and a D32 scene depth made and named by the renderer, freed with the target) give way to Godot's `RenderSceneBuffersRD` ([[Active development decisions#D119 · The forward renderer's buffers are Godot's render scene buffers|D119]]); the file part 4 started with the MSAA helpers ([[Active development decisions#D102 · RenderSceneBuffersRD's MSAA helpers come forward|D102]]) is rewritten whole. The scene's framebuffers and the tonemapper's source set are made on the buffers' textures and freed before the buffers are configured again.

#### P71 · Phase A's scene shader gives way to Godot's

*29 December 2026, REN-6 checkpoint 1, step 6, part 1 (RunicEngine ecbf548).* Phase A's scene shader (REN-3, moved onto the material storage in step 5, part 5) compiled two variants per material (depth and color), kept its pipelines in a map of its own by a key of its own, named the uniform sets itself, and left the shadow sampler and the packed specialization to the forward renderer. Godot's file whole replaces it: the 50 variants in four groups, Godot's pipeline key, hash and hash map ([[Active development decisions#D121 · Godot's pipeline hash map comes forward from checkpoint 7|D121]]), `_create_pipeline` whole, the debug shadow splits material and the material feedback buffer. The forward renderer takes Godot's uniform set numbers, the defines and default specialization Godot's constructor and `_update_shader_quality_settings` give, and `_render_list_template`'s pipeline choice; a pass's instances move to Godot's dynamic buffer ([[Active development decisions#D123 · A pass's instances in Godot's dynamic buffer before part 2|D123]]). The cull asks `UsesAlphaPass`, the scene renderer reads the default material from the storage, and the tests make the scene shader with the renderer's defines.

#### P76 · Phase A's passes give way to Godot's render lists

*29 December 2026, REN-6 checkpoint 1, step 6, part 3 (RunicEngine 11b3941).* Phase A's frame (REN-3, moved onto Godot's storages in step 5) culled surfaces into opaque and alpha lists of its own, sorted them by its own keys, drew each surface with a pass of its own (`PreparePass`, `DrawList`) and counted a draw call per surface; the debug layers handed it surfaces. Godot's geometry instances, surface caches, render lists, `_fill_instance_data`, render list template, `_setup_environment`, render pass uniform set and shadow passes replace it ([[Active development decisions#D129 · Phase A's frame draws through Godot's lists until part 4|D129]]): the cull hands over geometry instances, the debug layers draw through pooled ones, and Phase A's frame keeps only its order and its lights until part 4.

#### P79 · Phase A's frame gives way to Godot's

*30 December 2026, REN-6 checkpoint 1, step 6, part 4 (RunicEngine 54f5c5b).* Phase A's frame (REN-3, drawing Godot's render lists since part 3, [[Active development decisions#D129 · Phase A's frame draws through Godot's lists until part 4|D129]]) kept its own order, environment, lights, render buffers, tonemapper and scene data. Godot's RD scene renderer (`render_scene`, the post process and tonemap, `render_buffers_create`, `init`) and the forward renderer's `_render_scene` replace it, with Godot's tonemapper ([[Active development decisions#D132 · Godot's tonemapper comes forward from checkpoint 5|D132]]) and `update_ubo` ([[Active development decisions#D117 · RenderSceneDataRD's update_ubo comes with the scene renderer|D117]]); the scene renderer stands for the viewport until part 5 ([[Active development decisions#D135 · The scene renderer stands for the viewport until part 5|D135]]), and Phase A's directional lights and their shadows stand for the light storage until checkpoint 3.

#### P86 · Phase A's screen blit and the facade's viewport give way to Godot's compositor and viewports

*30 December 2026, REN-6 checkpoint 1, step 6, part 5 (RunicEngine 6109241).* Phase A's `ScreenBlit` (REN-4, a target blitted into a screen's open list) and the scene renderer's stand-in for the viewport ([[Active development decisions#D135 · The scene renderer stands for the viewport until part 5|D135]]: the targets' 3D buffers, the camera data, the previous camera) give way to Godot's `RendererCompositorRD`, its blit whole ([[Active development decisions#D138 · Godot's blit replaces Phase A's ScreenBlit|D138]]), and `RendererViewport` ([[Active development decisions#D136 · The viewports reach the scene cull through calls the server gives|D136]], [[Active development decisions#D140 · What the viewports wait for|D140]]); the facade becomes the rendering server's front ([[Active development decisions#D139 · The facade is the rendering server's front|D139]]), and RunicClient and the RunicEditor begin and end their frames on it.

#### P89 · The debug layer's hand-copied gizmo shaders give way to StandardMaterial3D

*30 December 2026, REN-6 checkpoint 1, step 6, part 6 (RunicEngine 9f81f3e).* The debug layer's two shaders (REN-4: the code BaseMaterial3D writes for a gizmo and a label, copied by hand and trimmed) are gone: its world, overlay and text materials are StandardMaterial3Ds made as Godot's gizmo plugin makes them ([[Active development decisions#D144 · The debug layer's materials are StandardMaterial3Ds|D144]]). Its 11 tests pass on them unchanged.

#### P95 · Phase A's shader conditions are not Godot's Expression

*30 December 2026, REN-6 checkpoint 1, step 7, found between parts 2 and 3 and rewritten in part 3 ([[Active development decisions#D152 · The checkpoint's last ten files are checked in part 3|D152]]).* Godot's shader preprocessor evaluates a `#if` or `#elif` condition with ShaderExpression: Godot's Expression with a tokenizer of its own, which parses the condition into Godot's tree of nodes and executes it on Godot's Variant operators; the preprocessor fails only when that gives nil. Phase A's port (REN-2) kept the tokenizer but evaluated the tokens on 64-bit integers of its own, and Godot 4.8 itself, given 101 conditions, disagrees with it on what many mean: Godot's tokenizer loses `^` and `~` (it reads on past them), so `0 ^ 1` is false and `~0` false; `defined(X)` is a boolean, and comparing it with an integer fails; tokens after a whole condition are ignored (`0 1` is false); an integer division or modulo by zero, or a shift of a negative number, at the top of a condition gives the error's text, which is true, and fails anywhere else; a unary `+` is not an expression, and `1 + !0` fails. **Done** in part 3 (RunicEngine f92fc1b): ShaderExpression is Godot's tokenizer again, on Godot's Expression ([[Active development decisions#D153 · What of Godot's Expression the shader conditions take|D153]], [[Active development decisions#D154 · The shader conditions' identifiers are ASCII|D154]], [[Active development decisions#D155 · Godot's undefined integer arithmetic, as x86-64 gives it|D155]]). Given Godot's 202 verdicts (the 101 conditions, each in a `#if` and in a `#elif`), Runic's preprocessor decides all 202 as Godot does, where Phase A's decided 152; Godot's lost `^` and `~` are kept ([[Active development problems#P96 · Godot's condition tokenizer loses the bitwise XOR and NOT|P96]]).
