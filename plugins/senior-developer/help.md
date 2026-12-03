# Senior Developer: help

A global agent for all your repositories. It analyzes, prioritizes, implements, tests, reviews and opens Pull Requests. **It never merges, approves or deploys.** You review and merge every PR.

---

## 1. `/run-issues`: process GitHub issues

Run it in a session opened in the repository folder.

| Parameter | Values | Default |
|---|---|---|
| `repo=` | `OWNER/REPO` (**required**) | none |
| `only=` | work **only** on issues with at least one of these labels | all issues |
| `ignore=` | comma-separated labels, in addition to the defaults | see below |
| `limit=` | maximum number of issues to implement | no limit |
| `priority=` | `high`, `critical`… | all |
| `mode=` | `normal`, `audit`, `resume` | `normal` |
| `related=` | `OWNER/REPO` of a linked repository, **read-only** | none |
| `create-issues=` | `propose` or `yes` (only with `related=`) | `propose` |

### Modes
- **normal**: analyze, then implement, test, review and open one PR per issue.
- **audit**: read-only. Writes a prioritized plan to `output/audits/`. Creates no branches, commits, PRs or issues.
- **resume**: picks up blocked issues once the PRs they depend on are **actually merged**.

### Labels ignored by default
`duplicate`, `invalid`, `wontfix`, `do not touch claude`, `in progress`

- **Variants matched:** case, hyphens and underscores (`do-not-touch-claude`, `In-Progress`…).
- **Untouchable issues:** ignored issues are never worked on. The agent **reads** them to detect conflicts.
- **Blocked by conflict:** an eligible issue that touches the same files or endpoints, contradicts an untouchable issue, depends on it or duplicates it is **blocked**, not implemented.
- **`blocked`, `on-hold`, `needs-information`:** never worked on; always listed in the report with their reason.
- **`backend`:** interpreted by repository type. Excluded in a frontend repo, in scope in a backend repo.

### Examples
```
/run-issues repo=SignatureDEV31/e-commerce-dashboard-front mode=audit
/run-issues repo=SignatureDEV31/e-commerce-dashboard-front limit=1
/run-issues repo=SignatureDEV31/e-commerce-dashboard-front ignore=backend limit=5
/run-issues repo=SignatureDEV31/yas-home-backend priority=high
/run-issues repo=SignatureDEV31/e-commerce-dashboard-front mode=resume
/run-issues repo=SignatureDEV31/e-commerce-dashboard-front only=bug limit=3
/run-issues repo=SignatureDEV31/e-commerce-dashboard-front only=ui,"good first issue" mode=audit
```

### Working only on chosen labels (`only=`)
- **Match rule:** an issue is in scope if it has **at least one** of the listed labels.
- **Exclusions still win:** `only` never overrides them. An issue with `only=bug` that also has `do not touch claude`, `in progress`, `wontfix`, a blocked label or an `ignore` label is still excluded.
- **Unknown labels:** if none of the labels exists in the repo, the run stops and lists the repo's labels.
- **Out-of-scope issues** are just counted in the report.

### Follow-up issues from another repository
```
/run-issues repo=SignatureDEV31/e-commerce-dashboard-front related=SignatureDEV31/yas-home-backend mode=audit
/run-issues repo=SignatureDEV31/e-commerce-dashboard-front related=SignatureDEV31/yas-home-backend create-issues=yes
```
- **What it reads:** **merged** PRs in the related repository; it never writes there.
- **Before proposing:** it verifies the need in the target repository's code and searches **all** issues for duplicates and conflicts.
- **`propose`:** lists the issues in the report. **`yes`:** creates at most 10 issues, in `repo=` only.
- **No immediate implementation:** it never implements an issue it created in the same run.

### Finishing backend-dependent issues
With `related=<backend repo>`, issues blocked by the `backend` rule are re-checked:
- **Unlocked** when the backend PR is **merged** and the endpoint or contract is verified on the backend's default branch. They're then implemented against the real contract (no mocks), and the PR cites the backend PR.
- **Still blocked** when the backend PR is open, partial or unclear. The report says what's missing.
- **Not unlocked if you excluded `backend` yourself** with `ignore=backend`.
- The agent doesn't remove the `backend` label; it tells you when you can.

```
/run-issues repo=SignatureDEV31/e-commerce-dashboard-front related=SignatureDEV31/yas-home-backend mode=audit
/run-issues repo=SignatureDEV31/e-commerce-dashboard-front related=SignatureDEV31/yas-home-backend limit=3
```

---

## 2. Call the agent in natural language
In any session:
- "Use the senior-developer agent to inspect this repository, read-only."
- "Use the senior-developer agent to fix issue #42 and open a PR."
- "Use the senior-developer agent to run a technical debt audit."

Or mention `@senior-developer`.

## 3. Full session as the agent (terminal)
```powershell
claude --agent senior-developer
```
The whole session follows the agent's instructions instead of Claude Code's default prompt.

## 4. Skills
- **`/pre-pr-review [base]`**: independent review (Critical, High, Medium, Low). Example: `/pre-pr-review origin/main`.
- **`/pragmatic-development`**: "simple, no overengineering" rules. Always active in the agent.
- **`/code-review`**: Claude Code's built-in review (`/code-review ultra` for the cloud review).
- **Automatic installs:** the agent can install other Skills when it needs them, only from trusted sources, after inspection, and never twice. Each install is recorded in `memory/skills-registry.md`.

---

## 5. Agent folders
All under `%USERPROFILE%\.claude\agents\senior-developer\`:

| Folder | Contents |
|---|---|
| `input/` | Documents you provide (specs, mockups, constraints). Reference them in your request. |
| `output/reports/` | `/run-issues` reports (normal and resume) |
| `output/audits/` | Audits (audit mode, tech debt, security…) |
| `output/summaries/` | Session summaries |
| `memory/` | Knowledge base: global preferences, decisions, `skills-registry.md` |
| `memory/repositories/` | One file per repository (stack, commands, conventions, Skills) |

The agent's native memory, managed by Claude Code, is in `%USERPROFILE%\.claude\agent-memory\senior-developer\`.

## 6. Useful PowerShell commands

Check the GitHub login:
```powershell
gh auth status
```
Create the `agent-proposed` label once per repository:
```powershell
gh label create agent-proposed -R OWNER/REPO
```
Open the reports:
```powershell
explorer "$env:USERPROFILE\.claude\agents\senior-developer\output"
```
Open the memory:
```powershell
explorer "$env:USERPROFILE\.claude\agents\senior-developer\memory"
```

---

## 7. What the agent never does
- Merge or approve a PR, or deploy.
- Force-push or delete remote branches.
- Touch your uncommitted changes (it uses a separate worktree).
- Push directly to `main` or a protected branch.
- Write to any repository other than the one in `repo=`.
- Expose or store secrets.
- Install MCP servers, hooks or global tools without asking.

## 8. Suggested first run
1. Open a new session in the repository folder.
2. Run `/run-issues repo=OWNER/REPO mode=audit` and read the report.
3. Run `/run-issues repo=OWNER/REPO limit=1`, then review the PR on GitHub.
4. Increase `limit` once you trust the results.

## 9. Language
Chat with the agent in any language (French is fine). Everything it produces is written in English: code, comments, files, commits, branches, issues, PRs, reports and memory.
