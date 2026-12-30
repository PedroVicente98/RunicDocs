---
title: "Active development"
aliases:
  - "Development log"
tags:
  - "active-development"
created: "2026-12-28"
modified: "2026-12-30"
---

What Claude Code builds in RunicEngine while the owner isn't watching, so that all of it can be followed live and reviewed afterwards: what is being done now, what is done and what comes next, every decision with the alternatives it left out, the problems and what was rewritten, the measurements, and every commit with its files. The owner asked for it on 28 December 2026. The run updates this folder at every step and pushes it to `main`: GitHub shows it at once, and the site a few minutes later, after it rebuilds.

### Now

![[Active development state#Next step]]

### The pages

| Page | What it holds | When it changes |
| :--- | :--- | :--- |
| [[Active development state]] | The run's state table: every slice and package of the phase with its status and commits, the open items, the measurements. Generated from the run's own state file | Every step |
| [[Active development timeline]] | What happened and when, newest first | Every step |
| [[Active development decisions]] | Every decision the run took alone, with the alternatives and what changing it would cost | When one is taken |
| [[Active development problems]] | Problems, conflicts with the plan, things rewritten, bugs found in Godot | When one is found |
| [[Active development metrics]] | Tests, warnings, lines read and written, checks, comparisons with Godot, performance | Every package |
| [[Active development commits]] | Every commit of the run in RunicEngine and RunicDocs, with its files and lines. Generated from git | Every push |
| [[Active development branches]] | The three branches of each repository, and what happened to the others | When a branch changes |

The two generated pages come from `tools/build_active_development.py` (see the repository's README); the others are written by the run.

### Where the work is

| What | Where |
| :--- | :--- |
| The code | RunicEngine, branch [`phase/b`](https://github.com/PedroVicente98/RunicEngine/tree/phase/b) |
| The run's own state file, which a new session resumes from | [`phase-b/README.md`](https://github.com/PedroVicente98/RunicEngine/blob/phase/b/phase-b/README.md) on that branch; [[Active development state]] is its copy |
| The plan's notes the port changes (the parity table, the port map, the slice notes) | RunicDocs, branch [`phase/b`](https://github.com/PedroVicente98/RunicDocs/tree/phase/b). They reach `main`, and this site, when the phase merges; until then the links below open them on GitHub |
| This folder | RunicDocs `main` |

### How the run works

* **The rules:** [Continuous development (Engine)](https://github.com/PedroVicente98/RunicDocs/blob/phase/b/content/Architecture/Continuous%20development%20%28Engine%29.md) (on RunicDocs' `phase/b`): the prompt that starts and resumes the run, the loop for each package (read, contract, Godot reference, code, compare, check, record, commit), and the order in which the run decides when RunicDocs is silent.
* **The port's rules:** [[Godot-derived code (Engine)]]: ports are one to one; each Godot file is read whole.
* **What is ported, file by file:** [Godot port map (Engine)](https://github.com/PedroVicente98/RunicDocs/blob/phase/b/content/Architecture/Godot%20port%20map%20%28Engine%29.md); **which techniques are done:** [Godot parity table (Engine)](https://github.com/PedroVicente98/RunicDocs/blob/phase/b/content/Architecture/Godot%20parity%20table%20%28Engine%29.md).
* **The slices of the phase:** [Slice 14a · New Godot base](https://github.com/PedroVicente98/RunicDocs/blob/phase/b/content/Development/Slice%2014a%20%C2%B7%20New%20Godot%20base.md) and [Slice 14b · The Godot port](https://github.com/PedroVicente98/RunicDocs/blob/phase/b/content/Development/Slice%2014b%20%C2%B7%20The%20Godot%20port.md), then slices 15 to 23 of the [[Vertical-slice roadmap]].

### The owner's directive of 28 December 2026

The owner wrote it in Portuguese; this is its content. It changes the run's stops and adds to its rules (the Continuous development note has it too):

1. **Go on until the owner says stop.** When the credit runs out, wait for it and resume.
2. **Port 100% of Godot first** (ray tracing included), then cut a new branch from that work for the rest of the Engine: its APIs and foundation, as the slices map them. (On 29 December the owner kept that work on `phase/b`: [[Active development decisions#D122 · The work after the port stays on phase/b, up to World UI|D122]].)
3. **Take every decision**, and record each one with the alternatives considered and not chosen.
4. **Three branches per repository**, in RunicEngine and RunicDocs: `main`, Phase A's and the current one. Every other branch removed; all work committed and pushed.
5. **Mark every finished slice where the owner can see it live**, outside the chat: this folder, with what is being done, what is done and what comes next, the commits and files, the decisions, the timeline, the problems, conflicts and rewrites, and the metrics; linked to the slices and notes it touches.
6. **A high-performance test:** a battle of 500 players with many entities and Jolt bodies, players moving and using abilities, the Flecs systems running in many granular stages and simulating many things, with fast queries; no network yet.

### The owner's word of 29 December 2026

At 09:12 the owner wrote "continue up to material editor": the run was to stop after [Slice 18 · Material editor](https://github.com/PedroVicente98/RunicDocs/blob/phase/b/content/Development/Slice%2018%20%C2%B7%20Material%20editor.md) (EDT-25).

At 15:19 the owner moved the stop to [Slice 20 · World UI](https://github.com/PedroVicente98/RunicDocs/blob/phase/b/content/Development/Slice%2020%20%C2%B7%20World%20UI.md), on `phase/b` ([[Active development decisions#D122 · The work after the port stays on phase/b, up to World UI|D122]]): the run goes on through the Godot port, the 500-player battle benchmark and slices 15 to 20, and stops there with its report (what is done, what is measured, what waits for the owner and why it stopped). The owner then reviews everything, the port and slices 17 to 20 above all, adjusts case by case, and merges `phase/b` into `main`; until then every decision stays provisional. Two things wait for that end, with the owner at the computer: the editor's viewport test, which needs the desktop session unlocked ([[Active development problems#P1 · The editor's viewport test needs an unlocked desktop|P1]]), and a stray image file at RunicEngine's root, which the owner deletes.

### What comes next

1. **Slice 14b, the Godot port:** REN-6 in seven checkpoints (device, shaders and storage; scene culling; clusters, lights and shadows; sky, fog and GI; effects, antialiasing and upscaling; decals, particles, skeletons, trails and streaming; ubershaders), then TXT-1 (text), REN-7 (2D canvas), AUD-3 (audio server, effects, drivers) and ANIM-1 (animation): 256 Godot files, about 228,500 lines to read whole. Ray tracing comes with the device (checkpoint 1): Godot 4.8 has it in its RenderingDevice (acceleration structures, ray-tracing pipelines, trace commands) and in no renderer effect ([[Active development decisions#D7 · Ray tracing|D7]]). Then the Godot parts no plan named, which "100%" includes ([[Active development decisions#D8 · Godot parts no plan names|D8]]).
2. **On `phase/b`, after the port** ([[Active development decisions#D122 · The work after the port stays on phase/b, up to World UI|D122]], which replaces [[Active development decisions#D9 · The branch after the port|D9]]): the 500-player battle benchmark ([[Active development decisions#D6 · The 500-player battle benchmark|D6]]), then slices 15 to 20 in the order of the [[Vertical-slice roadmap]], and the run's stop after slice 20 · World UI. Ray-traced effects ([[Active development decisions#D7 · Ray tracing|D7]]) come where the plan puts them: ray-traced GI is REN-18, in slice 77+.
