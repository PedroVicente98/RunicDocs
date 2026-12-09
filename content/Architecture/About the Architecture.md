---
title: "About the Architecture"
tags:
  - "architecture"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-09"
---

This is the single technical architecture for RunicEngine, RunicGame and RunicPlatform: what each one owns, how they connect, and the decisions behind them.

* **Ownership labels.** Every section and table names its owner: **Engine** (RunicEngine — generic mechanisms any MMORPG can use), **Game** (RunicGame — this game’s rules, content and executables) or **Platform** (RunicPlatform — services, SDK and infrastructure any MMORPG can use).

* **Goal.** The most performant architecture that does not sacrifice [[RunicGame — Complete MMORPG Vision|the game vision]], generic enough that another team could build a different MMORPG on Engine and Platform, including a much larger world.

* **Numbers** (rates, sizes, budgets) are planning targets unless the decisions log marks them as decided; final values come from profiling and playtests.

* **Code** appears only as contract sketches. Names are illustrative, not a frozen API.

* **Self-contained.** Everything needed is written here; the documents this one consolidates are listed by name in the footer.

* **What changed in v5 (9 December 2026).** RunicEngine is a standalone engine: no Godot runtime, editor, project format or build. Godot's renderer, text, audio and animation code is copied once and rewritten in Runic types ([[Godot-derived code (Engine)]]), and the editor is the Engine's own, in ImGui ([[Standalone runtime and editor (Engine)]]). The Engine runs any online game on its own, with GameNetworkingSockets and online interfaces that have a Local backend; the Platform puts a game at scale through an optional Engine plugin and includes no Engine header; a game is a project the editor opens, with no submodules ([[Engine, Platform and the game project (Engine, Platform, Game)]]). The coordinator splits the world into parts by load and opens channels in crowded regions ([[Automatic simulations and channels (Engine, Platform)]]). New notes: the ones linked here, plus [[Online interfaces, game shapes and services (Engine, Platform)]], [[Development environments and the Platform console (Engine, Platform)]], [[Scenes, prefabs and the project file (Engine)]], [[Concurrency and names (Engine)]], [[UI, input and animation (Engine)]] and [[Engine systems from Unity and Unreal (Engine)]]. Rewritten: the roadmap, the work packages, Repositories, Tools, Debug drawing, Render data, Client runtime, World authoring, Application and LayerStack, Platform and operations, the networking notes and Security. Godot integration moved to the Archive.

* **What changed in v4.** Godot was integrated as a library from the first build: it rendered, played audio and owned the window, input and player UI in the client, and it was the editor; v5 replaced that design ([[Godot integration (Engine)]], archived).
