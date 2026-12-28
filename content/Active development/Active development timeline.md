---
title: "Active development timeline"
tags:
  - "active-development"
created: "2026-12-28"
modified: "2026-12-28"
---

What the run did and when, newest first. Times are Brasília time (UTC−3); for commits they are the commit's time. Every commit, with its files, is in [[Active development commits]]; the decisions named here (D1, D2…) are in [[Active development decisions]], the problems (P1, P2…) in [[Active development problems]].

### 28 December 2026

* **20:41 · Godot's license headers checked:** RunicEngine 7e6b826, a scan that fails on a derived file whose license header or line of origin is missing or changed, with the headers it found broken fixed (D77, [[Active development problems#P30 · Godot license headers that lost a line|P30]]). Step 4 (the shader side) is next.
* **20:34 · REN-6 checkpoint 1, step 3 done:** RunicEngine 3e7d3e9 (Godot's whole rendering device and graph behind Godot's public API, with the uniform set cache, the shader include database, `multi_uma_buffer` and the shader library interface; Core gains Godot's RID and its pools, `PagedAllocator`, `SpinLock` and hash functions, Math gains `Rect2i`; the DevOverlay, the editor and the programs on Godot's API) and 249fd94 (the state table), RunicDocs `phase/b` c991b13 (the parity table and port map); 803 tests on `debug`, `ci-gcc` and `ci-clang` with the GPU and the validation layer required, no warning; Core's tests under ThreadSanitizer with no report; the first lit scene still 99.997% within 8/255 of Godot's.
* **19:24 to 20:34 · Step 3 built and checked.** The public API's forwards and the callers (D65 to D68, D74), the tests rewritten on Godot's API (D70, D71). The first build's runs found three Phase A mistakes that Godot's device refuses (P23 to P25), the graph gap EDT-1 had fixed, back in Godot 4.8's graph (P26, D69), tests that assumed Phase A's barriers and frame counts (P27, P28) and a test's counter that raced (P29); two of 803 tests failed on each preset in the first three-preset run, none in the second.
* **19:24 · Step 3 so far on origin:** RunicEngine `phase/b` 25a70c6: the step's new files and a patch of its other changes in `phase-b/wip-ren6-step3/`, which no build reads (D4, D50); the state file names what is left.
* **18:52 · The session resumed** on the owner's word, where it had stopped.
* **16:23 · The session stopped** at the usage limit, in the middle of step 3 (the device's sixth part compiling).
* **15:33 to 19:20 · REN-6 checkpoint 1, step 3: Godot's whole device written** (stopped 16:23 to 18:52 by the usage limit). Godot's `rendering_device.cpp` (10,239 lines) in nine parts in Godot's order (resources, textures, render passes and framebuffers, shaders and uniform sets, pipelines with ray tracing, screens and draw lists, compute and ray tracing lists, transfer workers, frames, initialization and the end), with its header, `rendering_device_graph`, Godot's RID pools and `Rect2i`, the shader include database, the uniform set cache (brought forward, P21), the error checks, the grouped profiler zones, and Godot's hash helpers, `PagedAllocator` and `SpinLock` in Core with tests (D50 to D64). Each part compiles with the Renderer's flags and no warning; five more Godot bugs are kept (P15 to P19). Not built yet: every caller of the device moves in the same commit (P20).
* **15:03 · REN-6 checkpoint 1, step 2 done:** RunicEngine 0d57f3b (Godot's driver interface and its whole Vulkan driver, ray tracing included, with the context, shader container, hooks and four new pinned libraries; the device and the graph on Godot's driver), RunicDocs `phase/b` 19d321a (the parity table and port map); 781 tests on `debug`, `ci-gcc` and `ci-clang` with the GPU and the validation layer required, no warning. Decisions D42 to D49; D45 replaces D22 (Godot's patches to VMA through its public interface).
* **14:20 to 15:03 · Step 2 finished and checked.** Godot's lines 6354 to 7605 (ray tracing, compute, queries, labels, breadcrumbs and the device fault report, the rest); the parts became `VulkanDriver.cpp` (8,537 lines); the device, the graph and the tests' recording driver were moved onto Godot's interface; the first run failed 47 of 781 tests, fixed by four changes ([[Active development problems#P11 · The first run on Godot's driver: 47 of 781 tests failing|P11]]).
* **14:20 · REN-6 checkpoint 1, step 2: two corrections toward Godot.** `render_pipeline_create` in Godot leaks re-spirv's temporary shader modules when the pipeline fails; the port had freed them, and now keeps Godot's bug, by the rule that bugs are ported as they are and noted ([[Active development problems#P3 · Godot leaks re-spirv's shader modules when a pipeline fails|P3]]). The port's re-spirv helper, written for render and compute pipelines, went back inline: Godot's compute pipeline has no re-spirv step ([[Active development problems#P10 · Two helpers written back as Godot has them|P10]]).
* **14:15 · This folder.** Created on RunicDocs `main`, with `tools/build_active_development.py`, which writes [[Active development state]] and [[Active development commits]] from the repositories (D5).
* **14:06 · The owner's directive in the plan.** RunicDocs `phase/b` 81e3539: the Continuous development note records it.
* **14:05 · The unfinished step on origin.** RunicEngine `phase/b` d564a07: step 2's driver parts (p1 to p12, Godot's lines 1 to 6354) and a patch with its other changes, in `phase-b/wip-ren6-step2/`, which no build reads (D4); the state file records the directive.
* **13:58 to 14:03 · Three branches per repository** (D3, [[Active development branches]]). RunicEngine: `phase/a` moved to the end of Phase A (2c89d99) and pushed; `layout` kept as the tag `archive/layout`; six branches deleted here and on GitHub; pull requests #200 and #201 closed. RunicDocs: `phase/a` created at the owner's local `main` (9ab1be6) and pushed; eight branches deleted on GitHub; pull requests #8 and #9 closed.
* **13:52 · The owner's directive** (Portuguese): go on until told to stop, port 100% of Godot with ray tracing, then a new branch for the rest of the Engine; take every decision and record it with its alternatives; only three branches; a live development folder in RunicDocs; a 500-player battle benchmark ([[Active development#The owner's directive of 28 December 2026|the directive]]).
* **10:43 · The session stopped** at the usage limit, in the middle of step 2: Godot's Vulkan driver ported through line 6354 of 7,605, uncommitted.
* **09:57 to 10:43 · REN-6 checkpoint 1, step 2 started:** the driver interface and Godot's Vulkan driver, one part per section of Godot's file: utilities, initialization, memory, buffers, textures, samplers, vertex arrays, barriers, fences and semaphores, commands, swap chains and framebuffers, shaders, uniform sets, transfers, pipeline cache, render passes, render commands and render pipelines.
* **09:57 · REN-6 checkpoint 1, step 1 done:** RunicEngine c77dc3e (Godot's `rendering_device_commons` whole: 232 data formats and their queries, every size and block equal to Godot's table), RunicDocs 35c0d69; 781 tests on `debug`, `ci-gcc` and `ci-clang`, no warning.
* **09:36 · IMP-4 done:** RunicEngine 011df2a (mesh LODs and shadow meshes at import, bit for bit with Godot 4.8 on eleven reference meshes), RunicDocs 6d06b1c.
* **09:07 · Slice 14a done:** RunicEngine d48dd71 (the seven presets, the runnable result, the slice note).
* **09:03 · IMP-3 done:** RunicEngine a59682d (the Importer on Godot 4.8), RunicDocs b3538e8.
* **08:24 to 08:45 · REN-14 done:** RunicEngine a6a8a40 and 701bf0c (the scene shaders, shader language, preprocessor, device and graph on Godot 4.8), RunicDocs 6a9c35b.
* **08:17 · MATH-2 done:** RunicEngine e0ba5f0 (Runic::Math on Godot 4.8), RunicDocs 2eabc80.
* **07:56 to 08:07 · Phase B's first session started:** RunicDocs `phase/b` cut from `docs/godot-4.8-port` with the owner's unpushed commits (D1); RunicEngine 0881ea8; the `debug` tests passed, 753 of 753.

### 26 December 2026

* **03:27 to 03:36 · The plan of Phase B** (the owner): RunicDocs 4d559db (the Godot port replanned on Godot 4.8: whole modules in slices 14a and 14b, the parity table) and 827767f (Continuous development, the port map file by file); RunicEngine `phase/b` cut from `stage-a-part-2` (225572a) with the run's state file and setup (f017cc3).

### 10 to 18 December 2026 · Phase A

Slices 0 to 14 with G1 and G2, on RunicEngine `phase/a` (its notes in [`phase-a/`](https://github.com/PedroVicente98/RunicEngine/tree/phase/a/phase-a)). On 18 December the owner's review brought DEV-4's readable trace, SIM-1's pause and single steps, EDT-1's fonts and tool strip and the RunicEditor's Play, Pause and Step; they came into `phase/b` on 28 December.
