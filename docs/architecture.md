# Proposed Cinderloom architecture

The [README](../README.md) defines the window, sprite and playable-demo milestones. This proposal assumes a small local 2D game and a Windows-first prototype. The game genre, language, toolchain, dependencies and subsequent platform support are open. See the [research comparison](engine-research.md) and [decision records](decisions/README.md).

## Module and data boundaries

Dependency arrows point from a caller toward its dependency. The host is the executable's composition point.

```mermaid
flowchart TD
    Host[Demo host] --> Game[Demo rules and world]
    Host --> Runtime[Tick, action and draw contracts]
    Host --> Adapter[Window, input and rendering adapter]
    Game --> Runtime
    Adapter --> Runtime
    Adapter --> Platform[Platform and graphics library]
```

| Area | Owns | First deliverable |
|---|---|---|
| Host | Startup, shutdown, event pump, frame loop, error reporting and wiring | A window with responsive close and controlled cleanup on startup failure |
| Engine runtime | Reusable timing, action and draw contracts, with small shared math as needed | A fixed-step clock that can be driven by synthetic elapsed times |
| Demo game | Authoritative world state, movement, collision rules and gameplay transitions | Headless initialization and a tick driven by explicit input |
| Platform and renderer adapter | Native window, device event translation, render submission and texture lifetime | One backend and a texture loaded from disk |
| Verification | Tests and fixtures exercised through public boundaries or the normal executable | Headless checks and a written window smoke test |

These are responsibilities. Introduce files and build targets when they serve a milestone. A separately linkable headless simulation and one executable are enough to begin.

## Frame and tick contract

1. Pump platform events, process quit and update held actions. Buffer edge-triggered actions until a simulation tick consumes them. Clear held state on focus loss and define what happens to pending edges.
2. Measure elapsed time from a monotonic clock. For the prototype, try 60 simulation ticks per second and at most five catch-up ticks per frame. Keep the fractional remainder and discard excess whole-step backlog once the cap is reached. Surface the dropped time or step count in diagnostics. Confirm these starting values with the demo.
3. Give each tick an explicit tick index, fixed duration and action input. Feed held actions to every applicable tick. Consume each buffered press or release once. If several transitions for one action arrive between ticks, preserve their order where gameplay depends on it.
4. Run movement, collision and game-state rules in that order. Apply additions and removals at an explicit boundary if iteration would otherwise be invalidated. Record previous and current transforms if interpolation is added.
5. Extract the data for rendering from completed world state, submit it, and present once per frame. Interpolation is optional. On spawn, teleport or reset, synchronize the previous and current render transforms to avoid a visible sweep.

Local test repeatability means the same build and fixture, initial state and tick inputs can exercise the same simulation path. When useful, capture the RNG seed and tick-indexed inputs. Exact checksums need stable field ordering and a defined representation. For floating-point behavior, start with targeted assertions and tolerances appropriate to the rules being tested. [Fixed timestep](https://gafferongames.com/post/fix_your_timestep/) · [Deterministic lockstep](https://gafferongames.com/post/deterministic_lockstep/)

## Engine invariants to establish in the prototype

- **Dependencies.** The game and headless simulation consume engine types and compile without the platform library. Native event types, texture pointers and renderer headers live in the adapter. Keep backend-specific types out of public game data.
- **Ownership.** The host keeps the backend alive while its resources are in use. Destroy dependent textures before the renderer, and the renderer before the window. Keep window and renderer work on the backend's required thread. Let the game own entities and the renderer own texture objects. [SDL renderer thread requirements](https://wiki.libsdl.org/SDL3/CategoryRender)
- **State.** Simulation owns gameplay truth. Presentation consumes draw data. Make mutation order explicit. Use ordinary calls for synchronous work and queue only the messages that need deferred delivery.
- **Conventions.** Start with logical game units for world geometry, seconds for continuous time and integer tick indexes for scheduling. A 2D prototype can use positive X right and positive Y down, with a top-left position convention for axis-aligned demo bounds. Keep physical window pixels, logical presentation size and world coordinates explicit at conversions. Record transform, bounds and edge-contact conventions alongside the first APIs that depend on them.
- **Failure.** An invalid asset path reports the asset identity and backend error. Required startup assets can fail startup cleanly. Runtime recovery or fallback is a policy decision for content that can continue safely. Assertions guard internal invariants and normal failure paths handle missing files or unavailable devices.
- **Persistence.** Serialize stable data and references when a second content workflow needs them. Use a schema version when durable data appears, and keep paths or source IDs independent of ephemeral runtime handles.
- **Performance.** Collect a baseline from a reproducible workload before optimizing. Record build type, hardware, scene size, frame-time percentiles and whether presentation waits for sync. Track CPU simulation and rendering separately where possible. If the demo targets 60 rendered frames per second, the total frame interval is about 16.7 ms. Measure where that time goes before assigning subsystem budgets.

## Milestones and acceptance

| Milestone | Work | Acceptance evidence |
|---|---|---|
| **0. Toolchain spike** | Verify the proposed language, library, compiler and build route against one OS and one graphics backend. Pin the selected dependency version and record its source and license. | Clean configure and build using documented commands. The executable starts, presents a frame and exits. Record actual tools and versions, plus the choice or blocker in an ADR. |
| **1. Runtime loop** | Open a window. Pump input, run the tick loop, clear and present, and shut down. | The window responds to close and focus changes. Synthetic clock checks cover zero ticks, multiple ticks and excess backlog. Startup errors identify the failed operation. |
| **2. Sprite and texture** | Load a texture from disk and move a sprite using actions. | Movement over a fixed tick count agrees at different render cadences. Brief taps survive a render frame with zero ticks. Held actions clear on focus loss. A missing texture produces the documented failure, and a visual smoke check confirms placement and movement. |
| **3. Playable collision demo** | Add a clear objective, controllable movement, simple collision, and a way to restart. Select a demo small enough to finish. | A person can play a full round and restart. Headless checks cover movement, representative collision edge cases and reset. Capture one performance baseline and record what the demo actually needs from the engine next. |

An original room escape or obstacle course is a possible demo. Collision assumptions should be small and visible. If discrete collision allows a fast object to cross a thin obstacle in a single tick, either bound the demo's speeds and thicknesses or add a swept test when the game requires it.

The first roadmap review uses the demo as evidence. Prioritize a scene hierarchy when content creation repeatedly needs parents and reusable instances, an ECS when system queries or composition become costly, and a lower-level renderer when a verified graphics requirement needs direct GPU control. Editor, 3D, networking, scripting, multithreading and hot reload are separate decisions with their own requirements.
