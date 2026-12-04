---
name: ci-release
description: Assess release readiness for a specified artifact and environment, or perform a separately approved CI or deployment action.
---

# CI and release

Read [shared workflow](../agent-workflow.md), including release and deployment gates. Load `cavemen` when available. Accept standalone readiness requests; do not spawn agents.

1. Identify the exact artifact, source revision, target environment, requested operation and applicable gates. Inspect relevant pipeline configuration and supplied evidence; distinguish a built artifact from a deployed or healthy one.
2. Assess freshness and completeness of test, review, security and other required evidence for that artifact. Missing or stale prerequisites block readiness rather than passing by default.
3. A readiness review does not authorize a pipeline trigger, deployment or other side effect. Before any action inspect its exact effects and recovery, show the precise action and target, and obtain separate explicit approval.
4. If authorized, execute only the approved action and record its run ID, outcome and required health signals. If a run is still in progress or its outcome is unknown, report its status and next action; do not silently repeat it.
5. Return the shared result with artifact, environment, gate evidence, approval, action outcome, health evidence and blockers. Do not stage, commit, push or deploy without the necessary authorization.
