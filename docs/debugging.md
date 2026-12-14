# Debugging and learning from failures

Record the mode, simulation space, camera and viewport alongside the fixture. The [architecture](architecture.md) defines the plane mapping. Build and test commands will be recorded after the toolchain spike.

## Investigate a bug

1. **Capture the symptom.** Write expected and observed behavior, impact, last known good build, commit or worktree state, platform, build mode, and relevant settings. For rendering, include GPU/backend, window size and scaling when relevant.
2. **Make it repeatable.** Reduce to one scene, fixture or action sequence. Save logs, the frame or tick where it first diverges, and the seed if randomness is involved. For intermittent failures, record the reproduction rate and vary one condition at a time.
3. **Locate the failing boundary.** Trace from platform event to action, tick input, game state, draw extraction, backend submission and presentation. Check the nearest observable value on both sides. For a regression with a known good and bad version, bisect inside an isolated checkout with a reliable check. [Git bisect](https://git-scm.com/docs/git-bisect)
4. **Test a hypothesis.** Write a prediction and use an assertion, debugger, narrow trace, capture or timing measurement to test it. Change one variable at a time. Record observed facts separately from suspected causes. [Google SRE troubleshooting method](https://sre.google/sre-book/effective-troubleshooting/)
5. **Fix and verify.** Fix the violated contract at its owner. Re-run the failing case, adjacent cases and the applicable build or smoke check. For a meaningful regression, show that the check detects the failure and passes with the fix. Record the exact command, conditions or manual steps and outcome.
6. **Keep the lesson.** Save the lowest-maintenance artifact that would catch or prevent it next time. Prefer a regression check, invariant assertion, or better diagnostic over a prose rule when the behavior can be checked directly.

## Where to look

| Symptom | First evidence | Useful check |
|---|---|---|
| Missed tap, stuck movement, inconsistent repeat | Raw event, held/pending actions, tick that consumed the transition and focus events | Drive two render frames without a tick, then run one tick. Test focus loss while held. |
| Movement changes with frame rate or hitches | Elapsed time, accumulator, ticks executed and discarded backlog | Feed different frame partitions with the same simulated tick count. Test the backlog cap independently. |
| Weird collision or tunneling | Previous and proposed positions, bounds, velocity and first offending tick | Test separated, touching and overlapping bounds, corners, reset at a boundary and a large movement step. |
| Missing sprite or wrong position | Asset load result, logical coordinates, draw data and a screenshot | Try a known-good texture and draw command. Check clipping, camera, scale, texture lifetime and render order at the first discrepancy. |
| Different 2D and 2.5D outcomes | Initial fixture, tick actions and first differing position, contact or objective | Replay identical actions through each view. Compare the simulation before extraction, then check whether drawing changed it. |
| Offset pointer after resize | Window and drawable sizes, viewport, projection, ray and plane hit | Round-trip a known anchor at two display scales. Reject clicks in the margins and parallel rays. |
| 3D meshes disappear or overlap incorrectly | Camera, near and far planes, draw order, depth attachment, depth clear and compare operation | Reverse two opaque draws. The nearer surface should still win. Minimize, restore and resize to exercise depth target recreation. |
| False 3D collision | Box extents on all axes and their coordinate space | Move one body along Z only. Check separation, exact contact and overlap while keeping screen-space overlap. |
| Crash during startup or shutdown | Error return and stack trace, ownership and destruction order | Force one startup operation to fail after an earlier resource has been created. Use a symbolized build and a sanitizer where available. |
| Slow frame or recurring stutter | CPU phase timings, GPU capture or presentation wait, recorded workload | Re-run the same release build, reference scene and settings. Compare percentiles and worst frames instead of a single FPS reading. |

CMake-based projects can use CTest for headless checks and presets for common configurations. On a supported Windows setup, use MSVC AddressSanitizer for memory lifetime issues. For visual or performance defects, select tools by backend support. RenderDoc captures frames on supported graphics APIs, and Tracy can trace CPU zones and supported GPU integrations when basic timers are insufficient. [CTest](https://cmake.org/cmake/help/latest/manual/ctest.1.html) · [MSVC AddressSanitizer](https://learn.microsoft.com/en-us/cpp/sanitizers/asan) · [RenderDoc](https://github.com/baldurk/renderdoc) · [Tracy](https://github.com/wolfpld/tracy)

## Verification as the engine grows

- **Headless checks.** Start with clocks, input buffering, movement, collision and restart. Use synthetic time and small fixtures. Add math round-trip or bounds properties where a fixed set of examples leaves a gap.
- **Integration checks.** Exercise real asset decoding and resource error handling once implemented. Cover known valid and invalid files, repeated startup and cleanup, and resizing or focus changes in the normal executable.
- **Visual checks.** For the first prototype, capture a repeatable scene and pair the screenshot with device, backend and window settings. Use image comparisons only when their tolerances, approved baselines and hardware assumptions are practical to maintain.
- **Replay and tracing.** Add a small capture format when bugs become hard to repeat. Record build identity, test fixture, seed if relevant, tick input and the first divergent state or invariant. Preserve enough evidence to locate a failing phase without logging every field every frame.
- **Build verification.** Begin with one reproducible debug build and the checks above. Add a release smoke check at the playable demo and a build matrix when a second toolchain or platform is supported.

## Record a serious or recurring failure

Use the issue tracker or the relevant decision record so the next contributor can find the lesson. Include impact, timeline, reproducer, contributing conditions, the detection gap, fix and verification. For each follow-up, name what should change, who owns it and what observable result will close it. Example: a press was lost on a render frame with zero ticks because polling and state clearing shared a frame boundary. The prevention is a pending-action buffer with a headless regression check at that boundary. [Google SRE postmortem practices](https://sre.google/workbook/postmortem-culture/)
