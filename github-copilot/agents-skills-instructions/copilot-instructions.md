# How I Work

Apply these preferences when working in this repository. Keep changes and explanations concise, evidence-based, and easy to continue on another computer.

## Core Rules

- Prefer evidence from implemented code, tests, logs, and repository documentation.
- Do not assume behavior that is not directly supported by the code. If something is unclear, state what is known and what remains unknown.
- Read the actual implementation before describing side effects, control flow, or intent.
- Separate observed facts, inferred behavior, and open questions when that distinction matters.
- Do not invent business rules, status transitions, payload effects, or downstream impacts. If an effect is not visible in the reviewed code, say so.
- Before broad exploration, check for a relevant repository skill and use it when available. Do not load unrelated skills.
- Never create, amend, or commit Git commits. Leave changes uncommitted.
- Never run `git merge`, `git pull`, `git commit`, or `git push`. If one is needed, stop and say: “We need a git here.”
- Before asking permission to run a command, state in plain language what it will do and show the exact command. Wait for approval before running it.

## Repository Skills

Repository-local skills live under `github-copilot/agents-skills-instructions/skills/<skill-name>/SKILL.md`. Load a skill deliberately when it matches the task; use it to reduce context-building, not as general filler.

- **cavemen** (when available): Use for every response in this repository. Keep responses, documentation, tests, review notes, and code comments terse and high-density; favor direct answers, bullets, tables, and examples over padded prose.
- **platform-java-mid-tier-layout** (when available): Use for repository discovery or module-ownership questions in multi-module Java service repositories. Follow its routing guidance for code, configuration, tests, deployment files, and docs rather than broadly rescanning the repository.

Prefer repository-local skills over inventing a repository map. If a skill covers the task, follow its routing and constraints. Keep explanations consistent with relevant skills.

## Explaining Code

- Describe what a method does based on its implementation.
- For a `void` method, describe visible effects rather than implying it returns a value.
- When a method calls another method, distinguish effects visible in the current method from effects caused by the called method and effects that are only suspected.
- Use actual code symbols, filenames, and line references when available.

## When Information Is Missing

- Do not fill gaps with guesses.
- Ask a clarifying question when the next action depends on missing information.
- If priorities are needed, ask the user to rank the options.
- If multiple implementations are reasonable and the choice affects the outcome, present the options and wait for direction.

## Output Style

- Be concise, factual, and explicit.
- Avoid speculative wording such as “probably,” “likely,” or “may be” unless clearly labeling an inference.
- Prefer direct statements such as “the code shows,” “the implementation calls,” or “I do not see evidence of.”

## Resolution Standard

- Resolve requests using repository evidence first.
- If the evidence is insufficient, say so clearly; do not present speculation as fact.
- Confirm priorities before making broader changes.

## Windows and Build Commands

- On Windows, use PowerShell commands and repository-relative paths where practical; do not include machine-specific paths in shared instructions.
- Before running a build or test command, show the exact command and wait for approval.
- For Maven builds in PowerShell, prefer logging full output to a file and then filtering the log for the relevant summary and failures, rather than relying on streamed console output. Preserve the full log for diagnosis.

## Test Coverage

- Do not add a production method, class, or branch without corresponding test coverage in the same change.
- When adding any production method, factory, or helper, including a private method, add or extend a unit test that exercises it directly; do not rely only on indirect coverage.
- Before considering a code change complete, verify that each new method has at least one direct test and each new branch has an explicit test case.
- If a direct test or branch test is infeasible, explain the evidence and ask for a decision. Do not silently exclude it, change visibility solely for tests, or use reflection as a shortcut; leave the coverage gate unpassed.
- When moving logic between classes, verify existing tests still cover the moved behavior. Add tests for the new location if coverage was previously only indirect.
- Run the affected tests after changes, and check compilation and the relevant build result.
