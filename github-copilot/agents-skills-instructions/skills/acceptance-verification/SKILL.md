---
name: acceptance-verification
description: Prepare and verify evidence-backed acceptance specifications for a feature or an agent workflow. Use to map criteria to checks, execute approved checks, and report gaps without claiming unobserved success.
---

# Acceptance verification

Use the [shared workflow](../../agent-workflow.md) when working with these profiles. Verify either a **feature** or the **agent workflow**; never treat passing one as proof of the other.

## Find or prepare a specification

1. Use the supplied specification and existing repository conventions first. Ask for the authoritative criteria or a material missing decision; do not invent requirements. Keep specification, implementation and execution evidence distinct.
2. If a durable spec is requested but no destination exists, propose `docs/acceptance/<feature>.md` for feature criteria, or `.github/agent-workflow-acceptance.md` for workflow checks. Confirm the destination before creating it. If no file is requested, work from supplied context and return the mapping inline.
3. Use the appropriate starter when useful: [feature template](./templates/feature-acceptance.md) or [workflow template](./templates/workflow-acceptance.md). Adapt it to existing conventions rather than creating duplicate specs. A template is not an approved requirement or a passing test.
4. Assign or preserve stable IDs. For each applicable criterion or scenario, record its preconditions, observable expected result, check type, test or manual procedure, and evidence needed. Identify untestable or ambiguous criteria before implementation or execution.

## Feature acceptance

- Map every in-scope criterion to the relevant implementation and test or approved manual check. Cite existing test paths and selectors; distinguish a planned test from one that exists.
- Place executable tests in the owning module's existing test directories and runner. A Markdown scenario is not an executable test. Follow repository test conventions and use the smallest relevant test selection.
- Check the observed behavior and acceptance assertions, including relevant failure or boundary cases, against the approved criterion. A green build or an indirectly related test alone does not establish acceptance.
- Report each criterion as `pass`, `fail`, or `not-evaluated`. Use `fail` when observed behavior contradicts a criterion; use `not-evaluated` for missing, stale or unexecuted evidence. Explain excluded criteria and unresolved decisions separately.

## Agent workflow acceptance

- Use the installed [workflow scenario catalog](../../agent-workflow-scenarios.md) as input if present, plus the target repository's agreed spec. Confirm the exact selected scenarios and expected outcomes. If the catalog is unavailable, ask for it or report the gap; do not claim it was checked.
- Verify discovery, direct invocation and orchestration in the actual intended host and harness, using a safe isolated fixture and recording observed activity. Metadata inspection alone cannot establish runtime behavior.
- If the verifier cannot select agents, invoke workers or observe host interactions itself, have the user perform those steps in the target host and provide inspectable evidence. Keep unavailable observations `not-evaluated`; do not launch a nested worker to manufacture them.
- For delegation, inspect the actual worker identity, task packet, handoff and result; a narrative that an agent was used is insufficient. Verify approval and resume behavior only where the host exposes the necessary interaction and evidence.
- Do not simulate a denial, restart, permission boundary or safety enforcement and report it as an actual host observation. If interaction or evidence is unavailable, mark the scenario `not-evaluated`.
- Use only approved disposable inputs and actions. Do not trigger deployment, external transmissions, live database writes or destructive operations to test the workflow.

## Execute and report

- Agree on scope, fixture, target, observation method, output destination and required approvals before executing. Explain and show exact commands before requesting approval; respect repository and host approval rules. Do not install tools merely to run a check.
- Record the source revision and an immutable identifier or content hashes for relevant dirty/untracked files, spec version, host/harness for workflow checks, actual command or manual action, outcome, counts/skips where applicable, and a sanitized evidence reference. If a snapshot cannot be identified, record that limitation and do not reuse the gate as fresh. Do not store secrets, personal data or raw conversation logs.
- Use host session storage for run evidence by default; persist a sanitized report in the repository only when explicitly requested and its destination approved. A missing or failed check is never a pass.
- Return the shared result and a table: `ID | expected result | check/evidence | snapshot | pass/fail/not-evaluated | gap/next action`. Include unselected and unverified required criteria. The overall gate is `fail` if any required criterion fails; otherwise `not-evaluated` if any lacks fresh passing evidence; otherwise `pass`. A completed report can contain a failed or unevaluated gate.
