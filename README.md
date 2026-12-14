# Cinderloom

Cinderloom is a game engine project for **2D, 2.5D and 3D** games. The first proposed demo is a small obstacle course. Play it in 2D, play the same rules with 3D visuals, then try a variant where depth changes which route you can take.

## Project status

**Planning phase.** The three modes are in scope. The toolchain, renderer and exact demo are proposals. The [task board](docs/plan.md) tracks owner decisions, dependencies and what counts as working. Build instructions will follow the first verified prototype.

## Planning

- [Engine architecture research and options](docs/engine-research.md)
- [Proposed architecture and mode contracts](docs/architecture.md)
- [Debugging and regression playbook](docs/debugging.md)
- [Architecture decision records](docs/decisions/README.md)
- [Working agreements for coding agents and contributors](AGENTS.md)
- [Agent roles, token use and owner control](docs/agent-workflow.md)

## First milestones

1. Prove one graphics path can draw a textured sprite and overlapping 3D geometry with correct depth.
2. Build a shared loop and finish a playable 2D round with collision and restart.
3. Replay the same round in 2.5D and compare the simulation state at every tick.
4. Add a 3D round with independent depth movement, spatial collision and a perspective camera.
