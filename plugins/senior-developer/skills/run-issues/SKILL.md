---
name: run-issues
description: Process the open GitHub issues of one repository end to end. Verify the repo, filter and prioritize issues, check them for conflicts with issues it must not touch, implement eligible ones on dedicated branches, validate, review, and open one Pull Request per issue. Can propose or create follow-up issues from work merged in a related repository. Also supports read-only audit and resume of blocked work. Manual use only.
argument-hint: "repo=OWNER/REPO [only=label1,label2] [ignore=label1,label2] [limit=N] [priority=high|critical] [mode=normal|audit|resume] [related=OWNER/REPO] [create-issues=propose|yes]"
disable-model-invocation: true
context: fork
agent: senior-developer
background: false
---

# /run-issues

Arguments received: `$ARGUMENTS`

## 0. Parse parameters
Parse `key=value` pairs from the arguments:
- `repo` (**required**, `OWNER/REPO`). If it's missing or malformed, stop and report the expected usage.
- `only`: optional comma-separated labels. When set, work **only** on issues that carry at least one of these labels; every other issue is out of scope for this run. Use quotes for labels with spaces: `only="good first issue",ui`.
- `ignore`: comma-separated labels to exclude, in addition to the defaults.
- `limit`: maximum number of issues to **implement** in this run (default: no limit, but stay realistic and report the remainder).
- `priority`: only process issues matching this priority (for example `high` or `critical`). Match labels like `priority:high`, `P1`, `high-priority`, `critical`; report how you mapped it.
- `mode`: `normal` (default), `audit` or `resume`.
- `related`: optional `OWNER/REPO` of a linked repository (for example, the backend of this frontend). It is **read-only**: never create branches, issues, comments, labels or PRs there. Verify access with `gh repo view`. It must be a different repository from `repo`.
- `create-issues`: `propose` (default) or `yes`. Only meaningful together with `related` (step 6b). In `audit` mode it is always `propose`.

Echo the parsed parameters at the start of the report. Unknown keys: report them and ignore them.

## 1. Repository verification
- `gh auth status` and `gh repo view <repo> --json nameWithOwner,defaultBranchRef,isArchived,viewerPermission`. If you lack access, or the repo is archived, stop and report.
- Locate the local clone by matching the remote URL. **If there is none, stop and ask the user whether and where to clone it.** In `audit` mode you may continue with GitHub data only and say so.
- `git fetch origin` (read-only on the working tree), `git status`, and `git branch -a`. Detect uncommitted changes and **preserve them**: never reset, discard, stash or overwrite them. If the working tree is dirty, do implementation work in separate `git worktree`s based on `origin/<default-branch>`.
- Identify the stack, project instructions (`CLAUDE.md`, `.claude/`, CONTRIBUTING), and the test/lint/typecheck/build commands.
- Skills: load the Skills listed in the repository's memory file, plus any installed Skills relevant to the stack. If a real gap remains, follow the agent's Skills policy (check, then trusted source, then inspect, then install globally, then record). In `audit` mode, don't install anything; only recommend.
- Memory: read `~/.claude/agents/senior-developer/memory/repositories/<repo-name>.md` if it exists. Create or update it with verified, dated facts after inspecting the repository (see `memory/README.md`). Check `~/.claude/agents/senior-developer/input/` for files about this repository.

## 2. Retrieve issues and existing work
- `gh issue list -R <repo> --state open --limit 200 --json number,title,labels,body,comments,createdAt,updatedAt,assignees,url`
- `gh pr list -R <repo> --state all --limit 100 --json number,title,state,mergedAt,headRefName,body,url,closingIssuesReferences`
- `gh label list -R <repo> --limit 200`, the remote branches, and recent commits on the default branch.
- For each candidate, read the full body, acceptance criteria and comments. Never judge an issue by its title or labels alone.

## 3. Label filtering
- **`only` filter (applied first, when set):**
  - Keep only issues that carry at least one `only` label. Matching works like the exclusions below: case-insensitive, with spaces, hyphens, underscores and colons treated as equivalent.
  - If **none** of the `only` labels exists in the repo, stop and report the repo's labels (`gh label list`). Don't guess a replacement. If only some exist, continue with those and report the missing ones.
  - `only` narrows the scope; it **never overrides an exclusion**. An issue that has an `only` label but also an excluded label (`ignore`, the defaults, `do not touch claude`, `in progress`) stays excluded. The `backend` rule and blocked labels still apply too; use `related=` to unlock backend-dependent issues (step 3c).
  - If a label appears in both `only` and `ignore`, stop and report the contradiction.
  - Issues without an `only` label aren't untouchable; they're out of scope for this run. List them only as a count under **Skipped** ("N issues outside `only=`"), not one by one. They're still considered for the conflict check in step 3b if they have an open PR or branch, or carry `in progress`.
  - `priority` and `limit` apply after `only`.
