# senior-developer

Claude Code plugin providing the **`senior-developer`** agent (autonomous engineering partner for frontend, backend, mobile, and full-stack repositories) along with `/run-issues` and its bundled engineering skills.

## Capabilities

- **Stack-Agnostic Engineering:** Adapts to any repository stack (NestJS/backend, PostgreSQL, Next.js/React, Flutter/Dart, Swift/SwiftUI, etc.) by inspecting existing manifests, conventions, tests, and CI config before making changes.
- **End-to-End GitHub Issue Execution (`/run-issues`):** Verifies repository access, filters/prioritizes open issues, checks conflicts against untouchable labels (`do not touch claude`, `in progress`, `wontfix`, `duplicate`, `invalid`), implements fixes on dedicated branches (`git worktree` when needed), runs tests, reviews diffs, and opens PRs.
- **Cross-Repo Dependency Tracking (`related=`):** Reads merged PRs in a linked repository (read-only) to unlock previously blocked issues or propose/create verified follow-up issues.
- **Audit & Resume Modes:** Supports read-only `mode=audit` planning and `mode=resume` after dependency PRs merge.
- **Safety Boundaries:** Never merges or approves PRs, never deploys, never force-pushes, never writes to `related=` repositories, and never prints or commits secrets.

## Bundled Skills

| Skill | Activation | Purpose |
|---|---|---|
| `pragmatic-development` | Preloaded on `senior-developer` | Ensures the smallest complete, well-tested solution matching existing conventions. |
| `pre-pr-review` | Preloaded on `senior-developer` | Runs an independent diff & caller review before every PR; Critical/High findings block opening the PR. |
| `run-issues` | Manual (`/senior-developer:run-issues`) | Orchestrates full GitHub issue triage, conflict detection, implementation, review, and PR creation via `senior-developer`. |
| `verification-before-completion` | On-demand (`/senior-developer:verification-before-completion`) | Enforces fresh verification output before claiming any fix, test, or task is passing. |

## Installation

Add the marketplace (once) and install the plugin:

```text
/plugin marketplace add Meriemchm/claude-agents
/plugin install senior-developer@meriemchm
```

### Scopes

```bash
# User scope (default, all repositories)
claude plugin install senior-developer@meriemchm --scope user

# Project scope (shared via .claude/settings.json)
claude plugin install senior-developer@meriemchm --scope project

# Local scope (personal to current repo via .claude/settings.local.json)
claude plugin install senior-developer@meriemchm --scope local
```

## Usage

### Run the GitHub issues workflow

```text
/senior-developer:run-issues repo=OWNER/REPO mode=audit
/senior-developer:run-issues repo=OWNER/REPO limit=1
/senior-developer:run-issues repo=OWNER/FRONTEND-REPO related=OWNER/BACKEND-REPO mode=resume
```

### Start a full interactive session

```bash
claude --agent senior-developer:senior-developer
```

### Delegate in an existing session

```text
Use the senior-developer agent to fix issue #42 and open a PR.
```

### Invoke other bundled skills

```text
/senior-developer:pre-pr-review origin/main
/senior-developer:pragmatic-development
```

### Updating

```text
/plugin marketplace update meriemchm
/plugin update senior-developer@meriemchm
```

See [help.md](./help.md) for parameter details, label rules, and PowerShell helpers.
