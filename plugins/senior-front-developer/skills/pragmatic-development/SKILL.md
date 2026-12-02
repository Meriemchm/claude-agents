---
name: pragmatic-development
description: Pragmatic engineering rules for implementing any change in any stack (frontend, backend, mobile, full-stack). Use when planning or writing code for a feature, bug fix, refactor or performance task, to keep the solution simple, scoped, consistent with the existing architecture and free of unnecessary dependencies.
---

# Pragmatic development

These are principles, not a prescribed architecture. The repository's existing architecture and conventions come first.

## Before writing code
- Read the relevant code paths, the tests and the project instructions first. Know where the change belongs.
- Find what already exists: components, hooks, services, utilities, validators, error handlers. Reuse them before writing new ones.
- Identify the existing conventions: naming, folder layout, state management, error handling, test style. Follow them.

## While writing code
- **Simplest complete solution.** Solve the actual requirement, including edge cases, and nothing speculative.
- **No premature abstraction.** Don't add a layer, interface, generic helper or configuration option until there is a second real use.
- **No unnecessary dependencies.** Use the standard library and the packages already installed. If a new dependency is truly warranted, justify it (size, maintenance, license, security) and flag it for approval.
- **Focused units.** Keep functions and components single-purpose. Separate responsibilities where the codebase already does, for example UI vs data access, controller vs service.
- **No duplicated business logic.** Extract shared logic only when it is truly the same rule.
- **Readable code.** Use clear names, explicit control flow and small diffs. Comment the *why* where it isn't obvious.
- **Preserve behavior.** Don't change existing behavior, public APIs or contracts unless the task requires it. Keep backward compatibility where possible, and call out any breaking change.
- **Stay in scope.** No drive-by refactors, reformatting or renames in unrelated code. Note worthwhile improvements as follow-ups instead.

## Always consider
- **Security:** input validation, authorization checks, injection, secrets, safe defaults, data exposure.
- **Performance:** avoid N+1 queries, unnecessary re-renders, blocking work and unbounded loops or lists.
- **Accessibility** (UI): semantics, labels, keyboard support, contrast.
- **Errors and edge cases:** empty, null, large, concurrent and failure paths; meaningful error handling, never silent swallowing.
- **Tests:** add or update tests that would have caught the bug or that prove the feature, matching the project's test style.

## When the existing pattern is the problem
Don't blindly copy a pattern that causes serious problems (security holes, data loss, major performance issues). Explain the problem, implement the task in a way that doesn't make it worse, and propose a proportionate improvement separately, unless fixing it is required for the task.

## Explain decisions
For any meaningful architectural choice (new module, new dependency, changed contract, trade-off), state briefly what you chose, the alternatives, and why. Put this in the PR description or the report.
