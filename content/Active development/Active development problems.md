---
title: "Active development problems"
tags:
  - "active-development"
created: "2026-12-28"
modified: "2026-12-28"
---

What went wrong or got in the way, numbered (P1, P2…): problems in the work, conflicts between the plan and what was found, bugs found in Godot, and the code the run rewrote. Each says what happened, what was done and where it stands. Decisions (D1, D2…) are in [[Active development decisions]].

### Open

#### P1 · The editor's viewport test needs an unlocked desktop

*28 December 2026.* `programs.runic_editor_viewports` timed out on the run's first check: the session was locked, so the compositor presented no frames to the editor's X11 window. It passed in Phase A. While presentation blocks, the editor also ignores SIGTERM (only SIGKILL stops it). **Where it stands:** recorded in the state's Open items; the run's checks pass with the desktop unlocked; the SIGTERM part is looked at with the render thread.

### Bugs found in Godot

The rule ([[Godot-derived code (Engine)]]): a bug found in Godot is ported as it is and noted here, unless it breaks a test.

#### P3 · Godot leaks re-spirv's shader modules when a pipeline fails

*28 December 2026, REN-6 checkpoint 1, step 2.* In `render_pipeline_create`, the shader modules re-spirv makes for a specialized pipeline are destroyed only after a successful `vkCreateGraphicsPipelines`; both early returns (the Adreno 660 workaround and the error) skip it, and the next call clears the list, so those modules are never destroyed. The port first destroyed them on every path; it was put back as Godot has it, with a comment at the place. **Where it stands:** ported as it is. If a test ever creates a pipeline that fails, the validation layer reports the modules at device destruction; the fix is three lines.

### Conflicts between the plan and what was found

#### P2 · The owner's unpushed work and the plan of 26 December

*28 December 2026, at the run's start.* The owner's local commits of 10 to 18 December, never pushed, met the plan of 26 December in two places: RunicDocs c6ffe6f (the Window row) against the SDL3 branch, and the re-plan of 18 December (9ab1be6) against the plan's order for slices 15 to 23. **Done:** the plan's wording won for the Window row and the order; the module tables came in ([[Active development decisions#D1 · What came into phase/b|D1]]).

#### P4 · Five branches held Phase A, none of them all of it

*28 December 2026.* `phase/a` (dbcaa4f) lacked Phase A's slices 10 to 14; `stage-a-part-2` held them, with six commits never pushed; RunicEngine's local `main` was 87 commits ahead of GitHub; RunicDocs' local `main` held ten Phase A commits never pushed; `layout` had four commits no other branch held. **Done:** every branch was checked commit by commit against `phase/a` and `phase/b` before any deletion ([[Active development decisions#D3 · Three branches per repository|D3]], [[Active development branches]]).

#### P5 · A step of the port that cannot build in pieces

*28 December 2026, REN-6 checkpoint 1, step 2.* The driver interface and Godot's Vulkan driver (7,605 lines) only build together: an interface method needs its driver in the same commit. So the step builds only once the whole driver is written, and its work spends hours unbuilt. **Done:** the driver is written in parts in Godot's order, each part checked against Godot's section before the next; the unbuilt parts are committed where no build reads them ([[Active development decisions#D4 · Unbuilt work is committed where no build reads it|D4]]).

### Solved

#### P6 · Godot's anonymous struct and -Wpedantic

*28 December 2026, step 2.* Godot's `RenderPassClearValue` puts depth and stencil in an anonymous struct inside a union, which the build's `-Wpedantic` refuses. **Done:** named members, same layout ([[Active development decisions#D38 · RenderPassClearValue is a union with named members|D38]]).

#### P7 · Names in step 1's types that Godot's driver uses differently

*28 December 2026, step 2.* Writing the driver against step 1's types found two sets of names that did not follow Godot's: the shader stage bits and the shader version enums. **Done:** renamed to Godot's, in step 2's patch.

#### P8 · Libraries the driver needs that Runic did not fetch

*28 December 2026, step 2.* Godot's driver includes `vk_enum_string_helper.h` (Vulkan-Utility-Libraries), and re-spirv needs SPIRV-Headers. **Done:** a pinned recipe for Vulkan-Utility-Libraries; re-spirv takes SPIRV-Headers from the copy SPIRV-Reflect already brings, so no second copy is fetched ([[Active development decisions#D25 · Four new pinned libraries, at Godot 4.8's versions|D25]]).

### Rewritten

Code the run replaced, and code it wrote twice.

#### P9 · Phase A's Vulkan driver gives way to Godot's

*REN-6 checkpoint 1, step 2, in progress.* Phase A's `VulkanDriver` (ported in slices 2 to 4 from parts of Godot 4.7.2) is replaced by Godot 4.8's whole `rendering_device_driver_vulkan`; `DeviceDriver.hpp` grows to Godot's whole `RenderingDeviceDriver` interface, the context to Godot's `RenderingContextDriverVulkan`, and the swap chain's extension goes back to Godot's "required" (Phase A had made it optional).

#### P10 · Two helpers written back as Godot has them

*28 December 2026, step 2.* The port first had a helper for binding uniform sets, shared by render and compute, and one for re-spirv's specialization, believed to be shared with `compute_pipeline_create`. Both were rewritten inline, as Godot has them: the two binding functions are separate in Godot, and Godot's compute pipeline has no re-spirv step at all (found when its section was read) ([[Active development decisions#D40 · Each Godot function keeps its own body|D40]]).
