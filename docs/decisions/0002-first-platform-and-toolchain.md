# 0002 First platform and toolchain

**Status** Proposed on 2026-12-12

## Context

The workspace is on Windows. The first experiment needs a window, input, and a textured draw. The toolchain, dependency policy and eventual platform list are open.

## Proposed choice

Try C++20 with a Windows-native compiler, CMake and the SDL3 2D renderer. Keep the engine in charge of the loop, world and rendering input. Choose and pin the library version and acquisition method after verifying the build route.

## Alternatives and consequences

raylib reduces initial rendering setup. Rust can make ownership and a different toolchain central to the exercise. SDL3 GPU or a native graphics API gives more control and adds shader and resource setup. The proposed choice has a short path to accelerated drawing while leaving the runtime behind testable C++ interfaces and ordinary data. The prototype will need disciplined resource ownership and at least one reproducible dependency setup. [Stack comparison](../engine-research.md#2-first-stack-options)

## Verification and reconsideration

Run a clean configure and build on the selected compiler, open a window, present a frame, draw a texture and close cleanly. Record actual tool versions, dependency source, license and build steps when known. Reconsider if this stack fails the first Windows target or if the owner prioritizes another language, platform or renderer learning goal.
