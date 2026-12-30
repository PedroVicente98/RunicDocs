---
title: "Active development decisions"
tags:
  - "active-development"
created: "2026-12-28"
modified: "2026-12-30"
---

Every decision the run took without the owner, numbered so that commits and other notes can cite them (D12). Each says what was decided, the alternatives considered and why they were not taken, and what changing it later would cost. All are provisional: the owner can reverse any of them. When RunicDocs is silent the run decides in this order: what RunicDocs recommends, then what Godot does, then what is easiest to undo ([Continuous development › Decisions during the run](https://github.com/PedroVicente98/RunicDocs/blob/phase/b/content/Architecture/Continuous%20development%20%28Engine%29.md#decisions-during-the-run)).

The decisions of 26 to 28 December 2026 that came before this folder were kept as one-line Open items in `phase-b/README.md` ([[Active development state#Open items for the owner]]); they are written out here with their alternatives. New ones are added at the end of their group.

### The run

#### D1 · What came into phase/b

*28 December 2026, at the run's start.*

* **Decided.** RunicDocs' `phase/b` was cut from `docs/godot-4.8-port` and took the owner's unpushed commits of 10 to 18 December: the Engine and Game module tables, Phase A's order with CNT-1 in slice 9, EDT-3's Runic::Inspector, open core and the editor's look and usability. Where they met the plan of 26 December, its wording won (SDL3, ANIM-2). RunicEngine's `phase/b` took the owner's requests of 18 December that were committed and not pushed: DEV-4's readable trace, `preview/` removed, SIM-1's pause and single steps, EDT-1's fonts and tool strip, the RunicEditor's Play, Pause and Step.
* **Left out.** The re-plan of 18 December (RunicDocs 9ab1be6: Engine essentials first, with transport, replication and play from the editor in slices 18 to 20) and the slice-number fixes that followed it (RunicEngine 2c89d99, RunicGame 8d7556e, RunicPlatform 49086cc).
* **Alternatives.** Taking the re-plan too: not taken, because the plan of 26 December, written later by the owner, sets another order and is the one the run's prompt follows. Taking none of the unpushed commits: not taken, because `checks.catalog_sync` fails against the published docs without the module tables.
* **Cost of changing it.** The re-plan is first a RunicDocs change (the order of slices 15 to 23). Its commits are kept on `phase/a` in RunicDocs and RunicEngine ([[Active development branches]]).

#### D2 · The reference tools are private copies

* **Decided.** Godot's references render with the Xvfb and lavapipe copies that Phase A unpacked and checked (`~/.cache/runic-xvfb`, `~/.cache/runic-lavapipe`), since `setup.sh` finds neither installed and installing needs sudo.
* **Alternatives.** System packages: they need the owner's password. References rendered on the GPU only: another machine could not reproduce them.
* **Cost of changing it.** None: `setup.sh` can install them later; the images do not change.

#### D3 · Three branches per repository

*28 December 2026, 13:58, by the owner's order. The record, with every SHA, is in [[Active development branches]].*

* **Decided.** In RunicEngine, `phase/a` moved to the end of `stage-a-part-2` (2c89d99: all of Phase A, with its six unpushed commits) and was pushed. In RunicDocs, `phase/a` was created at the owner's local `main` (9ab1be6: Phase A's ten unpushed commits, the re-plan included) and pushed. Every other branch was deleted after checking that `phase/a` or `phase/b` holds all of its commits. The `layout` branch, whose four commits neither holds, became the tag `archive/layout`. Pull requests #200 and #201 (RunicEngine) and #8 and #9 (RunicDocs) were closed with a comment, since deleting their branches closes them anyway.
* **Alternatives.** `phase/a` at the old local `phase/a` (dbcaa4f): not taken, it lacks Phase A's slices 10 to 14. Pushing RunicEngine's local `main`, 87 commits ahead of GitHub: not taken, the run never pushes `main`, and those commits are on GitHub in `phase/a`. Pushing RunicDocs' ten Phase A commits to `main`: not taken, the owner opened `main` to this folder only. Deleting `layout` without a tag: not taken, it would lose four commits.
* **Cost of changing it.** A deleted branch comes back from its SHA in one command; the tag becomes a branch the same way.

#### D4 · Unbuilt work is committed where no build reads it

* **Decided.** A step that does not build yet is committed under `phase-b/wip-<package>/`: its new parts as files, its changes to existing files as one patch. The step's own commit applies the patch and removes the folder.
* **Alternatives.** A branch named after the package, as the Continuous development note says: excluded by the owner's three branches. A commit of the unbuilt code in place: it would break the rule that every commit builds and passes, and bisecting. Leaving it uncommitted until it builds: hours of work would exist on one disk, and the owner asked for everything pushed.
* **Cost of changing it.** None.

#### D5 · The live view is a folder on RunicDocs main, partly generated

* **Decided.** `content/Active development/` on `main`. [[Active development state]] and [[Active development commits]] are generated by `tools/build_active_development.py` from the repositories, so they cannot drift from the run's state file and from git; the timeline, the decisions, the problems, the metrics and the branches are written by the run at every step.
* **Alternatives.** Everything written by hand: a second copy of the state table would drift from the first. Only a link to `phase-b/README.md` on GitHub: the owner asked for the folder to hold everything. A GitHub Project board: it holds no decisions or alternatives, and sits outside the docs.
* **Cost of changing it.** None.

#### D6 · The 500-player battle benchmark

* **Decided.** It opens the branch cut after the Godot port (D9), as that branch's first package. It runs headless on the Simulation, ECS and Physics modules as they are then (Flecs systems in many granular phases, cached queries, Jolt bodies and characters), with movement and abilities as the benchmark's own systems where the Engine has no gameplay API yet, and it records tick time per phase, query times and memory at 500 players and above.
* **Alternatives.** Now, between two steps of the port: not taken, because the owner ordered the port first and the Engine's APIs after it, and the benchmark measures that side. With slice 68 (battle scale), where the roadmap puts large battles: too late for a measurement the owner wants as a foundation. Inside slice 14b's check: it measures nothing the port touches.
* **Cost of changing it.** None: it reads only Simulation, ECS and Physics, so it can move earlier at any time.
* **Changed** on 29 December 2026 by [[Active development decisions#D122 · The work after the port stays on phase/b, up to World UI|D122]]: no branch is cut after the port, so the benchmark comes on `phase/b` right after it, before slice 15.

#### D7 · Ray tracing

* **Decided.** Godot 4.8 has ray tracing in its RenderingDevice only: acceleration structures (BLAS, TLAS), ray-tracing pipelines, shader binding tables and trace commands; no renderer effect of 4.8 uses them (checked in its source on 28 December 2026). The port brings all of that, on in every build (Godot leaves it out only on macOS and iOS, which Runic does not build), in REN-6 checkpoint 1: the driver in step 2, the device in step 3, `ShaderRD`'s ray-tracing shaders in step 4. Ray-traced effects (shadows, reflections, global illumination) are Runic's own techniques, on the branch after the port, where the plan puts techniques beyond Godot.
* **Alternatives.** Ray-traced effects inside the port: not taken, the port is one to one and Godot has none. Leaving ray tracing out until the plan names it: not taken, the owner asked for it.
* **Cost of changing it.** None.

#### D8 · Godot parts no plan names

* **Decided.** Skeleton modifiers and IK, the interactive music streams, the randomizer and generator streams and Theora video were left out until the owner answered (the Godot parity table, Next to the ported modules). The owner's "100% of Godot" answers it: they are ported after ANIM-1, at the end of slice 14b, each with its rows added to the port map when it starts. Theora brings libtheora and libogg, which Godot itself uses, under a BSD license.
* **Alternatives.** Leaving them out: against "100%". Porting them on the branch after the port: they belong to modules the port is already in (Animation, Audio), so they go while those modules are open.
* **Cost of changing it.** Time: roughly 20,000 more lines of Godot to read.

#### D9 · The branch after the port

* **Decided.** When the port map has no file left, a branch `engine/after-port` is cut from `phase/b`, and the rest of the Engine goes on there; `phase/b` stays as the finished port. The Active development folder follows the new branch.
* **Alternatives.** `phase/c`: wrong, since slices 15 to 23 still belong to Phase B. Going on in `phase/b`: against the owner's order. A name per slice: against the three branches.
* **Cost of changing it.** A rename.
* **Replaced** on 29 December 2026 by [[Active development decisions#D122 · The work after the port stays on phase/b, up to World UI|D122]]: the owner keeps the work after the port on `phase/b`, up to slice 20 · World UI.

### Slice 14a

#### D10 · MATH-2 in one commit

* **Decided.** Contract and code in one commit (e0ba5f0).
* **Alternatives.** The contract first, then the code, as the loop says: the package is small and its contract does not build without its code.
* **Cost of changing it.** None.

#### D11 · REN-14 in two commits

* **Decided.** The shaders, the scene data and the references (a6a8a40), then the shader language, the device and the docs (701bf0c); each passes the `debug` tests alone.
* **Alternatives.** One commit: too large to read. One commit per Godot file: they don't build alone.
* **Cost of changing it.** None.

#### D12 · Godot 4.8's number printing is not taken

* **Decided.** Godot 4.8 prints a shader's float constants with a new third-party library (`num_scientific`, grisu2); Runic's `ShaderStrings` already prints the shortest text that reads back as the same float (`std::format`). The two can differ in notation, never in value.
* **Alternatives.** Taking grisu2: one more library for the same values.
* **Cost of changing it.** One library and one function.

#### D13 · IMP-3 ported Image::resize whole

* **Decided.** Godot 4.8's three compressors resize a first level that is not whole blocks (nearest filter); Phase A had no resize, so all of `Image::resize` was ported, beyond the diff.
* **Alternatives.** Porting only the nearest filter: a stand-in, which the one-to-one rule forbids.
* **Cost of changing it.** One file, `ImageResize.cpp`.

#### D14 · The texture import keeps Godot 4.8's defaults

* **Decided.** 4.8 adds `compress/high_quality_mode` (the ASTC profile) and `mipmaps/preserve_alpha_test_coverage` with its threshold; the `.runicmeta` has no such settings, so the Importer uses the automatic profile and keeps no coverage.
* **Alternatives.** Adding the settings now: the plan's file format (Scenes, prefabs and the project file) doesn't have them.
* **Cost of changing it.** Two `.runicmeta` fields.

#### D15 · The import cache's format 2

* **Decided.** 4.8's compressors write other bytes (BC1 and ETC1 no longer dither), so the cache's format went to 2 and every asset imports once more.
* **Alternatives.** Keeping format 1: caches with 4.7.2's bytes would be read as 4.8's.
* **Cost of changing it.** None.

### Slice 14b

#### D16 · IMP-4 is the Importer's half of mesh LODs

* **Decided.** IMP-4 writes LODs and shadow meshes into the import cache, bit for bit with Godot 4.8; the renderer picks among them in REN-6 (`render_forward_clustered`, checkpoint 1, checked in checkpoint 2); cooked meshes carry LODs in REN-8, client packages in COOK-4.
* **Alternatives.** Changing `CookedMesh` and the Cooker now so that they carry LODs: another module's interface inside an Importer package.
* **Cost of changing it.** The interface change, when REN-8 comes.

#### D17 · The mesh import keeps Godot 4.8's defaults

* **Decided.** LODs on, shadow meshes on, a 20° normal merge angle.
* **Alternatives.** `.runicmeta` settings per file (Godot also has them per mesh): not in the plan's format yet.
* **Cost of changing it.** Three `.runicmeta` fields.

#### D18 · Visual surfaces are imported as Godot imports them

* **Decided.** For its LODs to be Godot's, a visual surface is no longer welded (IMP-1 welded it; Godot's glTF import never welds), its vertices are in `optimize_indices`' order, and its normals are normalized again only when the node's transform turns them. Collision is unchanged.
* **Alternatives.** Keeping IMP-1's weld: the LODs would no longer match Godot's bit for bit.
* **Cost of changing it.** The bit-for-bit match.

#### D19 · ImporterMesh.cpp without floating-point contraction

* **Decided.** Godot's x86-64 build has no fused multiply-add; the references match with and without it (measured), and the flag keeps Godot's arithmetic by construction.
* **Alternatives.** Allowing contraction: matches today, by luck of the data.
* **Cost of changing it.** One line of the Importer's CMakeLists.txt.

#### D20 · The import cache's format 3

* **Decided.** Meshes gained LODs and shadow surfaces, so every asset imports again once.
* **Alternatives.** None that keeps old caches correct.
* **Cost of changing it.** None.

#### D21 · REN-6 checkpoint 1 in seven steps

* **Decided.** About 50,000 lines of Godot; each step (the state's Next step) is its own commit that builds and passes; the reference scenes and the comparison close the checkpoint.
* **Alternatives.** One commit for the whole checkpoint: a commit too large to review or bisect. Steps can be squashed only by the owner (no force-push in a run).
* **Cost of changing it.** None.

#### D22 · The AMD integrated-GPU allocation count is not ported

*Replaced on 28 December 2026 by [[#D45 · Godot's patches to VMA through VMA's public interface|D45]], which ports it.*

* **Decided.** Godot sets `VMA_ALLOCATOR_CREATE_IGNORE_MAX_MEMORY_ALLOCATION_COUNT_BIT` on integrated AMD GPUs (GH-125146), a flag that exists only in Godot's own patch to VMA. Third-party code is never edited, and Runic's VMA is the pinned 3.5.0 download, so the flag is not set; the code says so where Godot sets it.
* **Alternatives.** A VMA release with such a flag: none known. Godot's patch applied at fetch time: an edit of third-party code. With nothing, integrated AMD GPUs may fail allocations past the driver's count.
* **Cost of changing it.** One line, if VMA gains the flag.

#### D23 · CORE-4's world anchors come forward to slice 20

* **Decided.** CLI-6 (slice 20) needs CORE-4's world anchors, which the plan puts in slice 47; only that part comes forward.
* **Alternatives.** Moving CLI-6 after slice 47: the world UI would wait 27 slices.
* **Cost of changing it.** None.

#### D24 · One BVH pair per 64 m cell is measured before it is kept

* **Decided.** At long draw distances one BVH pair per cell could mean tens of thousands of trees; REN-6 checkpoint 2 measures it against blocks of cells at 1, 5 and 10 km and keeps the faster one.
* **Alternatives.** Choosing now: there is no measurement yet.
* **Cost of changing it.** None until checkpoint 2.

#### D25 · Four new pinned libraries, at Godot 4.8's versions

*REN-6 checkpoint 1, step 2.*

* **Decided.** zstd (BSD-3), smol-v (MIT), re-spirv (MIT) and Vulkan-Utility-Libraries (Apache-2.0, for `vk_enum_string_helper.h`), each pinned with its SHA-256 at the version Godot 4.8 carries in `thirdparty/`. The Renderer's row of the Engine modules table gains them.
* **Alternatives.** Newer releases: the port would run on other code than Godot's. Copying Godot's `thirdparty/` folders: third-party code comes as pinned downloads, never copied.
* **Cost of changing it.** One pin each.

#### D26 · The shader container comes in step 2

* **Decided.** `rendering_shader_container` was planned for step 3, but the Vulkan driver's `shader_create_from_container` reads it, and a driver method needs what it reads in the same commit; so it comes in step 2, with `rendering_shader_container_vulkan`.
* **Alternatives.** A stub until step 3: a stand-in, which the one-to-one rule forbids.
* **Cost of changing it.** None.

#### D27 · Godot's build switches become constants, and its debug-only parts are in every build

* **Decided.** Godot's `#define` switches become named constants with Godot's values (`kRespvEnabled`, `kPrintNativeCommands`, `kVulkanRaytracingEnabled` and the others), so their code is compiled and checked in every build. What Godot keeps only in debug or dev builds is in every build: the breadcrumb buffer that finds the command a lost device stopped at, the check that a persistent buffer isn't mapped twice in a frame, the memory tracking (switched on at run time, as Godot's `--extra-gpu-memory-tracking`), and the transient-texture errors.
* **Alternatives.** Preprocessor switches as in Godot: code that is never compiled breaks silently. Debug-only parts only in debug builds: the release build is where a lost device must be explained.
* **Cost of changing it.** A few bytes per object and one buffer; each switch is one constant.

#### D28 · Debug utils are always requested

* **Decided.** Godot enables `VK_EXT_debug_utils` only in verbose mode or dev builds, because third-party layers spam users with messages; Runic always asks for it: object names and labels for tools, and the messenger that the tests' validation report needs.
* **Alternatives.** Godot's rule: the tests could not require zero validation errors in a release build.
* **Cost of changing it.** One condition.

#### D29 · The surface's extensions come from the window

* **Decided.** Godot's platform subclasses of the context (X11, Wayland, Windows…) name the surface extension and make the surface; in Runic the SDL3 window does both (Window's boundary), and the context takes the extensions from the window's spec.
* **Alternatives.** Porting Godot's platform subclasses: Runic's window is SDL3, not Godot's display servers.
* **Cost of changing it.** None.

#### D30 · The Vulkan version follows Godot

* **Decided.** The application asks for Vulkan 1.2 unless the instance only has 1.0, and the device's features are checked as Godot checks them; Phase A's own floor of 1.2 is gone.
* **Alternatives.** Keeping the 1.2 floor: devices Godot runs on would be refused.
* **Cost of changing it.** One check.

#### D31 · Runic's validation report stays

* **Decided.** Phase A's `ValidationReport` (the count of validation-layer messages the tests require to be zero) is kept next to Godot's messenger, which still prints them.
* **Alternatives.** Only Godot's messenger: the tests would lose their check.
* **Cost of changing it.** None.

#### D32 · The public VertexAttribute and SpecializationConstant stay until step 3

* **Decided.** The driver interface takes Godot's types in step 2; the public render-device types that the rest of the Engine uses change with the device, in step 3.
* **Alternatives.** Changing the public API in step 2: the device that uses it is step 3's.
* **Cost of changing it.** None.

#### D33 · VMA is built as Godot builds it

* **Decided.** VMA calls the global Vulkan functions volk loaded (`VMA_STATIC_VULKAN_FUNCTIONS`, Godot's volk build); its Win32 external memory is left out, as in Godot's build files; Godot's `_DEBUG` checks in VMA are not turned on.
* **Alternatives.** VMA's own function loading: another path than Godot's.
* **Cost of changing it.** Two definitions.

#### D34 · Godot's project settings become constants

* **Decided.** The settings the driver reads (the descriptors per pool, the zstd level, the pipeline cache's options…) are named constants at Godot's defaults; Runic has no project-settings module yet.
* **Alternatives.** A settings module now: outside the package.
* **Cost of changing it.** Each constant becomes a read when settings exist.

#### D35 · Android's parts are not ported

* **Decided.** Swappy frame pacing and the Android-only fields of the driver are left out: Android is not a target of the plan. `SwapChainSetMaxFps` stays, empty, since Godot uses it only for Swappy.
* **Alternatives.** Porting them unbuilt: code no build compiles.
* **Cost of changing it.** One function and a few fields, if Android becomes a target.

#### D36 · Godot's PagedAllocator becomes new and delete

*Replaced on 28 December 2026 by [[#D63 · The driver's bookkeeping goes back to Godot's paged pool|D63]], once step 3 brought Godot's `PagedAllocator` into Core.*

* **Decided.** The driver's objects (buffers, textures, shaders, pipelines' infos) are allocated with `new` and `delete`.
* **Alternatives.** Porting `PagedAllocator` from Godot's core: another module (Core). Core's pool: a later change, measured.
* **Cost of changing it.** One allocator per object type.

#### D37 · The missing-features alert becomes an error

* **Decided.** Godot shows an alert when the device lacks required features; Runic returns the message to the caller, which reports it.
* **Alternatives.** An SDL message box from the Renderer: the Renderer does not own the window's dialogs.
* **Cost of changing it.** One call.

#### D38 · RenderPassClearValue is a union with named members

* **Decided.** Godot's depth and stencil sit in an anonymous struct, which `-Wpedantic` refuses; here they are `depthStencil.depth` and `depthStencil.stencil`, with the same layout as `VkClearValue` (checked at compile time).
* **Alternatives.** Turning the warning off for the file: the build uses `-Wpedantic` everywhere.
* **Cost of changing it.** None.

#### D39 · Godot's ERR_SKIP becomes kSwapChainSkipped

* **Decided.** A swap chain is not made while the surface has no area (a minimized window); the failure carries the message `kSwapChainSkipped`, which the caller compares.
* **Alternatives.** A new result type: `Core::Result` has no codes.
* **Cost of changing it.** One constant.

#### D40 · Each Godot function keeps its own body

* **Decided.** Each Godot function is ported with its own body, as Godot writes it, even where two look alike (binding uniform sets for render and for compute differ only in the bind point); a helper exists only where Godot has one, or where a Godot macro or template has no Runic equivalent (`ALLOCA` storage, `STEPIFY`, `ARRAY_SIZE`). Godot's `hash_murmur3_buffer` is ported next to its only user, the pipeline cache.
* **Alternatives.** Shared helpers for look-alike code: shorter, but the port could no longer be read side by side with Godot's file, which is how it is checked. murmur3 in Core: a second module in one package.
* **Cost of changing it.** None.

#### D41 · Layered windows are off

* **Decided.** Godot's `OS::is_layered_allowed` (windows transparent to the desktop) is `kLayeredAllowed = false`: Runic's windows are never layered.
* **Alternatives.** Reading it from the window: no Runic window is layered.
* **Cost of changing it.** One constant.

#### D42 · No dynamic depth bias

*28 December 2026, REN-6 checkpoint 1, step 2.*

* **Decided.** Phase A's `DrawListSetDepthBias` and `RenderPipelineSpec::depthBias` are removed: Godot's driver has no command for a dynamic depth bias (a pipeline's rasterization state holds its bias), and nothing in the Engine called them.
* **Alternatives.** Keeping them as a Runic addition: it needs an interface method and a dynamic state Godot does not have, for no caller.
* **Cost of changing it.** One command in the driver and one dynamic state, if a technique needs it.

#### D43 · The pipeline cache follows Godot

*28 December 2026, REN-6 checkpoint 1, step 2.*

* **Decided.** The pipeline cache is made only when the device has a `pipelineCachePath` (Godot's `pipeline_cache_enabled`); `DeviceInfo::pipelineCacheSize` (Godot's `pipeline_cache_size`: the cache's bytes at startup, then when last saved) replaces Phase A's `pipelineCacheBytesLoaded`; it is saved at the end only when it has grown, after querying its size, as Godot's `update_pipeline_cache` does. Its test checks Godot's meaning: an empty cache has its header's size, and a foreign or broken file starts an empty one.
* **Alternatives.** Keeping Phase A's field: a number Godot does not have, and the save without the size query broke on Godot's driver, which serializes the size the query set.
* **Cost of changing it.** One field and its test.

#### D44 · Godot's pipeline statistics are ported, off

*28 December 2026, REN-6 checkpoint 1, step 2.*

* **Decided.** Godot's `RECORD_PIPELINE_STATISTICS` (a CSV line per pipeline: name, hash, stage, specialization, glslang, re-spirv, time) is the constant `kRecordPipelineStatistics`, off as in Godot, with Godot's file and columns; its code is compiled in every build (D27).
* **Alternatives.** Leaving the `#if` block out: a part of Godot's file not ported.
* **Cost of changing it.** None.

#### D45 · Godot's patches to VMA through VMA's public interface

*28 December 2026, REN-6 checkpoint 1, step 2. Replaces [[#D22 · The AMD integrated-GPU allocation count is not ported|D22]].*

* **Decided.** Godot patches its copy of VMA twice for the driver; Runic's VMA is the pinned 3.5.0 download and third-party code is never edited, so each patch's effect is made through VMA's public interface. Patch 0003 (`vmaCalculateLazilyAllocatedBytes`) is the same sum from `vmaCalculateStatistics` over the memory types that are lazily allocated. Patch 0004 (`VMA_ALLOCATOR_CREATE_IGNORE_MAX_MEMORY_ALLOCATION_COUNT_BIT`, GH-125146) skips VMA's one check of `maxMemoryAllocationCount` on integrated AMD GPUs: VMA is built without that check (`VMA_DEBUG_DONT_EXCEED_MAX_MEMORY_ALLOCATION_COUNT 0`), and the `vkAllocateMemory` and `vkFreeMemory` the driver gives VMA make the same check, per device, unless the device is an integrated AMD GPU. VMA's other use of the count (it stops preferring dedicated allocations past three quarters of it) stays, as with Godot's patch.
* **Alternatives.** Godot's patches applied at fetch time: an edit of third-party code. A VMA release with the flag: none has it (3.5.0 is the newest). Nothing (D22): integrated AMD GPUs could fail allocations past the driver's count, and the lazily allocated memory would read 0.
* **Cost of changing it.** Two functions and a definition (`VulkanDriver.cpp`, `VulkanMemoryAllocator.cpp`).

#### D46 · The device keeps its API on Godot's driver until step 3

*28 December 2026, REN-6 checkpoint 1, step 2.*

* **Decided.** Step 2 replaces the driver whole, and the device (`RenderDevice`, Godot's `rendering_device`, step 3) keeps its public API: inside, it now does what Godot's `initialize` and `_execute_frame` do (the GPU choice with the type score and `RUNIC_GPU`, a main queue and a present queue when no family presents, a semaphore per frame for the separate present queue), makes shaders through the driver's shader container and its bytes (`shader_compile_binary_from_spirv`, then `shader_create_from_bytecode`), and calls Godot's driver for uniform sets, render passes, pipelines (a vertex format per layout) and screens. It still reflects shaders with slice 2's `ShaderReflection.cpp` for its own layout.
* **Alternatives.** Porting the device whole in the same step: 14,700 more lines of Godot in a step that could not be checked in pieces (P5).
* **Cost of changing it.** None: step 3 replaces this code with Godot's.

#### D47 · A screen's image count is the count the device asked for

*28 December 2026, REN-6 checkpoint 1, step 2.*

* **Decided.** Godot's driver does not report how many images a swap chain has; `ScreenInfo::imageCount` records the count the device asks for (the frames in flight and one more, Godot's desired count).
* **Alternatives.** A driver method that returns the count: not in Godot's interface. Dropping the field: the client and the tests print it.
* **Cost of changing it.** One field.

#### D48 · A device without a window asks for no surface extension

*28 December 2026, REN-6 checkpoint 1, step 2.*

* **Decided.** Godot always has a window, so it always asks for `VK_KHR_swapchain` (required) and `VK_EXT_swapchain_colorspace`. Runic's tests and tools make devices without a window, where the context asks for no surface extension (D29), and both extensions need `VK_KHR_surface`: the validation layer reports them. The device asks for the swap chain extension, and the context for the color spaces, only when surfaces are enabled.
* **Alternatives.** Always asking for `VK_KHR_surface` too: a headless machine may have no surface extension at all. Keeping Godot's requests: a validation error in every test without a window.
* **Cost of changing it.** Two conditions.

#### D49 · Every buffer is a copy source and destination

*28 December 2026, REN-6 checkpoint 1, step 2.*

* **Decided.** Godot's buffer functions (`vertex_buffer_create`, `storage_buffer_create`…) give every buffer the transfer-from and transfer-to usages, since the device's updates and reads go through staging copies; the step-2 device gives them to every buffer it makes, until step 3 brings those functions.
* **Alternatives.** Phase A's usages per kind of buffer: the validation layer reports copies into buffers without the usage.
* **Cost of changing it.** None: step 3 replaces it.

#### D50 · Step 3 lands as one commit; its parts wait on phase/b as files

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot's device (`rendering_device`, 12,650 lines with its header) and its graph (`rendering_device_graph`, 3,853) replace Phase A's device and graph together, and every caller of the device moves to Godot's API in the same commit; until it builds, the parts are committed under `phase-b/wip-ren6-step3/`, which no build reads (as step 2, D4).
* **Alternatives.** A device and a graph committed separately: neither builds without the other. Keeping Phase A's API in front of Godot's class: a second API to maintain, and not Godot's.
* **Cost of changing it.** None.

#### D51 · Godot's RID and RID_Owner whole in Core, with typed handles

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** RunicDocs › Godot-derived code makes RID and RID_Owner "typed handles with a generation, in chunked pools as fast as RID_Owner": `Core::Rid` is Godot's RID whole, `Core::TypedRid<Tag>` names its kind (explicit from a `Rid`, a `Rid` wherever Godot takes any id), and `RidOwner`, `RidPtrOwner` and `RidAlloc` are Godot's pools whole (chunks that never move, a free list, a validator per element as its generation), with Godot's tests. Core is their home, as Godot's `core/templates` (the text and audio ports share them). The device's handles keep Phase A's names (`BufferId`, `TextureId`, `ShaderId`…). The validators come from one process-wide atomic counter, as Godot's `base_id`.
* **Alternatives.** A Renderer-private copy: the text and audio ports would need another. A counter per pool instead of the process-wide one: a constructor argument per pool, and ids no longer unique across pools.
* **Cost of changing it.** The counter: one argument per pool.

#### D52 · Screens are keyed by Godot's window ids

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** The device's screens use Godot's `WindowId` and the device hands a window's surface to the context (`WindowCreate`, `WindowDestroy`), which Godot's display server does; Runic has no display server holding the context.
* **Alternatives.** Screens keyed by Phase A's `ScreenId`: not Godot's API.
* **Cost of changing it.** Two functions.

#### D53 · Godot's Rect2i becomes Math::Rect2i

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot's `Rect2i` (core/math/rect2i) is ported whole into Math, which owns the math types; Phase A's `PixelRect` and `Region` go.
* **Alternatives.** A Renderer-private rectangle: the text, UI and audio ports would need another.
* **Cost of changing it.** None.

#### D54 · Godot's worker-pool tasks run on Core's worker pool

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** The graph's secondary command buffers and the pipeline cache's save, which Godot runs on its `WorkerThreadPool`, are jobs on the `Core::WorkerPool` the spec gives; without one they run on the calling thread.
* **Alternatives.** A thread of the device's own: a second pool beside Core's.
* **Cost of changing it.** None.

#### D55 · The public device is Godot's API, forwarding to Godot's whole class

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** `Runic::Renderer::RenderDevice` (public) offers Godot's public functions in Runic names and types and forwards each to `Detail::RenderingDevice`, Godot's whole class, private to the Renderer. Phase A's creation specs (`BufferSpec`, `TextureSpec`, `RenderPipelineSpec`…) go. Godot's script bindings (`_bind_methods`, the `RD*` wrappers, the `*_bind_compat_*` functions) stay out (RunicDocs › Godot-derived code › Left behind).
* **Alternatives.** One class with its state behind a pointer: every Godot body rewritten to reach its state through it. Godot's class itself public: its driver-side types would reach the public header.
* **Cost of changing it.** None.

#### D56 · Godot's error macros become the Renderer's error checks

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot's `ERR_FAIL_*`, `ERR_CONTINUE`, `ERR_PRINT`, `WARN_PRINT` and `CRASH_*` become the Renderer's `RUNIC_ERR_*` (`Source/Device/ErrorChecks.hpp`), one line each as Godot writes them, logging Godot's text with the file's area; Godot's error codes become `Core::Result` errors with Godot's text.
* **Alternatives.** Each check written out as an if, a log and a return (step 2's style): about 750 checks, three times the lines, and the port no longer reads side by side with Godot. A Core port of Godot's `error_macros.h`: Godot's core is left behind.
* **Cost of changing it.** None.

#### D57 · Godot's shader include database and glslang entry point

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** `ShaderIncludeDB` is ported (`Source/Shaders/ShaderIncludeDb`) with Godot's process-wide registry; the GLSL compiler gains Godot's `compile_glslang_shader` (language and SPIR-V versions from the driver's container format, debug information from the spec).
* **Alternatives.** A registry the device owns: Godot's includes are registered before any device exists.
* **Cost of changing it.** The registry: one object to pass.

#### D58 · Godot's settings come from the device's spec

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** What Godot's device reads from its project settings, command line, OS and Engine singleton is a `RenderDeviceSpec` field with Godot's default (frame queue size, staging buffer sizes, timestamp count, pipeline cache…); `GODOT_RG_REORDER` and `GODOT_RG_FULL_BARRIERS` are `RUNIC_RG_REORDER` and `RUNIC_RG_FULL_BARRIERS`, read as Phase A reads `RUNIC_GPU`. Godot's `get_singleton` is not ported: the program owns its devices.
* **Alternatives.** A settings registry the device reads: Runic's settings are typed values a program passes.
* **Cost of changing it.** None.

#### D59 · Godot's MurmurHash3 helpers, PagedAllocator and SpinLock join Core

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** `hash_murmur3_one_32`, `hash_murmur3_one_64` and `hash_fmix32` (`Core/Public/HashFunctions.hpp`), `PagedAllocator` and `SpinLock` are ported into Core beside RID (D51): Godot's uniform set cache, its driver and its scene code use them. Their tests check Godot's hash values and the pool under eight threads. The device first had the hashes in its own file; Math's `Rect2i` keeps a private copy (Math cannot depend on Core).
* **Alternatives.** Copies in each file that hashes: the same code in many places. Core's own pools: not Godot's costs.
* **Cost of changing it.** None.

#### D60 · Godot's grouped profiler zones on Core's zones

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot's `GodotProfileZoneGroupedFirst`, `GodotProfileZoneGrouped` and `GodotProfileZoneGroupedEndEarly` become the Renderer's `RUNIC_RENDER_ZONE_GROUPED*` (`Source/Device/ProfileZones.hpp`) on Core's zones: one zone per group at a time, each ending where the next begins, shown in the CPU timeline and in Tracy in development builds. The zones are named after the Runic calls they time.
* **Alternatives.** A grouped zone in Core's `CpuTimeline.hpp`: a change to Core for one module's use.
* **Cost of changing it.** Ten lines moved, one include per user.

#### D61 · The frame number for timestamps comes from the caller

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot tags each frame's timestamps with `Engine::get_frames_drawn`; the device takes it from its caller (`SetEngineFramesDrawn`), since Runic has no Engine singleton.
* **Alternatives.** The device's own count of frames: a different number from the one the profiler shows.
* **Cost of changing it.** One line.

#### D62 · Godot's uniform set cache comes forward, without a singleton

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** `UniformSetCacheRD`, planned for step 5, is ported now (`Source/Storage/UniformSetCacheRd`), because the device's `texture_replace_rid` calls it. It registers itself with its device (Godot's singleton), each entry knows its cache so the invalidation callback needs no global, and the device checks that a cache exists (Godot's always does). Its script binding (`get_cache_array`) stays out.
* **Alternatives.** Leaving `texture_replace_rid` without the cache until step 5: a stand-in. A singleton as in Godot: RunicDocs' no-singleton rule.
* **Cost of changing it.** None.

#### D63 · The driver's bookkeeping goes back to Godot's paged pool

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Replaces D36. Godot's driver keeps its buffer, texture, shader and other infos in one `PagedAllocator` of `VersatileResource`; step 2 used `new` and `delete`, because the pool was not in Core. Now that it is (D59), `VersatileResourceTemplate` is ported into the driver interface and the Vulkan driver uses it as Godot does.
* **Alternatives.** Keeping `new` and `delete`: a heap allocation per resource, not Godot's costs (RunicDocs › Godot-derived code: containers keep Godot's costs).
* **Cost of changing it.** None.

#### D64 · A device made for a window is Godot's main instance

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot's main instance is its singleton device with a main window: it prints the header, keeps the pipeline cache and may not `submit` or `sync`. Runic has no singleton, so a device made for a window is the main instance (two at once would both be). The spec's `pipelineCachePath` is the folder Godot calls `user://vulkan/`, and the file is named as Godot names it, `pipelines.<rendering method>.<device>[.editor].cache` (the spec gains Godot's rendering method, `forward_plus` by default). Phase A's pipeline cache test moves to an offscreen window.
* **Alternatives.** Every device the program makes as a main instance: devices without a window would keep the cache too, which Godot never does.
* **Cost of changing it.** One condition.

#### D65 · The callers move to Godot's API in the same step

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** The DevOverlay's ImGui renderer, the editor's ImGui renderer and shell, RunicClient and the RunicEditor move to Godot's device API in the step's commit (RunicEngine 3e7d3e9), because the step replaces Phase A's API and every commit builds and passes ([[Active development problems#P20 · Step 3 builds only with every caller moved|P20]]). These are changes outside the Renderer in a Renderer package; each module's `ARCHITECTURE.md` records its part.
* **Alternatives.** A layer keeping Phase A's API on top of Godot's: a second API to keep and to remove later, and callers that do not show Godot's. Stopping for the owner: the run's rule lets a change that can be undone go ahead, recorded.
* **Cost of changing it.** None: each caller's change can be read on its own in the commit.

#### D66 · The ImGui renderers draw an index array per command

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot's `draw_list_draw` takes no index offset, so both ImGui renderers make an index array per ImGui command over the frame's index buffer (Godot's `index_array_create`, at the command's offset, with its count) and free them at the next upload. Each renderer makes a pipeline per framebuffer format, the first time a target of that format draws, with one color attachment.
* **Alternatives.** An index buffer per command: more buffers and uploads. Index arrays kept across frames by offset and count: fewer creations, and a cache to empty whenever the buffer grows.
* **Cost of changing it.** Local to the two renderers.

#### D67 · The forward renderer's passes on Godot 4.8's device calls

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** The forward renderer's passes begin their draw lists with Godot 4.8's draw flags: the shadow atlas clears depth inside its rectangle (a `Rect2i`), the depth prepass clears everything, the opaque pass clears color, the alpha and tonemap passes load. The tonemapper makes its pipeline per framebuffer format, as Godot's `PipelineCacheRD` does, so a target of any format can be tonemapped.
* **Alternatives.** One tonemap pipeline for the render target's format, as Phase A had: a target of another format would need its own path.
* **Cost of changing it.** None: steps 5 and 6 port Godot's storage and scene renderer whole.

#### D68 · A few helpers beside Godot's public API

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** The public `RenderDevice` adds to Godot's API only what Runic's callers need and Godot gets elsewhere: `Create` (whose window becomes Godot's main window), `WindowCreate` and `WindowDestroy` (D52), `ValidationMessages` with `ValidationReport.enabled` (whether the validation layer is checking), `CreateLocalDevice`, `SetEngineFramesDrawn` (D61), and the free functions `FreeRidIfValid` (frees an id Godot's `*_is_valid` says is live), `SpanOfOne`, `BytesOf` and `BytesOfValue` (where Godot builds a `VectorView` or a `PackedByteArray`).
* **Alternatives.** Each caller writing these out: the same lines in every caller.
* **Cost of changing it.** None.

#### D69 · The graph keeps EDT-1's fix and leaves REN-4's out

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot 4.8's graph has the gap Phase A fixed in EDT-1: it gives a write's memory dependency to the first reader only, and a later reader that depends on less sorts into an earlier level, ahead of that barrier. `RenderGraphTest.EveryReaderOfAWriteWaitsForItEvenWhenReorderedFirst` fails without the fix, so the fix stays ([[Active development problems#P26 · Godot 4.8's graph still has the gap EDT-1 fixed|P26]]). Phase A's REN-4 change (a frame's first use of a resource waits on the previous frame's write) is not brought back: Godot gives the buffers it rewrites every frame a copy per frame, and with the validation layer's synchronization checks on, no test shows a hazard without it.
* **Alternatives.** Godot's graph unchanged: the test fails, and the editor's two screens read an uploaded index buffer with no barrier. REN-4's change kept as well: a change to Godot's algorithm that no test needs.
* **Cost of changing it.** REN-4's change is eight lines, if steps 5 and 6 find a buffer rewritten every frame without Godot's copies.

#### D70 · The graph's tests read the levels from Godot's labels

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot's graph has no statistics API; when a label was pushed, it names each level it records ("name (L<n>) (Kinds)"), so the graph's tests count the levels and their kinds from the recording driver's label calls. A test helper records a past frame first, so the trackers are past their first use, as in a running program, and a new test shows the first use's barrier from no access.
* **Alternatives.** A Runic statistics accessor on the graph: a change to Godot's class for the tests alone.
* **Cost of changing it.** The tests' helpers.

#### D71 · Windowless tests submit and sync; the pipeline cache's tests open an offscreen window

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** A device made without a window is not Godot's main instance and may submit and sync (D64), so the windowless GPU tests submit and sync, or read data back (Godot's `texture_get_data` and `buffer_get_data` flush first). Only a main instance keeps the pipeline cache, so its tests open an offscreen SDL window and check the file Godot writes, `pipelines.<rendering method>.<device>.cache`.
* **Alternatives.** A test-only switch letting a windowless device keep the cache: a branch Godot does not have.
* **Cost of changing it.** The tests.

#### D72 · The programs count the frames they draw

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot's `get_frames_drawn` counts every frame the device begins, the frames it flushes when a swap chain is made or resized included. RunicClient and the editor count the frames they present for their exit line ("RUNIC: renderer: 60 frames drawn"), and RunicClient logs its screen's size once, after the first prepare has made the swap chain (Phase A's device printed it).
* **Alternatives.** The programs' checks on Godot's count: the number would depend on how many resizes a run sees.
* **Cost of changing it.** A counter per program.

#### D73 · Phase A's handle pool stays for the storage until steps 5 and 6

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** The device's resources are Godot's RIDs in `RidOwner` pools (D51). Phase A's `HandlePool` no longer serves the device, but the Renderer's texture, mesh and material storage still keep their records in it, so it moves from `Source/Device/` to `Source/Storage/` until steps 5 and 6 port Godot's storage, which uses `RID_Owner`.
* **Alternatives.** Moving the storage onto `RidOwner` now: rewriting code that steps 5 and 6 replace with Godot's.
* **Cost of changing it.** None: it goes in steps 5 and 6.

#### D74 · The editor's other windows count up from the main window's id

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** The editor's main window is the device's `kMainWindowId` (Godot's `MAIN_WINDOW_ID`), and each window ImGui opens beside it takes the next id (`kMainWindowId + 1` onward), made and freed with `WindowCreate` and `WindowDestroy`.
* **Alternatives.** ImGui's own viewport ids: hashes, where Godot's window ids are small numbers counted from the main window's.
* **Cost of changing it.** One counter.

#### D75 · Material shaders hand their SPIR-V to Godot's shader creation

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Phase A's `ShaderReflection` (slice 2's part of Godot's shader container) is removed: the device reflects a shader through the driver's shader container, as Godot's `shader_create_from_spirv` does, so a material shader's result gives its SPIR-V stages (`MaterialShaderResult::SpirvStages`), and tests read a shader's reflection from the container.
* **Alternatives.** Keeping Phase A's reflection beside the container's: two reflections of every shader.
* **Cost of changing it.** None.

#### D76 · The files that take Godot's macros carry its license

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** `ErrorChecks.hpp` (Godot's error macros and their texts, from `error_macros.h` and `error_list.cpp`) and `ProfileZones.hpp` (Godot's grouped zones, from `profiling.h`) carry Godot's MIT header and a line of origin, as every derived file does: their bodies are Runic's, but their interface and texts are Godot's.
* **Alternatives.** Treating them as Runic's own code: Godot's texts would be copied without its notice.
* **Cost of changing it.** Two headers.

#### D77 · A scan keeps Godot's license headers whole

*28 December 2026, after REN-6 checkpoint 1, step 3.*

* **Decided.** `cmake/checks/GodotHeaderScan.cmake` fails on a derived file whose license header or line of origin is missing or changed (`checks.godot_header_broken` on a fixture, `checks.repository_godot_headers` on the repository: 111 derived files), after three kinds of broken headers were found ([[Active development problems#P30 · Godot license headers that lost a line|P30]]). It accepts an origin line the formatter wrapped, which its package joins later ([[Active development problems#P14 · Origin notes on two lines in files outside the step|P14]]). RunicEngine 7e6b826.
* **Alternatives.** Reading each header by eye before a commit: what missed the three.
* **Cost of changing it.** One script and two tests to remove.

#### D78 · The default depth texture's value is a constant

*28 December 2026, REN-6 checkpoint 1, step 3.*

* **Decided.** Godot's `TextureStorage` fills its default depth texture with `Math::make_half_float(1.0f)`; the port writes the value as a named constant (`kHalfFloatOne`, `0x3C00`) until a port needs Godot's conversion itself, which then replaces it. Godot writes this half float into a 16-bit unorm texture, which is kept ([[Active development problems#P31 · Godot's default depth texture holds a half float in a unorm format|P31]]).
* **Alternatives.** Porting `make_half_float` into Math now: a Math change for one constant.
* **Cost of changing it.** One line.

#### D79 · Godot's CryptoCore comes whole, on Godot's own Mbed TLS

*28 December 2026, REN-6 checkpoint 1, step 4.*

* **Decided.** Godot's shader cache names its folders and files with SHA-256 and SHA-1 (`CryptoCore` and `String::sha256_text`, `sha1_text`). Godot's `core/crypto/crypto_core` comes whole into Runic::Core (`Public/CryptoCore.hpp`, `Source/Crypto/`), with the hash texts of Godot's String and the get_entropy of its Linux and BSD, Windows and macOS platforms, on Mbed TLS 4.1.2, the version Godot 4.8 carries. The recipe fetches Mbed TLS's official release file (it carries TF-PSA-Crypto and the generated files), pinned with the SHA-256 Mbed TLS publishes in its release notes, and builds the "light" source list of Godot's `core/crypto/SCsub` under Godot's configuration headers (`RunicPsaConfig.h`, `RunicMbedtlsConfig.h`, `threading_alt.h`) and Godot's platform functions (zeroize, the entropy source, the threading layer). It is an object library whose objects join Core's archive, so the library and Core's platform functions resolve each other in one archive, as in Godot's core. Godot's MSVC patch to Mbed TLS (`pk.h`) is not applied: third-party code is never edited, and no Windows build runs yet. RunicEngine 61ced99.
* **Alternatives.** Runic's own SHA-1 and SHA-256 code in Core: not Godot's library, and the cache's file names would rest on code no Godot test checks. Hashing with xxHash from the zstd recipe: changes the names Godot's cache files have. Porting only the hash functions of `crypto_core`: the port takes Godot's file whole. Mbed TLS from its git tag: the tag lacks the TF-PSA-Crypto submodule and the generated files.
* **Cost of changing it.** One recipe and seven files of Core; the shader cache's keys follow whatever hashes Core offers.

#### D80 · CryptoCore is initialized once per process, by the entry point

*28 December 2026, REN-6 checkpoint 1, step 4.*

* **Decided.** Godot initializes CryptoCore in `register_core_types` and finalizes it in `unregister_core_types`. In Runic the entry point's `RunMain` (Runic::Application) does both, around the program's whole life; tests and tools that use CryptoCore call it themselves. A cross-module change for one Core package (Application's `EntryPoint.cpp` and its `ARCHITECTURE.md`). RunicEngine 61ced99.
* **Alternatives.** Initializing on first use inside each CryptoCore function: hides an order Godot makes explicit and needs a lock on every call. Initializing it when the render device is created: the first user today, but not the only one Godot has (random bytes, AES).
* **Cost of changing it.** One class in `EntryPoint.cpp`.

#### D81 · The engine's version and commit come from Core, written at every build

*29 December 2026, REN-6 checkpoint 1, step 4.*

* **Decided.** Godot's ShaderRD hashes the engine's version and commit (`GODOT_VERSION_NUMBER`, `GODOT_VERSION_HASH`) into the names of its cache files, so a new build never reads an older build's shaders. Runic::Core gains `EngineVersion.hpp` (`EngineVersionNumber`, `EngineVersionHash`): the number is RunicEngine's project version, the hash the commit git reports, written into the build folder at every build by a target that rewrites the file only when its text changes, as Godot's build writes `version_hash.gen.cpp`. ShaderRD hashes them under Godot's labels (`[GodotVersionNumber]`, `[GodotVersionHash]`). Runic's own code, not derived from Godot's. RunicEngine f653f78.
* **Alternatives.** Godot's own version and commit (4.8-stable, 6b1d992) as constants: a change to Runic's port would not change the cache's names, and an old shader could be read. Reading the commit when CMake configures: a new commit without a new configure would keep the old hash. A version inside the Renderer: Godot's `core/version.h` is core's, and its other readers (the editor, project files, crash reports) come later.
* **Cost of changing it.** One header, one generated file and one target in Core's `CMakeLists.txt`.

#### D82 · ShaderRD whole, with Godot's build script run when a shader is made

*29 December 2026, REN-6 checkpoint 1, step 4.*

* **Decided.** Godot's `shader_rd.h` and `.cpp` are ported whole into `Renderer/Source/Shaders/ShaderRd` (every function in Godot's order, with its checks and messages). Godot's build runs `glsl_builders.py` on each `.glsl` file and generates a ShaderRD class whose constructor passes the stages' text to `setup`. Runic embeds the `.glsl` files as text, so the script's part (`include_file_in_rd_header`, `build_rd_header`) is `BuildRdShaderCode`, run when a shader is made, and `GeneratedShaderRd` stands for the generated classes. The part of ShaderRD that needs no device (`_add_stage`, `_build_variant_code`, `_build_variant_stage_sources`) is `ShaderTemplate`, which `ShaderRd` owns and the bake tool runs ahead of time: the ten baked shader headers came out byte for byte the same. A version's groups compile as group tasks on the device's worker pool (Core's `WorkerPool` stands for Godot's WorkerThreadPool, D58), each task drawing variants from a shared counter as Godot's do; without a pool, on the calling thread. What Godot reads from its singletons comes from the device's spec (`renderingDriver` is new, for `OS::get_current_rendering_driver_name`) through two getters on the device (`GetSpec`, `GetWorkerPool`). The cache folders and the set of embedded versions are statics, as Godot's are. Godot's `_decompress_code` (the compressed text of its generated headers) is not taken. RunicEngine f653f78.
* **Alternatives.** Generating a C++ class per `.glsl` file at build time, as Godot's build does: a generator and a header per file for text the program already holds, and the class's only content is its call to `setup`. Keeping Phase A's template reader beside ShaderRD: two readers of one format that would drift (D83). Compiling the groups with `std::async` or threads of ShaderRD's own: Godot uses its pool, and Runic's pool is Core's. Settings per ShaderRD instead of statics: Godot sets them once for the process.
* **Cost of changing it.** `BuildRdShaderCode` and `GeneratedShaderRd` would give way to generated classes; the rest is Godot's.

#### D83 · Phase A's material compile gives way to ShaderRD

*29 December 2026, REN-6 checkpoint 1, step 4.*

* **Decided.** Phase A's `ShaderTemplate::Parse` and `Build`, `BuildMaterialVariant`, `CompileMaterialShader` and `MaterialShaderResult` are removed. `TranslateMaterialShader` stays (the front half of Godot's `ShaderData::set_code`). The scene shader makes its ShaderRD from the scene template and a version per material (`version_create`, `version_set_code`, `version_get_shader`), as Godot's `SceneShaderForwardClustered` does, and a material's shader data frees its version. The template reader now reads as Godot's build script: text before the first section is dropped (Phase A reported it), an unknown `#[name]` is code, a file may hold compute beside other sections (ray tracing wins over compute, compute over vertex and fragment), and an include stops at a file the stage already holds (no depth limit). Runic keeps one difference, for REN-2's Done when: `#line` directives where a stage's lines jump, so glslang's errors name their file and line; Godot's build writes none and relies on the numbered code `compile_stages` prints, which Runic prints too. The tests moved with it: `MaterialShader.*` translate and draw through a ShaderRD version, `ShaderTemplate.*` test Godot's reading, `ShaderRd.*` are new. RunicEngine f653f78.
* **Alternatives.** Keeping `CompileMaterialShader` as a shortcut over ShaderRD: a second path to the same result, which Godot does not have. Keeping Phase A's error for text before the first section: Godot's build drops it, and the port follows Godot.
* **Cost of changing it.** The scene shader's two functions and the material tests.

#### D84 · Godot's editor-only code compiles in Runic's development builds

*29 December 2026, REN-6 checkpoint 1, step 4.*

* **Decided.** Godot compiles the editor's side of its shading language (`EditorLanguage`, `ShaderLanguage::complete`, `ShaderPreprocessor::preprocess_for_editor`) only in editor builds (`TOOLS_ENABLED`). Runic compiles it with `RUNIC_DEVELOPMENT_BUILD`, Core's flag (1 in development builds: the RunicEditor and the development programs; 0 in shipping builds), so a shipping build carries none of it, as RunicDocs' client package check asks of editor-only code; its tests run in development builds only. RunicEngine e7b4661.
* **Alternatives.** Compiling it always: shipping programs would carry code only the editor calls, which Godot leaves out. A switch of the Renderer's own: a second line where Core's flag already draws one. Leaving it to the editor's package (EDT): the port takes Godot's files whole, and these functions are in `shader_language.cpp` and `shader_preprocessor.cpp`.
* **Cost of changing it.** One condition in three headers and two source files, and the tests' guards.

#### D85 · A material's preprocessor error goes on to the parser, as in Godot's Shader::set_code

*29 December 2026, REN-6 checkpoint 1, step 4.*

* **Decided.** Godot 4.8 splits the preprocessor's entry point in two: the runtime's `preprocess(code, filename, result, includes)` gives no error text, and when it fails `Shader::set_code` hands the code as written to the RenderingServer, whose parser reports the first directive ("Tokenizer: Unknown character #35: '#'") at its line; the editor's `preprocess_for_editor` gives the preprocessor's own message. `TranslateMaterialShader` now does what `Shader::set_code` does (test `MaterialShader.APreprocessorErrorIsReportedAtTheDirective`); Phase A's diagnostic gave the preprocessor's message. RunicEngine e7b4661.
* **Alternatives.** Keeping Phase A's message: the runtime entry point would keep Godot 4.7.2's merged signature, which 4.8 split. Asking `PreprocessForEditor` for the message in development builds: a material's diagnostic would depend on the kind of build.
* **Cost of changing it.** A few lines in `TranslateMaterialShader`.

#### D86 · Godot's completion types in Runic types

*29 December 2026, REN-6 checkpoint 1, step 4.*

* **Decided.** Godot's `EditorLanguage` completion types (`core/object/editor_language.h`, new in 4.8: `CompletionKind`, `CompletionLocation`, `TextEdit`, `CompletionOption`) come into `Renderer/Source/Shaders/EditorLanguage.hpp`, without an option's `default_value` (a Variant that only GDScript fills; Runic has no Variant) and without the class's script functions (`complete_code`, `lookup_code` and the rest belong to Godot's script editor). The cursor is the byte 0xFF (Godot's U+FFFF; UTF-8 text never holds that byte), as Phase A's parser had it, and the call hint marks its argument with the same byte. The parser's maps are unordered here, so an identifier's options come sorted by name (Godot's HashMap keeps the order they were found in; its editor sorts them). The include-path callback is a `std::function` (Godot's is a function pointer). RunicEngine e7b4661.
* **Alternatives.** U+FFFF's UTF-8 bytes as the marks: valid text a shader could hold. An insertion-ordered map for the options: the order Godot finds them in comes from its own HashMaps, which the parser's unordered maps do not keep anyway. A stand-in for `default_value`: nothing would read it.
* **Cost of changing it.** The header and one constant; the options' order is one container.

#### D87 · Godot's RenderingServer enums are public, with a namespace alias

*29 December 2026, REN-6 checkpoint 1, step 5.*

* **Decided.** `servers/rendering/rendering_server_enums.h` comes whole into `Renderer/Public/RenderingServerEnums.hpp` (namespace `Runic::Renderer::RenderingServerEnums`), public as the device's enums are (`RenderDeviceTypes.hpp`, step 1), since the public API takes Godot's settings (texture and instance types, light, environment and viewport settings) as the port reaches them. Godot's `#define RSE RenderingServerEnums` is a namespace alias (`RSE::`), and its deprecated `Features` enum, which Godot says was never used, stays out. RunicEngine 193e632.
* **Alternatives.** Private in `Source/Storage/`: each later package that puts a setting in the public API would move it. Runic's own enums for each public type, as Phase A wrote them in `SceneTypes.hpp`: a second name for each Godot value and a translation at the boundary.
* **Cost of changing it.** One include path in each file that uses it.

#### D88 · Godot's storage bases stay interfaces, filled checkpoint by checkpoint

*29 December 2026, REN-6 checkpoint 1, step 5.*

* **Decided.** Godot's storage bases (`servers/rendering/storage/`: `RendererUtilities`, `RendererTextureStorage`, `RendererMaterialStorage`, `RendererMeshStorage`, `RenderData`, `RenderSceneData`, `RenderSceneBuffers`) stay abstract classes the RD storage implements, as in Godot, without Godot's `Object` and bindings. Their data and code come whole (`Dependency`, `DependencyTracker`, the default clear color, the multimesh interpolation, the scene buffers' configuration). A base's methods for a later checkpoint's part (decals, the area light atlas, canvas textures, texture streaming) come with that part, so a base grows with its RD class, as RunicDocs › Godot port map says of the shared files. `RendererUtilities` comes whole in part 1: nothing implements it before part 6. RunicEngine 193e632.
* **Alternatives.** No bases, the RD classes alone (Runic has one renderer, so the virtual layer serves no second implementation): the structure would differ from Godot's, and Godot's diffs land in the bases. Every base whole at once: each pure virtual method needs its implementation in the same commit, which would pull the later checkpoints' parts into step 5.
* **Cost of changing it.** Removing the bases is mechanical: their methods move into the RD classes.

#### D89 · The storage's singletons become the renderer context

*29 December 2026, REN-6 checkpoint 1, step 5.*

* **Decided.** Godot's storage and caches reach each other through singletons (`TextureStorage::get_singleton()`, `FramebufferCacheRD::get_singleton()`, `RD::get_singleton()`, the RSG globals). RunicDocs › Godot-derived code makes the RSG globals the renderer context, and Runic has no globals: the framebuffer cache is an object the context holds, each of its entries names its cache, as the uniform set cache's do ([[Active development decisions#D62 · Godot's uniform set cache comes forward, without a singleton|D62]]), and `PipelineCacheRd::Setup` takes the device, since Godot's `PipelineCacheRD` lives in arrays, default-constructed, and reads the device's singleton. The storage parts that follow take the context the same way. RunicEngine 193e632.
* **Alternatives.** Singletons as in Godot: RunicDocs rules them out, and one process holds several devices (the editor's windows, the tests).
* **Cost of changing it.** None to plan for: it is RunicDocs' rule.

#### D90 · Step 5 in seven parts

*29 December 2026, REN-6 checkpoint 1, step 5.*

* **Decided.** The storage (about 18,700 lines of Godot) goes in seven parts, each read whole, built, checked on the three presets and committed on its own, as step 4 went in three: 1. the foundations (the RenderingServer enums, the dependency tracker, the framebuffer and pipeline caches, the forward ids); 2. Godot's `Image` where the runtime reaches it; 3. the texture storage's textures; 4. its render targets; 5. the material storage with the global and instance shader uniforms; 6. the mesh storage with the multimesh interpolation and the surface packing, and the storage's utilities; 7. the render scene buffers and data. The order follows what each part reads. A function of these files that calls a later checkpoint's module (copy effects, lights, fog and GI, decals, particles, skeletons, texture streaming, the canvas) comes with that checkpoint, and the Renderer's `ARCHITECTURE.md` names each.
* **Alternatives.** One commit for the whole storage: a single unchecked stretch of about 18,700 lines. The parts in Godot's file order: the texture and material storages read each other, so one would wait for the other's commit anyway.
* **Cost of changing it.** None: the parts are a schedule, not code.

#### D91 · Godot's Image moves to Core

*29 December 2026, REN-6 checkpoint 1, step 5, part 2.*

* **Decided.** Godot's `Image` (`core/io/image`), which IMP-1 and IMP-3 wrote in Runic::Importer, moves to Runic::Core (`Public/Image.hpp`, `Source/Image/`), where Godot keeps it: the texture storage (part 3), the compositor, the scene renderer, GI, sky and the effects read, convert and decompress images at run time, and the Renderer may not link the Importer, a tool that never ships. Part 2 adds what the texture storage calls: `decompress`, `fill`, `convert_ra_rgba8_to_rg`, `validate_3d_image` and its text, and Godot's static mipmap offsets. Its tests move with it; the compression tests stay with the Importer's compressors. A change across three modules (Core, the Importer, the Renderer), recorded here as the run note asks. RunicEngine 02e97d5.
* **Alternatives.** Runic::Assets, which the Renderer and the Importer may both use: Assets loads cooked data, and Godot's Image is core. A second Image in the Renderer: two copies of Godot's code to keep on 4.8. The Renderer linking the Importer: the catalog forbids it, and a tool would ship.
* **Cost of changing it.** Moving four files and their includes again.

#### D92 · Godot's decompressors live in the Renderer, and their libraries ship

*29 December 2026, REN-6 checkpoint 1, step 5, part 2.*

* **Decided.** Godot's bcdec, etcpak and astcenc modules set Image's decompress hooks in every build. Here their code is the Renderer's (`Source/ImageCodecs/`), the only runtime module that decompresses (the texture storage, when the device cannot sample a format). bcdec comes pinned at Godot's commit (80859ed, version 0.985, MIT or Unlicense; Godot uses it for the same job, so the rule for new pins allows it); etcpak and astc-encoder, development-only until now (the Importer's compressors), ship with the Renderer; ConvectionKernels stays with the Importer, since Godot decompresses BPTC with bcdec. RunicEngine 02e97d5.
* **Alternatives.** In Core beside Image, as Godot links them in every build: every program, the servers included, would link three codec libraries for images a server never decodes. A module of their own: a new row in RunicDocs' Engine modules table, an owner decision. No decompression, the device's formats only: Godot's texture storage decompresses what a device lacks (ETC2 and ASTC on most desktop GPUs, BC on most mobile ones).
* **Cost of changing it.** Moving three files and their links.

#### D93 · Godot's codec hooks become a table the caller passes

*29 December 2026, REN-6 checkpoint 1, step 5, part 2.*

* **Decided.** Godot's Image keeps its codecs in static function pointers (`_image_compress_bc_func` and the other compressors, `_image_decompress_bc` and the other decompressors) that its modules set when the engine starts. Here `Core::ImageCodecs` holds the same ten entries, and `Image::Compress`, `CompressFromChannels` and `Decompress` take it: the Importer passes `ImageCompressors()`, the Renderer `ImageDecompressors()`. An unset entry is a codec the build lacks: `Compress` fails with the reason, `Decompress` fails as Godot's `ERR_UNAVAILABLE`. The compressors keep IMP-1's `Result` where Godot's return nothing. RunicEngine 02e97d5.
* **Alternatives.** Godot's static pointers, set once by each module: globals (RunicDocs' rule: none), and a test or a program would depend on which modules ran their setup. A registry object in Core that the entry point fills: the same table, one more object every caller reaches.
* **Cost of changing it.** One parameter on three functions and their callers.

#### D94 · Godot's own third-party files come as pinned files

*29 December 2026, REN-6 checkpoint 1, step 5, part 2.*

* **Decided.** Godot's etcpak decompressor calls block decoders that Godot wrote "based on the code from the original repository" (`thirdparty/etcpak/DecodeRGB.cpp` and `.hpp`, BSD-3-Clause, etcpak's), which etcpak's 2.1 release does not have. They come pinned as an archive would: `runic_fetch_files` (new in `cmake/RunicThirdParty.cmake`, documented in `cmake/README.md`) downloads each from Godot's repository at 6b1d992 with its SHA-256 into `external/godot-etcpak-decode-6b1d9928/`, and the `etcpak_decode` recipe builds them over etcpak 2.1's tables, which are byte for byte Godot's copy. Third-party code stays unedited and out of git. RunicEngine 02e97d5.
* **Alternatives.** etcpak 2.1's own whole-image decoders (`Decode.cpp`), one block at a time through a block-sized buffer: not Godot's code, and `Decode.cpp` pulls in etcpak's older bcdec beside Godot's. Godot's two files copied into the Renderer: third-party code in the repository, against the rule for `external/`. Godot's whole repository as a pinned archive: some 40 MB for two files.
* **Cost of changing it.** One recipe.

#### D95 · Third-party code compiles with warnings off, as Godot builds its thirdparty folder

*29 December 2026, REN-6 checkpoint 1, step 5, part 2.*

* **Decided.** Part 2's first check found 7 warnings under Clang, all in etcpak 2.1's own `ProcessRGB.cpp` (a shift past 32 bits, a `!` without parentheses): moving etcpak's target to the Renderer's build compiled it again, and the warnings had been there since IMP-3, hidden in later logs by builds that did not recompile it. Godot builds its `thirdparty` folder with warnings off (`env_thirdparty.disable_warnings()` in each module's build script), and Runic never edits third-party code. So every third-party library the build compiles (not an interface or imported target) now compiles with `-w` (`/w` with MSVC), set where a recipe's targets are marked `SYSTEM` (`cmake/RunicThirdParty.cmake`, `cmake/README.md`); Runic's own targets keep every warning, as errors on the CI presets. The three presets ran again on the commit. RunicEngine 02e97d5.
* **Alternatives.** The flag on etcpak alone: the next library with a warning would surprise the same way. Leaving the warnings and counting only Runic's: the checks' count would include code nobody here may change. Patching etcpak: third-party code is never edited.
* **Cost of changing it.** One `if` in one function.

#### D96 · Godot's Ref<Image> becomes a Core::Image value

*29 December 2026, REN-6 checkpoint 1, step 5, part 3.*

* **Decided.** Godot's texture storage passes images as `Ref<Image>`, a reference-counted pointer, and `_validate_texture_format` returns either the image it was given or a converted copy. Here an image is a `Core::Image` value (part 2 made Godot's Image a value type in Core), a null `Ref` an empty image (Godot's `p_image.is_null()` checks become `IsEmpty()`), and `ValidateTextureFormat` returns a reference to the image or to the converted copy, which the caller holds in a variable of its own; Godot's `Vector<Ref<Image>>` is a span of images, and where Godot builds a vector of the validated images, the converted copies live in a vector beside it. Every call reads and converts exactly what Godot's does. RunicEngine 03e0a72.
* **Alternatives.** `std::shared_ptr<Core::Image>` as Godot's `Ref`: every image the editor, the importer and the renderer hand over would be a heap object shared by pointer, for a sharing nothing here needs. Returning a new image always: a copy of every texture's pixels when Godot copies none.
* **Cost of changing it.** Every signature of the storage that takes an image, and their callers (the scene renderer's facade, the debug layer).

#### D97 · Godot's shared storage files are split by part, each deferred function named in place

*29 December 2026, REN-6 checkpoint 1, step 5, part 3.*

* **Decided.** `texture_storage` (6,464 lines with its base's 218) holds textures, render targets, decals and their atlas, the area light atlas, the drawable textures' blit and mipmaps and the canvas textures, which call modules later parts and checkpoints bring. Part 3 ports everything that calls nothing later, in Godot's order; each function that waits has a comment where Godot has it, naming what brings it: the render targets and their SDF shader (part 4, with Phase A's render targets kept until then), the canvas texture info, the texture blit shader and the drawable textures' blit and default material (the material storage, part 5), the drawable textures' mipmaps (the copy effects, checkpoint 5), the area light atlas's update (the lights, checkpoint 3), the decals, their atlas's update and their data (checkpoint 6). D90's rule, applied to a file. RunicEngine 03e0a72.
* **Alternatives.** Stubs that log "not yet" for each deferred function: code that is not Godot's, to delete later. The whole file in one part, with the modules it calls ported first: the port's order turned around, checkpoints 3, 5 and 6 inside checkpoint 1.
* **Cost of changing it.** None to undo; each later part adds its functions where the comments stand.

#### D98 · Godot's half floats and rotate_90 come into Core

*29 December 2026, REN-6 checkpoint 1, step 5, part 3.*

* **Decided.** The texture storage writes half floats with Godot's `Math::make_half_float` (the default depth texture's 1.0, the RGB10A2 expansion in `texture_2d_get`), and its 3D placeholder turns an image with `Image::rotate_90`. MATH-2 left `math_funcs.h`'s half floats to the module that needs one, with its origin; Image (Core) and the texture storage (Renderer) both do, so they go in Core (`Public/HalfFloat.hpp`: `halfbits_to_floatbits`, `halfptr_to_float`, `half_to_float`, `make_half_float`, exactly Godot's), and replace Core's own conversions, which rounded to the nearest half where Godot's truncate and flush to +0 what a half cannot hold normalized: an image converted to a half format now holds Godot's values, and Core's image tests pass unchanged. `rotate_90` joins Core's Image, with `ClockDirection` from `math_defs.h`. A change across two modules, recorded here as the run note asks. RunicEngine 03e0a72.
* **Alternatives.** A private copy in the Renderer: two half-float conversions in one process, Core's rounding and Godot's truncating, whose images would differ. In Math beside `Approx.hpp`, which Core and the Renderer both reach: Math's ARCHITECTURE.md leaves `math_funcs.h`'s other functions to the module that needs one, and Image, in Core, is the first that does; Math would be a third module changed for them. Keeping Core's rounding conversions: images that differ from Godot's in the last bit.
* **Cost of changing it.** Moving one header (and `rotate_90`, if it went too) and their includes.

#### D99 · The texture storage is an object over the device; textures are made as Godot's RenderingServer makes them

*29 December 2026, REN-6 checkpoint 1, step 5, part 3.*

* **Decided.** Godot's `TextureStorage` is a singleton reached through `RSG::texture_storage` and reads the device's singleton; here it is built over the device (`TextureStorage(RenderingDevice &)`) and the scene renderer holds it, as D89 made of the caches (RunicDocs: the RSG globals become the renderer context). Godot's `Engine::is_editor_hint()` is the storage's `SetEditorHint`, which the editor sets; `texture_rd_get_default` is const, since the scene shaders read the defaults through a const storage. The facade's `CreateTexture2D` gains a `Core::Image` form (the `ImageData` form makes an RGBA8 image and calls it), and it and the debug layer's font allocate a texture, then initialize it, as Godot's RenderingServer's `texture_2d_create` does; Phase A's GPU debug names for the defaults go, since Godot names none. RunicEngine 03e0a72.
* **Alternatives.** A process-wide editor flag in Core, as Godot's `Engine`: a global, against RunicDocs' rule. Keeping only the `ImageData` form: the editor and the importer would convert every image to RGBA8 first, losing Godot's formats.
* **Cost of changing it.** One setter and one constructor parameter.

#### D100 · A Godot bug the validation layer reports on wrapped native images is kept

*29 December 2026, REN-6 checkpoint 1, step 5, part 3.*

* **Decided.** `texture_create_from_native_handle` wraps a native image in a device texture (`texture_create_from_extension`) and `texture_rd_initialize` makes its views. When the image's format has an sRGB view (RGBA8, and the BC, ETC2 and ASTC families), that view hands Vulkan a `VkImageViewUsageCreateInfo` whose usage is 0, which the validation layer reports: Godot's Vulkan driver fills that usage from the image's creation info, which it never fills for an image it did not make. The run note keeps a Godot bug and notes it unless it breaks a test; the texture storage's test wraps an R8 image, which has no sRGB view, and the bug is recorded ([[Active development problems#P43 · Godot's texture storage: native images, debug usage, 3D layers|P43]]) and named in the Renderer's `ARCHITECTURE.md`. Runic has no caller of native handles yet (Godot's are XR and external plugins). RunicEngine 03e0a72.
* **Alternatives.** Fixing the driver: `texture_create_from_extension` records the usage the device was given, a change to Godot's driver code that no reference scene checks. Testing the RGBA8 path and fixing it: the same fix, with the test that shows it.
* **Cost of changing it.** One function in the Vulkan driver and a test.

#### D101 · The render targets' canvas SDF and back buffer effects wait for their modules

*29 December 2026, REN-6 checkpoint 1, step 5, part 4.*

* **Decided.** Godot's render targets make and process their signed distance field with the canvas's SDF shader (`RenderTargetSDF`, `canvas_sdf.glsl`, built in the storage's constructor), and copy, clear and blur their back buffer with the copy effects. The port map puts `canvas_sdf.glsl` with REN-7 (the 2D canvas) and `copy_effects` with checkpoint 5, so D90's rule holds them there: `_render_target_allocate_sdf`, `render_target_get_sdf_framebuffer`, `render_target_sdf_process` and the shader's making and freeing come with REN-7; `render_target_copy_to_back_buffer`, `render_target_clear_back_buffer` and `render_target_gen_back_buffer_mipmaps` with checkpoint 5. Everything else of the render targets is here, the SDF's rect, flags, settings and dummy texture included, and each deferred function has a comment where Godot has it. Godot's header declares `render_target_get_back_buffer_uniform_set(RID, RID)`, which Godot defines nowhere; it is not ported. RunicEngine 1e21e81.
* **Alternatives.** Bringing `canvas_sdf.glsl` forward now, as part 4 brings RenderSceneBuffersRD's helpers ([[Active development decisions#D102 · RenderSceneBuffersRD's MSAA helpers come forward|D102]]): a shader and its pipelines with no caller until the canvas draws its light occluders, tested alone. Waiting with all of the render targets until checkpoint 5: Phase A's render targets would stay through four more checkpoints.
* **Cost of changing it.** None to undo; REN-7 and checkpoint 5 add their functions where the comments stand.

#### D102 · RenderSceneBuffersRD's MSAA helpers come forward

*29 December 2026, REN-6 checkpoint 1, step 5, part 4.*

* **Decided.** `render_target_get_nearest_supported_msaa` calls `RenderSceneBuffersRD::get_nearest_supported_msaa`, which calls the class's static `msaa_to_samples` and `samples_to_msaa`: three functions of part 7's file. They come now into `Storage/RenderSceneBuffersRd`, the file part 7 completes, with Godot's origin, as step 3 brought the uniform set cache forward ([[Active development problems#P21 · The plan puts the uniform set cache in step 5; the device needs it in step 3|P21]]). Godot's static reads the device's singleton; here it is given the device. Godot's `print_verbose` when MSAA falls back logs at the debug level, as part 2's decompressors' timings do. RunicEngine 1e21e81.
* **Alternatives.** Static helpers inside the texture storage: Godot's functions in another class, to move again in part 7. Leaving `render_target_get_nearest_supported_msaa` out until part 7: the render targets would not be whole, and no render target could ask for MSAA.
* **Cost of changing it.** None: part 7 adds the rest of the class around them.

#### D103 · The framebuffer cache is given to the texture storage

*29 December 2026, REN-6 checkpoint 1, step 5, part 4.*

* **Decided.** Godot's `RenderTarget::get_framebuffer` reads `FramebufferCacheRD::get_singleton()`. Part 1 made the cache an object the renderer context holds ([[Active development decisions#D89 · The storage's singletons become the renderer context|D89]]); the scene renderer now holds one, before its texture storage, and builds the storage over the device and the cache (`TextureStorage(RenderingDevice &, FramebufferCacheRd &)`); `RenderTarget::GetFramebuffer` takes the cache. The cache goes after the storage, so the render targets' framebuffers are freed before it counts what is still in use. RunicEngine 1e21e81.
* **Alternatives.** The storage owning a cache of its own: Godot has one cache for the whole renderer (the effects and the scene renderer ask it for framebuffers too), and two caches would make two framebuffers of the same textures. A global: against RunicDocs' rule (no singletons).
* **Cost of changing it.** One constructor parameter.

#### D104 · The scene renderer frees what its users leave

*29 December 2026, REN-6 checkpoint 1, step 5, part 4.*

* **Decided.** Godot's RenderingServer leaves freeing to its users and reports at exit the RIDs nobody freed. Phase A's scene renderer freed its users' textures and render targets with itself; part 3 moved the textures to Godot's RIDs and lost that, so the scene renderer's tests that keep a texture to the end reported it leaked ([[Active development problems#P47 · Part 4's first build and tests|P47]]). The scene renderer now keeps the RIDs of the textures and render targets it made for its users and frees what is left when it goes: after the materials and passes that use them, before the storage (a member between the two). Its `Free` of a handle it does not know does nothing, as Phase A's did. RunicEngine 1e21e81.
* **Alternatives.** Godot's way: every user frees all it made, and a leak is reported at exit; every test and program would gain frees for a report that says nothing about the port. Freeing in the scene renderer's destructor: before the materials whose uniform sets use the textures.
* **Cost of changing it.** One member and its use in five functions.

#### D105 · Godot's Variant becomes a typed shader value

*29 December 2026, REN-6 checkpoint 1, step 5, part 5.*

* **Decided.** Godot's material storage, instance uniforms and shading language pass a uniform's value as a `Variant`. RunicDocs ([[Godot-derived code (Engine)]]) says Godot's Variant becomes "a typed shader value for uniforms": `ShaderValue` (`Public/ShaderValue.hpp`, `Shaders/ShaderValue.cpp`) keeps Godot's whole `Variant::Type` list in Godot's order (the instance parameters' tables and the property lists index it) and holds the types a uniform takes (bool, int, float, the vectors, rects, matrices, `Color`, RID and the packed arrays), with the constructors, conversions and comparison the storage and the shading language call (Godot's `_to_int` and `_to_float`, the vector, matrix, color and RID conversions, the arrays element by element). A string, object, dictionary, AABB, callable, signal or node path is never held; a texture uniform's type is OBJECT and its value the texture's RID, as Godot's RenderingServer takes it. It replaces Phase A's `std::variant` alias, and the facade's `SetMaterialParameter` takes it. RunicEngine c40efbe.
* **Alternatives.** Phase A's `std::variant` of six types: it cannot tell a `Color` from a `Vec4`, nor convert an int to a float, the way Godot's conversions do, so the storage could not be ported whole. Godot's whole Variant: strings, objects, dictionaries and callables the renderer never stores.
* **Cost of changing it.** The type of the parameter API and of the storage's signatures.

#### D106 · Godot's Color is the Renderer's color type

*29 December 2026, REN-6 checkpoint 1, step 5, part 5.*

* **Decided.** Godot's storage tells a color from a vector: only a `Color` is converted from sRGB for a `source_color` uniform, and a global uniform of COLOR type stores the color and its linear value. Math's `ARCHITECTURE.md` says color types are the Renderer's until several modules share them, so Godot's Color comes into `Public/Color.hpp` (four floats, opaque black by default, Godot's `hex` and `srgb_to_linear` in Godot's arithmetic) and the shader values use it. The device's clear colors (`ClearColor`, a `Math::Vec4`) and the texture storage keep the `Math::Vec4` earlier parts gave them. RunicEngine c40efbe.
* **Alternatives.** Converting the device and the texture storage to `Color` now: a signature change part 5 does not need. A color type in Math: against Math's rule while one module uses it.
* **Cost of changing it.** A mechanical signature change wherever a `Vec4` stands for a color.

#### D107 · Godot's Vector4i is Math's IVec4

*29 December 2026, REN-6 checkpoint 1, step 5, part 5.*

* **Decided.** Godot's Variant has `Vector4i`, which a shader's `ivec4` uniform takes. Math gains `IVec4` (GLM's `ivec4`, beside `IVec2` and `IVec3`): a change outside the Renderer's package, recorded as such, of one line in Math's public header and its `ARCHITECTURE.md`. RunicEngine c40efbe.
* **Alternatives.** An integer vector of the Renderer's own: a second type beside Math's family.
* **Cost of changing it.** One alias.

#### D108 · PropertyInfo lives with the shaders

*29 December 2026, REN-6 checkpoint 1, step 5, part 5.*

* **Decided.** Godot's `PropertyInfo` (`core/object/property_info.h`) describes a shader's parameters, the global uniforms and an instance's uniforms. It comes into `Shaders/PropertyInfo.hpp` with Godot's property hints and usage flags (the shading language's partial copy of the hint enum moved there); its Dictionary conversions and GDExtension parts, which nothing in the renderer calls, are not taken. RunicEngine c40efbe.
* **Alternatives.** In Core, where Godot keeps it: no other module describes properties yet. In `Public/`: the facade hands none out yet.
* **Cost of changing it.** Moving one header.

#### D109 · No singletons in the material storage

*29 December 2026, REN-6 checkpoint 1, step 5, part 5.*

* **Decided.** Godot's material storage is a singleton that the scene shader, the texture storage and the instance uniforms reach through `get_singleton()` and `RSG`, and it holds function pointers per shader type that make a shader's and a material's data. Here, by RunicDocs' rule (no globals, as [[Active development decisions#D89 · The storage's singletons become the renderer context|D89]] and [[Active development decisions#D99 · The texture storage is an object over the device; textures are made as Godot's RenderingServer makes them|D99]]), the storage is an object the scene renderer holds, built over the device and the texture storage with Godot's project settings as values ([[Active development decisions#D58 · Godot's settings come from the device's spec|D58]]: the global buffer's size, the nearest-mipmap setting, the project's global uniforms); the request functions are `std::function`s the scene shader and the texture storage register; a material's data knows its storage as it knows its `self`; the texture blit's shader data holds the texture storage; the instance uniforms take the storage per call; Godot's `Engine::is_editor_hint()` is `SetEditorHint`; Godot's `Mutex` is a `std::recursive_mutex`. RunicEngine c40efbe.
* **Alternatives.** A process-wide storage pointer, as Godot's singleton: a global. Plain function pointers with a user-data pointer: Godot's shape, with a cast in every request.
* **Cost of changing it.** A constructor and the registration calls.

#### D110 · The compiler reads the global uniforms' types from the storage it is given

*29 December 2026, REN-6 checkpoint 1, step 5, part 5.*

* **Decided.** Godot's shader compiler checks a `global uniform` against `RSG::material_storage->global_shader_parameter_get_type` through `RenderingServer::global_shader_uniform_type_get_shader_datatype`, and only in the editor (`Engine::is_editor_hint()`). Here the compiler is given the material storage (`ShaderCompiler::SetMaterialStorage`), the shading language's type function is a `std::function`, and it is passed only when the storage's editor hint is set, so the parser's condition stays Godot's (`func != nullptr`). `global_shader_uniform_type_get_shader_datatype` (from `rendering_server.cpp`) is the storage's. The compiler also prints Godot's compile error (each file's code, the error's line marked) and keeps the diagnostic the facade returns. RunicEngine c40efbe.
* **Alternatives.** An editor flag in the compile info: a field Godot does not have. The compiler reaching the storage through the scene renderer: a dependency on the facade.
* **Cost of changing it.** One setter and the function's type.

#### D111 · The texture blit comes forward from step 6

*29 December 2026, REN-6 checkpoint 1, step 5, part 5.*

* **Decided.** The material storage makes a texture blit shader's data (`TexBlitShaderData`) from the texture storage's blit shader, and a drawable texture's blit and default material, which part 3 named for part 5 ([[Active development decisions#D97 · Godot's shared storage files are split by part, each deferred function named in place|D97]]), need it. `tex_blit.glsl` is in checkpoint 1's list and its code is the texture storage's, so it comes now rather than with the scene renderer (step 6): `tex_blit.glsl` and the `samplers_inc.glsl` it includes (`Shaders/Scene/`, unchanged), the texture storage's blit shader with its compiler and Godot's actions, its default shader and material, `texture_drawable_blit_rect`, the drawable textures' default material and `canvas_texture_get_info`, which the material storage's texture uniforms read. The blit's time comes from a total-time source the compositor gives (step 6; 0 until then); its uniform set cache is the one registered with the device, which the scene renderer makes, as Godot's compositor does. The decal atlas's mark after a blit is named for checkpoint 6 and the drawable mipmaps for checkpoint 5. A Runic loader (`SceneShaderSources`) gives both shaders their embedded sources. RunicEngine c40efbe.
* **Alternatives.** Leaving the blit for step 6: the texture blit shader data would have no shader to compile with, and the drawable textures no blit, until then.
* **Cost of changing it.** None to undo; step 6 connects the time source.

#### D112 · The scene path runs on Godot's material storage

*29 December 2026, REN-6 checkpoint 1, step 5, part 5.*

* **Decided.** Phase A's material path (`MaterialShader`: preprocess, parse, translate; the scene shader's own shader and material records on handle pools; the parameter check and the uniform buffer filling of Phase A's storage) gives way to Godot's. The scene shader's shader and material data derive from the storage's: Godot's `set_code` (the scene shader's compiler under its mutex, the entry points, the render modes, the version's code, the pipelines cleared), `is_animated`, `casts_shadows`, the native code, and `update_parameters` through the storage's `update_parameters_uniform_set`; the scene shader registers them for spatial shaders, and its default and overdraw shaders and materials are the storage's. The facade's `CreateMaterialShader` is Godot's `Shader` resource: it preprocesses ([[Active development decisions#D85 · A material's preprocessor error goes on to the parser, as in Godot's Shader::set_code|D85]]), refuses a `shader_type` other than spatial at line 1, and gives the code to a storage shader, failing with the compiler's diagnostic. `SetMaterialParameter` takes a value of the uniform's property type: a `source_color` uniform takes a `Color`, a sampler a texture (the tests and RunicClient moved their colors). `Render` updates the global uniforms and the queued materials before culling, the two steps of Godot's `update_dirty_resources` this part has (part 6 brings it whole). A user's materials are freed before their shaders, and both before the scene shader; the texture blit's shader is freed first, as Godot's `finalize` does. RunicEngine c40efbe.
* **Alternatives.** Keeping Phase A's path beside the storage until step 6: two material systems, the scene drawing with one while the storage's tests check the other. Accepting a `Vec4` for a color uniform: the facade would decide the sRGB conversion that Godot's storage decides from the value's type.
* **Cost of changing it.** The facade's material functions and the scene shader's two data classes.

#### D113 · Godot's surface arrays become typed vectors

*29 December 2026, REN-6 checkpoint 1, step 5, part 6.*

* **Decided.** Godot's RenderingServer takes a surface as an `Array` of `ARRAY_MAX` Variants (each nil or the packed array that mesh array takes), its blend shapes as an Array of such Arrays, and its LODs as a Dictionary from an edge length to the indices. The packing (`mesh_create_surface_data_from_arrays`, `_surface_set_data`, `mesh_surface_make_offsets_from_format`, `_get_array_from_surface`, `mesh_create_arrays_from_surface_data`, `mesh_add_surface_from_arrays`, the getters and `fix_surface_compatibility`) comes whole into `Storage/SurfaceArrays` as functions that take the mesh storage (Godot's `RSG::mesh_storage`). The Array becomes `SurfaceArrays`, an array of `SurfaceArray`: a `std::variant` of nothing and the seven packed arrays Godot's mesh code takes (bytes, int32, float, double, Vector2, Vector3, Color). An array of another type than the one expected converts as Godot's Variant converts it, through the shader value ([[Active development decisions#D105 · Godot's Variant becomes a typed shader value|D105]]); the LODs are `SurfaceLods`, a map ordered as Godot sorts its keys. RunicEngine 434a668.
* **Alternatives.** Godot's whole Variant and Array: strings, objects and dictionaries the packing never reads. A struct with one typed vector per array: Godot's arrays take more than one type (positions and uvs as Vector2 or Vector3, tangents as floats or doubles), which a struct would have to choose for, so Godot's conversions could not be ported. The packing in the facade: Godot keeps it in the RenderingServer, below which the storage's tests and later callers (ImmediateMesh, the importer's meshes at run time) need it.
* **Cost of changing it.** The functions' parameter types and their callers (the facade's `CreateMesh`, the tests); the packing itself stays.

#### D114 · The transform interpolator sits in the Renderer

*29 December 2026, REN-6 checkpoint 1, step 5, part 6.*

* **Decided.** The multimesh physics interpolation calls Godot's `TransformInterpolator` (`core/math/transform_interpolator.cpp`), which reads Basis's axis and angle and `Transform3D::xform(AABB)` as well. They come whole into the Renderer: `Scene/TransformInterpolator` beside `Scene/SceneMath.hpp`, which holds the pieces of Godot's core math only the Renderer calls and gains the axis and angle, the transformed AABB, `lerp` and the octahedral decoders. RunicEngine 434a668.
* **Alternatives.** Math, where Godot keeps them (`core/math`): a change outside the package for a function one module calls, and Math's Basis has no axis-angle form yet; they move there when a second module needs them (the Simulation's interpolation is Runic's own). Core: not math.
* **Cost of changing it.** Moving two files and their test, and the namespace.

#### D115 · The engine's state reaches the mesh storage through sources

*29 December 2026, REN-6 checkpoint 1, step 5, part 6.*

* **Decided.** Godot's mesh storage reads the engine's state from singletons: the frame (`RSG::rasterizer->get_frame_number()`, which starts at 1), the viewports and compositor effects that use motion vectors, `Engine::is_in_physics_frame()` and the physics interpolation fraction. Here, by RunicDocs' rule (no globals, as [[Active development decisions#D89 · The storage's singletons become the renderer context|D89]] and [[Active development decisions#D109 · No singletons in the material storage|D109]]), they are functions the program sets on the storage (`SetFrameNumberSource`, `SetMotionVectorsSources`, `SetInPhysicsFrameSource`, `SetPhysicsInterpolationFractionSource`), at Godot's initial values until then: frame 1, no motion vectors, not in a physics frame, fraction 0. The compositor, the viewports and the main loop set them when they come (step 6 and later). A frame of 0 would be wrong: Godot's `motion_vectors_last_change` starts at the largest value, and at frame 0 an unchanged multimesh would seem changed a frame ago. RunicEngine 434a668.
* **Alternatives.** Godot's singletons: globals. The values passed in each call: Godot's signatures change in every multimesh setter, which reads the frame. A renderer context object now: it has nothing else to hold until the compositor comes (step 6), where these four may join it.
* **Cost of changing it.** Four setters become a context reference; their callers only.

#### D116 · A visibility notifier's deferred call goes through the program's sink

*29 December 2026, REN-6 checkpoint 1, step 5, part 6.*

* **Decided.** A visibility notifier in Godot holds two Callables, and `visibility_notifier_call` calls one now or with `call_deferred` (the main thread's message queue). Here the callbacks are `std::function`s, and a deferred call goes through a sink the program sets on the utilities (`SetCallDeferredSink`, the program's main thread queue); without a sink it runs at once. RunicEngine 434a668.
* **Alternatives.** Running every call at once: the deferral Godot asks for is lost, and a callback would run inside the renderer's culling. A queue of the utilities' own that the program drains: a queue Godot does not have and a drain step the program must remember. Core's `MainThreadQueue` used directly: the Renderer would depend on the program's threading.
* **Cost of changing it.** One setter and one call site.

#### D117 · RenderSceneDataRD's update_ubo comes with the scene renderer

*29 December 2026, REN-6 checkpoint 1, step 5, part 7.*

* **Decided.** `RenderSceneDataRD::update_ubo` fills the scene data uniform buffer from the scene renderer (`RendererSceneRenderRD`'s shadow kernels and roughness limiter), the environment and the sky (checkpoint 4), the light storage (`reflection_probe_is_interior`, checkpoint 3) and the camera attributes (checkpoint 5). By [[Active development decisions#D97 · Godot's shared storage files are split by part, each deferred function named in place|D97]], it comes with the scene renderer in step 6, the first of those to arrive, and reaches the others named in place as they come. Part 7 brings the rest of the file: the camera, views and frame state, the projection with Godot's depth correction and TAA jitter, Godot's `UBO` layout (2,864 bytes, this frame's and the previous one's) and the buffer's creation. Until step 6 the forward renderer fills the buffer as `update_ubo` does for the passes it draws, as it has since Phase A. RunicEngine f7ea4fc.
* **Alternatives.** An interface for what `update_ubo` reads, which the forward renderer implements now: a layer Godot does not have, removed again in step 6. A template instantiated by the scene renderer later: code that compiles only then, so part 7 would commit unchecked code. Sources the program sets, as [[Active development decisions#D115 · The engine's state reaches the mesh storage through sources|D115]]: about 25 functions for one step.
* **Cost of changing it.** Moving one function between files.

#### D118 · render_data_rd and its base go to step 6

*29 December 2026, REN-6 checkpoint 1, step 5, part 7.*

* **Decided.** Godot's `RenderDataRD` (`storage_rd/render_data_rd.h`) and its base `RenderData` (`storage/render_data`), which the plan put in part 7, go to step 6 with the scene renderer. Their fields are the scene renderer's nested types (`RendererSceneRender::RenderShadowData`, `RenderSDFGIData`, `RenderSDFGIUpdateData`), the cull's (`PagedArray<RenderGeometryInstance *>`, checkpoint 2) and `RenderingServerTypes::RenderInfo`; they have no function a test could check before their users exist. Phase A's `RenderData` (the cull's result in `Scene/SceneCull.hpp`) gives way to Godot's then. RunicEngine f7ea4fc.
* **Alternatives.** Porting them now with forward declarations: a nested type cannot be forward-declared, so the scene renderer's header would have to come too. Porting them now under another name than Phase A's `RenderData`: a name Godot does not have, renamed again in step 6.
* **Cost of changing it.** None in code: two small files move between steps.

#### D119 · The forward renderer's buffers are Godot's render scene buffers

*29 December 2026, REN-6 checkpoint 1, step 5, part 7.*

* **Decided.** The forward renderer's buffers per render target, which Phase A made itself (a color and a D32 depth texture per target), are a `RenderSceneBuffersRD` from part 7 on: made as `RendererSceneRenderRD::render_buffers_create` makes them (storage use, Godot's 512 cluster elements, RGBA16F) and configured as `RendererViewport::_configure_3d_render_buffers` configures a viewport's (one view, no 3D scaling, MSAA or antialiasing, Godot's FSR sharpness of 0.2, no mipmap bias, 4x anisotropy), again when the target is resized. The scene's color and depth are their internal color and depth, so the depth is Godot's D32 with stencil, or D24 with stencil where the device does not take it, and the color gains Godot's storage and input attachment use. `set_vrs` and `setup_render_buffer_data`'s custom data come with VRS (checkpoint 5), this renderer (step 6) and GI (checkpoint 4), named in place. The first lit scene still matches Godot 4.8's image. RunicEngine f7ea4fc.
* **Alternatives.** Keeping Phase A's textures until step 6 ports the viewports: two buffer systems for a step, and the ported buffers without a caller. Porting the viewport now: it is step 6's.
* **Cost of changing it.** One function (`BuffersFor`) and the buffers' record.

#### D120 · Step 6 in four parts

*29 December 2026, REN-6 checkpoint 1, step 6.*

* **Decided.** Step 6, the scene renderer, is about 19,200 lines of Godot: `renderer_scene_render` (973), `renderer_scene_render_rd` (2,294), `render_forward_clustered` (6,338), `scene_shader_forward_clustered` (1,481), `renderer_compositor` (165) and `renderer_compositor_rd` (573), `renderer_viewport` (2,100), `scene/resources/material` (5,100), `render_data_rd` and `storage/render_data` (190), `best_fit_normal.glsl` (43). It goes in four parts, from the bottom up as step 5 went in seven ([[Active development decisions#D90 · Step 5 in seven parts|D90]]), each read whole, built, checked on the three presets and committed on its own. (1) `scene_shader_forward_clustered` whole: its 50 variants in Godot's four groups, the pipeline key and its hash, the ubershader constants, the debug shadow splits material, the material feedback buffer, the shadow sampler and the shader list, on Godot's pipeline hash map ([[Active development decisions#D121 · Godot's pipeline hash map comes forward from checkpoint 7|D121]]). (2) The scene renderer: `renderer_scene_render` and `renderer_scene_render_rd`, `render_data_rd` and its base ([[Active development decisions#D118 · render_data_rd and its base go to step 6|D118]]), `RenderSceneDataRD::update_ubo` ([[Active development decisions#D117 · RenderSceneDataRD's update_ubo comes with the scene renderer|D117]]), `render_forward_clustered` whole, `renderer_geometry_instance` (checkpoint 2's file, which the scene renderer's interface and the forward renderer's instances need) and `best_fit_normal.glsl`; about 10,000 lines, split again when read if it needs to be. (3) `renderer_compositor` and `renderer_compositor_rd`, `renderer_viewport`. (4) `scene/resources/material`: Godot's `Material`, `ShaderMaterial` and `BaseMaterial3D` with its shader generation, which slice 18's material editor edits. What calls a later checkpoint's module comes with that checkpoint, named in place ([[Active development decisions#D97 · Godot's shared storage files are split by part, each deferred function named in place|D97]]).
* **Alternatives.** One commit for the whole step: about 19,000 lines unbuilt for many hours, and a commit too large to review. Godot's files in another order, the compositor first: the compositor and the viewport call the scene renderer, which calls the scene shader, so a top-down order cannot build part by part. `scene/resources/material` with slice 18's material editor: the port map has it in this checkpoint, and the editor needs it working first.
* **Cost of changing it.** None until a part is committed; after that, only the order of the parts left.

#### D121 · Godot's pipeline hash map comes forward from checkpoint 7

*29 December 2026, REN-6 checkpoint 1, step 6, part 1.*

* **Decided.** `pipeline_hash_map_rd.h` (242 lines), which the port map puts with checkpoint 7 (ubershaders and pipeline compiles), comes whole with part 1, in the Renderer's `Source/Shaders/`: the scene shader's `ShaderData` keeps its pipelines in one, and Godot's `_create_pipeline` hands each pipeline it makes to it. Its compilations run as jobs on the device's worker pool (Core's `WorkerPool`, as ShaderRD's groups do, [[Active development decisions#D54 · Godot's worker-pool tasks run on Core's worker pool|D54]]), or on the calling thread when the device has no pool. Godot's high priority for a compilation the caller waits for is dropped: Core's pool has no priorities, and a wait runs the queued jobs meanwhile. A task whose pipeline arrived is waited for before it is freed ([[Active development problems#P68 · Godot's pipeline hash map drops a compilation task without waiting for it|P68]]). Checkpoint 7 keeps the rest of its package: `pipeline_deferred_rd`, the ubershader's use and the display of the compile counts. The file is written and kept unbuilt in RunicEngine's `phase-b/wip-ren6-step6/` ([[Active development decisions#D4 · Unbuilt work is committed where no build reads it|D4]]; RunicEngine bce2ce1) until part 1 builds.
* **Alternatives.** Keeping Phase A's map of pipelines per key in the scene shader until checkpoint 7: two pipeline caches for four checkpoints, and part 1 not Godot's whole file, whose `_create_pipeline` adds to the hash map. A cache of Runic's own with Godot's interface: not a port.
* **Cost of changing it.** None: the file would move with no change, and its tests with it.

#### D122 · The work after the port stays on phase/b, up to World UI

*29 December 2026, 15:19: the owner's word.*

* **Decided.** The owner wrote (in Portuguese) that the run goes on from where it stands up to World UI, on `phase/b`, and that they will review everything once the Godot port and Editor essentials, Material editor, UI layer and World UI are done, adjust case by case, and then merge into `main`. The run reads it so: (1) the stop moves from slice 18 · Material editor to slice 20 · World UI (UI-1 in slice 19; CORE-4's world anchors, CLI-6, UI-2 and UI-4 in slice 20), where the run stops with its report; (2) no branch is cut after the port, so [[Active development decisions#D9 · The branch after the port|D9]] is replaced, and the 500-player battle benchmark ([[Active development decisions#D6 · The 500-player battle benchmark|D6]]), which was to open that branch, comes on `phase/b` right after the port, before slice 15; (3) slices 15 and 16, which the owner's list did not name, are done in their place, since "up to World UI" from where the run stands includes them and the state table orders them so (provisional); (4) every decision stays provisional until the owner's review, which comes before the merge; (5) two things wait for that end, with the owner at the computer: the editor's viewport test with the desktop session unlocked ([[Active development problems#P1 · The editor's viewport test needs an unlocked desktop|P1]]), and the untracked `first_lit_scene_runic.ppm` at RunicEngine's root, which the owner deletes. Ray-traced effects ([[Active development decisions#D7 · Ray tracing|D7]]) stay where the plan puts them: ray-traced GI is REN-18, in slice 77+.
* **Alternatives.** Cutting `engine/after-port` after the port, as D9 said: against the owner's word, and a fourth branch. Skipping slices 15 and 16 because the owner's list did not name them: they come before slice 17 in the roadmap, and nothing in the owner's word removes them.
* **Cost of changing it.** A branch can be cut from `phase/b` at any time; the order of slices 15 and 16 can change until they start.

#### D123 · A pass's instances in Godot's dynamic buffer before part 2

*29 December 2026, REN-6 checkpoint 1, step 6, part 1 (RunicEngine ecbf548).*

* **Decided.** Godot's scene shader declares a pass's instances (set 1, binding 2) a dynamic storage buffer, and a uniform set must bind such a binding as one. Until Godot's `SceneState` comes (part 3, in [[Active development decisions#D125 · Step 6's scene renderer in three parts|D125]]'s numbering), each of Phase A's passes (the depth prepass, the opaque and alpha passes, one per shadow) holds its instances as `SceneState` holds a render list's: a `MultiUmaBuffer<1>` (`multi_uma_buffer.h`, ported in step 3), grown as `grow_instance_buffer` grows it (a power of two, 4,096 instances at least), mapped, written and flushed as `_fill_instance_data` does, and bound with Godot's fallback buffer when the pass has no instances.
* **Alternatives.** A plain storage buffer, as Phase A had: the binding would have to change in Godot's shader. Phase A's buffers made dynamic and persistent: such a buffer is mapped once per frame, and two render targets drawing in one frame would map a pass's buffer twice, which the driver refuses.
* **Cost of changing it.** None to speak of: part 3 (D125's numbering) replaces it with Godot's `SceneState` whole.

#### D124 · No device has a worker pool until the compositor

*29 December 2026, REN-6 checkpoint 1, step 6, part 1 (RunicEngine ecbf548).*

* **Decided.** The programs (RunicClient's scene layer, the editor's UI layer) and the tests make their devices without Core's worker pool, so ShaderRD's variants and the pipeline hash map's pipelines compile on the calling thread, where Godot's compile on its `WorkerThreadPool`. Part 1 makes it show: the scene shader's base group compiles eight variants per material where Phase A compiled two, so a scene shader starts in 3.2 s in a debug build (0.8 s before), and the Renderer's debug tests take 232 s (73 s). The programs give their devices a pool when they move onto Godot's compositor (step 6, part 5 in [[Active development decisions#D125 · Step 6's scene renderer in three parts|D125]]'s numbering), whose port says where the device lives; the tests then make theirs with one. The pool's paths are tested meanwhile: ShaderRD's variants and the hash map's background compile each have a test on a four-thread pool.
* **Alternatives.** A pool now, in RunicClient's scene layer, the editor's UI layer and the test support: two modules outside the Renderer changed before the compositor's port says where the device lives, and every GPU test on threads at once.
* **Cost of changing it.** A pool and a field of the device's spec in each program and in the test support.

#### D125 · Step 6's scene renderer in three parts

*29 December 2026, REN-6 checkpoint 1, step 6, after part 1 (RunicEngine f77fdc4).*

* **Decided.** Read whole, Godot's scene renderer (`renderer_scene_render`, `renderer_scene_render_rd`, `render_forward_clustered`, `renderer_geometry_instance`, the render data, `update_ubo`, `best_fit_normal.glsl`) is about 10,000 lines, and with the three storages [[Active development decisions#D126 · The scene renderer's data storages come forward|D126]] brings, 11,900. Step 6 goes in six parts instead of [[Active development decisions#D120 · Step 6 in four parts|D120]]'s four: 1, the scene shader (done); 2, the scene renderer's interface and data, with no GPU code (`renderer_scene_render`, `renderer_geometry_instance`, the render data, the three storages), Phase A's frame taking its environment from the environment storage; 3, the forward renderer's instances, pipelines and lists (the geometry instances and their surface caches, the pipelines per surface and per mesh, the render lists, `SceneState`, `_fill_render_list`, `_fill_instance_data`, `_render_list_template` whole with the ubershader fallback), Phase A's cull making geometry instances and Phase A's passes drawing Godot's lists; 4, the frame (`renderer_scene_render_rd` whole, the rest of `render_forward_clustered`, `update_ubo`, `best_fit_normal.glsl`), Phase A's frame giving way, its directional lights and shadows standing for the light storage until checkpoint 3 and its tonemapper for the tone mapper until checkpoint 5; 5, the compositor and the viewport; 6, the material resources. Each part is read whole, built, checked on the three presets and committed on its own.
* **Alternatives.** One commit for the whole scene renderer: hours of work with no build in between. A cut by Godot's files (the RD base first, the forward renderer after): the base cannot be built or tested without the renderer it serves.
* **Cost of changing it.** Nothing until a part is committed; after that, only the parts still to come.
* **Changed** on 29 December 2026 with part 2 (RunicEngine f089b82): Phase A's frame takes its environment from the storage in part 4, not part 2, with `update_ubo`, the first code that reads it; in part 2 nothing but the tests uses the new classes, and part 4 also wires the mesh storage's count of compositor effects with motion vectors to the compositor storage.

#### D126 · The scene renderer's data storages come forward

*29 December 2026, REN-6 checkpoint 1, step 6, after part 1 (RunicEngine f77fdc4).*

* **Decided.** `renderer_scene_render` holds Godot's environment storage and compositor storage as members and forwards 128 calls to them (116 and 12), and `update_ubo`, `render_scene` and `_render_scene` read the camera attributes storage. The three are data with no GPU code (`storage/environment_storage`, 1,282 lines, checkpoint 4; `storage/camera_attributes_storage`, 316, and `storage/compositor_storage`, 291, checkpoint 5), so they come forward to step 6, part 2, and the interface, `update_ubo` and the frame are ported whole. What reads them on the GPU (the sky, fog, GI, the screen-space effects, the compositor effects' callbacks, depth of field, auto exposure) stays in its checkpoint. Phase A's environment (a background color, an ambient light, the tonemapper's exposure and white) becomes an environment of Godot's storage.
* **Alternatives.** Stand-ins that read Phase A's environment where Godot reads the storages: the interface, `update_ubo` and the frame would not be Godot's whole until checkpoints 4 and 5, and the stand-ins would be written to be thrown away.
* **Cost of changing it.** Moving three files back to their checkpoints, with stand-ins in their place.

#### D127 · The forward renderer without Godot's singletons

*29 December 2026, REN-6 checkpoint 1, step 6, part 3 (RunicEngine 11b3941).*

* **Decided.** Godot's geometry instances reach their renderer through `RenderForwardClustered::get_singleton()` (`_mark_dirty`, the dependency callbacks, `set_transform`), and the renderer reads the rasterizer's frame number (`RSG::rasterizer->get_frame_number()`) and calls the rendering server's `redraw_request()`. Here each geometry instance holds the renderer that made it, and the frame number and the redraw request are a source and a sink the renderer is given (`SetFrameNumberSource`, `SetRedrawRequestSink`). Until the compositor gives them (part 5), the frame number is `kInitialFrameNumber` (1) and no one hears a redraw request.
* **Alternatives.** Global pointers set as Godot's singletons are (Runic keeps none: [[Active development decisions#D89 · The storage's singletons become the renderer context|D89]]); the renderer passed to every call that needs it, which changes Godot's signatures.
* **Cost of changing it.** The instance's field and the two setters.

#### D128 · The light storage's and the render buffer data's format functions come forward

*29 December 2026, REN-6 checkpoint 1, step 6, part 3 (RunicEngine 11b3941).*

* **Decided.** The pipelines part 3 compiles ahead (`_mesh_compile_pipelines_for_surface`) name the framebuffer format of each pass they draw into, which Godot reads from the light storage's static functions (the reflection probes' color and depth, the shadow atlas, the shadow cubemaps) and from `RenderBufferDataForwardClustered`'s (specular, normal and roughness, VoxelGI). Those statics come forward with part 3: the light storage's in `Storage/LightStorage` (its first part; the rest of the file is checkpoint 3's), the render buffer data's in the forward renderer (the rest of the class is part 4's). Godot reads the device and the scene renderer's preferred color format through singletons; here they are arguments.
* **Alternatives.** Phase A's format constants in their place, which would make the compilation choose formats Godot does not; the whole light storage brought forward, which is checkpoint 3's work and reads the cluster builder.
* **Cost of changing it.** Moving the statics back, with constants in their place.

#### D129 · Phase A's frame draws through Godot's lists until part 4

*29 December 2026, REN-6 checkpoint 1, step 6, part 3 (RunicEngine 11b3941).*

* **Decided.** Until part 4 ports `_render_scene`, Phase A's frame draws Godot's render lists in Godot's order: the setup, `_fill_render_list` and the sorts, the pipeline requirements, the clear color, the depth prepass, the shadows (the atlas cleared once, each split appended, as `_pre_opaque_render` does), the lights, the opaque and the alpha passes, through Godot's `_setup_environment`, render pass uniform set and render list template. The scene renderer keeps a geometry instance of the forward renderer per instance, set up as Godot's `instance_set_base` sets one up and freed before its mesh; the cull hands those instances over; the debug layers draw through pooled geometry instances, the overlay batch's priority on its material. The counts are Godot's render info: a draw call per repeat run, and a shadow caster per instance where Phase A counted surfaces. The scene data's `update_ubo` stays Phase A's stand-in ([[Active development decisions#D117 · RenderSceneDataRD's update_ubo comes with the scene renderer|D117]]).
* **Alternatives.** Phase A's passes kept beside Godot's lists for a part (two draw paths, and the lists untested by a frame); part 3 and part 4 in one commit (about 4,000 lines of the forward renderer at once).
* **Cost of changing it.** Part 4's `_render_scene`, which replaces it anyway.

#### D130 · The tests reach the forward renderer's private state through a friend

*29 December 2026, REN-6 checkpoint 1, step 6, part 3 (RunicEngine 11b3941).*

* **Decided.** Godot keeps the forward renderer's geometry instances, surface caches, render lists and shadow passes private and gives them no reader. The tests reach them through `RenderForwardClusteredTestAccess`, a struct the renderer names a friend and the tests define, so the class keeps Godot's members and their access.
* **Alternatives.** Public accessors made for the tests (an interface Godot does not have); testing only through a frame's image and counts (the sort keys, the repeat runs and the shadow slices would go unchecked).
* **Cost of changing it.** The friend line and the tests' reads.

#### D131 · The interface's later-module calls go until their modules come

*30 December 2026, REN-6 checkpoint 1, step 6, part 4 (RunicEngine 54f5c5b).*

* **Decided.** Part 2 ported Godot's `RendererSceneRender` whole, its calls pure virtuals. 32 of them have a body, in `RendererSceneRenderRD` and the forward renderer, that is wholly a later module's: SDFGI's update, pending regions and debug probe (`sdfgi_update`, `sdfgi_get_pending_region_count`, `_bounds`, `_cascade`, `sdfgi_set_debug_probe_select`), the skies (`sky_allocate`, `sky_initialize`, `sky_set_radiance_size`, `sky_set_mode`, `sky_set_material`, `sky_bake_panorama`), the SSR half size, the SSAO and SSIL quality, the SDFGI ray count and frames (three calls), the fog volume instances (five) and VoxelGI's (five), the particles' collider heightfield, GI's half resolution, sub-surface scattering's quality and scale, and the area light atlas's bake. They leave the interface until their modules come (GI, the sky and the fog with checkpoint 4; the screen-space and copy effects with checkpoint 5; the particles storage with checkpoint 6), each named in place where it was, as the calls that reach a later module are ([[Active development decisions#D97 · Godot's shared storage files are split by part, each deferred function named in place|D97]]). The interface keeps `environment_set_ssr_roughness_quality`, `update`, `environment_bake_panorama` and `free`, whose bodies part 4 ports.
* **Alternatives.** Empty overrides in the RD scene renderer (stand-ins that read as a port); the calls kept pure in the interface, which leaves the RD scene renderer abstract until checkpoint 6 and its frame untestable.
* **Cost of changing it.** The 32 declarations, which each module adds back anyway.

#### D132 · Godot's tonemapper comes forward from checkpoint 5

*30 December 2026, REN-6 checkpoint 1, step 6, part 4 (RunicEngine 54f5c5b).*

* **Decided.** Part 4's plan kept Phase A's tonemapper until checkpoint 5. Godot's `_render_buffers_post_process_and_tonemap` calls the `ToneMapper`, which needs no other effect, so it comes now, whole (`effects/tone_mapper.h` and `.cpp`, in `Source/Effects/`): its push constant, its settings and `tonemapper()`, which takes its uniform sets from the uniform set cache and draws one triangle with its variant's pipeline. Its four variants that are not multiview are baked from `tonemap.glsl`; the multiview ones are disabled, as Godot disables them without XR. Phase A's tonemapper (the linear curve only) is gone with its frame. The glow and the auto exposure the tonemapper applies come with their effects (checkpoint 5).
* **Alternatives.** Phase A's tonemapper for one more checkpoint (a stand-in where the port can be whole); the effects brought forward with it (checkpoint 5's work: the copy, luminance and screen-space effects read the blur textures, the sky and the GI).
* **Cost of changing it.** Moving the two files back to checkpoint 5, with a stand-in in their place.

#### D133 · Godot's index check joins the error checks

*30 December 2026, REN-6 checkpoint 1, step 6, part 4 (RunicEngine 54f5c5b).*

* **Decided.** The soft shadow filters' setters check their quality with `ERR_FAIL_INDEX_MSG`, which the error checks lacked: `RUNIC_ERR_FAIL_INDEX_MSG` joins `Device/ErrorChecks.hpp`, beside the other checks the ported files call, with Godot's message.
* **Alternatives.** The check written out at each use (two lines where Godot has one, and again in each later file that uses it).
* **Cost of changing it.** The macro's uses.

#### D134 · Godot's LTC tables are written into a header at build time

*30 December 2026, REN-6 checkpoint 1, step 6, part 4 (RunicEngine 54f5c5b).*

* **Decided.** `_update_render_base_uniform_set` uploads Godot's two lookup tables of the area lights (linearly transformed cosines), which Godot's build writes into `ltc_lut.gen.h` with `make_ltc_lut.py` from two `.dds` files. The two files are copied unchanged into `Source/Storage/Ltc/` (Godot's `COPYRIGHT.txt` names no other license for them, so they come under Godot's), and `Bake/MakeLtcLut.cmake` writes the header (`RendererLtcLut.hpp`: the tables' size, 64, and the two tables as bytes) when the module builds, as the script does; the forward renderer's tests compare the uploaded textures with it byte for byte. The port map gains the row the three files lacked.
* **Alternatives.** The generated header committed (about 650 KB of text, which can fall out of step with its source); Python at build time (a new build dependency); the files read at run time (a path every program must ship and find).
* **Cost of changing it.** The CMake rule and the include.

#### D135 · The scene renderer stands for the viewport until part 5

*30 December 2026, REN-6 checkpoint 1, step 6, part 4 (RunicEngine 54f5c5b).*

* **Decided.** In Godot a viewport keeps its render target's 3D buffers and configures them (`_configure_3d_render_buffers`), gives the frame its mesh LOD threshold (`_draw_3d`) and shows its render target's texture (`render_target_get_texture`, whose view reads the alpha as one when the target is not transparent); the cull builds the camera data (`render_camera`). Until `RendererViewport` comes (part 5) and the cull's `render_camera` (checkpoint 2), `SceneRenderer` does those, on lines that carry Godot's header for them: it keeps each target's buffers from `render_buffers_create`, holds one environment made from its `EnvironmentSpec` (a color background, the ambient light, the background's reflections, the linear tonemapper with the exposure and the white), builds the camera data with one view, a Camera3D's 20 cull layers and no TAA jitter, and returns the viewport texture. The previous frame's camera is this frame's until the viewport keeps it, and no viewport counts motion vectors until part 5; the mesh storage reads the compositor storage's count. As in Godot, the opaque pass clears the alpha to 0 behind the scene and the tonemapper keeps it, so the first lit scene's test reads the image as Godot's capture does (`texture_2d_get` converts a target that is not transparent to RGB8).
* **Alternatives.** The buffers kept in the forward renderer, where Phase A kept them (not Godot's place); the color texture returned with its alpha forced to one in the tonemapper (an edit of Godot's shader).
* **Cost of changing it.** Part 5 moves the buffers and the camera into the viewport anyway; until then, the scene renderer's lines.

#### D136 · The viewports reach the scene cull through calls the server gives

*30 December 2026, REN-6 checkpoint 1, step 6, part 5 (RunicEngine 6109241).*

* **Decided.** Godot's `RendererViewport` calls `RSG::scene`, the RenderingMethod (`RendererSceneCull`): whether a RID is a camera or a scenario, the scenario's environment and visibility mask, `render_empty_scene` and `render_camera`. Runic has no singletons ([[Active development decisions#D89 · The storage's singletons become the renderer context|D89]]): the viewports hold `RenderingMethodCalls`, which the server sets, and a call not given is the cull's "nothing there" (not a camera, not a scenario, nothing drawn). Until the scene cull comes (checkpoint 2), the facade gives them: a camera per viewport, one scenario holding the facade's environment, and `render_camera` with Phase A's cull and Godot's camera data (no TAA jitter: the facade's viewports have no TAA); the scenario's visibility mask and `render_empty_scene` (for a canvas background, which the facade's environment never has) are the cull's own and are not given.
* **Alternatives.** An interface class for the RenderingMethod with a stand-in cull behind it (Godot's shape, but a second cull for checkpoint 2 to replace); the viewports calling the facade directly (a dependency Godot does not have).
* **Cost of changing it.** The viewports' six calls and the facade's lambdas; checkpoint 2 gives the calls from Godot's cull.

#### D137 · Godot's compositor makes and owns the storages and the scene renderer

*30 December 2026, REN-6 checkpoint 1, step 6, part 5 (RunicEngine 6109241).*

* **Decided.** As `RendererCompositorRD`'s constructor does, the compositor makes and owns the uniform set and framebuffer caches, the texture, material and mesh storages, the utilities, the texture blit shader, the scene shader and the forward renderer; the camera attributes stay the server's (the facade's), as Godot's `RSG::camera_attributes`. `Create` and `Initialize` report what the device refused (Godot prints it and goes on). The shader cache's folder is the device spec's `shaderCachePath` (Godot's `user://` cache): empty means no cache, and there is no `res://` cache, as Runic bakes its built-in shaders. GL's `create`, `make_current` and `is_viable` are the Compatibility renderer's (excluded).
* **Alternatives.** The facade making the storages and the renderer itself, as before (not Godot's ownership); a default shader cache folder (a path Runic would have to choose for every program).
* **Cost of changing it.** The facade's `Create` and the compositor's constructor.

#### D138 · Godot's blit replaces Phase A's ScreenBlit

*30 December 2026, REN-6 checkpoint 1, step 6, part 5 (RunicEngine 6109241).*

* **Decided.** `blit_render_targets_to_screen` comes whole (the lens distortion, the screen's rotation, sRGB and debanding, the HDR reference multiplier and output range), sampling `render_target_get_rd_texture` as Godot's does, and Phase A's `ScreenBlit` (REN-4) goes with its `Forget`: Godot drops a target's uniform set through the dependency cascade. `BlitRenderTargetsToScreenList` is Runic's: the same blits into a list the caller opened and ends, so the debug overlay and the editor draw after them, which the facade's `BlitRenderTargetToScreen` offers.
* **Alternatives.** The overlay drawn in a second list after Godot's (a second render pass per frame on the screen); ScreenBlit kept beside Godot's blit (two blits to keep).
* **Cost of changing it.** The list variant and the facade's call to it.

#### D139 · The facade is the rendering server's front

*30 December 2026, REN-6 checkpoint 1, step 6, part 5 (RunicEngine 6109241).*

* **Decided.** `SceneRenderer::Create` makes the server's parts in `RenderingServerDefault::_init`'s order (the camera attributes, the compositor made and initialized, the viewports) and sets Main's default clear color (`rendering/environment/defaults/default_clear_color`, 0.3 grey). A render target is a viewport (its RID the target's id) with its camera; `Render` draws it once (`VIEWPORT_UPDATE_ONCE`, then `draw_viewports` without a swap), so a target of a pixel is not drawn, as in Godot. `BeginFrame` and `EndFrame` are `_draw`'s `begin_frame` (with the timestamps' frame begin) and `end_frame`: RunicClient calls both, the RunicEditor calls `BeginFrame` (EditorUI swaps). The facade frees its viewports, then the viewports, then the compositor: Godot finalizes the compositor first, but Runic's viewports free their render targets in the texture storage the compositor owns.
* **Alternatives.** The programs keeping the device's `SwapBuffers` (no frame clock for the scene renderer, no timestamps' frame); `Render` drawing the target outside `draw_viewports` (Godot's visibility and clear rules skipped).
* **Cost of changing it.** The two programs' calls and the facade's `Render`.

#### D140 · What the viewports wait for

*30 December 2026, REN-6 checkpoint 1, step 6, part 5 (RunicEngine 6109241).*

* **Decided.** The viewports are Godot's whole but for what a later module does, named in place ([[Active development decisions#D97 · Godot's shared storage files are split by part, each deferred function named in place|D97]]): the occlusion culling's buffers (checkpoint 2; Godot's base occlusion cull keeps none, so the settings are kept and the buffer's sizing is named in `_draw_3d`), the shadow atlas (checkpoint 3; its size is kept), the canvases with their 2D lights, SDF and layers (REN-7; until then Godot's path without a canvas, which marks the SDF off). `viewport_set_use_xr` and the canvas calls are left out, as are `viewport_set_positional_shadow_atlas_quadrant_subdivision` and `viewport_set_occlusion_culling_build_quality`, whose whole bodies are the light storage's and the occlusion culling's ([[Active development decisions#D131 · The interface's later-module calls go until their modules come|D131]]); `viewport_set_vflip` and `_resize_occlusion_culling_buffer` are declared by Godot and never defined ([[Active development problems#P85 · Godot declares two viewport functions it never defines|P85]]); `call_set_vsync_mode` is the display server's. Godot's `WARN_PRINT_ONCE` statics are flags per viewport object.
* **Alternatives.** Stand-ins for the occlusion buffer or the shadow atlas (code that checkpoints 2 and 3 would replace).
* **Cost of changing it.** Nothing now: those checkpoints fill the named places.

#### D141 · Godot's material resources come whole, with the Shader resource

*30 December 2026, REN-6 checkpoint 1, step 6, part 6 (RunicEngine 9f81f3e).*

* **Decided.** Godot's `material.h` and `material.cpp` come whole as `Scene/Material` (Material, ShaderMaterial, BaseMaterial3D, StandardMaterial3D, ORMMaterial3D, PlaceholderMaterial), and the Shader resource ShaderMaterial draws with (`scene/resources/shader`, found on the way and given a port map row) as `Scene/Shader`. Godot's ShaderInclude resource is not a class: the include loader the caller gives already resolves an `#include` (REN-2), so the Shader resource keeps the paths its code includes (`include_dependencies`) and whoever watches those files calls `DependencyChanged`, as a ShaderInclude's changed signal does. What a later module does is named in place ([[Active development decisions#D97 · Godot's shared storage files are split by part, each deferred function named in place|D97]]): `_mark_initialized` comes with CanvasItemMaterial (REN-7), texture streaming with checkpoint 6, and `inspect_native_shader_code`, `get_argument_options` and the configuration warnings with the material editor (slice 18). The parts Godot keeps while `DISABLE_DEPRECATED` is off, its default, are kept, as the earlier parts kept them: ShaderMaterial's older parameter names, the `PackedFloat32Array` to `PackedVector4Array` conversion and StandardMaterial3D's 3.x names. The shader's NOTE line names RunicEngine and its version where Godot's names Godot Engine 4.8.stable.
* **Alternatives.** BaseMaterial3D alone, the part slice 18 needs first (not one to one: ShaderMaterial is in the same file and the parity table); a ShaderInclude class over the loader (a second path to the same files); Godot's NOTE line word for word (a generated shader that names another engine).
* **Cost of changing it.** The NOTE line is one format string; a ShaderInclude class would sit beside the loader.

#### D142 · The scene resources' server and BaseMaterial3D's shared state

*30 December 2026, REN-6 checkpoint 1, step 6, part 6 (RunicEngine 9f81f3e).*

* **Decided.** Godot's scene resources call the RenderingServer singleton, and BaseMaterial3D keeps its shaders by key, its dirty list, its shader names and the 2D materials in statics. Runic has no singletons ([[Active development decisions#D89 · The storage's singletons become the renderer context|D89]], [[Active development decisions#D109 · No singletons in the material storage|D109]]): the resources are given a `ResourceServer` (the material and texture storages, the utilities that free, the include loader, and the editor hint and the physical light units they read, Godot's `Engine::is_editor_hint` and project setting), and BaseMaterial3D's statics are a `Shared` object, one per renderer, whose constructor is `init_shaders` and destructor `finish_shaders`; every BaseMaterial3D is made with one. The facade makes both after the compositor and calls `FlushChanges` (Godot's `flush_changes`, which its scene tree calls when idle) as each frame begins, before the compositor's `begin_frame`.
* **Alternatives.** Process-wide statics, as Godot's (two renderers would share shaders made on another device); flushing as each frame ends (a change made during a frame would wait one more frame to draw).
* **Cost of changing it.** The constructors' first argument and the facade's two members.

#### D143 · Godot's object model on property tables

*30 December 2026, REN-6 checkpoint 1, step 6, part 6 (RunicEngine 9f81f3e).*

* **Decided.** A `Ref<Material>` or `Ref<Shader>` is a `std::shared_ptr`, and a `Ref<Texture2D>` the texture storage's RID: a material does not own a texture ([[Active development decisions#D105 · Godot's Variant becomes a typed shader value|D105]]). ClassDB's registration (`_bind_methods`' `ADD_GROUP`, `ADD_SUBGROUP`, `ADD_PROPERTY` and `ADD_PROPERTYI`) is each class's table of properties (the property's info, its index, a setter and a getter by name), generated from Godot's registration lines, which `Set`, `Get` and `GetPropertyList` read in the order Godot's Object reads its class's: the table's properties first, through their setters and getters with Godot's argument checks (`VariantCasterAndValidate`: a value whose type does not convert strictly is reported, and the setter still takes it converted; a texture must be a 2D texture of the storage), then `_set` and `_get`, with Godot's categories and property validation. `emit_changed` and `notify_property_list_changed` are revisions that count the changes; the meta `_stencil_owned` is a field. A property whose value is an object (`next_pass`, `shader`) is listed but set only by its typed function. The method bindings, the GDVIRTUAL calls scripts override, the enum constants' bindings and Resource's own properties are not taken. Godot's HashMaps are `std::unordered_map`s, which only changes the order of server calls that set independent parameters.
* **Alternatives.** No access by name (the material editor and the tests would need code per property); a generic Object and ClassDB (a reflection system the Engine does not have; EDT-3's Inspector is its place); Godot's insertion-ordered HashMap (a container for an order nothing reads).
* **Cost of changing it.** Another reflection would replace the generated tables and the three functions that read them.

#### D144 · The debug layer's materials are StandardMaterial3Ds

*30 December 2026, REN-6 checkpoint 1, step 6, part 6 (RunicEngine 9f81f3e).*

* **Decided.** The debug layer (REN-4) drew with the shader code BaseMaterial3D writes for a gizmo and a label, copied by hand and trimmed. With BaseMaterial3D ported, it makes its materials with it, as `EditorNode3DGizmoPlugin::create_material` makes a gizmo's with vertex colors (unshaded, alpha blending, both faces, no fog, the sRGB vertex color as albedo; white, as the colors are the vertices'), the text's with the font as its albedo texture (nearest, not repeated). It keeps REN-4's render priorities (0 and 1, not Godot's `RENDER_PRIORITY_MIN + 1`), and its overlay batch keeps its alpha blending without the depth test, where Godot's selected on-top gizmo is opaque at the highest priority (`set_on_top_of_alpha`). The world and physics layers share the shaders of the same key.
* **Alternatives.** The hand-copied code kept (two copies of the generator's output to keep in step); Godot's priorities and on-top settings (an opaque overlay, and the debug elements sorted before the other alpha materials).
* **Cost of changing it.** The layer's `MakeGizmoMaterial`.

#### D145 · Step 7 in three parts, the meshes with LODs in checkpoint 2

*30 December 2026, REN-6 checkpoint 1, step 7, part 1 (RunicEngine 6044de8).*

* **Decided.** Step 7, the checkpoint's reference scenes and the comparison, goes in three parts, each built, checked on the three presets and committed on its own: the texture scene; the material scene; then the parity rows, the module's docs and the issue's comment that close the checkpoint. Step 7's wording named meshes with LODs as well, and RunicDocs' port map checks the mesh LOD selection with checkpoint 2's scenes (its section on checkpoint 2, Scene culling: "they are ported and checked here"), where the facade's meshes take their LODs: what RunicDocs writes decides, so the LOD scene comes with checkpoint 2.
* **Alternatives.** A LOD scene now (the facade's LODs a checkpoint before the culling that selects them, against what the port map says); one scene for the textures and the materials (a larger image, where a wrong cell hides more easily within the tolerance and a failure says less).
* **Cost of changing it.** Nothing ported: a scene is a test, and the facade's LODs come either way.

#### D146 · The facade's layered and 3D textures

*30 December 2026, REN-6 checkpoint 1, step 7, part 1 (RunicEngine 6044de8).*

* **Decided.** The facade gains `CreateTextureLayered` (Godot's `texture_2d_layered_create`: a 2D array's layers, a cube map's six faces or the faces of an array of cube maps, by `TextureLayeredType`) and `CreateTexture3D` (`texture_3d_create`: the format, the size, the mipmaps and every slice of every level), with typed handles (`TextureLayeredId`, `Texture3DId`) that a `ShaderValue` takes as their RIDs, and their `Free`. A texture the storage refuses gives no handle, as with `CreateTexture2D` ([[Active development problems#P92 · A texture the storage refused left its RID allocated|P92]]).
* **Alternatives.** Godot's texture resources (ImageTexture3D, Cubemap, Texture2DArray) in the facade (a resource layer over the same server calls, which the facade has for no texture); the storage's RIDs handed out raw (every other facade handle is typed).
* **Cost of changing it.** The two functions and their handles.

#### D147 · The texture scene's images are Godot's bytes

*30 December 2026, REN-6 checkpoint 1, step 7, part 1 (RunicEngine 6044de8).*

* **Decided.** The texture scene's script writes every image's bytes as Godot holds them (`textures.bin`, mipmaps included) and the test uploads them unchanged, so the comparison checks what checkpoint 1 ported (the texture storage's format table with its swizzles, sRGB views and conversions, the decompressors, the sampling of each texture type) and not the compressors: Godot's compressors run on the CPU (`compress_with_gpu` off) for the formats they write, and a format no compressor writes takes the blocks of a format of the same block size (DXT3, built by hand from DXT1's color blocks with the alpha in 4 bits). A quad shows each of Godot's 49 image formats (its color and alpha through its sRGB and its linear view, an integer format through an unsigned sampler), and one each a texture with mipmaps, a 2D array, a cube map, a cube map array and a 3D texture, at 960 by 540 (`render_reference.sh` takes the size). The reference scenes' common parts (the files, the lines every scene writes, the comparison) are a test header the first lit scene's test uses too.
* **Alternatives.** The test compressing the images through Runic's own compressors (it would compare Runic's compressors with Godot's images, a question the Importer's tests answer); PNG files (the test has no decoder, and compressed formats are no PNGs).
* **Cost of changing it.** The scene's script and its loader in the test.

#### D148 · The facade's StandardMaterial3D and ORMMaterial3D, by property name

*30 December 2026, REN-6 checkpoint 1, step 7, part 2 (RunicEngine b30d84e).*

* **Decided.** The facade makes Godot's StandardMaterial3D and ORMMaterial3D (`CreateStandardMaterial3D`, `CreateOrmMaterial3D`) and sets their properties by the inspector's name (`SetMaterialProperty`: Godot's `Object::set`, with the setters' argument checks of [[Active development decisions#D143 · Godot's object model on property tables|D143]]; a texture by its handle). The renderer owns them, by their server material, and frees one with `Free`. A change waits for `BeginFrame`, which flushes the materials as Godot's scene tree does when idle ([[Active development decisions#D142 · The scene resources' server and BaseMaterial3D's shared state|D142]]), or until a mesh or an instance is given the material, where Godot asks for its `get_rid`, which writes a waiting shader first. An unknown name fails on an ORMMaterial3D and, Godot's way, only warns on a StandardMaterial3D ([[Active development problems#P87 · StandardMaterial3D's _set reports an unknown name as set|P87]]).
* **Alternatives.** A typed setter for each property (some 160 functions, and the material editor of slice 18 goes by name anyway); Godot's `BaseMaterial3D` handed out (a private type of the module).
* **Cost of changing it.** The three functions.

#### D149 · The meshes' vertex colors and second UVs after the material

*30 December 2026, REN-6 checkpoint 1, step 7, part 2 (RunicEngine b30d84e).*

* **Decided.** `MeshSurfaceData` gains `colors` and `uv2s` (Godot's `ARRAY_COLOR` and `ARRAY_TEX_UV2`), packed as Godot packs them, and they come after `material`, so the fields before keep their places. The initializers that list the fields in order give the two new ones: the module's own and RunicClient's debug scene, a program the package may edit; no other module builds a `MeshSurfaceData`.
* **Alternatives.** Godot's array order (the colors before the UVs), which would move `material` in every initializer; a second structure for the extra arrays (two ways to give a surface).
* **Cost of changing it.** The initializers.

#### D150 · One include loader per renderer

*30 December 2026, REN-6 checkpoint 1, step 7, part 2 (RunicEngine b30d84e).*

* **Decided.** `SetShaderIncludeLoader` gives the renderer one loader for the files a material shader `#include`s, which the preprocessor of `CreateMaterialShader` and the Shader resources (through the `ResourceServer`) read, as Godot's ResourceLoader serves every shader. The loader is asked for the path as written in the directive, with the path of the file that has it, and returns the file's path and code. Without one, an include does not resolve and the shader fails at its line ([[Active development problems#P93 · The facade's material shaders cannot include files|P93]]).
* **Alternatives.** A loader in each `MaterialShaderSource` (every caller passing the same one); the facade reading files itself (the Renderer does not know where a program's content is).
* **Cost of changing it.** The setter and a field.

#### D151 · What the material scene leaves out

*30 December 2026, REN-6 checkpoint 1, step 7, part 2 (RunicEngine b30d84e).*

* **Decided.** The material scene has StandardMaterial3D's and ORMMaterial3D's features, a feature or two in each of 70 cells, and leaves out what it cannot compare now: refraction and proximity fade read the screen and depth textures, and subsurface scattering is a screen-space effect, which later checkpoints bring with their scenes; alpha antialiasing needs MSAA, and anisotropic filtering is the device's own, so neither matches an image from another device; point size and particle trails need points and particles, which the facade's meshes do not draw. The test compares each cell on its own as well as the whole image, at the owner's tolerance (99% of the pixels within 8/255), so that a wrong cell cannot hide within the whole image's 1%.
* **Alternatives.** Every feature now, the left-out ones failing or drawing nothing to compare; the whole image only (a cell entirely wrong is about 1% of it).
* **Cost of changing it.** A cell each, in the scene of the checkpoint that brings the feature.

#### D152 · The checkpoint's last ten files are checked in part 3

*30 December 2026, REN-6 checkpoint 1, step 7, after part 2.*

* **Decided.** The metrics' rest of checkpoint 1 is eleven files: `material_storage`, read in step 5's part 5 and counted with checkpoint 6's texture streaming, and ten that Phase A ported and slice 14a moved to 4.8, which no step had checked whole: seven GLSL files (`scene_forward_clustered.glsl` and its include, `blit.glsl`, `integrate_dfg.glsl`, `half_inc.glsl`, `oct_inc.glsl`, `scene_data_inc.glsl`), `shader_types`, `shader_warnings` and `shader_expression`. Part 3 checks the ten before it closes the checkpoint. The GLSL files are Godot's byte for byte but the license header, `shader_types` is Godot's statement for statement, `shader_warnings` function for function; `shader_expression` is not ([[Active development problems#P95 · Phase A's shader conditions are not Godot's Expression|P95]]), and part 3 ports it again.
* **Alternatives.** Closing the checkpoint with the ten counted as Phase A left them; a fourth part for them.
* **Cost of changing it.** None: an order of work.

#### D153 · What of Godot's Expression the shader conditions take

*30 December 2026, REN-6 checkpoint 1, step 7, part 3 (RunicEngine f92fc1b).*

* **Decided.** `Expression` (RunicEngine's `Source/Shaders/Expression.cpp`) takes Godot's Expression where ShaderExpression's tokens reach it: the parser for the tokens that tokenizer makes (constants, identifiers, parentheses, the operators), the execution of the nodes they make (inputs, constants, `self`, the operators, a member or a call on `self`), and `Variant::evaluate`'s rows for nil, booleans and integers, with the error texts Godot's evaluators write (`ExpressionValue`). Left out: Expression's own tokenizer (strings, floating-point numbers, the built-in functions and types, `self`, `in`, `**`, `$` inputs), the dictionaries, arrays, constructors, built-in function calls, indexing and member access only its tokens make, and the operators' rows for texts and Godot's other Variant types. They serve the scripts' Expression class and need Godot's whole Variant and Object, which the Engine does not have. No condition a shader can write is affected: each is evaluated as Godot evaluates it ([[Active development problems#P95 · Phase A's shader conditions are not Godot's Expression|P95]]).
* **Alternatives.** Godot's Expression whole, on a Variant ported for it (the whole Variant and its utility functions, for a class nothing in the Engine calls); Phase A's evaluator kept (50 of Godot's 202 verdicts differ).
* **Cost of changing it.** The left-out parts, ported if a caller ever needs them, Godot's Variant first.

#### D154 · The shader conditions' identifiers are ASCII

*30 December 2026, REN-6 checkpoint 1, step 7, part 3 (RunicEngine f92fc1b).*

* **Decided.** ShaderExpression's identifiers take ASCII letters, digits and `_`: the module's rule for shader text (UTF-8 bytes, identifiers and numbers ASCII), so a byte past ASCII is an unexpected character. Godot reads a Unicode identifier (its XID tables in `core/string/char_range.cpp`), which then fails to execute, being a member of an instance never passed: both refuse such a condition, with other messages ("Unexpected character." here, "Condition evaluation error." in Godot).
* **Alternatives.** Godot's XID tables (some 1,500 ranges) and UTF-8 decoding in the tokenizer, for the message.
* **Cost of changing it.** The two character tests, with the tables.

#### D155 · Godot's undefined integer arithmetic, as x86-64 gives it

*30 December 2026, REN-6 checkpoint 1, step 7, part 3 (RunicEngine f92fc1b).*

* **Decided.** Where a condition reaches arithmetic that C++ leaves undefined, Runic gives what Godot's x86-64 builds give: a 64-bit overflow wraps (`9223372036854775807 + 1 < 0` holds), a shift count is taken modulo 64 (`(1 << 64) == 1` holds, as Godot's binary shows), and a power past int64's range converts to the smallest value. `hex_to_int`'s and `to_int`'s corners wrap the same way.
* **Alternatives.** Refusing such a condition (a difference from Godot, on conditions Godot takes); ARM64's saturating conversion for the power, where Godot's own builds differ (no condition reaches the power: ShaderExpression has no token for it).
* **Cost of changing it.** Three helpers.

#### D156 · Checkpoint 2 in six steps

*30 December 2026, REN-6 checkpoint 2, before step 1 (RunicEngine's `phase-b/README.md`).*

* **Decided.** Checkpoint 2's Godot files (`renderer_scene_cull`, `rendering_light_culler`, `renderer_scene_occlusion_cull`, `dynamic_bvh` and the raycast module's `raycast_occlusion_cull`: 10,041 lines; `renderer_geometry_instance` came in checkpoint 1) go in six steps, each read whole, built, checked on the three presets and committed on its own, as checkpoint 1's were: 1, the foundations (DynamicBVH, BinSortedArray, the math the culling calls); 2, the light culler; 3, the occlusion culling on Embree 4.4.0, built as Godot builds it; 4, the scene cull's state (cameras, scenarios, instances, pairing, visibility ranges and parents, the dirty-instance update, a pair of trees per cell); 5, its frame (`render_camera`, `_render_scene`, `_scene_cull` on Core's pool, the directional shadows, the occlusion buffers, the cells' offsets into the forward renderer's lists, Phase A's cull removed); 6, the reference scenes and the measurements. The scene cull calls the light culler and the occlusion culler, so they come first, and its 6,005 lines split where Godot's file does, between what changes the scene and what draws a frame. Godot's `PagedArray` stays a `std::vector`, as checkpoint 1 has it, so `bin_sorted_array` goes to the Renderer, not Core.
* **Alternatives.** One commit for the checkpoint (a 10,000-line change no check could narrow down); the scene cull before the culler and the occlusion culler, each named in place until it came.
* **Cost of changing it.** Nothing: an order of work.

#### D157 · The Renderer computes as Godot does, bit for bit

*30 December 2026, REN-6 checkpoint 2, step 1 (RunicEngine fbfb742).*

* **Decided.** Godot builds all its code with `-ffp-contract=off` (`platform/linuxbsd/detect.py`, `platform/windows/detect.py`): no fused multiply-adds, so every operation rounds on its own. The Engine's x86-64-v3 baseline has FMA, which GCC and Clang use where they may. The Renderer and its tests now build with `-ffp-contract=off`, and SceneMath keeps Godot's arithmetic: its steps in double (`get_fovy`, `set_perspective`), its float `deg_to_rad` and `rad_to_deg` (the factor computed in float), its normalization by a division (a zero vector stays zero), the order of its operations in the point and plane transforms, and its unary minus (GLM's `-v` is `0 - v`, which gives +0 where Godot gives -0). A Godot project has Godot 4.8's binary compute 133 cases of the math the culling calls (3,930 numbers: projections and their values, planes and endpoints under three cameras, convex mesh points, transforms, inverses, `looking_at`, normalization, boxes); SceneMath gives the same bits for every one. Before the two last fixes, 89 numbers differed: `get_fov` by one unit in the last place, and zeros by their sign.
* **Alternatives.** Keeping the compilers' fused multiply-adds and comparing within a few units in the last place (visible sets could then differ from Godot's at the frustum's edges, which checkpoint 2's scenes compare); building the whole Engine without them (a choice for the owner and RunicDocs, since the simulation's code is not Godot's).
* **Cost of changing it.** One compile option, and the reference test's tolerance.

#### D158 · The light culler after the scene cull's state

*30 December 2026, REN-6 checkpoint 2, step 1 (RunicEngine fbfb742).*

* **Decided.** Godot's `rendering_light_culler` includes `renderer_scene_cull.h` and works on its `Instance` and `InstanceBounds`: a light's base and transform, an instance's transformed box, the bounds the cull keeps for each instance. It cannot be ported before them, while the occlusion culling needs nothing of the scene cull. So [[Active development decisions#D156 · Checkpoint 2 in six steps|D156]]'s steps are reordered: 2, the occlusion culling; 3, the scene cull's state; 4, the light culler; 5, the frame.
* **Alternatives.** The light culler in step 2 on stand-in types for the scene cull's (not Godot's file as it is, and rewritten in step 3); the light culler folded into the frame's step.
* **Cost of changing it.** Nothing: an order of work.

#### D159 · Embree's scenes are built by Core's pool

*30 December 2026, REN-6 checkpoint 2, step 2 (RunicEngine c01e694).*

* **Decided.** Godot builds each scenario's occluder scene on a thread of its own (`commit_thread`), whose `rtcCommitScene` runs the build on Embree's own threads: the device is made with `threads=` the processors but two (at least one), and Embree starts that many threads but one the first time it builds. RunicDocs' one worker pool (Core's pool runs culling and command recording; no second pool competing for cores) and Core's rule that no library owns threads rule that out, so the build is jobs of Core's pool that join it (`rtcJoinCommitScene`): as many as Embree's device has threads and the pool has threads besides the driving one (Embree's scheduler takes at most twice its threads in joiners). The device keeps Godot's `threads=`, which sizes Embree's split of the work, and never starts a thread: a test counts the process's threads, and with Godot's `rtcCommitScene` it finds 13 more on 16 processors. The scenario reads the jobs' group where Godot reads `commit_done` and swaps its scenes at the first update that finds the group done, as Godot does. Without a pool, or with a pool of one worker, the build runs at once on the calling thread.
* **Alternatives.** Embree's own threads with Godot's commit thread (a second pool competing for cores, against RunicDocs); one job and a single-threaded build (`threads=1`: nothing held but one worker, and the build as slow as one core makes it); a kind of Core job the driving thread never runs while it waits for other work (a change to Core's interface, which this package reports rather than makes); a build the frame waits for (Godot builds in the background).
* **Cost of changing it.** One function (`StartCommit`). What this way costs: a build holds the workers it joins while it runs, and a commit job still queued when the driving thread waits for other work is run by that thread, which then waits for the build; step 6 measures scenes whose occluders move.

#### D160 · A query visits the cells whose trees can hold what meets it

*30 December 2026, REN-6 checkpoint 2, step 3 (RunicEngine eb598da).*

* **Decided.** RunicDocs › Godot-derived code › Culling per cell keeps Godot's DynamicBVH unchanged, one pair per render cell with positions local to the cell, and has culling and pairing test the cells' root bounds first ([[Active development decisions#D24 · One BVH pair per 64 m cell is measured before it is kept|D24]] measures it in step 6); how a shape finds the cells it must test, what an instance reaching past its cell does and how the flat arrays name their cells were open. A scenario keeps its cells in a map by render cell, each with Godot's pair of trees in the cell's space, made when a leaf first enters the cell and freed when both trees are empty, and for each tree a list of the cells with leaves and a list of those with a far-reaching leaf. A leaf is far-reaching when its box reaches more than one cell (`kNearCellReach`) past its own cell on an axis. A shape given in one cell's space (the pairing's box, `instances_cull_aabb`'s, `instances_cull_ray`'s segment's box) visits, once each, the cells from `ceil(min / 64 − 2)` to `floor(max / 64 + 1)` on each axis relative to its cell (clamped to the cells' range; a box with no number in it visits none), each looked up in the map (or, when that range holds more cells than have leaves, the cells with leaves walked and kept if in range), and then the cells with a far-reaching leaf; `instances_cull_convex` walks every cell with leaves, since a convex shape may be open. The shape is moved into a visited cell's space by the cells' distance, worked out in double and cast to float. An instance keeps three cells: the one its transform is relative to, the one its boxes are in (Godot leaves an instance whose basis has no volume where its leaf and arrays were, but works its box out) and the one its leaf is filed in; its entries in the scenario's flat arrays and in the visibility array name the leaf's cell, so that the frame moves each cell into the camera's space once (step 5).
* **Alternatives.** Godot's one pair per scenario (32-bit positions, which need every instance moved when the origin moves: against RunicDocs); flat arrays per cell (Godot's frame scans one array per scenario and splits it among the threads by index); testing every cell's root bounds in each query (a cost that grows with the cells, about 24,000 over 10 km); a near reach of half a cell (8 lookups for a small box instead of 27, but every light over 32 m across becomes far-reaching and is visited by every query); levels of cells (more code than Godot's, before [[Active development decisions#D24 · One BVH pair per 64 m cell is measured before it is kept|D24]]'s measurement); the cells' coordinates in the arrays instead of pointers (a lookup per entry each frame).
* **Cost of changing it.** The cells' section of the scene cull (`ForEachCellNear`, `ForEachCellWithLeaves`, the cells' lists) and the two places that file a leaf; the reach is one constant. [[Active development decisions#D24 · One BVH pair per 64 m cell is measured before it is kept|D24]]'s measurement in step 6 may change the cell a tree covers.

#### D161 · The occluders reach the occlusion culling in one float space

*30 December 2026, REN-6 checkpoint 2, step 3 (RunicEngine eb598da).*

* **Decided.** Godot's occlusion culling keeps a scenario's occluders in one Embree scene, in float, from the transforms the scene cull gives it. Runic's places are a cell and a position in it, so the scene cull gives an occluder's transform with its cell's corner added, in double, then cast to float: one float space per scenario, around the world's origin (a float's step is 1 mm at 8 km and 4 mm at 32 km). Step 5 gives the culling the camera in the same space.
* **Alternatives.** An origin per scenario near the camera, the scene placed again when the camera goes far (every occluder of the scenario rebuilt; Godot's double-buffered build would show it a frame late); an Embree instance per cell (Embree's one instance level allows it, but the rays would traverse instances where Godot's traverse one scene).
* **Cost of changing it.** One function (`OcclusionTransform`) and step 5's camera. Provisional until step 6 measures worlds 10 km across.

#### D162 · The trees' optimization goes to one cell a frame

*30 December 2026, REN-6 checkpoint 2, step 3 (RunicEngine eb598da).*

* **Decided.** Godot's `update` gives each of a scenario's two trees `rendering/limits/spatial_indexer/update_iterations_per_frame` (10) incremental optimization passes a frame. With a pair per cell ([[Active development decisions#D160 · A query visits the cells whose trees can hold what meets it|D160]]), the passes go to one cell's pair a frame for each scenario and tree, the cells taking turns through the list of cells with leaves (a cursor that starts over at its end), so a tree is optimized as often as Godot's when there is one cell and a frame's cost stays Godot's.
* **Alternatives.** Godot's passes for every cell each frame (about 36 ms a frame over a world 10 km across: 24,000 cells, 10 passes, about 150 ns a pass); the cells changed since their last turn first (a list of changed cells to keep).
* **Cost of changing it.** One function (`OptimizeNextCell`). Step 6 measures how the trees hold up with moving instances.
