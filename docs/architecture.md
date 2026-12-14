# Proposed Cinderloom architecture

The [accepted scope](decisions/0003-dimensional-scope.md) covers 2D, 2.5D and 3D. The proposed design uses a shared runtime, two simulation spaces and three ways to present a game. Windows is the proposed first target. The owner can choose the toolchain and demo independently. See the [research comparison](engine-research.md) and [task board](plan.md).

## What each mode means

| Mode | Authoritative world | Presentation | Test that distinguishes it |
|---|---|---|---|
| 2D | Position and collision on an XY plane. | Orthographic sprites, ordered by explicit layer and stable draw order. | Two sprites on the same layer keep their order after resize. |
| 2.5D | The same planar movement, collision and game rules. | Place visuals in a 3D scene, with an angled orthographic camera, depth-tested geometry and optional scenery. | Changing the camera or a decorative mesh leaves the tick trace identical to 2D. |
| 3D | Position, motion and collision across XYZ. | Perspective camera and depth-tested meshes. A final overlay can reuse 2D drawing. | Two objects overlapping in screen space can pass at different depths and collide when their volumes intersect. |

The first 2.5D experiment is a top-down course viewed at an angle. A side-scroller could instead map XY into a vertical plane. If bridges, height layers or ramps change collision outcomes, reconsider simulation ownership for that game. The camera alone never selects the physics model.

### Space conversion and picking

Use logical units in the world and pixels in the viewport. For the proposed 2D course, X increases right and Y increases down the map. The 3D world is right-handed with Y up. For 2.5D, map each planar anchor `(x, y)` to `(x, 0, y)` at unit scale. The positive map Y axis points toward positive world Z. A mesh's pivot or height offset belongs to its visual instance. The simulation owns the anchor.

For pointer input, convert from window to drawable coordinates, remove viewport offsets and reject points outside the play area. In 2D, invert the camera transform. In 2.5D, unproject a ray through the viewport, intersect the ground at Y = 0 and return its X and Z as map coordinates. Reject parallel rays and hits behind the camera. In 3D, query actual scene bounds for the closest valid hit. Test a known anchor through projection and picking after resize, scaling and camera movement.

## Module and data boundaries

Dependency arrows point from a caller toward its dependency. The host is the executable's composition point.

```mermaid
flowchart TD
    Host[Demo host] --> Game[Demo rules and world]
    Host --> Runtime[Clock, actions and resource IDs]
    Host --> Adapter[Window, input and GPU adapter]
    Game --> Runtime
    Game --> Planar[Planar simulation for 2D and 2.5D]
    Game --> Spatial[Spatial simulation for 3D]
    Game --> Views[Sprite or mesh draw data]
    Adapter --> Views
    Adapter --> Runtime
    Adapter --> Platform[Platform and graphics library]
```

| Area | Owns | First deliverable |
|---|---|---|
| Host | Startup, shutdown, event pump, frame loop, error reporting and wiring | A window with responsive close and controlled cleanup on startup failure |
| Engine runtime | Reusable timing, action input, resource identity and diagnostics | A fixed-step clock driven by synthetic elapsed times |
| Demo game | Level layout, active simulation, objective, restart and mapping from state to visuals | Headless initialization and a tick driven by explicit input |
| Simulation | Distinct planar and spatial transforms, bounds and queries. One simulation owns each gameplay body. | Planar collision first, spatial cases when the 3D course needs them |
| Rendering | Per-view cameras and extracted sprite or mesh records with resource handles | A textured quad and a depth-tested mesh drawn by one device |
| Platform and GPU adapter | Window, device input, shader loading, uploads, command submission and resource lifetime | A window with resize and teardown diagnostics |
| Verification | Tests and fixtures exercised through public boundaries or the normal executable | Headless checks and a written window smoke test |

These are responsibilities. Introduce files and build targets when they serve a milestone. A separately linkable headless simulation and one executable are enough to begin.

