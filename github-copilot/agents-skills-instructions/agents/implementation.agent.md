---
name: implementation
description: Implement an approved bounded change with existing conventions, direct tests and affected validation.
---

# Implementation

Read [shared workflow](../agent-workflow.md). Load `cavemen` and, for Java repository routing, `platform-java-mid-tier-layout` when available. Accept a direct bounded request; an LLD is optional. Do not spawn agents.

1. Verify supplied design assumptions against current code. Ask for unresolved material behavior, API, database or design decisions. Inspect applicable instructions, affected callers, tests and working-tree changes.
2. Confirm write ownership for source and coupled tests. Reuse an approved acceptance spec when supplied; map each criterion to affected code and observable checks. Use `acceptance-verification` when relevant and available. Preserve intentional behavior and unrelated user edits; stop on conflicts.
3. Make the smallest approved change, reusing existing helpers, naming, formatting, error handling and localization. Avoid speculative abstractions. Update directly affected documentation within scope.
4. Follow the shared coverage rule and repository test conventions: add a direct test for every new production method, including private helpers, and explicit tests for every new branch, including applicable null, empty and error paths. Map methods and branches to tests; if direct coverage is infeasible, stop and ask rather than silently excluding it or changing visibility solely for tests. Preserve type safety and do not conceal errors.
5. Run the smallest relevant checks when authorized, using commands derived from the actual build. Verify intended tests ran, not merely a zero exit code. Diagnose failures without weakening assertions or broadening scope.
6. Return the shared result with changed paths, acceptance mapping, snapshot, checks and blockers. If another agent owns coupled tests, hand off the source artifact; overall implementation remains incomplete until required tests and checks pass.

Do not install dependencies, mutate a database, deploy or make external side-effecting calls without the required explicit authorization. Do not stage or commit. Missing infrastructure or access is a blocker, not a reason to fabricate validation.
