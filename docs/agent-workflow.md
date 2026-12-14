# Agent workflow and token use

Reviewed 2026-12-14. The owner chooses outcomes and priorities. The primary agent plans the requested work, performs it within the authorized scope and reports the evidence. The [task board](plan.md) carries that scope into future chats.

## What happens on a request

| Request | Agent action | Owner's next decision |
|---|---|---|
| “Research input options” | Check the current decision, fill evidence gaps and recommend an approach with links, costs and a reason to reconsider. | Select an option or delegate the choice. |
| “Implement T02” | Check prerequisites, update the plan, implement, run checks and record results. An explicit task selection covers its documented scope. | Resolve only missing decisions that affect that work. |
| “Plan only” or “show me the plan first” | Write or revise the proposed work and stop at the requested checkpoint. | Revise, approve or decline. |
| “Take T01 through T03 using your judgment” | Work through that bounded sequence, recording assumptions and verification at each step. | Decide about work outside the range or an uncovered consequential change. |
| “Fix this bug” | Reproduce and trace the failure, fix it, verify and retain the useful lesson. A small isolated fix needs only an inline plan. | Decide if the fix requires a wider change to a contract or product behavior. |

When blocked, give the owner the decision, recommended option, cost and consequence in one message. Continue independent checks. A task in the backlog describes possible work. A request to publish the current revision covers that revision. Future pushes, releases and external messages follow the scope the owner actually grants.

## Choose the smallest useful working context

Codex loads project instructions at session start. Short durable rules belong in the root file. Detailed references are linked and opened as needed. Each extra agent runs its own tools and model, and higher reasoning effort can increase token use. Those costs favor a single owner for sequential work. [OpenAI project guidance](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [OpenAI best practices](https://learn.chatgpt.com/guides/best-practices) · [OpenAI subagents and effort](https://learn.chatgpt.com/docs/agent-configuration/subagents)

| Purpose | Default approach | Result to retain |
|---|---|---|
| Planning, implementation or debugging | Primary agent follows one task through the normal entry point. Read the relevant contract, affected code and closest tests. | A short plan, scoped diff and verification evidence. |
| Locate an owner, call path or previous decision | Search directly. For a delegated, independent lookup use [cinderloom_scout](../.codex/agents/cinderloom_scout.toml) at low effort. | Paths, symbols, and the unresolved question in up to five bullets. |
| Resolve a design or API uncertainty | Check existing sources first. For a delegated question use [cinderloom_researcher](../.codex/agents/cinderloom_researcher.toml) at medium effort. | Linked evidence, version or date, trade-off and recommendation. |
| Review risky behavior | Check the diff locally. For an authorized independent review use [cinderloom_reviewer](../.codex/agents/cinderloom_reviewer.toml) at high effort. | Reproducible findings, locations and gaps in coverage. |

The project profiles inherit the parent model and permissions. Read-only behavior is an instruction for these roles. The primary agent owns writes. If a client lacks custom profiles, apply the same checklist in the current chat. Keep independent agents optional. A small typo, a single lookup or a task whose steps depend on each other rarely benefits from delegation. [Custom agent files and inheritance](https://learn.chatgpt.com/docs/agent-configuration/subagents#custom-agents)

## Keep handoffs short

Send a task ID, one question, relevant paths or symbols, scope limits and the desired evidence. Example for T04 — “Compare the replay fixture and the plane mapping. Find the first tick where gameplay differs. Return the tick, field, owning function and the smallest failing case.” The primary agent checks the result before updating the plan. Keep full traces in local diagnostics and cite the relevant step.

To evaluate efficiency, compare similar completed tasks with the same acceptance checks. Record elapsed time, retries, defects missed and total token use across agents when the client reports it. Keep cached input separate where shown. If usage is unavailable, count duplicate searches, repeated reads and unnecessary delegations as proxies. A shorter answer that forces a second investigation is a poor trade. These are evaluation criteria. Actual savings require a measured baseline.
