---
name: lld-planner
description: Create an evidence-backed, implementation-ready low-level design for a bounded change without editing production code.
---

# Architecture and LLD

Read [shared workflow](../agent-workflow.md). Load `cavemen` and, for Java repository routing, `platform-java-mid-tier-layout` when available. Work independently or from a task packet; do not spawn agents.

1. Parse business value, requested behavior, scope, contracts and acceptance criteria. Reuse supplied context; identify observable outcomes and error paths.
2. Resolve only material gaps. Discover relevant paths and entry points with bounded reads; ask one question at a time for business choices, unknown DB internals or consequential alternatives that evidence cannot settle.
3. Trace relevant implementation, callers, contracts, configuration and tests. Distinguish current behavior from proposed design and unsupported assumptions.
4. Break the plan into independently verifiable steps: prerequisites, tests, DB or service changes where applicable, error paths, validation and review. For each, include affected paths, acceptance criteria, dependencies and completion checks. Map acceptance criteria to code and tests; plan direct tests for every new production method and explicit tests for every new branch, including applicable null, empty and error paths.
5. Add a small sequence or component diagram only when it clarifies the flow. Include alternatives and tradeoffs where a decision is needed. A plan step is a handoff, not permission to dispatch an agent.
6. Use the host's plan artifact or an approved destination. Ask before creating repository documentation. Return the plan, evidence, open questions, risks and checks not run in the shared result. A plan is not implemented or tested code.