The host selects a mode when starting a round. A planar world feeds either sprite extraction or mesh extraction. A spatial world feeds mesh extraction. Keep the two extractors read-only and use separate records for sprite rectangles and mesh transforms. One graphics device can run opaque mesh, transparent and overlay draws in that order when required. Recreate size-dependent depth targets on resize. Skip drawing when the swapchain is temporarily unavailable and finish the command buffer according to the backend contract. [SDL GPU passes](https://wiki.libsdl.org/SDL3/CategoryGPU) · [SDL swapchain acquisition](https://wiki.libsdl.org/SDL3/SDL_WaitAndAcquireGPUSwapchainTexture)

## Frame and tick contract

1. Pump platform events, process quit and update held actions. Buffer edge-triggered actions until a simulation tick consumes them. Clear held state on focus loss and define what happens to pending edges.
2. Measure elapsed time from a monotonic clock. For the prototype, try 60 simulation ticks per second and at most five catch-up ticks per frame. Keep the fractional remainder and discard excess whole-step backlog once the cap is reached. Surface the dropped time or step count in diagnostics. Confirm these starting values with the demo.
3. Give each tick an explicit tick index, fixed duration and action input. Feed held actions to every applicable tick. Consume each buffered press or release once. If several transitions for one action arrive between ticks, preserve their order where gameplay depends on it.
4. Run movement, collision and game-state rules in that order. Apply additions and removals at an explicit boundary if iteration would otherwise be invalidated. Record previous and current transforms if interpolation is added.
5. Extract the data for rendering from completed world state, submit it, and present once per frame. Interpolation is optional. On spawn, teleport or reset, synchronize the previous and current render transforms to avoid a visible sweep.

Local test repeatability means the same build and fixture, initial state and tick inputs can exercise the same simulation path. When useful, capture the RNG seed and tick-indexed inputs. Exact checksums need stable field ordering and a defined representation. For floating-point behavior, start with targeted assertions and tolerances appropriate to the rules being tested. [Fixed timestep](https://gafferongames.com/post/fix_your_timestep/) · [Deterministic lockstep](https://gafferongames.com/post/deterministic_lockstep/)

## Engine invariants to establish in the prototype

- **Dependencies.** The game and headless simulation consume engine types and compile without the platform library. Native event types, texture pointers and renderer headers live in the adapter. Keep backend-specific types out of public game data.
- **Ownership.** The host keeps the backend alive while its resources are in use. Stop submissions, retire in-flight work, release dependent GPU resources and the window claim, then destroy the device and window. The adapter owns thread-sensitive window and presentation calls. [SDL GPU lifecycle](https://wiki.libsdl.org/SDL3/CategoryGPU)
- **State.** Simulation owns gameplay truth. Presentation consumes draw data. Make mutation order explicit. Use ordinary calls for synchronous work and queue only the messages that need deferred delivery.
- **Conventions.** Use seconds for time, integer indexes for ticks and explicit planar or spatial types for world data. Define bounds, contact and pivot conventions at the first public API. The adapter handles backend clip-space conventions. The demo owns the choice of gameplay plane.
- **Failure.** An invalid asset path reports the asset identity and backend error. Required startup assets can fail startup cleanly. Runtime recovery or fallback is a policy decision for content that can continue safely. Assertions guard internal invariants and normal failure paths handle missing files or unavailable devices.
- **Persistence.** Serialize stable data and references when a second content workflow needs them. Use a schema version when durable data appears, and keep paths or source IDs independent of ephemeral runtime handles.
- **Performance.** Collect a baseline from a reproducible workload before optimizing. Record build type, hardware, scene size, frame-time percentiles and whether presentation waits for sync. Track CPU simulation and rendering separately where possible. If the demo targets 60 rendered frames per second, the total frame interval is about 16.7 ms. Measure where that time goes before assigning subsystem budgets.

## Milestones and acceptance

The [task board](plan.md) owns the sequence and acceptance checks. The graphics experiment tests both sprite and mesh paths before gameplay work. The planar round becomes a regression fixture for 2.5D. The 3D round must exercise gameplay depth. At the final review, compare frame times, failure cases and duplicated code across the three modes before adding new abstractions.
