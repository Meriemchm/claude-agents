# senior-front-developer

Claude Code plugin providing the **`senior-front-developer`** agent (Senior Frontend Developer, Frontend Architect, and UI/UX Engineer) and its bundled frontend/engineering skills.

## Capabilities

- **New Project Discovery:** Structured multi-round discovery (product, stack, design system, localization/RTL/SEO/extras) producing an approval-gated specification before scaffolding.
- **Next.js / React / TypeScript / Tailwind CSS Architecture:** Feature modules, `ui/` / `layout/` / `shared/` component boundaries, Server/Client component separation, Tailwind v3/v4 token systems, and WCAG 2.1 AA accessibility.
- **Existing Codebases:** Inspects the project's actual stack, tokens, and conventions first, reusing existing primitives without unnecessary abstractions.
- **Backend Dependency Handoff:** When a linked backend repository is assigned, verifies gaps read-only and creates `need backend` GitHub issues in the backend repository via `gh` without touching backend code.
- **Safety & Verification:** Never merges, deploys, force-pushes, or commits secrets; validates with lint, typecheck, tests, build, and Playwright browser checks when available.

## Bundled Skills

| Skill | Activation | Purpose |
|---|---|---|
| `pragmatic-development` | Preloaded on `senior-front-developer` | Keeps implementations simple, scoped, and aligned with existing repo conventions. |
| `design-system` | On-demand (`/senior-front-developer:design-system`) | Audit tokens/components for consistency, document patterns, or extend a design system. |
| `design-critique` | On-demand (`/senior-front-developer:design-critique`) | Structured feedback on usability, hierarchy, and visual consistency. |
| `accessibility-review` | On-demand (`/senior-front-developer:accessibility-review`) | WCAG 2.1 AA accessibility audit (contrast, keyboard nav, semantics, screen readers). |
| `pre-pr-review` | On-demand (`/senior-front-developer:pre-pr-review`) | Independent branch/diff review classifying findings as Critical, High, Medium, or Low. |
| `verification-before-completion` | On-demand (`/senior-front-developer:verification-before-completion`) | Requires fresh verification command output before claiming work is complete or passing. |

## Installation

Add the marketplace (once) and install the plugin:

```text
/plugin marketplace add Meriemchm/claude-agents
/plugin install senior-front-developer@meriemchm
```

### Scopes

```bash
# User scope (default, all repositories)
claude plugin install senior-front-developer@meriemchm --scope user

# Project scope (shared via .claude/settings.json)
claude plugin install senior-front-developer@meriemchm --scope project

# Local scope (personal to current repo via .claude/settings.local.json)
claude plugin install senior-front-developer@meriemchm --scope local
```

## Usage

### Start a full interactive session (recommended for new projects)

```bash
claude --agent senior-front-developer:senior-front-developer
```

### Delegate in an existing session

```text
Use the senior-front-developer agent to audit the design system and propose token fixes.
```

### Invoke a bundled skill directly

```text
/senior-front-developer:design-system audit
/senior-front-developer:accessibility-review src/app/dashboard/page.tsx
/senior-front-developer:pre-pr-review origin/main
```

### Updating

```text
/plugin marketplace update meriemchm
/plugin update senior-front-developer@meriemchm
```

See [help.md](./help.md) for additional workflow examples and local memory conventions.
