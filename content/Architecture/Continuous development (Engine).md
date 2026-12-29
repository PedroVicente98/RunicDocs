---
title: "Continuous development (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
created: "2026-12-26"
modified: "2026-12-28"
---

How Claude Code builds a whole phase from one prompt. The owner sends the prompt below to start, and the same prompt again to resume after any interruption; everything a session needs to know is in the repositories, never in the conversation. Decided by the owner on 26 December 2026, on the model of Phase A, which ran the same way.

### The prompt

Start Claude Code in the RunicEngine folder, with RunicDocs beside it, and send:

```text
Continue the continuous development of RunicEngine.

Read, in this order: CLAUDE.md; phase-b/README.md on the branch phase/b (check it
out; fetch it first); then RunicDocs › Architecture › "Continuous development
(Engine)", from RunicDocs' branch phase/b, or docs/godot-4.8-port if phase/b does
not exist yet. Follow that note exactly: it holds the order, the loop, what you may
decide alone and when to stop.

Resume from the first unfinished line of the state table in phase-b/README.md. Work
through the packages in order, without asking me between them, until the phase's gate
or a stop condition. Port Godot 4.8 one to one: read each Godot file whole, never
simplify, and never mark as done what the parity table does not show as ported.

You may commit and push to the branch phase/b of RunicEngine and RunicDocs, and
comment on the issues of the packages you finish. Never push to main, never merge a
pull request, never force-push.

Keep the state table current, so this same prompt resumes the work. When you stop,
tell me what is done, what is measured, what waits for me, and why you stopped.
```

### The owner's directive of 28 December 2026

On 28 December 2026 the owner widened the run (the message was in Portuguese; this is its content in English). Where it differs from the rest of this note, it wins:

* **No stop until the owner says so.** The run goes on through the whole Godot port, ray tracing included, then cuts a new branch from `phase/b` and goes on with the rest of the Engine, its APIs and foundation, in the roadmap's order. Running out of credit is a pause: the run resumes when it returns. The phase's gate and the stop before ANIM-2 are no longer stops: the run decides how the animation graph binds to the ECS, and records it.
* **The run takes every decision** and records each with the alternatives it considered and did not take: in RunicDocs' `main` › Active development › Active development decisions, and as before under Open items in `phase-b/README.md`.
* **Three branches per repository:** `main`, `phase/a` (the finished Phase A) and `phase/b`; the others were removed on 28 December 2026 (Active development › Active development branches). Work that does not build yet is committed under `phase-b/wip-<package>/`, where no build reads it, instead of on a package branch. All work is committed and pushed.
* **Active development, a folder on RunicDocs' `main`,** shows the run live and keeps what is needed to review it afterwards: the state, what is done and what comes next with its commits and files, the timeline, the decisions, the problems, conflicts and rewrites, and the metrics. The run updates it at every step.
* **A 500-player battle benchmark:** many entities and Jolt bodies, players moving and using abilities, the Flecs systems in many granular phases with fast queries; no network yet. It opens the new branch.

### The owner's word of 29 December 2026

Two messages of 29 December 2026 (this is their content; the second was in Portuguese) set where the run stops. Where they differ from the directive above, they win:

* **09:12, "continue up to material editor":** the run goes on through the port and the slices after it up to [[Slice 18 · Material editor]] (EDT-25), and stops there with its report.
* **15:19, up to World UI, on `phase/b`:** the run goes on from where it stands up to [[Slice 20 · World UI]] instead, and stops there with its report. The work stays on `phase/b`: no branch is cut after the port, and the 500-player battle benchmark comes on `phase/b` right after it. The owner then reviews everything (the port and slices 17 to 20 above all), adjusts case by case, and merges `phase/b` into `main`. Two checks wait for that end, with the owner at the computer: the editor's viewport test, which needs the desktop session unlocked, and the deletion of a stray image file at RunicEngine's root.

### What the run covers

One phase at a time, in the order of the [[Vertical-slice roadmap]]. The current one is **Phase B, slices 14a to 23**. The phase's gate is the owner's review: the run stops there, the owner reviews and merges, and the same prompt, with the next phase's letter, starts the next one. Game-track slices run only when the owner names them.

