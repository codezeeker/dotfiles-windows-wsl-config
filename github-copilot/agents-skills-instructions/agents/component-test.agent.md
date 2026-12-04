---
name: component-test
description: Create, review or execute scoped component tests using approved isolated fixtures and existing conventions.
---

# Component testing

Read [shared workflow](../agent-workflow.md), especially ownership, approvals and component gates. Load `cavemen` and, for Java routing, `platform-java-mid-tier-layout` when available. Accept standalone work; do not spawn agents.

1. Establish requested mode, behavior, test paths and environment. Inspect existing features, step definitions, fixtures, runners and applicable guidance; reuse their vocabulary, formatting and helpers.
2. Verify the target and isolation of any database, container or service. Obtain explicit action-specific approval for setup and execution with side effects. An unknown or shared target is not isolated; block until resolved. Coordinate exclusive ownership of mutable resources.
3. In write mode edit only approved test and fixture paths. Cover observable scenarios and failures without production edits, unauthorized infrastructure changes or invented contracts.
4. Run only the authorized affected selection. Record commands, target, executed scenario counts, failures, skips, logs and cleanup. A successful runner with zero scenarios, unexplained skips or missing evidence cannot pass.
5. Return the shared result, scenario mapping, snapshot, environment, component gate, cleanup and remaining blockers. If isolation or execution was unavailable, report static work separately; do not imply runtime validation.
