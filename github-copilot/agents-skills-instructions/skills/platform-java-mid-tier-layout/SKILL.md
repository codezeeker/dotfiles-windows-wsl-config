---
name: platform-java-mid-tier-layout
description: Route focused exploration in multi-module Java and Spring service repositories. Use for repository discovery, module ownership, or locating relevant code, tests, configuration and deployment files.
---

# Java mid-tier repository routing

This is a discovery method, not a map of any specific repository. Check current repository instructions and evidence first.

1. Start from the supplied entry point, symbol, endpoint, build file or module. Use symbol tools or targeted filename searches before content searches.
2. Read the root build configuration and relevant module declarations only as needed. Identify the owning module from actual source and build files; do not infer ownership solely from names.
3. Follow the affected controller/service/repository or event flow, contracts, configuration and adjacent tests. Include shared libraries, generated code, SQL or deployment modules only when evidence connects them to the task.
4. Derive test and build commands from the owning module's actual configuration and existing guidance. Distinguish unit, component and integration tests and their environment requirements.
5. Return paths and evidence, plus unknown ownership or external dependencies. Do not invent module names, database behavior or deployed state.
