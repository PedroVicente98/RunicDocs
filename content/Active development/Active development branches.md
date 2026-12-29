---
title: "Active development branches"
tags:
  - "active-development"
created: "2026-12-28"
modified: "2026-12-29"
---

The branches of RunicEngine and RunicDocs, and what happened to the others. On 28 December 2026 the owner asked for three per repository: `main`, Phase A's, and the one with the current work; every other branch removed, and all work committed and pushed. Why each choice was made, with its alternatives: [[Active development decisions#D3 · Three branches per repository|D3]]. Any deleted branch can be made again from its SHA below (`git branch <name> <sha>`), since GitHub keeps the commits.

### The branches now

| Repository | Branch | What it holds | Tip on 28 December 2026 |
| :--- | :--- | :--- | :--- |
| RunicEngine | `main` | The published Engine; the run never pushes it | a934b2d on GitHub (the owner's local `main`, 87 commits ahead at 7c81133, is all in `phase/a`) |
| RunicEngine | `phase/a` | All of Phase A: slices 0 to 14, G1 and G2, with the owner's review of 18 December | 2c89d99 |
| RunicEngine | `phase/b` | Phase B, the Godot 4.8 port: the run's work, cut on 26 December from Phase A at 225572a | moves with the run |
| RunicDocs | `main` | The published docs and this folder | moves with the run |
| RunicDocs | `phase/a` | Phase A's docs: the owner's ten commits of 10 to 18 December that were never pushed, the re-plan of 18 December included | 9ab1be6 |
| RunicDocs | `phase/b` | Phase B's plan and the port's notes (the parity table, the port map, the slice notes) | moves with the run |

No branch is cut after the Godot port: the owner's word of 29 December 2026 keeps the work on `phase/b` up to slice 20 · World UI, and the owner then reviews it and merges it into `main` ([[Active development decisions#D122 · The work after the port stays on phase/b, up to World UI|D122]], which replaces [[Active development decisions#D9 · The branch after the port|D9]]).

### What happened to the others

**RunicEngine.**

| Branch | Tip | Commits only it had | What was done |
| :--- | :--- | :--- | :--- |
| `stage-a-part-2` | 2c89d99 | none: `phase/a` now ends at its tip | `phase/a` moved to it; deleted here and on GitHub |
| `phase/a` (before) | dbcaa4f | none: inside `stage-a-part-2` | moved forward to 2c89d99 and pushed (it was never on GitHub) |
| `preview/slices-3-11` | 7c81133 | none | deleted here and on GitHub |
| `slice/1` | ca752c5 | none | deleted here and on GitHub; pull request #200 closed |
| `slice/2` | addcf3c | none | deleted here and on GitHub; pull request #201 closed |
| `temp/build-2` | a934b2d | none: the same commit as GitHub's `main` | deleted here and on GitHub |
| `layout` | 1c1b810 | four (5b2bb14, 1379f5f, f07ed93, 1c1b810: the frozen layout of every planned folder) | kept as the tag `archive/layout`; the branch deleted here and on GitHub |

**RunicDocs.** Every branch below was on GitHub only, and `phase/b` holds all its commits.

| Branch | What it was | What was done |
| :--- | :--- | :--- |
| `docs/godot-4.8-port` | The Godot 4.8 plan of 26 December; `phase/b` was cut from it | deleted; pull request #9 closed |
| `docs/window-sdl3` | Window and input on SDL3 (10 December) | deleted; pull request #8 closed |
| `docs/appendix-merge-and-changelog`, `docs/slice-37a-lua-scripting`, `knowledge-and-dialogue`, `v5-decisions-2026-12-10`, `v5-standalone-engine`, `visualizations/knowledge-workbench` | Branches already merged into `main` | deleted |

RunicDocs' local `main`, which held Phase A's ten commits, now matches GitHub's `main`; those commits are on `phase/a`.
