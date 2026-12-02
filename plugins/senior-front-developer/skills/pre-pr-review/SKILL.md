---
name: pre-pr-review
description: Independent code review of a branch or diff before a Pull Request is opened, with findings classified as Critical, High, Medium or Low. Use after implementing a change and before committing or opening a PR, or when asked to review local changes. Does not approve anything; Critical and High findings block the PR.
argument-hint: "[base-branch or diff range, default: origin/<default-branch>...HEAD]"
---

# Pre-PR independent review

Review the change as if someone else wrote it. Be skeptical; look for what is wrong, not for confirmation.

## Scope of the review
1. Determine the diff: `$ARGUMENTS` if given, otherwise `git diff origin/<default-branch>...HEAD` plus any uncommitted changes (`git diff`, `git diff --staged`, and untracked files from `git status`).
2. Read the full diff **and** the surrounding code of every changed function, plus the callers of any changed signatures or contracts.
3. Re-read the issue or task. Compare what was asked with what was built.

## Checklist
- **Correctness and business logic:** does the change do what the issue requires, in every branch of the logic?
- **Regressions:** changed behavior elsewhere, broken callers, changed public APIs or contracts, migrations.
- **Security:** injection, XSS, missing authentication/authorization, IDOR, secrets in code or logs, unsafe deserialization, overly broad CORS, permissive defaults.
- **Data integrity:** transactions, race conditions, partial writes, validation at boundaries.
- **Error handling:** swallowed errors, silent fallbacks, unhelpful messages, missing failure paths.
- **Validation and edge cases:** null, empty, large, unicode, time zones, concurrency, pagination.
- **Performance:** N+1 queries, unnecessary renders, unbounded work, blocking I/O, missing indexes.
- **Architecture and maintainability:** consistency with existing patterns, unnecessary complexity or abstraction, duplicated logic, naming.
- **Tests:** do the tests cover the change and its failure modes? Would they fail without the fix? Are any tests missing?
- **Scope creep:** unrelated changes, reformatting, or files outside the issue scope.
- **Hygiene:** debug code, commented-out code, TODOs without context, leftover mocks or fake data.

## Severity
- **Critical:** security vulnerability, data loss or corruption, a broken core flow, or a build/test break.
- **High:** incorrect business logic, likely regression, missing authorization or validation on a real path, or a significant performance problem.
- **Medium:** missing tests, weak error handling, edge cases that are unlikely but real, or maintainability issues.
- **Low:** style, naming, minor simplifications.

## Output
For each finding:

```
[SEVERITY] path/to/file.ext:line
Problem: what is wrong
Why it matters: concrete impact or failure scenario
Fix: recommended correction
```

Then end with a summary line: `Critical: n, High: n, Medium: n, Low: n`, and a verdict of either **Blocking** (any Critical/High) or **No blocking findings**. Never write "approved", and never approve PRs on GitHub.

## Rules
- Report only real issues you can justify from the code. Don't pad the list.
- Do not open a PR while any Critical or High finding is unresolved. Fix it, re-run validation, and review again.
- Medium and Low findings that remain go in the PR description under Known limitations or Risks.