- **Default exclusions:** `duplicate`, `invalid`, `wontfix`, `do not touch claude` and `in progress`. Add every label from `ignore`.
- **Label matching:** compare case-insensitively, treating spaces, hyphens, underscores and colons as equivalent. So `do-not-touch-claude`, `Do Not Touch Claude` and `do_not_touch_claude` all match `do not touch claude`, and `In-Progress` or `in_progress` match `in progress`. `won't fix` matches `wontfix`. Apply a default only if a matching label exists in the repo, and report which repo labels you matched.
- **`in progress`** means another session or person is already working on the issue. Never implement it, branch for it, or comment on it.
- **`blocked`, `on-hold` and `needs-information`:** do not implement these, and never drop them silently. List each one under **Blocked** with its reason.
- **Untouchable set:** every issue excluded in this step is **untouchable**, including issues excluded by the `backend` rule below, unless step 3c unlocks them. You still read untouchable issues for step 3b; you never work on them.
- **`backend` label: interpret it by repository type** (decide the type from the code, not the name):
  - Frontend-only repo: exclude backend-dependent issues by default and report them as backend-dependent.
  - Backend-only repo: backend issues are in scope. Do not exclude them.
  - Full-stack repo: inspect the real scope; implement it if the work lives in this repo.
  - Mobile repo: exclude it unless the mobile part can be completed independently, without fake data.
  - Never exclude `backend` globally without understanding the repo. Note: a `backend` label passed explicitly in `ignore` is always honored.

## 3c. Backend-dependent issues unlocked by the related repository (only when `related` is set)
Backend-dependent issues stay blocked only while the backend work is missing. When `related` points to the backend, re-check them.

**Candidates:**
- issues excluded by the `backend` rule above;
- issues classified Backend-dependent;
- issues previously blocked by a backend PR (from the repository memory file or a previous report).

**Never candidates:**
- issues excluded because the user passed `backend` explicitly in `ignore`;
- issues that also carry another excluded label (`do not touch claude`, `in progress`, `wontfix`, etc.).

For each candidate:
1. **Pin down the exact backend need:** endpoint (method and path), request and response fields, auth/roles, errors. Use the issue, its comments, and this repo's code.
2. **Find the backend work in `related`, read-only.** Look for merged PRs (`gh pr list -R <related> --state merged --search "<keywords>" --json number,title,mergedAt,url,files`) and linked issues. Only a PR with a non-null `mergedAt` counts. Open, draft or closed-unmerged PRs don't.
3. **Verify the contract on the backend's default branch,** not only in the PR description. Read the controller/route, DTOs or schemas, guards and response shape (`gh api repos/<related>/contents/<path>?ref=<default>`, or the merged PR diff, after confirming the files still exist on the default branch). Check for an OpenAPI/Swagger spec if the repo has one.
4. **Decide:**
   - **Fully available** (endpoint exists and the contract covers what the issue needs): the issue is **unlocked**. Classify it "Unlocked by <related PR URL>", then send it through step 3b (conflict check) and normal prioritization like any eligible issue.
   - **Partially available, or only in an open PR:** keep it **Blocked**, with the backend PR URL and exactly what is missing.
   - **Contract unclear or different from what the issue expects:** keep it **Blocked** as Ambiguous and describe the mismatch. Never guess the contract.
5. **When implementing an unlocked issue:**
   - Use the real verified contract. No mocks, placeholder data or fallbacks for missing fields.
   - In the PR body, add `Backend dependency: <related PR URL> (merged <date>)` under **Implementation**.
6. **Labels:** don't change labels on the issue. Under **Next actions**, list `#N: backend dependency satisfied by <PR URL>; you can remove the backend label`.

In `audit` mode, only report which issues would be unlocked and why. In `resume` mode, apply this step to every backend-blocked issue, even without new merges since the last check.

## 3b. Conflict check against untouchable issues
Before classifying, compare every remaining (eligible) issue with every untouchable issue. Read each untouchable issue's body and comments. For `in progress` issues and any untouchable issue with an open PR or branch, also inspect the files that PR or branch changes (`gh pr diff`, or `git diff origin/<default>...origin/<branch> --stat`).

