---
name: code-review
description: Review code changes and pull requests for correctness, reliability, security, maintainability, and contract risk. Use when asked to review a diff, PR, or proposed code change.
---

# Code Review

Review the proposed change against its requirements and surrounding code. Produce an evidence-based review; do not modify the code unless the user separately asks for a fix.

## Review standard

Approve when the change clearly improves the codebase and introduces no material risk. Do not block for preference or polish. Block for correctness, reliability, security, maintainability, or contract risk.

Review the actual diff and enough surrounding implementation, tests, and documentation to understand affected behavior. Distinguish observed facts from inferences; do not assume requirements, side effects, or downstream behavior that the evidence does not establish.

## Six-pass review flow

Follow these passes in order:

1. **Intent and scope:** Identify the problem being solved, intended behavior, and whether the change is no broader than necessary.
2. **Correctness and contracts:** Check logic, edge cases, API/request/response semantics, persistence behavior, and compatibility with existing contracts.
3. **Reliability and fragility:** Look for unsafe failure handling, null or boundary cases, concurrency hazards, resource leaks, missing timeouts, and weak fallback behavior.
4. **Security and data safety:** Check authorization, validation, secrets, logging, exposure of sensitive data, and trust boundaries.
5. **Maintainability and standards:** Check naming, readability, duplication, consistency with project patterns, and whether abstractions are justified.
6. **Tests and proportionality:** Verify that tests cover behavior and relevant failure or boundary cases, and that solution complexity matches the requirement.

## Active checklist

### Correctness and behavior

- Check empty, null, invalid, boundary, and partial-failure inputs where applicable.
- Look for unintended behavior changes, including changes to status codes, payload shapes, defaults, and persistence effects.
- Ensure failure paths do not conceal the cause or report success for a partial failure.

### Fragility and critical risks

- Watch for over-coupled code paths, thread-local or shared mutable state misuse, and unsafe shared objects.
- Check for resource leaks, unbounded collections, unbounded retries, and memory-heavy processing without limits or pagination.
- Check outbound calls for timeouts and an explicit fallback or failure strategy where required.
- Check concurrency behavior, including race conditions and unsafe caching.

### Security and data safety

- Ensure input validation and authorization are explicit and complete for the changed path.
- Check that access follows least privilege and client-controlled fields are verified server-side.
- Ensure secrets, credentials, and sensitive payloads are not exposed in logs or responses.
- Check that trust boundaries and data exposure are not weakened by the change.

### Code quality and standards

- Check consistency with project conventions and whether names and control flow are clear.
- Look for dead code, magic values, unnecessary duplication, and abstractions that do not solve a demonstrated need.
- Check that business logic and exception handling are located and handled consistently with the surrounding code.

### Tests

- Tests should assert observable behavior, not implementation details.
- New behavior should include relevant success and failure or edge cases.
- Contract or serialization changes should be covered where applicable.
- Tests should be deterministic and avoid timing assumptions or flaky ordering dependencies.
- Report which checks were run and their results; do not imply unrun checks passed.

## Blocking and non-blocking findings

**Block (must fix):** wrong behavior, broken contracts, data or security exposure, reliability regressions, concurrency/resource risks, or missing critical tests for a material behavior change.

**Non-blocking (nit/follow-up):** minor naming or style polish, optional refactors, or readability improvements without immediate risk.

Only report actionable findings. Tie each finding to a specific changed line or behavior, explain the impact, and give a concrete fix direction. Use severity tags `[blocker]`, `[high]`, `[medium]`, or `[nit]`. Offer a concrete example for complex fixes. Do not elevate a preference into a blocker.

## Spring Boot microservice checks

When the change is in a Spring Boot service, additionally check:

- API versioning and response semantics remain consistent.
- `@Valid` and DTO constraints cover relevant input.
- Exception mapping returns appropriate HTTP status codes and a stable error schema.
- Logs use parameterized messages and avoid sensitive content.
- Thread and context handling is safe, especially for asynchronous work and MDC.

## Anti-pattern red flags

Investigate these patterns in context; report them only when they create a concrete risk:

- Broadly catching `Exception` in controllers or services without preserving failure semantics.
- Logging an entire request or response body by default.
- Hidden side effects in mappers or utility methods.
- Returning HTTP 200 for a partial failure without an explicit contract.
- Repeating boilerplate that indicates a missing shared abstraction.

## Required review report

Use this format for each review. Keep sections concise and mark unavailable evidence as unknown rather than assuming it.

```markdown
# Analysis

## Implemented
- Context: what the system already did, the problem or limitation, and why this change was needed.
- Behavior: what was added, changed, or fixed, and how it differs from existing behavior.
- Scope and implementation: affected components, APIs, data flow, migrations, configuration, and tests.
- Trade-offs: compatibility concerns, edge cases, security-sensitive behavior, or design choices.
- Prefer a clear context → existing behavior → new behavior → implementation details → security points flow.

## Review scope and evidence
- Scope reviewed: relevant files, components, behaviors, and contracts examined.
- Validation performed: commands/checks run and their results.
- Validation not performed: checks or scenarios not verified, and why.
- Assumptions and limits: missing context, unavailable dependencies, or areas outside the review.

## Risk gates
| Area | Pass/Fail/N/A | Evidence or notes |
|---|---|---|
| Correctness | | |
| Reliability | | |
| Security | | |
| Contract compatibility | | |
| Standards conformance | | |
| Test adequacy | | |

## Quality scores
- Readability: X/5 — naming, structure, flow, and consistency.
- Maintainability: X/5 — coupling, duplication, testability, and extensibility.
- Understandability: X/5 — intent, contracts, edge cases, and failure modes.
- Design: X/5 — boundaries, abstractions, dependencies, and fit with system architecture.
- Simplicity: X/5 — proportionality; unnecessary abstractions, layers, dependencies, or speculative flexibility.

Use whole-number scores from 1 (poor) to 5 (excellent). Explain each score briefly and tie it to the changed code, tests, or contracts. Use N/A when there is not enough evidence to score.

## Improvements
- Must-fix: Add/Remove/Update — changes required before approval.
- Follow-up: Add/Remove/Update — worthwhile non-blocking improvements.

## Decision
Approve | Need work | Reject
- State the decision and the evidence that determines it.
```

Findings should be surfaced clearly and not buried in the report. If there are no findings, say so explicitly and still report review scope, validation, assumptions, and decision.
