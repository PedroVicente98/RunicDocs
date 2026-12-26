---
title: "UI, input and animation (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
created: "2026-12-09"
modified: "2026-12-26"
---

Player UI on RmlUi behind a Runic layer, input on SDL3 with Godot's InputMap design, and Godot's AnimationTree ported into the ECS. Decided between 5 and 8 December 2026; the window and input library is SDL3 since 10 December 2026, replacing GLFW ([[Decisions log]]). What the game's UI shows and how its HUD looks is the Game's ([[Render data, extraction and world UI (Engine, Game)#World UI diegetic first, with fallbacks|World UI]]).

### Player UI on RmlUi

Decided on 6 and 8 December 2026: everything is RmlUi, on screen and in the world, with fonts from the TextServer. Optimizations (batching, LOD, textures of repeated plates) live inside the UI module and are decided in its slice; only their entry points are fixed now.

* **RmlUi behind the Runic API,** as Flecs is behind the ECS: RmlUi types never appear in public headers. Runic::UI's API is screens, view models bound to client state, world panels, the HUD layout and input routing. RmlUi's code is never modified: everything goes through its render, system, font-engine and file interfaces.
* **Batched drawing by default.** The backend (RmlUi's RenderInterface, which is ours) keeps compiled geometry in one large GPU buffer. Each RenderGeometry becomes a record (offset, translation, texture, scissor), and at the end of the frame consecutive records with the same texture, scissor and shader become one indirect draw (Godot 4.7.2's RenderingDevice has draw_list_draw_indirect). A UI that doesn't change sends nothing to the GPU.
* **Why the backend matters.** No published comparison of Godot's UI and RmlUi exists. In the code, Godot's canvas renderer batches consecutive rectangles, nine-patches and small primitives with the same texture, while RmlUi batches nothing and leaves that to the backend; RmlUi's own Vulkan renderer issues one vkCmdDrawIndexed per RenderGeometry. So the difference is in the backend, and the backend is ours: it can batch more than Godot. On the CPU, RmlUi recomputes CSS (selectors, cascade, flexbox) only for changed elements, and Godot recomputes anchors and containers; nobody has measured either, so slice 19 does.
* **Text through the TextServer.** RmlUi lets the whole font engine be replaced, FreeType included. The TextServer implements that interface, and RmlUi gains shaping, fallback fonts and MSDF without one line of RmlUi changing (TXT-1 with UI-1).
* **Targets to measure in slice 19:** a test HUD of 500 elements in at most 10 draw calls; the UI's CPU time per frame measured and recorded; the same screen on a naive backend, for comparison. They are a proposal, revisited when implemented.
* **Name tags are RmlUi too,** with the same RCSS, in three bands. Near: a live RmlUi document. Middle: the RmlUi plate rendered to an atlas when its content changes and drawn batched, with dynamic bars as instanced quads. Far: MSDF text in the style of Label3D, without a node, or nothing. Damage numbers use the Label3D path. The interaction ring is a decal when it is only graphic, or an RmlUi document lying on the ground when it has text.
* **UI in the world.** An RmlUi document drawn into a render target on a quad in the world. A click becomes a ray, the ray a UV coordinate, and the UV a document coordinate (slice 20: a test notice board accepts clicks).
* **A movable HUD,** as in TERA. Each HUD widget declares itself movable. A layout mode lets the player drag, snap, resize, hide and reset widgets, and the layout is saved per player. The editor uses the same mode to build the default layout. It is an Engine mechanism; the game decides which widgets exist (UI-4, slice 20).

### Input

Decided on 6 December 2026: an API with contexts now, starting with one context, on the design of Godot's InputMap. A key is stored as an SDL scancode plus its keycode; the name comes from the keyboard layout when it is shown, and is stored only as a cache.

* **What SDL3 gives.** Every key event carries two codes. The scancode is the physical key, from one list for every OS (the USB usage tables), named after the US keyboard: SDL_SCANCODE_W is the key where W sits on a US keyboard, whatever is printed on it. The keycode is what that key types in the current layout, and SDL_GetKeyName gives its name, for showing shortcuts. On AZERTY, the key in W's US position has a Z printed on it: pressing it gives SDL_SCANCODE_W with the keycode for z, so "move forward" bound to SDL_SCANCODE_W lands in the same place (ZQSD happens by itself) and the controls screen shows "Z". On the Brazilian ABNT2 layout, Ç is the US semicolon's position.
* **Text input** (decided 10 December 2026, for Chinese at launch). Chinese is typed through the system's input method: the player types pinyin, the input method shows the text being composed and a list of candidate characters, and only the chosen characters are committed. SDL3 sends the composition and the committed text as separate events. A focused text field turns text input on for its window (a text input context keeps gameplay keys from acting meanwhile), reports its caret so the candidate list opens beside it, and RmlUi's text-input handler draws the composition inline; the game may also draw the candidate list itself, which matters in fullscreen.
* **Keys that print nothing** (Shift, F1, arrows) have no layout name; their names are ours and go through UI translation.
* **When the letter matters** (I for inventory), a binding may ask for the letter instead of the position; optional, per action.
* **Timing on keys:** hold, tap, N taps, repeat, chords and sequences (CLI-10, slice 15).
* **Contexts.** Godot's input map is simple: actions, events per action, deadzone, strength, just pressed and just released; CLI-2 already has that shape (actions, chords, modifiers, presets). In Unreal's Enhanced Input, mapping contexts come and go at run time with priorities, and a higher context that consumes the input blocks the lower ones. Runic's action map belongs to a context, and the stack of active contexts starts with one; priorities and consumption come later without breaking users of the API.
* **From Godot's input system** (Input 2,381 lines, InputMap 957, InputEvent 1,952 in 4.7.2) only the InputMap's design and useful pieces such as deadzones and axes come over; devices, cursors and gamepads already come from SDL3 (Godot itself has used SDL3 for its controllers on desktop since 4.5), and the rest serves Godot's nodes and DisplayServer, which don't exist here.
* **A controls editor** like Godot's InputMap editor: named actions, the WASD, space, shift and E defaults, and each key's local name (slice 15).

### Animation

Decided on 8 December 2026, as recommended: Godot's graph becomes data, its parameters come from components and evaluation runs on the client. How the graph binds to the ECS may change after the owner's study of Flecs with the AnimationTree, at slice 23's kickoff ([[Open questions#Engine|Open questions]]). A state has transitions and an attack has stages that the ECS state alone does not describe; the ECS state stays in charge.

| Godot 4.7.2 part | What it is | Lines |
| :---- | :---- | :---- |
| The graph | State machine (1,913), blend tree with OneShot, Transition, Blend, Add, TimeScale and TimeSeek (1,949), 1D and 2D blend spaces (618 and 942), the AnimationTree (1,166). They are Resources, not nodes: already data | 6,588 |
| AnimationMixer | The node that samples tracks, blends and applies to the skeleton | 2,619 |
| Animation | Tracks, keys and interpolation | 6,558 |
| Graph editors | State machine, blend tree and blend spaces, in Godot's UI; a reference, the interface is rebuilt | 7,019 |

* **Two levels.** The ECS holds the game state: the movement mode (walk, run, swim, fly, mount), the attack phase (ability, phase and start tick, from CMB-1's timelines) and flags such as stunned or mounted. Godot's graph turns that state into a pose: a state machine at the top with one state per mode, and inside each blend spaces (speed and direction), sub-machines and one-shots for an attack's stages. No game decision lives in the graph: the server says "attacking, phase 2 of 3, since tick 1234"; the graph picks the pose.
* **Parameters come from components.** The graph declares its parameters (speed, direction, mode, phase, phase time), and a binding table reads each one from a component every frame. With the phase and its start tick, the client fast-forwards the animation to the right point, which is what ping resolution needs (Godot's TimeSeek; see [[Ping resolution (Engine, Game)#Telegraph fast-forward|Telegraph fast-forward]]).
* **Evaluation on the client.** A system of the Animation module evaluates every animated entity, in chunks of 256 on the worker pool, and hands poses to the renderer through the presenter's change lists. The server never evaluates animation: the timing of attacks comes from their phases in ticks.
* **Clip events.** Footsteps, sounds and sparks as marks on the clip's timeline, which become cues on the client, on the model of Godot's method tracks.
* **The editor.** State machine and blend tree editors in ImGui with imgui-node-editor (the AI editor's library), and a live view of an entity's graph with its current state and weights (EDT-23).
* **2D later.** Neither the graph nor its evaluation depends on 3D; only applying the pose to a skeleton does, so the door to 2D stays open.
* **Size.** About 9,200 lines of runtime to port (graph and mixer), plus parts of Animation, and the editor rebuilt. The port comes in slice 14b (ANIM-1), with no ECS binding; slice 23 binds it to components (ANIM-2) and builds the editor, and whether slice 23 splits is decided at its kickoff.
