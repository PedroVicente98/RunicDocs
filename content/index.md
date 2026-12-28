---
title: "RunicDocs"
aliases:
  - "Home"
tags:
  - "home"
cssclasses:
  - "home-dashboard"
created: "2026-11-03"
modified: "2026-12-28"
---

The RunicGame and RunicEngine design documentation, kept as Markdown. It started on 2026-11-03 as an export of
the documents in the [RunicMMOEngine Drive folder](https://drive.google.com/drive/folders/1hSflbWXn8Y2Ox-3QPFpXjrVkMo5warhv).

> [!abstract] Vision
> How the game works. The Vision states the rules. It is a work in progress: everything in it can change until it is
> implemented and tested.
>
> - [[RunicGame — Complete MMORPG Vision|Contents]]
> - [[Overview]]
> - [[Recorded decisions and next steps]]
> - [[How the systems connect]]

> [!info] Architecture
> How the Engine, the Platform and the Game build it; it links to the Vision for the rules.
>
> - [[RunicEngine — Technical Architecture|Contents]]
> - [[Architecture overview]]
> - [[Engine, Platform and the game project (Engine, Platform, Game)|Engine, Platform and the game project]]: version 5, the standalone engine
> - [[Modules, work packages and the implementation contract (Engine, Platform, Game)|Modules and work packages]]
> - [[Vertical-slice roadmap]]
> - [[Decisions log]]

> [!tip] Ideias
> The ideas inbox, one note per idea ID, kept whole as history.
>
> - [[RunicGame — Ideias|Contents]]
> - [[Ideias overview]]: every idea in full on one page
> - By status: [Open](tags/status/open) · [Partial](tags/status/partial) · [Being designed](tags/status/being-designed) · [In game vision](tags/status/in-game-vision)
> - [[Archived and Discarded ideas|Archived and discarded]]

> [!success] Development
> The vertical slices and their work packages, with their status from the GitHub issues.
>
> - [[RunicGame — Development|Slices checklist]]
> - [[Development overview]]: every slice in full
> - [[Slice 0 · Build without Godot|Slice 0]]: where it starts
> - By phase: [A](tags/phase/a) · [B](tags/phase/b) · [C](tags/phase/c) · [D](tags/phase/d) · [E](tags/phase/e) · [F](tags/phase/f) · [G](tags/phase/g) · [H](tags/phase/h) · [I](tags/phase/i) · [J](tags/phase/j) · [K](tags/phase/k)
> - [GitHub Project](https://github.com/users/PedroVicente98/projects/7)

> [!example] Active development
> What the Engine run is building right now, live: its state, timeline, decisions with their alternatives, problems,
> metrics and commits.
>
> - [[Active development]]: where it is and what comes next
> - [[Active development state|State]] · [[Active development timeline|Timeline]] · [[Active development decisions|Decisions]] · [[Active development problems|Problems]] · [[Active development metrics|Metrics]] · [[Active development commits|Commits]]

> [!note] Lore and quests
> In the RunicGame repository.
>
> - [[RunicGame — Lore|Lore]]
> - [[RunicGame — Quest Design|Quest Design]]

> [!quote] Archive
> The original appendices, unchanged, all merged into the Vision and the Architecture. The second link lists the notes that hold each one's content. The last entry is a note that a later version of the Architecture replaced.
>
> - [[RunicGame — Appendix Nodes, Economy and Exploration|Nodes, Economy and Exploration]] · [notes](tags/appendix/nodes-economy-exploration)
> - [[RunicGame — Appendix Ping Resolution|Ping Resolution]] · [notes](tags/appendix/ping-resolution)
> - [[RunicEngine — Appendix Security|Security]] · [notes](tags/appendix/security)
> - [[RunicEngine — Appendix Database Layout|Database Layout]] · [notes](tags/appendix/database-layout)
> - [[RunicGame — Appendix Content Pipeline and Art Direction|Content Pipeline and Art Direction]] · [notes](tags/appendix/content-pipeline)
> - [[RunicGame — Design Compile, 5 to 9 November 2026|Design Compile, 5 to 9 November]] · [notes](tags/appendix/design-compile)
> - [[RunicGame — Appendix Rendering, Lighting and Visibility|Rendering, Lighting and Visibility]] · [notes](tags/appendix/rendering-lighting-visibility)
> - [[RunicGame — Combat Systems Review|Combat Systems Review]] · [notes](tags/appendix/combat-review)
> - [[Godot integration (Engine)|Godot integration]]: the version 4 design, replaced on 9 December 2026

> [!example] Updates
> What changed in the notes, newest first.
>
> - [[Update timeline]]

**How the vault is organized.** A folder is a document (its H1), a note is a section (an H2), and the headings inside a
note are its subsections (H3 and below). Every note name is unique, so a link like `[[Combat]]` always finds the same
note. Each document's main note lists its sections in order.
