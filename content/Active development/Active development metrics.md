---
title: "Active development metrics"
tags:
  - "active-development"
created: "2026-12-28"
modified: "2026-12-29"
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
| REN-6 checkpoint 1, step 4 (2 of 3) · `shader_rd` whole, on Godot's CryptoCore (1 of 3, 61ced99) | 1 | 1,545 | 1,545 | +2,957 −587 | 61ced99, f653f78 |
| The rest of REN-6 checkpoint 1 | 45 | 61,555 | 0 | | |
| REN-6 checkpoints 2 to 7 | 121 | 64,419 | 0 | | |
| TXT-1, REN-7, AUD-3, ANIM-1 | 69 | 66,013 | 0 | | |
| **Slice 14b** | **253** | **227,864** | **35,877 (15.7%)** | | |

Slice 14a (MATH-2, REN-14, IMP-3) moved Phase A's ported files from Godot 4.7.2 to 4.8: its files are counted in the port map's slice 14a table, not here. Godot's core files that step 3 brought into Core and Math (`rid.h`, `rid_owner.h`, `paged_allocator.h`, `spin_lock.h`, three functions of `hashfuncs.h`, `rect2i.h`) are not in slice 14b's list and are not counted either.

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
| REN-6 checkpoint 1, step 4 | 28 December, from 20:41 (stopped 21:12 to 23:52 by the usage limit) | In progress: 2 of 3 done |

### The 500-player battle

Not run yet: it opens the branch after the port ([[Active development decisions#D6 · The 500-player battle benchmark|D6]]). It will record, at 500 players and above: tick time per Flecs phase, query times, Jolt's step time, memory, and the number of entities and bodies.