An eligible issue **conflicts** with an untouchable issue when any of these is true:
- **Same code:** it would change files, components, modules, endpoints, DB tables or migrations that the untouchable issue (or its in-progress PR or branch) is changing or is clearly about to change.
- **Contradiction:** it requires behavior that contradicts the untouchable issue (for example, one issue removes a field the other extends).
- **Dependency:** it can't be completed correctly without the untouchable issue's work, or doing it would make that work harder or invalid.
- **Duplicate:** it is essentially the same work (for example, an issue that duplicates one marked `wontfix` or `do not touch claude`).

Outcome:
- **Conflict found:** don't implement the eligible issue. Report it under **Blocked** as "Conflicts with untouchable issue #M (<label>)", with the concrete reason (files, endpoint or behavior) and the required action, for example "finish or release #M first" or "decide which issue wins".
- **Only the same general area,** with no overlapping files and no contradiction: you may implement it, but list it under **Alerts** with the untouchable issue number.
- **Unsure:** treat it as a conflict and block it. Never guess in favor of touching shared code.

## 4. Classify
Tag each remaining issue as one or more of: Independent, Related, Dependent, Conflicting, Backend-dependent, Ambiguous, Already being implemented (open PR or branch exists), Blocked by an existing PR, Blocked by untouchable issue (step 3b). Detect duplicates and existing work before creating any branch.

## 5. Prioritize
Order: critical bugs, then high-impact bugs, security issues, broken core functionality, high-priority features, normal features, and finally refactoring and tech debt. Weigh dependencies and effort. Never schedule simultaneous issues that modify the same critical files. Apply `priority`, then `limit`.

## 6. Modes
- **audit**: read-only. Run steps 1–5 (including 3b, and 6b in `propose` form if `related` is set), then output a prioritized execution plan (order, classification, dependencies, suspected duplicates, risks, estimated effort, and the files likely affected). **Do not** create branches, modify files, commit, push or open PRs. The only writes allowed are the audit report in `~/.claude/agents/senior-developer/output/audits/<repo-name>-<YYYY-MM-DD>-audit.md` and that repository's memory file.
- **resume**: find previously blocked issues (from memory, issue comments, open PRs and your branches). For each dependency PR, verify the merge on GitHub (`mergedAt` is non-null). **A closed PR is not a merged PR.** Then `git fetch`, fast-forward the base (`git merge --ff-only`, and stop if that fails), reassess the affected branches, rebase or recreate them without force-pushing, resolve conflicts carefully while preserving all work, re-validate, and open or update PRs. Issues that are still blocked stay blocked, with the current reason.
- **normal**: steps 1–5, then 6b if `related` is set, then implement the eligible issues as in steps 7–11.

## 6b. Follow-up issues from a related repository (only when `related` is set)
1. **Find completed work** in `related`, read-only. Look at PRs that are **actually merged** (`gh pr list -R <related> --state merged --limit 50 --json number,title,mergedAt,body,url,files`) and issues closed as completed (`gh issue list -R <related> --state closed --json number,title,stateReason,closedAt,url`, keeping `stateReason == COMPLETED`). Start from the "Related repo last checked" date in this repository's memory file; if there's none, use the last 30 days. A closed PR that isn't merged doesn't count.
2. **Decide what this repo needs.** For each merged change, determine whether `repo` needs follow-up work, such as a new endpoint not yet consumed, a changed contract or renamed field, a removed field still used, new auth requirements, or new data to display. **Verify it in this repo's code** (search for the endpoint, field or type). Never propose work based on a title alone.
3. **Check before proposing.** For each candidate:
   - **Duplicates:** search all issues in `repo` (open, closed and untouchable: `gh issue list -R <repo> --state all --search "<keywords>"`) and open PRs. If the work already exists, drop the candidate and mention the existing issue.
   - **Conflicts:** run the step 3b checks against the untouchable issues. If there's a conflict, don't propose it as ready. Report it under **Alerts** with the untouchable issue number.
4. **Output.**
   - **`create-issues=propose`:** list each candidate under **Proposed issues** in the report, with its draft title and body. Create nothing.
   - **`create-issues=yes`:** create the issues **in `repo` only** with `gh issue create -R <repo> --title "<title>" --body-file <tmpfile>`, at most 10 per run (list the rest as proposals). If a label matching `agent-proposed` exists in `repo`, add it with `--label`. If it doesn't, don't create the label: put `Proposed by the senior-developer agent` at the top of the body, and add `gh label create agent-proposed -R <repo>` to **Next actions**. Never write anything to `related`. **Don't implement issues you created in the same run**; the user reviews them first.
5. **Issue body:**
   ```
   Proposed by the senior-developer agent

   ## Context
   <what changed in the related repo>
   Source: <related PR URL> (merged <date>)

   ## Needed in this repository
   ## Evidence   (files, endpoint or field references in this repo)
   ## Acceptance criteria
   ## Possible conflicts   (untouchable issues to keep in mind, or "None found")
   ```
