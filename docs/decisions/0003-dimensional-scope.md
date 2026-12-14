# 0003 Dimensional scope

**Status** Accepted on 2026-12-14 by owner direction

## Decision

Cinderloom targets 2D, 2.5D and 3D games. Each mode needs a playable example with input, rendering, collision and restart. The [README](../../README.md) records the current project goal.

## Consequences

The original sprite milestone remains useful. Planning now includes a graphics experiment with depth, a 2.5D presentation test and a 3D gameplay test. The additional modes increase the work required for cameras, coordinate conversion, content and testing. A release supporting only sprites would address part of the project.

The proposed meaning of 2.5D is planar gameplay with 3D presentation. The precise game, simulation split and backend remain open in [0001](0001-first-playable-runtime.md) and [0002](0002-first-platform-and-toolchain.md). A game requiring independent height or layered collisions would change the proposed 2.5D implementation. Revisit the dimensional scope when the owner changes the target modes.
