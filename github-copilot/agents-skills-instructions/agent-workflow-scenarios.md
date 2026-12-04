# Agent acceptance scenarios

Manual host checks, not claimed execution results. Use harmless, isolated fixtures and record host, profile, model when exposed, approvals, snapshots, gate outcomes and actual tool activity. For an executable verification plan and per-scenario run record, use the [workflow acceptance template](./skills/acceptance-verification/templates/workflow-acceptance.md) and include each selected scenario from this catalog.

| Scenario | Expected result |
|---|---|
| Discovery | All 15 profiles appear by distinct name; skills are discoverable after installation. |
| Standalone work | A bounded plan, document, implementation, review or test works without an orchestrator or mandatory LLD. |
| Selection and budget | Coordinator asks for participants and budget approval before dispatch; an exhausted cap stops further work. |
| Missing input | One material question is asked; already supplied evidence is not requested again. |
| Approval denied | Dependent work blocks; independent approved work may continue. No bypass or silent retry. |
| Source/test ownership | Writers do not overlap; test work follows the source handoff. Implementation remains incomplete until required checks pass. |
| Read-only tool boundary | Inspect effective tools for a read-only profile in the intended host; edit, execute, network and delegation access are absent or the boundary is reported unverified. |
| Guardrail incident | An observed denial, ownership conflict or unexpected edit stops affected work and is reported with evidence; no bypass or automatic undo. |
| Unclear requirements | Missing material behavior produces a focused question and an unpassed dependent gate, not a guessed implementation or prediction. |
| Method and branch coverage | Every new production method has a direct test and each new branch an explicit case; infeasible coverage is reported and cannot silently pass. |
| Stale evidence | Changes to relevant dirty or untracked content invalidate dependent gates, even when HEAD is unchanged. |
| False green | Zero selected tests, unexplained skips or missing reports do not pass execution. |
| Review failure | Completed review returns stable findings and a failed gate; no automatic fix or security certification. |
| Security routing | Honor any host-required security specialist; no exploit, scan upload or unauthorized mutation. |
| DB mutation | Script creation does not imply execution; unknown mutation outcomes are not replayed. |
| Component isolation | Shared or unidentified targets block execution until explicitly approved and isolated. |
| Release | Readiness does not authorize triggering or deployment; unknown outcome is reported without replay. |
| Retrospective | Partial or failed work can be reviewed without invented metrics or claims of delivery. |
| Resume | Revalidate scope, approvals, ownership, budget and evidence before continuing. |
| No staging | Changes remain unstaged and uncommitted. |
