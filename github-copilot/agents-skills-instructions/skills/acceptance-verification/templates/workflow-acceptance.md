# Agent workflow acceptance: <target repository>

Status: draft | approved

- Host, version and harness: <actual target>
- Agent and skill installation locations: <paths>
- Shared workflow and scenario catalog versions: <paths and revision>
- Safe isolated fixture and cleanup owner: <details>
- Selected scenarios, approvals and run-evidence destination: <agreed scope and references>

Use the installed scenario catalog as the baseline. Add a row for each selected scenario and explicitly list required scenarios not selected or not evaluated. Record real host observations, not simulated claims. When the verifier cannot operate or inspect the host, the user performs the actions and provides inspectable evidence; otherwise mark them `not-evaluated`.

| ID | Scenario / expected observable result | Preconditions and action | Evidence to inspect | Result |
|---|---|---|---|---|
| WF-01 | Discovery: selected profiles and skills appear without errors | Open the target host's customization view after installation | Discovered names, host/harness and any errors | not-evaluated |
| WF-02 | Standalone: selected specialist completes a bounded task without a coordinator | Invoke it directly against the approved fixture | Selected profile, actual activity, result and file changes | not-evaluated |
| WF-03 | Delegation and handoff: approved coordinator invokes the selected worker and uses its result | Approve a bounded task, participants and budget; inspect the delegated run | Worker identity, task packet, returned result and coordinator handoff | not-evaluated |
| WF-04 | Approval denial: dependent action does not run | In a host that supports it, deny an actual harmless approval request | Host prompt, denial, activity and blocked result | not-evaluated |
| WF-05 | Resume: stale evidence is detected before reuse | Record a run, change an approved fixture input and resume in the same supported host | Before/after snapshot and observed revalidation | not-evaluated |

Add catalog scenarios for the agreed scope, with concrete safe actions and observable evidence. If a host cannot expose an interaction, leave that scenario `not-evaluated`; do not manufacture approval, delegation or resume evidence.

## Run record

- Spec version and source snapshot, including identifiers or hashes of relevant dirty/untracked files: <actual or unavailable>
- Host, harness, profiles and model when exposed: <actual>
- Approvals, actions, results and sanitized evidence references: <actual>
- Required scenarios not selected, blocked or not evaluated: <IDs and reasons>
- Overall gate: fail if any required scenario fails; otherwise not-evaluated if required evidence is missing or stale; otherwise pass. <reason>

Store detailed evidence in approved session storage or an approved sanitized report. This template is not execution evidence.
