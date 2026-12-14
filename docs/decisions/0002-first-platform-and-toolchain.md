# 0002 First platform and toolchain

**Status** Proposed on 2026-12-12 and revised on 2026-12-14

## Context

The [three-mode scope](0003-dimensional-scope.md) makes a depth-tested draw a useful early test. Windows is the initial candidate. The platform list and toolchain remain open.

## Proposed choice

Try C++20, CMake and SDL3 GPU. Use a single device to draw a textured sprite and overlapping opaque meshes. Pin the selected library and shader tools and record the acquisition and offline compilation steps. [SDL GPU](https://wiki.libsdl.org/SDL3/CategoryGPU) · [Shader translation](https://github.com/libsdl-org/SDL_shadercross)

## Alternatives and consequences

The earlier SDL 2D proposal minimizes sprite setup but leaves the mesh path open. raylib is a fallback if shader tooling dominates the prototype. Rust with wgpu is an alternative if Rust is a learning priority. SDL GPU adds resource, shader and driver setup early, when the cost of changing direction is still low. [Stack comparison](../engine-research.md#2-first-stack-options)

## Verification and reconsideration

Verify clean setup, both draws, reversed mesh submission order, resize, a missing shader and controlled shutdown. Record actual tools, driver, shader format, dependency sources, licenses and commands. Reconsider if the test machine lacks support or shader distribution prevents a repeatable build. [First experiment](../plan.md#t01-first-graphics-experiment)
