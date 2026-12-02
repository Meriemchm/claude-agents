# claude-agents

A distributable [Claude Code](https://code.claude.com/) plugin marketplace (`meriemchm`) packaging two independent engineering plugins — **`senior-front-developer`** and **`senior-developer`** — along with their bundled skills.

## Available Plugins

| Plugin | Agent | Description | Bundled Skills |
|---|---|---|---|
| [`senior-front-developer`](./plugins/senior-front-developer/README.md) | `senior-front-developer` | Senior Frontend Developer, Frontend Architect, and UI/UX Engineer for Next.js, React, TypeScript, and Tailwind CSS (new-project discovery, design systems, components, accessibility, responsive UI, and `need backend` issue handoff). | `pragmatic-development` *(preloaded)*, `design-system`, `design-critique`, `accessibility-review`, `pre-pr-review`, `verification-before-completion` |
| [`senior-developer`](./plugins/senior-developer/README.md) | `senior-developer` | Autonomous engineering partner for any stack (frontend, backend, mobile, full-stack) with end-to-end GitHub issue execution, conflict detection, worktree isolation, code review, and PR creation. | `pragmatic-development` *(preloaded)*, `pre-pr-review` *(preloaded)*, `run-issues`, `verification-before-completion` |

Both plugins are independently installable.

---

## Installation

### 1. Add the Marketplace

Inside a Claude Code session:

```text
/plugin marketplace add Meriemchm/claude-agents
```

Or from your terminal:

```bash
claude plugin marketplace add Meriemchm/claude-agents
```

### 2. Install One or Both Plugins

Inside Claude Code:

```text
/plugin install senior-front-developer@meriemchm
/plugin install senior-developer@meriemchm
```

Or from your terminal:

```bash
claude plugin install senior-front-developer@meriemchm
claude plugin install senior-developer@meriemchm
```

### Installation Scopes

Claude Code supports three plugin installation scopes:

| Scope | Where it applies | Terminal example |
|---|---|---|
| `user` *(default)* | Available across all your projects (`~/.claude/settings.json`) | `claude plugin install senior-front-developer@meriemchm --scope user` |
| `project` | Shared with your team via `.claude/settings.json` in the repo | `claude plugin install senior-front-developer@meriemchm --scope project` |
| `local` | Personal to you for the current repo only (`.claude/settings.local.json`, gitignored) | `claude plugin install senior-front-developer@meriemchm --scope local` |

In interactive `/plugin install`, you can also choose the scope when prompted, or pass `--scope <user|project|local>` directly.

---

## Invoking the Agents

### Full Interactive Session (Terminal)

Start Claude Code with an agent as the primary system persona (recommended for multi-turn discovery with `senior-front-developer`):

```bash
claude --agent senior-front-developer:senior-front-developer
# or
claude --agent senior-developer:senior-developer
```

### Delegating in Any Session

Mention the agent by name or ask Claude Code to use it:

```text
Use the senior-front-developer agent to design and build the settings page.
```

```text
Use the senior-developer agent to audit this repository, read-only.
```

Or invoke `/senior-developer:run-issues` directly to trigger `senior-developer` on GitHub issues:

```text
/senior-developer:run-issues repo=OWNER/REPO mode=audit
```

---

## Using Bundled Skills

Preloaded skills (`pragmatic-development` on both agents, plus `pre-pr-review` on `senior-developer`) are automatically active whenever the agent runs.

You can also invoke any bundled skill manually using its plugin-namespaced slash command:

**`senior-front-developer` skills:**
- `/senior-front-developer:pragmatic-development`
- `/senior-front-developer:design-system [audit | document | extend] <component or system>`
- `/senior-front-developer:design-critique <Figma URL, screenshot, or description>`
- `/senior-front-developer:accessibility-review <Figma URL, URL, or description>`
- `/senior-front-developer:pre-pr-review [base-branch or diff range]`
- `/senior-front-developer:verification-before-completion`

**`senior-developer` skills:**
- `/senior-developer:run-issues repo=OWNER/REPO [ignore=...] [limit=N] [priority=high|critical] [mode=normal|audit|resume] [related=OWNER/REPO] [create-issues=propose|yes]`
- `/senior-developer:pragmatic-development`
- `/senior-developer:pre-pr-review [base-branch or diff range]`
- `/senior-developer:verification-before-completion`

---

## Updating Installed Plugins

Refresh the marketplace catalog and update installed plugins inside Claude Code:

```text
/plugin marketplace update meriemchm
/plugin update senior-front-developer@meriemchm
/plugin update senior-developer@meriemchm
```

Or from your terminal:

```bash
claude plugin marketplace update meriemchm
claude plugin update senior-front-developer@meriemchm
claude plugin update senior-developer@meriemchm
```

Restart your Claude Code session after updating so the new plugin version takes effect.

---

## Repository Structure

```text
claude-agents/
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   ├── senior-front-developer/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json
│   │   ├── agents/
│   │   │   └── senior-front-developer.md
│   │   ├── skills/
│   │   │   ├── accessibility-review/
│   │   │   ├── design-critique/
│   │   │   ├── design-system/
│   │   │   ├── pragmatic-development/
│   │   │   ├── pre-pr-review/
│   │   │   └── verification-before-completion/
│   │   ├── help.md
│   │   └── README.md
│   └── senior-developer/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── agents/
│       │   └── senior-developer.md
│       ├── skills/
│       │   ├── pragmatic-development/
│       │   ├── pre-pr-review/
│       │   ├── run-issues/
│       │   └── verification-before-completion/
│       ├── help.md
│       └── README.md
├── LICENSE
└── README.md
```

## License

[MIT](./LICENSE)
