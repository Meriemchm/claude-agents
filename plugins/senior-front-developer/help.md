# senior-front-developer: quick help

Senior Frontend Developer / Frontend Architect / UI-UX Engineer for Next.js, React, TypeScript and Tailwind CSS.
Agent definition: `~/.claude/agents/senior-front-developer/senior-front-developer.md`

## 1. New project: run it as the main agent (recommended)
Discovery needs a conversation, so start the agent directly from the frontend repository folder:

```powershell
cd "C:\path\to\my-frontend-repo"
claude --agent senior-front-developer
```

First message example:

```text
New project: an admin dashboard for an e-commerce store.
Users: store owners and staff. Main features: products, orders, customers, analytics.
Backend repository: OWNER/backend-repo
References: <links or screenshots>
```

What happens:
1. It inspects the repository and Git status.
2. Discovery in short rounds: product, stack, design system, then extras (i18n/RTL, SEO, roles...) only if relevant.
3. It presents a 10-point project specification and **waits for your approval**.
4. It scaffolds and builds incrementally, validating each stage (lint, types, build, browser check).
5. It saves decisions in the repository (`docs/`) and in its memory.

## 2. One-off tasks: from a normal session
Open a session (desktop app or `claude`) in the frontend repository, then ask:

```text
Use the senior-front-developer agent to improve the responsiveness of the products page.
```

or mention it directly:

```text
@senior-front-developer create the product edit form with validation
@senior-front-developer audit the design system and propose fixes
@senior-front-developer integrate the orders API. Backend: OWNER/backend-repo
```

No discovery round for existing projects: it reads the project memory and the code, then works.
Limitation: launched this way it cannot ask you questions mid-run. If it needs information, it stops and returns its questions with recommendations; answer them and ask it to continue.

## 3. Backend repository and `need backend` issues
- Assign the backend once per project: `Backend repository: OWNER/REPO`. It is saved in the project memory.
- When an endpoint or field is missing, it verifies it in the backend code (read-only) and opens an issue labeled `need backend` **in the backend repository**, then continues the frontend work that does not depend on it.
- No backend assigned and one is needed: it asks you which repository.
- It never edits backend code, branches or PRs.

## 4. Skills
- Installed Skills (`react-best-practices`, `frontend-design`, `design-system`, `accessibility-review`...) are loaded automatically when needed.
- New Skills: it checks for a real gap, inspects the Skill, explains why it helps, and **asks your approval before installing**. Recorded in `memory/skills-registry.md`.

## 5. Useful phrases
| You want | Say |
|---|---|
| Continue a defined project | `Continue the project. Next milestone: <...>` |
| Change a design decision | `Update the design system: primary color <...>` (it updates tokens, docs and memory) |
| Commit / open a PR | `Commit this on a branch and open a PR` (never done unless asked; it never merges) |
| Review before PR | `Run a pre-PR review of the current changes` |
| See what it remembers | Open `memory/repositories/<repo-name>.md` |

## 6. It never does this without you
Merge, deploy, force-push, delete branches, overwrite uncommitted changes, install third-party Skills, choose a new project's design or stack alone, commit or open a PR unasked.

## 7. Files
```
~/.claude/agents/senior-front-developer/
├── senior-front-developer.md        agent definition
├── help.md                          this file
└── memory/
    ├── README.md                    memory rules
    ├── global-preferences.md        your cross-project preferences
    ├── engineering-decisions.md     reusable engineering lessons
    ├── design-system-decisions.md   recurring visual preferences (no project tokens)
    ├── skills-registry.md           installed / evaluated Skills
    └── repositories/<repo>.md       one file per project
```
You can edit any memory file by hand. Never add YAML frontmatter (`---`) to files in this folder: Claude Code would try to load them as agents.
