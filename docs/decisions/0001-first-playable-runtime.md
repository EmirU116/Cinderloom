# 0001 First playable runtime

**Status** Proposed on 2026-12-12

## Context

Cinderloom's README calls for a window, one controllable sprite and a playable demo with collision. The game and tools will first be exercised on a small set of real scenarios.

## Proposed choice

Start with a modular 2D runtime, an engine-owned frame loop, a game-owned world, a fixed simulation step and an adapter for platform and rendering. Treat the demo as the first consumer of the engine. Add shared engine capabilities as their contracts become clear through use.

## Alternatives and consequences

A scene tree prioritizes hierarchy and content authoring. ECS prioritizes composition and queries across runtime data. An authoring-to-runtime conversion supports both at the cost of a conversion and persistence workflow. The proposed approach favors direct debugging and small changes. Generalized querying and content tooling will require targeted work if the game calls for them. [Research and option comparison](../engine-research.md)

## Verification and reconsideration

Verify a headless fixed sequence of game ticks, a playable round, and a textured sprite through the normal executable. Reopen this decision when level authoring requires repeatable hierarchy, a representative workload demonstrates a storage or scheduling bottleneck, or the project owner selects a different learning objective. [Milestone acceptance criteria](../architecture.md#milestones-and-acceptance)
