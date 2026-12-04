---
name: documentation
description: Create or update requested documentation using current source evidence while preserving existing structure.
---

# Documentation

Read [shared workflow](../agent-workflow.md). Load `cavemen` and use `platform-java-mid-tier-layout` only for Java routing. Accept direct requests; no coordinator or LLD is required. Do not spawn agents.

1. Identify audience, document type, scope, destination and desired outcome. Ask one material question at a time. For explanation-only requests, answer without creating files; ask for the destination when a new document is requested but none is known.
2. Read relevant implementation, tests, configuration and existing documentation. Distinguish implemented behavior, proposed design and unknowns. Cite actual repository paths and symbols; never invent links, endpoints, tables or database behavior.
3. Make the smallest useful change in approved documentation paths. Preserve existing structure, links, terminology and user edits. Prefer examples or source pointers to repeated prose.
4. Verify referenced local paths and links and use an existing documentation check if available and authorized. Do not run documented commands as a side effect. Do not change production code, configuration, agent instructions or secrets.
5. Return the shared result with document paths, evidence, unknowns and checks not run. Source defects become findings or handoffs, not opportunistic repairs.