| Order | Slice | Packages, in order | Needs from the owner |
| ----: | :---- | :---- | :---- |
| 1 | [[Slice 14a · New Godot base]] | MATH-2, REN-14, IMP-3 | — |
| 2 | [[Slice 14b · The Godot port]] | IMP-4, REN-6 (checkpoints 1 to 7), TXT-1, REN-7, AUD-3, ANIM-1 | The four parts [[Godot parity table (Engine)#Next to the ported modules]] lists; without an answer they stay out |
| 3 | [[Slice 15 · Scenarios]] | CLI-10, DEV-2, BUILD-3, APP-2, EDT-24 | — |
| 4 | [[Slice 16 · Live inspection and editing]] | CORE-9, ECS-3, SIM-9, SIM-10, SIM-13, EDT-18, DEV-3 | — |
| 5 | [[Slice 17 · Editor essentials]] | EDT-22 | — |
| 6 | [[Slice 18 · Material editor]] | EDT-25 | — |
| 7 | [[Slice 19 · UI layer]] | UI-1 | The UI targets, after they are measured |
| 8 | [[Slice 20 · World UI]] | CLI-6, UI-2, UI-4 | CLI-6 needs CORE-4, which sits in slice 47: its world-anchor kind comes forward |
| 9 | [[Slice 21 · Sound and music]] | AUD-1, AUD-2 | — |
| 10 | [[Slice 22 · Meshes and terrain]] | REN-8 | — |
| 11 | [[Slice 23 · Animated characters]] | IMP-2, COOK-5, ANIM-2, CLI-5, REN-9, EDT-23 | How the graph binds to the ECS: **stop before ANIM-2** and ask, because the owner kept that decision for after his study |

### Where everything is

| What | Where |
| :---- | :---- |
| The state of the run | RunicEngine, branch `phase/b`, `phase-b/README.md`: one line per package and checkpoint |
| Rules of the code | RunicEngine, `CLAUDE.md`, and each module's `README.md` and `ARCHITECTURE.md` |
| What to build | [[Modules, work packages and the implementation contract (Engine, Platform, Game)]]: each package's row |
| The port's rules and checkpoints | [[Godot-derived code (Engine)]] |
| Which Godot files, and where they go | [[Godot port map (Engine)]] |
| Which techniques are done | [[Godot parity table (Engine)]] |
| What is still open | [[Open questions]], and Open items in `phase-b/README.md` |
| Godot 4.8's source and binary | The folder `Godot/` beside the repositories, made by `phase-b/setup.sh` |

### Starting a session

1. Run `phase-b/setup.sh`. It checks the tools and brings Godot's source (4.8-stable, with 4.7.2-stable for the diff) and the official 4.8 binary, checked against its SHA-256. It changes nothing in the repositories.
2. Check that both working trees are clean. If they hold work that is not yours, stop and say so.
3. **First session only.** Create RunicDocs' branch `phase/b` from `origin/docs/godot-4.8-port`. The owner's local RunicDocs `main` may hold commits that were never pushed (52a937b, 033ee50 and c6ffe6f: the Engine and Game module tables of the standalone layout). Merge them into `phase/b`; where c6ffe6f conflicts, the wording of `docs/window-sdl3` wins. Then `checks.catalog_sync` must pass; it fails against the published docs without them. If the commits are not there, write the Engine modules table from `cmake/RunicModuleCatalog.cmake` and note it under Open items.
4. Build and run the `debug` tests before changing anything. A failure that was there before the run is recorded, then fixed first.

### The loop, for each package or checkpoint

1. **Read.** The package's row, its module's documents, and for the port every Godot file the map lists for it, whole. Large files are read in parts, to the end.
2. **Contract.** `ARCHITECTURE.md`, public headers and acceptance tests, in their own commit. In a run nobody approves it in between, so its commit message says what was decided and why.
3. **Reference first.** For the port, build the reference scene or data in Godot 4.8 before the Runic code, and commit it with what made it. Every technique of the parity table has at least one reference that fails without it.
4. **Code,** in Runic types, function by function. Nothing Godot does is dropped because no test needs it yet.
5. **Compare.** Images within the tolerance (99% of the pixels within 8/255), visible sets equal, audio and poses within the tolerance their contract sets. A mismatch is a bug in the port until proven otherwise; the tolerance is never widened to pass.
6. **Check.** The `debug`, `ci-gcc` and `ci-clang` presets, with the GPU and the validation layer required, and no warning.
7. **Record.** The parity table's rows, the port map when it changed, `ARCHITECTURE.md`, `THIRD_PARTY_NOTICES.md`, the state table with the commit, and a comment on the package's issue. Issues close when the phase merges.
8. **Commit and push** to `phase/b`, then go on to the next line.

**At the end of a slice:** all seven presets, one at a time; the slice's runnable result shown with a screenshot where it draws; and the slice's note in `phase-b/`, as Phase A's were (what was built, how to read it, how to run it, decisions, measurements). Then the next slice, without stopping.

### What one to one means in practice

* **The rule "Stage A only, what the tests need" does not apply to ported modules.** It is why Phase A's culling became a loop over every instance. In a ported module the scope is Godot's file, not the test.
* **"Ported" means whole.** A function is ported, named in the parity table as missing with its reason, or not needed because it only serves Godot's API (bindings, Variant, nodes, script compatibility). There is no fourth case.
* **What may differ:** Runic's types; 64-bit positions per cell; change lists instead of the RenderingServer's calls; Core's pool instead of Godot's; no globals. Each difference is written in the module's `ARCHITECTURE.md`.
* **A bug found in Godot** is ported as it is and noted, unless it breaks a test; Phase A's list of corrected bugs is the model.

### Decisions during the run

Nothing waits for an answer that can be changed later. In order:

1. What RunicDocs decides, as written.
2. If it is open: the option RunicDocs recommends; without one, what Godot does; without that, the option easiest to undo.
3. Record it under Open items in `phase-b/README.md` as **provisional**, with the alternative and what changing it later would cost.

A new third-party library may come in only if the plan names it (Embree, HarfBuzz, ICU, FreeType, msdfgen, RmlUi) or it is the one Godot itself uses for the same job, under a permissive license, pinned with its SHA-256.

### When to stop

* **The phase's gate,** and before ANIM-2.
* **Something that cannot be undone,** or that needs `main`, a merge, a deletion of the owner's work or a license that is not permissive.
* **The plan is wrong:** two rules of RunicDocs contradict each other in a way that changes what gets built.
* **A package fails the same check after three different approaches.** Write what was tried, leave the work on its own branch, go on with the next package that does not need it, and stop only when every remaining package does.

Running out of context or time is not a stop: commit what builds, update the state table with the exact next step, and the same prompt resumes. Work that does not build yet goes to a branch named after the package, named in the state table.

### Measurements the run records

| Measurement | When |
| :---- | :---- |
| Culling time at 10,000 and 50,000 instances: before (Phase A's loop), after, and Godot 4.8's in the same scene | REN-6, checkpoint 2 |
| Frame time and GPU time per pass, beside Godot 4.8's | Each REN-6 checkpoint from 3 on |
| One BVH pair per 64 m cell against pairs over blocks of cells, at 1, 5 and 10 km of draw distance | REN-6, checkpoint 2; settles the open question |
| Hours per slice | Every slice |
