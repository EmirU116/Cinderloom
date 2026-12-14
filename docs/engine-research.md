# Cinderloom engine architecture research

Initial research dated 2026-12-12, updated 2026-12-14 for [2D, 2.5D and 3D](decisions/0003-dimensional-scope.md). The genre, supported platforms and dependency preferences remain open.

**Recommendation.** Build a single modular runtime and test C++20, CMake and SDL3 GPU on Windows. The original sprite-only experiment favored SDL's 2D renderer. With 3D now in scope, proving mesh depth and shader delivery early is worth additional setup. The stack and module design are proposals.

## Which parts should all three modes share?

Godot gives 2D and 3D worlds distinct physics spaces and drawing environments. Its orthographic camera keeps projected size independent of distance. Unreal also exposes a planar constraint on spatial movement. These are precedents for two approaches to plane-based play. [Godot World2D](https://docs.godotengine.org/en/stable/classes/class_world2d.html) · [Godot World3D](https://docs.godotengine.org/en/stable/classes/class_world3d.html) · [Godot Camera3D](https://docs.godotengine.org/en/stable/classes/class_camera3d.html) · [Unreal planar movement](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Components/Movement/Planar/SetPlaneConstraintEnabled)

| Design | Benefit | Cost and deciding experiment |
|---|---|---|
| **Shared runtime with planar and spatial simulation** | A 2D game can swap its presentation for 3D while keeping exactly the same contacts and game rules. | Two sets of bounds and queries. Compare 2D and 2.5D tick traces and measure actual duplication when the spatial round exists. |
| One spatial simulation constrained for planar games | Useful when a game regularly moves between floors or needs spatial contacts while walking on a plane. | Every 2D fixture gains depth conventions and constraints. Prefer it if the first game needs height-aware contacts or frequent transitions between spaces. |
| Separate complete 2D and 3D engines | Maximum freedom to tune each path independently. | Duplicates input, timing, diagnostics and resource lifetime. Consider only if measured platform or performance requirements make a shared runtime impractical. |

Use one active simulation per body. Let the first 2.5D round expose errors by changing only extraction and camera. If it needs a different collision result for the same planar state, document the missing gameplay dimension and reassess the world model. [Proposed space conversion](architecture.md#space-conversion-and-picking)

## 1. Architecture options

| Option | How it works | Why choose it | What it costs | Fit for Cinderloom today |
|---|---|---|---|---|
| **1. Modular runtime with simple world state** | Plain game records and arrays describe state. Explicit functions run movement, collision and game rules. A thin host drives input, ticks and presentation. | Few moving parts, direct call stacks and fast headless tests. The demo exposes real reuse opportunities. | Typed code changes are needed for new behaviors. Shared authoring and generalized queries require additional work when they become useful. | **Best default.** Directly serves the README's milestones. |
| **2. Scene tree with composed objects** | Nodes own parent/child hierarchy and local transforms. Components attach data or behavior. The root scene organizes lifetime and authoring. | Strong fit for visually authored levels, reusable scene instances and hierarchical transforms. | Requires clear ownership, ordering, activation, deletion, reference and serialization semantics. Deep hierarchies can complicate update costs and debugging. | Choose earlier if reusable scenes or an editor drive the first game. |
| **3. ECS-first runtime** | Entity IDs identify rows of data. Systems query components and run in an explicit schedule. A library can provide storage and queries. | Strong fit for simulations dominated by repeatable operations over many similarly shaped objects or for extensive runtime composition. | Adds structural mutation semantics, ordering, query conventions, cross-system ownership and persistence decisions. Adoption can move complexity from objects into schedules and data layout. | Choose early if the first game is explicitly a simulation or ECS is itself the learning objective. |
| **4. Authoring hierarchy with data-oriented runtime** | Human-editable scenes or prefabs are validated and converted into runtime arrays or an ECS world. Rendering consumes extracted data. | Serves both richer content workflows and measured runtime throughput needs. | The importer, stable identity, two representations and bake/debug tooling become real product surfaces. | Plausible evolution. It needs both an authoring problem and a runtime problem to earn its complexity. |

These are architectural centers of gravity. They can coexist. A scene tree may own authoring and transforms while gameplay uses arrays, and a data-oriented subsystem can improve one hot loop without replacing the world model.

### Evidence from existing engines

- **Godot** divides its engine into scene, server, and platform/driver layers, with core and main code serving multiple layers. The useful precedent is that scene authoring does not need to own the backend. The full Godot layering serves capabilities far beyond the first Cinderloom demo. [Godot architecture overview](https://docs.godotengine.org/en/stable/engine_details/architecture/godot_architecture_diagram.html)
- **Unreal** composes actors with components, with scene components supplying transforms and attachment. This is a practical basis for reusable behavior and transform hierarchy. It also makes attachment, lifetime and update order contracts that somebody must own. [Unreal Engine component model](https://dev.epicgames.com/documentation/en-us/unreal-engine/components-in-unreal-engine)
- **Unity Entities** stores matching component sets in archetype chunks. Adding or removing components can move entities among chunks and cause synchronization or query-cache work. That makes workload shape, component churn and query volume better design inputs than an entity-count slogan. [Unity archetypes](https://docs.unity.cn/Packages/com.unity.entities@1.0/manual/concepts-archetypes.html) · [Unity structural changes](https://docs.unity.cn/Packages/com.unity.entities%401.4/manual/optimize-structural-changes.html)
- **Bevy** documents schedule ambiguity when systems interact without explicit ordering. Even a serial Cinderloom runtime benefits from named phases and clear write ownership. Parallel scheduling should solve a measured problem after those dependencies are understood. [Bevy systems and ordering](https://docs.rs/bevy/latest/bevy/ecs/system/index.html)
- **EnTT** shows a C++ registry approach with component pools, views and groups. If Cinderloom needs general querying, a representative benchmark can compare typed arrays, a sparse-set registry such as EnTT, and an archetype system using the demo's actual iteration and add/remove patterns. Measure frame-time percentiles and memory alongside workflow complexity. [EnTT ECS guide](https://github.com/skypjack/entt/wiki/Entity-Component-System)
- **Godot's asset importer** illustrates why source assets and generated runtime data can have separate lifecycles. Start by loading a texture from disk and record the path and failure. Introduce import caching, stable asset identities and an explicit schema when reuse or tooling needs those guarantees. [Godot import process](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/import_process.html)
- **Unreal's Render Dependency Graph** tracks render passes and resource use. It is a useful reference once the renderer has multiple interdependent passes and temporary resources whose lifetimes are hard to manage manually. A sprite pass has little scheduling complexity. [Unreal Render Dependency Graph](https://dev.epicgames.com/documentation/unreal-engine/render-dependency-graph-in-unreal-engine)

### Why option 1 wins now

The first demo primarily tests the path from input to a visible, playable result. Option 1 makes those calls easy to trace and lets movement and collision run without a window. Scene trees and ECS pay off through workflows that have yet to appear in the project. Choosing their storage, persistence and scheduling rules now would make later changes affect more code. Keep the boundaries that make each choice reversible: platform-independent inputs, game-owned data, and renderer-facing draw data.

Revisit option 2 when several demo levels or objects need repeatable hierarchical authoring. Revisit option 3 when a representative profile or upcoming workload shows query, iteration or composition pressure, or when the user explicitly prioritizes ECS as a learning goal. Revisit option 4 once both authoring and runtime require different representations and the conversion can be tested.

## 2. First stack options

| Candidate | Strength for the first demo | Reason to select or change |
|---|---|---|
| **C++20 + CMake + SDL3 GPU** | One platform library and a programmable path for sprite quads, spatial meshes and depth targets. | Preferred experiment. It requires shader tools, a compatible driver and explicit resource setup. Verify both draw paths from a clean checkout. |
| **C++ + raylib** | Very short path from window to sprite. A good fit when gameplay experiments or feedback speed matter most. | Choose if quick iteration outweighs lower-level platform and renderer exploration. Keep raylib calls at the host/drawing boundary so game tests remain headless. |
| **Rust + winit/wgpu, or an SDL binding** | Rust makes ownership a visible part of the design. A lower-level GPU route teaches buffers, pipelines and resource lifetimes. | Choose if Rust ownership or GPU programming is a first-class learning goal. Direct GPU work adds setup and debugging before the gameplay path is proven. |
| **C++ + SDL3 2D renderer** | Direct texture drawing for a short isolated sprite experiment. | Cheap to start. A mesh and depth path would still need separate work. Revisit for a deliberately limited 2D prototype. |

SDL GPU describes render passes with depth targets and backend-specific shader formats. Device selection depends on the formats the application can supply. SDL_shadercross provides an offline translation tool. For the experiment, document one working compiler and shader format, load the outputs from a clean build directory and deliberately remove one output to check diagnostics. Shader tooling and build time count toward the cost of this choice. [GPU passes and shaders](https://wiki.libsdl.org/SDL3/CategoryGPU) · [Device creation](https://wiki.libsdl.org/SDL3/SDL_CreateGPUDevice) · [SDL_shadercross](https://github.com/libsdl-org/SDL_shadercross)

SDL documents main-thread requirements for its 2D API and provides a separate GPU API. wgpu describes a cross-platform graphics API over native backends. CMake presets cover configurable local build and test workflows. The choice of versions, acquisition method and toolchain belongs to the first spike. [SDL3 2D rendering](https://wiki.libsdl.org/SDL3/CategoryRender) · [SDL3 GPU API](https://wiki.libsdl.org/SDL3/CategoryGPU) · [raylib](https://www.raylib.com/) · [wgpu project](https://github.com/gfx-rs/wgpu) · [CMake presets](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html)

## 3. Patterns that earn a place

| Pattern | When it pays off | Starting application |
|---|---|---|
| Composition | Different objects share independent capabilities. | Compose plain data and functions. Promote shared capabilities as the demo produces real examples. |
| Command | An action needs to be recorded, repeated or separated from its input device. | Translate device events into gameplay actions or tick input. Add payloads only when useful. |
| State machine | A small number of modes have well-defined transitions. | Use explicit states for playing, paused and finished if those modes appear in the demo. |
| Handle and ownership wrapper | A subsystem owns resources with a finite lifetime. | Bind cleanup to the owning object. Add generation counters when recyclable handles must detect stale references. |
| Typed events | A producer has independent consumers or crosses a phase boundary. | Define ownership, scope and delivery phase. Use ordinary calls for behavior that requires a result now. |
| Data-oriented storage | A profile shows a hot, regular walk over state. | Improve that data path first. Compare before and after against the same workload. |

The patterns address distinct problems. Adopt them where the problem can be named and evaluated. [Robert Nystrom, Game Programming Patterns source](https://github.com/munificent/game-programming-patterns)

## 4. Timing and physics lessons

A fixed tick lets the game run the same sequence of simulation steps at different render cadences. An accumulator feeds those steps. A work cap prevents catch-up from dominating the next frame, and interpolation can smooth presentation between completed states. Fixed stepping alone gives no cross-platform replay guarantee. Exact results also depend on inputs, execution order, numeric behavior, random streams, and the toolchain. Box2D's determinism write-up is a concrete account of the care this can require. [Fix Your Timestep!](https://gafferongames.com/post/fix_your_timestep/) · [Box2D determinism](https://box2d.org/posts/2024/08/determinism/)

For the first collision demo, simple axis-aligned checks with an explicit contact convention teach the engine's update and debugging contracts. If game design calls for robust rigid bodies, joints or continuous collision, evaluate a maintained physics library against the known game cases. The engine can still own timing, lifetime, world-to-physics mapping and test fixtures. [Box2D simulation documentation](https://box2d.org/documentation/md_simulation.html)

The [architecture proposal](architecture.md) turns these trade-offs into boundaries and acceptance checks. The [debugging playbook](debugging.md) covers verification and how to carry discoveries forward.
