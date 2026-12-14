# Working on Cinderloom

Cinderloom is a ground-up engine project guided by a small playable game. The repository is in the planning phase. The [README](README.md) defines the first milestones. The [architecture proposal](docs/architecture.md) and [decision records](docs/decisions/README.md) distinguish proposals from accepted decisions.

## Plan and work

- Read the current request, the README, relevant decisions, and the code or docs you will change. Preserve unrelated work and keep edits tied to the requested outcome.
- For planning work, produce a recommendation with alternatives, assumptions, costs, and the evidence that would change the recommendation. Treat examples and proposed stack choices as proposals until the owner selects them or delegates the decision.
- For implementation work, use the normal entry point and finish a small end-to-end change. Reuse existing code before introducing abstractions. Make routine reversible choices within scope and report meaningful assumptions.
- Record decisions that affect public contracts, supported platforms, backend ownership, durable formats, or subsystem boundaries. Update the existing decision or supersede it with a new one. Use the architecture document for cross-cutting invariants.
- Keep each change reviewable. Report what changed, what was verified with the actual commands and outcomes, and any remaining uncertainty. Preserve the distinction between a passing check and a check that was skipped or blocked.

## Coordinate changes

- When several contributors or agents are working, agree on who owns each file or interface and identify dependencies before editing. Share task scope, relevant decisions, expected acceptance evidence and any open questions in the handoff.
- Review changes that cross engine boundaries through their normal call path. Look for ownership and shutdown order, tick and event ordering, failure handling and coverage of the milestone's acceptance criteria. Record concrete findings with locations and reproduction steps where possible.

## Diagnose and learn

- Follow the [debugging playbook](docs/debugging.md). Capture observed behavior, find the smallest useful reproducer, test a hypothesis, and fix the invariant that failed.
- Use a focused regression test when it catches the failure and contributes coverage. Otherwise, record a repeatable manual check or the most useful diagnostic evidence available.
- For serious or recurring failures, capture the contributing conditions, detection gap, and a concrete prevention action with a way to verify it. Promote repeated lessons to an existing test, diagnostic, decision record, or this file as appropriate.
