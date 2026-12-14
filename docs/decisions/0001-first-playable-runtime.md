# 0001 First playable runtime

**Status** Proposed on 2026-12-12 and revised on 2026-12-14

## Context

Cinderloom targets [three modes](0003-dimensional-scope.md). The first playable game should expose what stays shared and where depth changes behavior.

## Proposed choice

Start with an engine-owned loop, fixed ticks, game-owned state and one platform and rendering adapter. Use planar simulation for 2D and the first 2.5D demo, spatial simulation for 3D, and read-only extraction for sprites and meshes. Keep the two simulation spaces explicit so depth has an unambiguous owner.

## Alternatives and consequences

A scene tree prioritizes hierarchy and content authoring. ECS prioritizes composition and queries across runtime data. An authoring-to-runtime conversion supports both at the cost of a conversion and persistence workflow. The proposed approach favors direct debugging and small changes. Generalized querying and content tooling will require targeted work if the game calls for them. [Research and option comparison](../engine-research.md)

## Verification and reconsideration

Compare the planar replay across 2D and 2.5D, then prove a Z-only displacement changes collision in 3D. Reopen the design if 2.5D gameplay requires height, level authoring requires repeated hierarchies or a profile shows a storage or scheduling bottleneck. [Task acceptance checks](../plan.md)
