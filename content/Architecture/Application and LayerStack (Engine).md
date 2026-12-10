---
title: "Application and LayerStack (Engine)"
tags:
  - "architecture"
  - "repo/engine"
source: "RunicEngine — Technical Architecture"
source_url: "https://docs.google.com/document/d/1GOCAfCfUjXrdDzDlcPFirDjGKZ6h20uFtqAEfqHy-dA/edit"
created: "2026-10-14"
modified: "2026-12-10"
---

Every executable is an Application on the Engine’s ApplicationHost: a stack of layers that receives events top-down and updates bottom-up, while the simulation’s internal order stays inside its scheduler. It is the pattern of TheCherno's Hazel engine, which RunicEngine already follows in APP-1; the standalone engine adds a window module, a loop paced by the renderer, a development UI hook and a queue to the main thread ([[Standalone runtime and editor (Engine)]]).

### Entry point

The Engine owns main(). It calls CreateApplication(), which each program defines: the Engine's RunicServer, RunicClient, RunicEditor, RunicBot and runic-cook, and each game's shipping `<Game>Server` and `<Game>Client`, which link the Engine and the game's modules together ([[Engine, Platform and the game project (Engine, Platform, Game)#Programs and names|Programs and names]]). In development builds the Engine's programs load the game's modules instead (GMOD-1). The Application then builds its LayerStack and hands control to the ApplicationHost. A whole frame fits in RunFrame, and Run only repeats it under the loop policy, so a host that does not own the loop can still drive the Engine one frame at a time.

```cpp
// Illustrative contract, not a frozen API.
class Layer {
public:
    virtual ~Layer() = default;
    virtual void OnAttach() {}                        // acquire resources
    virtual void OnDetach() {}                        // release everything acquired
    virtual void OnEvent(Event& event) {}             // top to bottom; stop when handled
    virtual void OnUpdate(const FrameTime& time) {}   // bottom to top, once per loop
    virtual void OnRender() {}                        // client and tools only
    virtual void OnDevUI() {}                         // development builds only, drawn by the ImGui overlay
};

class ApplicationHost {
public:
    void Run() {                                      // owners of the loop: every program
        while (!m_StopRequested)
            RunFrame(m_LoopPolicy.Next());            // paced by the present, or fixed 60 Hz
    }
    void RunFrame(const FrameTime& time) {            // one complete step
        DrainQueuedEvents();
        m_Layers.UpdateBottomUp(time);
        m_Layers.RenderBottomUp();
        EndOfFrame();                                 // drain the MainThreadQueue, apply layer changes
    }
    void PostToMainThread(Task task);                 // any thread; runs at the next EndOfFrame
};

int main(int argc, char** argv) {
    Runic::ApplicationHost host(Runic::CreateApplication({ argc, argv }));   // --key=value arguments
    host.Run();
}
```

RUNIC_ENTRY_POINT() defines main() in one source file instead of a header, as Hazel does. The Application is one per process and never a singleton: it owns the LayerStack, the MainThreadQueue, the project context and the module loader, and layers receive what they need at attach.

### Loop policies

| Program | Loop | Per iteration |
| :---- | :---- | :---- |
| RunicServer and `<Game>Server` | Fixed 60 Hz loop that sleeps until the next quantum | Events, OnUpdate; no rendering |
| RunicClient and `<Game>Client` | Paced by the renderer's present (vsync or capped) | Events, OnUpdate, OnRender, the overlay in development builds |
| RunicClient --local | Paced by the present; the simulation inside keeps its fixed steps | Events, OnUpdate, OnRender |
| RunicEditor | Paced by the present | Events, OnUpdate, OnRender, the editor's panels |
| RunicBot | Fixed 60 Hz loop | Events, OnUpdate; no rendering |
| runic-cook | Runs once | One cook layer that runs, then stops |
| Launcher | Paced by the present | Events, OnUpdate, OnRender |

### Stacks per executable

| Program | Layers, bottom to top | Overlays (always above layers) |
| :---- | :---- | :---- |
| RunicServer and `<Game>Server` | Network (ingress and egress, the online backend: Local or the RunicPlatform plugin) → Simulation (scheduler and world; one or more simulations) → the plugin's lifecycle layer when the plugin is enabled → AttachChannel (development and staging builds) | None |
| RunicClient and `<Game>Client` | Window (SDL3: events, input, text input) → Network → Prediction → Presentation (interpolation, camera, render extraction, audio cues) → Renderer, UI and Audio | DevOverlay (ImGui), development builds only; a shipping client has no overlay, attach or ImGui |
| RunicClient --local | Window → Simulation → loopback transport → Prediction → Presentation → Renderer, UI and Audio | DevOverlay |
| RunicEditor | Window → the editor shell and docks → the open scene's local world → viewports → play sessions as child processes → attach clients | None; the editor is ImGui throughout |
| RunicBot | Network → bot runtime (prediction subset and bot brains for many sessions) | None |
| runic-cook | One cook layer | None |
| Launcher | Window → login and patch (through the plugin when the game uses the Platform) → UI | None |

The Engine supplies every layer above as reusable classes: Window, Network, Simulation, Prediction, Presentation, the AttachChannel and the DevOverlay. The RunicPlatform plugin supplies the lifecycle layer (Agones) and the online backend over the Platform; without the plugin the Local backend runs ([[Online interfaces, game shapes and services (Engine, Platform)]]). A game configures and composes them through its modules and adds its own, such as the client's game-state screens. The Network is the layer of everything that leaves the process: client and server traffic, links between simulations, the online backend and the attach channel. Dependencies point downward: the Engine core includes nothing from the Platform or the game.

### Transitions

State changes are layer replacements applied at the EndOfFrame, never mid-update.

* **Client:** Boot → Login → Character select → World. Each step replaces the presentation layer of the previous one and shows that state's RmlUi screen; OnDetach releases its renderer, audio and network resources before OnAttach of the next runs. The world is not a scene the client loads: the World state shows the HUD while the presenter draws the cells and entities the server sends.
* **Server:** Starting → Ready → Draining → Shutdown, driven by the lifecycle layer and the coordinator. Draining hands parts off before the process exits ([[Automatic simulations and channels (Engine, Platform)]]).

### Implementation rules

The LayerStack is organization and event propagation only; it must cost close to nothing next to the simulation.

| Rule | Prevents |
| :---- | :---- |
| The LayerStack owns layers through std::unique\_ptr; popping hands ownership back or destroys the layer explicitly | Leaks and double deletes from raw pointers |
| Push, pop and replace are queued and applied at the EndOfFrame, once per loop | Iterator invalidation and layers changing mid-update |
| Layers and overlays are separate ranges; overlays always sit above | Insertion-index bugs |
| Input and window events dispatch immediately without heap allocation (stack events, no strings) | Per-frame memory churn |
| Other events (connections, service replies) are queued and drained once per loop by the owning layer | Re-entrancy and ordering surprises |
| Work from other threads that needs the main thread goes through PostToMainThread; large flows have their own queues ([[Concurrency and names (Engine)]]) | One queue becoming a bottleneck; hidden cross-thread calls |
| No layer blocks: network, services and disk work run on their own threads and only enqueue | Stalls that steal simulation time |
| Time comes from one clock as integer ticks or double seconds, never accumulated floats | Drift over long uptimes |
| No global Application singleton reachable from simulation threads; layers receive what they need at attach | Hidden coupling and data races |
| Simulation order lives in the scheduler, never in layer order | Combat results that depend on UI layers |
| Each layer's time per loop is measured and exported | Silent overhead |
