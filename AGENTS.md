# Working on Cinderloom

Cinderloom is planning a 2D, 2.5D and 3D engine. Read the request, [README](README.md), relevant [decisions](docs/decisions/README.md) and affected files. Use the [architecture](docs/architecture.md) for cross-cutting contracts.

## Plan automatically and preserve owner control

- For a small fix, plan inline. For multi-step project work, create or update one [task](docs/plan.md) before editing. State the outcome, scope, dependencies, checks and open decisions. Replan when evidence changes.
- An explicit request authorizes that scope. Treat planning requests as planning. Work through verification on authorized tasks, making reversible choices independently. Preserve unrelated work. Keep follow-ups proposed until selected or delegated.
- Ask once at an unresolved scope change, major dependency, public contract, durable format, destructive action or publication. Honor prior authorization. Continue independent work. Record consequential choices and alternatives in the relevant decision record.
- Finish with actual commands, results, skipped checks and remaining uncertainty. Update task status and evidence. Keep proposals distinct from accepted choices.

## Use context deliberately

- Default to one agent. Search first, read targeted sections, reuse current evidence and summarize long logs. For authorized delegation, use the [role guide](docs/agent-workflow.md), give each agent one question and assign one writer per file. The primary agent integrates and checks the normal entry point.
- For every retained research finding, put a **direct Markdown link to the source actually read** beside the claim. Prefer primary sources, include the version or date for changing facts, and distinguish evidence from recommendations. Link local evidence by relative path. Label unverified claims and never invent a citation.

## Diagnose and learn

- Follow the [debugging playbook](docs/debugging.md). Capture observed behavior, find the smallest useful reproducer, test a hypothesis, and fix the invariant that failed.
- Use a focused regression test when it catches the failure and contributes coverage. Otherwise, record a repeatable manual check or the most useful diagnostic evidence available.
- For serious or recurring failures, capture the contributing conditions, detection gap, and a concrete prevention action with a way to verify it. Promote repeated lessons to an existing test, diagnostic, decision record, or this file as appropriate.
