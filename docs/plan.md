# Cinderloom task board

**Planning checkpoint · 2026-12-14** — The owner selected 2D, 2.5D and 3D. The next proposed action is **T01**, a bounded graphics experiment. No implementation task is active. The owner can select a task, a range, or delegate a choice. The [agent workflow](agent-workflow.md) explains how work starts and stops.

## Proposed sequence

| ID | Outcome | Depends on | Status |
|---|---|---|---|
| T01 | One executable draws a textured sprite and depth-tested geometry | Owner selects or delegates the experiment | Proposed |
| T02 | A shared loop turns input into repeatable simulation ticks | T01 and a chosen build route | Proposed |
| T03 | A playable 2D course with restart and a saved test fixture | T02 | Proposed |
| T04 | The same course in 2.5D with matching tick results | T03 | Proposed |
| T05 | A playable 3D variant where depth affects collisions | T02 and the course layout from T03 | Proposed |
| T06 | Compare all modes and recommend the next investment | T04 and T05 | Proposed |

Use **Proposed → Selected → In progress → Verified**. Mark a blocked task with the specific obstacle and independent checks completed. A request can select a task directly. Keep each active entry current with scope, next action, checks and evidence. Record actual commands and results or a link to the relevant commit or run. Add newly discovered work as a proposal. A verified task closes its own scope.

## T01 First graphics experiment

**Decision for the owner.** Try C++20, CMake and SDL3 GPU on Windows for one experiment. The main cost is shader compilation and GPU setup. raylib is the simpler candidate if fast game iteration becomes the priority. The result informs [the stack decision](decisions/0002-first-platform-and-toolchain.md). Selecting this experiment authorizes a trial of the candidate stack.

1. Inventory the compiler, build tools and supported graphics driver. Choose a reproducible dependency route. Record exact versions, source URLs, licenses, shader format and build commands.
2. Build one executable with startup diagnostics, a window, one graphics device and controlled shutdown. Compile a minimal shader offline. Keep the fixture local and reproducible with a small procedural checkerboard and two overlapping opaque triangles.
3. Draw a textured quad beside the triangles. Reverse the triangle submission order and verify that the nearer one wins in both frames. Record the observed result and a capture where available.
4. Resize, minimize, restore and close. Force a missing shader, verify that its path appears in the error and check cleanup. Repeat the documented build in a clean output directory.

**Exit evidence.** A repeatable build, the two draw cases, a shutdown check and an explicit recommendation to adopt or revisit the stack. If the experiment fails, record the first failed operation and tool or driver details. Keep camera controls, game rules, engine-wide asset formats and editor work for later tasks.

## T02 Shared loop and input

Build a headless fixed-step clock and input buffer, then connect them to the window. Try 60 ticks per second with five catch-up ticks per frame. Use a synthetic clock to check that two half-steps yield one tick, a press survives a zero-tick frame and a three-tick frame consumes it once. Feed 7.5 steps and expect five simulated steps, two discarded and half a step retained. Exercise focus loss, close and a startup failure through the executable. [Tick contract](architecture.md#frame-and-tick-contract)

## T03 Playable 2D course

Use a start, obstacle, goal and restart. Load a texture from disk, move the player with actions and define edge contact. Check separated, touching and overlapping bounds, corners, restart and missing assets. Bound speed relative to obstacle thickness or demonstrate a swept test. Finish a round manually. Keep a fixed sequence of tick inputs with expected positions, contacts and objective state for T04. Compare at two render cadences with equal simulated ticks.

## T04 Planar game with 3D visuals

Render T03 through an angled orthographic camera with depth-tested meshes. Use the same input fixture and compare every tick, including restart. Rotate the camera or move a decorative mesh and verify the gameplay trace remains identical. Round-trip a known map point through picking at two viewport sizes. Capture the 2D and 2.5D views at the same tick. [Space conversion](architecture.md#space-conversion-and-picking)

## T05 Spatial gameplay

Reuse the objective, input loop and GPU path. Add a perspective camera, a spatial player volume and an obstacle that can be bypassed along Z. Check pairs separated along each individual axis, exact contact and overlap. Verify that changing only depth can turn a blocked route into a valid route. Complete and restart the course in the normal executable.

## T06 Review the three modes

Run the same build and machine with recorded scene sizes, viewport, presentation settings and a repeatable camera path per mode. Capture CPU simulation time, render submission time, median and 95th-percentile frame times and visible defects. Recheck all three rounds after a clean start. Document the first measured bottleneck or authoring problem and recommend one follow-up with evidence, costs and a condition for revisiting it. The owner chooses the next priority.
