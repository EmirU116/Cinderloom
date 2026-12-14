# Architecture decision records

Use a short record when a choice establishes a public contract, adds a major dependency or supported platform, changes subsystem ownership, or commits to a durable format. Routine implementation details can live with the code and tests. [Michael Nygard, Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

| Record | Status | What settles it |
|---|---|---|
| [0001 First playable runtime](0001-first-playable-runtime.md) | Proposed | Project owner selects the direction or delegates it, and the first demo validates the assumptions |
| [0002 First platform and toolchain](0002-first-platform-and-toolchain.md) | Proposed | Project owner selects or delegates the stack choice and the Windows spike provides build and rendering evidence |
| [0003 Dimensional scope](0003-dimensional-scope.md) | Accepted | Owner requested support for 2D, 2.5D and 3D on 2026-12-14 |

Use Proposed while a choice is open, Accepted once the project commits, and Superseded when another record replaces it. Record the date, context, choice, alternatives, consequences, verification and trigger for reconsideration. Link any later record that supersedes a decision.
