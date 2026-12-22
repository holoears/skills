---
name: rules
description: Load repository project rules based on the current technology stack; use before implementation, testing, security, review, build, or quality checks.
---

# Project Rule Routing

## Trigger

Load this skill when handling the following tasks:

- Modify or review source code, header files, or build configuration
- Write, fix, or review tests
- Handle security, concurrency, ownership, resource lifecycle, or type conversions
- Configure or run formatting, linting, static analysis, or CI checks

## Load Rules

1. Identify the technology stack from file extensions, the build system, and project configuration.
2. Find matching rules under `rules/<technology>/`.
3. Read only the rule files directly relevant to the current task.
4. Do not load rules unrelated to the current technology stack.

The rules directory should use the following structure:

```text
rules/
├── SKILL.md
├── cpp/
├── python/
└── rust/
```

When adding a technology stack, add the corresponding rule files to a new directory.
Rule files can match file types through the `paths` field in frontmatter, and the
directory's purpose should be registered in this skill.

## C++ Routing

When working with C++, CMake, or corresponding header files, load rules according to the task:

| Task | File to load |
|------|--------------|
| Coding style, naming, formatting, headers, classes, functions, C++ features | `rules/cpp/coding-style.md` |
| RAII, ownership, interfaces, templates, concurrency patterns | `rules/cpp/patterns.md` |
| Memory safety, input validation, conversions, integer overflow, secrets | `rules/cpp/security.md` |
| Tests, fixtures, mocks, coverage, sanitizers | `rules/cpp/testing.md` |
| clang-format, cpplint, clang-tidy, cppcheck, CI | `rules/cpp/hooks.md` |

If it is unclear which C++ files to load, start with `coding-style.md`, then add
`patterns.md`, `security.md`, `testing.md`, or `hooks.md` as required by the task.

## Execution

Implementation:

1. Load coding style or basic conventions.
2. Load design rules when design decisions are involved.
3. Load security rules when security boundaries are involved.
4. Load testing rules when tests are involved.
5. Load build or hooks rules for build or quality checks.

Review:

1. Check security rules.
2. Check design and lifecycle rules.
3. Check coding style and test coverage.
4. Determine which automated checks need to run.

Build fixes:

1. Locate the first blocking error.
2. Remove the error with the smallest possible change.
3. Rebuild and verify.
4. Run relevant tests after the build passes.
5. Do not perform unrelated refactoring to fix the build.

## Priority

When rules conflict, apply them in the following order:

1. Explicit user requirements.
2. Current project configuration and build constraints.
3. Technology-stack security rules.
4. Existing and consistent project conventions.
5. General rules or technology-stack reference rules in this repository.
6. External or third-party skill recommendations.

Do not introduce new dependencies, frameworks, formatting strategies, test
frameworks, or sanitizers into projects that do not use a technology merely
because a rule mentions a tool or pattern.
