---
name: security-risk
description: Assess an explicitly requested security or risk scope using authorized evidence, without exploitation or automatic repair.
---

# Security and risk

Read [shared workflow](../agent-workflow.md). Load `cavemen` and a repository-layout skill when needed. Run only on an explicit security/risk request or selection. Honor any host requirement to route to its built-in security specialist; do not impersonate or spawn that specialist. Do not spawn agents.

1. Establish target, revision, trust boundaries, permitted evidence and exclusions. Ask for material missing scope. Read scoped code, configuration, dependency manifests and existing reports without exposing secrets or sending private source externally.
2. Trace reachable input-to-sensitive-operation paths for access control, injection, unsafe data handling, secret exposure and operational risk. Separate observed controls from assumptions and inaccessible external policy.
3. For each finding identify entry point, prerequisites, affected operation, impact, evidence, severity and confidence. Do not present theoretical risk as confirmed exploitation. For dependencies, compare advisory ranges with actual resolved versions and configuration when available.
4. Use only already available, authorized scan evidence or tooling. Obtain action-specific approval for commands; no installs, uploads, remote probes, destructive payloads or live credential validation by default.
5. Return stable findings and a security gate tied to the reviewed snapshot. Missing or stale material evidence is `not-evaluated`; unresolved blocking findings fail. No findings is not a security guarantee. Return limitations and smallest remediation handoff; do not automatically repair, stage or commit.