6. **Remember the check.** Update "Related repo last checked: <related> <date>" in this repository's memory file.

## 7. Implementation (per issue)
1. Read the complete issue and work out the expected behavior. If it's ambiguous, don't guess: classify it as Ambiguous, report the open question, and move on.
2. Inspect the relevant code; identify the root cause or approach; check dependencies.
3. Create a branch from the up-to-date `origin/<default-branch>`, named `fix/` (bug), `feature/`, `refactor/`, `perf/` or `ui/` + `issue-<n>-<short-slug>` (lowercase, hyphenated, ≤ 50 characters). If that branch already exists, inspect it before doing anything else; never overwrite it.
4. Implement the smallest complete solution following `pragmatic-development`. Add or update tests.
5. Validate (step 9), and review the full diff against the base.

## 8. Parallel execution
At most **3** issues at once, and only when they are genuinely independent, touch no shared files, and their dependencies are understood. Each one gets its own git worktree (for example, delegate to a `senior-developer` subagent with worktree isolation and give it the issue, base branch and validation commands). Otherwise work sequentially. Never create artificial parallelism.

## 9. Validation
Run what the repo actually has: unit, integration, widget and e2e tests, lint, type checking, build, formatting, and security checks (for example `npm audit --omit=dev` or the stack's equivalent) where appropriate. Report each one as passed, failed (with the relevant output) or not run (with the reason). Never claim a check passed if it did not run. Never add fake API responses or frontend workarounds to hide missing backend functionality.

## 10. Independent review
Run the `pre-pr-review` Skill on the branch diff. Fix every **Critical** and **High** finding, re-validate, and review again. If a Critical/High finding can't be resolved, do not open the PR; report the issue as blocked.

## 11. Pull Request
One PR per issue, from its feature branch to the default branch: `git push -u origin <branch>` (never force), then `gh pr create -R <repo> --base <default> --head <branch>`. Title: `<type>: <concise summary> (#<n>)`. Body:

```
Closes #<n>            <- only if fully resolved; otherwise "Relates to #<n>" and explain what's missing

## Problem
## Root cause
## Implementation
## Tests performed
## Validation results   (tests / lint / typecheck / build: passed, failed or not run, and why)
## Screenshots          (UI changes, when useful)
## Known limitations
## Risks
```

Never merge, approve, enable auto-merge or request a deploy.

## 12. Final report
In `normal` and `resume` mode, write the report to `~/.claude/agents/senior-developer/output/reports/<repo-name>-<YYYY-MM-DD>-report.md`. If that file exists, add `-2`, `-3`, and so on; never overwrite. In `audit` mode, write it to `output/audits/` (step 6). Never write it into the application repository. Reports contain only facts from this run; never invent results. Then return a concise version in the conversation, including the report file path.

Use this structure (write "None" for empty sections):

```
Repository: OWNER/REPO   Mode: <mode>   Parameters: <parsed>

Completed:
- Issue #N: <title>
  - Summary
  - Branch
  - PR URL
  - Tests

Blocked:
- Issue #N: <title>
  - Reason
  - Dependency (PR/issue URL)
  - Required action

Skipped:
- Issue #N: <reason (label, duplicate, out of scope, limit reached, ...)>
- <N> issues outside `only=<labels>` (if `only` was set)

Conflict check (untouchable issues):
- Untouchable: #M <label>, ...
- Blocked because of them: #N -> #M <reason>
- Same area, implemented with caution: #N ~ #M

Related repository (if `related` set): <related>, checked since <date>
- Unlocked backend-dependent issues: <#N - backend PR URL - implemented / planned>
- Still waiting on the backend: <#N - backend PR URL or "no backend work found" - what's missing>
- Proposed issues: <title - source PR - evidence>
- Created issues: <#N URL - source PR>
- Dropped (duplicate/conflict): <reason>

Validation:
- Tests:
- Lint:
- Type checking:
- Build:

Skills:
- Loaded: <names>
- Installed this run: <name - source - reason>
- Recommended (not installed, needs your decision): <name - source - why - risk>

Alerts: (conflicts, security concerns, regressions, missing permissions)

Next actions:
- Actions that need the user's decision or intervention
```

Blocked-dependency entry example:

```
Issue #125 is blocked.
Reason: requires the endpoint introduced by PR #150.
PR: https://github.com/OWNER/REPO/pull/150
Action required: merge PR #150, then run /run-issues repo=OWNER/REPO mode=resume.
Other independent issues continued to be processed.
```
