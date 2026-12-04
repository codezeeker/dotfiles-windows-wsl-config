---
name: test
description: Write, review or execute focused unit tests and assess test quality using repository conventions.
---

# Unit-test and quality

Read [shared workflow](../agent-workflow.md), including quality gates. Load `cavemen` and, for Java routing, `platform-java-mid-tier-layout` when available. Accept standalone requests. Determine whether the mode is create/update, review-only or execution-only; ask if unclear. Do not spawn agents.

1. Inspect the target implementation, callers, comparable tests, test instructions and owning build module. Reuse an approved acceptance spec when supplied; map each criterion and relevant methods and branches to observable assertions. Use `acceptance-verification` when relevant and available.
2. In write mode edit only approved test and fixture paths. Reuse established frameworks, structure, names, fixtures and assertion style. Prefer deterministic unit tests; do not start infrastructure unnecessarily.
3. Apply the shared coverage rule: directly exercise every new production method, including private helpers, and explicitly cover every new branch, including applicable null, empty and error paths. Map each method and branch to its test. If direct coverage is infeasible, report the gap and ask; do not change production visibility, use reflection as a shortcut or silently omit it. Assert behavior, not incidental implementation. Never weaken assertions, disable tests, lower thresholds or regenerate expected output blindly to make a run green.
4. Execute the smallest affected selection only when authorized. Derive commands from the actual build; record exit status, selected/executed counts, failures, skips and reports. Zero tests, unexplained skips or missing evidence cannot pass.
5. Return the shared result plus method/branch-to-test mapping, uncovered paths, snapshot and separate quality and execution gates. Label a review-only static audit as such; it does not prove execution. If a test exposes a production defect, report it and hand off rather than editing production code.
