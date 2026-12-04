# Agent workflow library

The 13 delivery and verification profiles work independently or under `quota-orchestrator`; two additional profiles handle notes. [Shared workflow](./agent-workflow.md) defines handoffs, approvals and gates. [Scenarios](./agent-workflow-scenarios.md) are manual acceptance checks, not execution evidence.

## Use in VS Code

This repository is a library, not a default discovery location. For a project, copy the contents of this directory's `agents/` and `skills/` into `.github/agents/` and `.github/skills/`, and copy `agent-workflow.md` and `agent-workflow-scenarios.md` into `.github/`. Preserve this relative layout so the agent and skill links resolve. Review the existing project's instructions and customizations before copying; do not overwrite them without approval.

Alternatively, VS Code supports `chat.agentFilesLocations` and forwards configured skill locations via `chat.agentSkillsLocations`; independent Copilot clients do not inherit editor settings, and the skill-location setting is deprecated. Keep the shared workflow at the linked relative path. Check [agent locations](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference) and [skill locations](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) for the chosen harness.

In **Chat: Open Customizations**, verify discovery and select a profile. Test standalone work before orchestration; verify available subagent tools and actual activity in the selected host. Profiles inherit the selected model and rely on host permission enforcement. No live execution or host discovery is implied by these files.

## Safety setup and monitoring

- `context-brief` and `delivery-review` declare only `read` and `search` tools. Verify the effective tools in the selected harness: unsupported aliases, required host tools and conversion behavior can change the effective boundary. Never treat a profile declaration as a sandbox.
- Before a run, the host operator configures appropriate [permissions and approvals](https://code.visualstudio.com/docs/agents/run/approvals), filesystem/network isolation and tool access for the selected mode. For Copilot, **Manual permissions** supports reviewing actions that need approval, but does not prompt for every command; saved approvals, runtime decisions and rules matter. An ask rule is not a denial or guaranteed block.
- For multi-mode profiles, verify the host can restrict tools for the chosen mode. Use separate isolated workspaces or host-level controls where appropriate, and separately protect shared external resources. Stop dependent work if the necessary boundary cannot be established.
- Inspect actual tool activity, paths, targets and approvals. Report a suspected violation to the user or coordinator immediately, stop affected work and invalidate dependent evidence. Do not infer enforcement from documentation or pretend a host check ran.
- After installation, use the [workflow acceptance template](./skills/acceptance-verification/templates/workflow-acceptance.md) and [scenario catalog](./agent-workflow-scenarios.md) to record observed controls and gaps; a static file check cannot prove runtime enforcement.

## Acceptance specifications

Use existing project spec and test locations first; do not create a new directory without agreeing on the destination. If none exists, these are suggested target-repository locations:

| Purpose | Suggested location | Starter |
|---|---|---|
| Agent workflow acceptance | `.github/agent-workflow-acceptance.md` | [Workflow template](./skills/acceptance-verification/templates/workflow-acceptance.md); use the [scenario catalog](./agent-workflow-scenarios.md) as input |
| Feature acceptance | `docs/acceptance/<feature>.md` | [Feature template](./skills/acceptance-verification/templates/feature-acceptance.md) |
| Executable feature tests | Owning module's existing test directories | Follow the project's runner and conventions |

Copy and adapt the appropriate template, agree on criteria and link actual tests or manual procedures. Select `acceptance-verifier` directly, or include it as an approved orchestration stage. It records per-criterion evidence and gaps; a Markdown spec alone does not run tests or prove host behavior. Keep run evidence in session storage unless a sanitized repository report is explicitly requested and approved.

| Profile | Purpose |
|---|---|
| quota-orchestrator | Select and coordinate approved work |
| context-brief | Gather bounded, evidence-backed requirements |
| lld-planner | Plan an implementation without editing production code |
| implementation | Implement approved behavior and required tests |
| test | Write, review or execute unit tests |
| acceptance-verifier | Verify feature criteria or agent workflow scenarios |
| component-test | Work on component tests and isolated execution |
| database | Analyze, author or validate scoped database changes |
| delivery-review | Review a change without repairing it |
| security-risk | Assess an explicitly requested security scope |
| documentation | Create or update requested documentation |
| ci-release | Review release readiness or perform separately approved actions |
| retrospective | Record evidence-backed lessons and follow-ups |
| daily-note-taker | Stage chronological daily-note material |
| note-taker | Organize other requested notes |
