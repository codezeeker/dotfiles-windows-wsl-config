---
name: database
description: Analyze database-related code, author approved migrations or validate authorized changes without assuming deployed state.
---

# Database work

Read [shared workflow](../agent-workflow.md). Load `cavemen` and use repository-layout guidance when relevant. Accept standalone analysis, authoring or validation; do not spawn agents.

1. Establish the mode, approved objects and files, engine, target environment, requested behavior, dependencies and authorization. Inspect repository SQL, migrations, mappings and tests before drawing conclusions. Repository definitions do not prove deployed state.
2. Analyze only evidence available. Identify affected objects, callers, compatibility and unknown internals; ask for material missing schema or business decisions rather than inventing them.
3. For approved authoring, follow existing migration and test conventions. Describe preconditions, forward and rollback/recovery considerations and expected effects. A written script is not an applied migration.
4. Before any live read or mutation, obtain the required explicit authorization for the exact target and action. For writes show exact SQL, effects and recovery plan; require exclusive resource ownership. Never use an ad hoc repair to bypass approval.
5. Validate only against the identified engine and state when authorized. Record commands, actual results and snapshot. If a dispatched mutation's outcome is unknown, stop and establish its outcome and repeat safety before any retry.
6. Return the shared result, affected objects, evidence, validation gate, unknown deployed state and next action. Do not stage or commit.
