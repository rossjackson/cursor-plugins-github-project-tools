# App Coder

A Cursor plugin that implements GitHub tickets and feature work using specialized **backend-coder** and **frontend-coder** agents. It consumes the `app-coder` metadata block from tickets created by [github-ticket-generator](../github-ticket-generator/), or implements ad-hoc features from natural language.

## What it does

1. **Resolve work** — reads a GitHub issue (via `app-coder` metadata block), issue URL, or conversation context.
2. **Route** — selects frontend-coder, backend-coder, or both based on labels and ticket area.
3. **Implement** — writes TypeScript code following strict clean-code, ESLint, and file-structure conventions.
4. **Verify** — runs tests and lint when configured; maps results to acceptance criteria.

## Agents

| Agent | Use when |
|-------|----------|
| **frontend-coder** | UI work, Material UI components, Emotion/CSS styling |
| **backend-coder** | Express routes, services, middleware, API logic |

## Coding standards (summary)

- Uncle Bob clean code: small functions, meaningful names, single responsibility
- Arrow functions for all functions and callbacks
- ESLint `eslint:recommended` alignment; cyclomatic complexity **≤ 6**
- No barrel files (`index.ts` re-exports)
- One primary export per implementation file; helpers in `*.helpers.ts`
- Unit tests co-located with every source file

### Frontend component layout

Each component lives in its own folder:

```
userProfile/
├── UserProfile.tsx              # PascalCase; single export: UserProfile
├── userProfile.styles.ts        # @emotion/css only; never sx prop
├── userProfile.helpers.ts
├── userProfile.test.tsx
├── userProfile.styles.test.ts
└── userProfile.helpers.test.ts
```

Subcomponents get their own folder with the same structure. No barrel files.

### Backend Express layout

```
src/routes/getUserRoute/
├── getUserRoute.ts
├── getUserRoute.helpers.ts
└── getUserRoute.test.ts
src/services/userService/
├── userService.ts
├── userService.helpers.ts
└── userService.test.ts
```

Routes stay thin; business logic lives in services.

## Prerequisites

### GitHub Personal Access Token (for ticket handoff)

Required when implementing from GitHub issues:

```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_your_token_here"
```

Token needs `repo` scope. Add to your shell profile so Cursor inherits it on launch.

### GitHub MCP server

This plugin bundles the official GitHub MCP server. On first use, approve the `github` server in **Cursor Settings → MCP**.

## Installation

Install via the parent marketplace ([../../README.md](../../README.md)) or symlink for local development:

```bash
export MARKETPLACE="$HOME/repos/cursor-plugins-github-project-tools"
mkdir -p ~/.cursor/plugins/local

ln -sf "$MARKETPLACE/plugins/app-coder" ~/.cursor/plugins/local/app-coder
```

Restart Cursor or run **Developer: Reload Window**, then install `app-coder` from the **github-project-tools** marketplace.

## Configuration (optional)

Add to the **consuming workspace** (the repo where code is written):

**`.cursor/app-coder.config.json`**

```json
{
  "frontendPath": "src/frontend",
  "backendPath": "src/backend",
  "testCommand": "npm test",
  "lintCommand": "npm run lint",
  "defaultBranchPrefix": "feat/"
}
```

| Field | Description |
|-------|-------------|
| `frontendPath` | Root path for React/MUI components (default: infer from workspace) |
| `backendPath` | Root path for Express modules (default: infer from workspace) |
| `testCommand` | Command to run unit tests after implementation |
| `lintCommand` | Command to run ESLint after implementation |
| `defaultBranchPrefix` | Prefix for suggested branch names from ticket `branchHint` |

If you use github-ticket-generator, **`.cursor/github-ticket.config.json`** is also read for default repo context.

## Usage

### Slash command

```
/app-coder
```

Alias: `/implement-ticket`

### Natural language

The skill auto-invokes when you describe implementation work, for example:

- "Implement ticket #42"
- "Build the user profile page from the GitHub issue"
- "I want to add rate limiting to the API endpoints"

### GitHub ticket handoff

Tickets from github-ticket-generator include an `app-coder` metadata block:

````markdown
```app-coder
{
  "targetRepo": "owner/repo",
  "issueNumber": 42,
  "type": "feature",
  "priority": "P2",
  "labels": ["enhancement", "frontend"],
  "branchHint": "feat/user-profile",
  "acceptanceCriteria": [
    "Criterion 1",
    "Criterion 2"
  ]
}
```
````

Provide the issue URL or number; the skill fetches the issue, parses the block, and implements against acceptance criteria.

### Agent routing

| Labels / area | Agent |
|---------------|-------|
| `frontend`, `ui`, `[ui]` | frontend-coder |
| `backend`, `api`, `[api]` | backend-coder |
| Both or full-stack | Both agents in parallel |

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Skill not auto-invoking | Run `/app-coder` explicitly; confirm plugin is installed |
| Cannot fetch GitHub issue | Set `GITHUB_PERSONAL_ACCESS_TOKEN`; enable GitHub MCP |
| Rules not applied | Confirm app-coder plugin rules are enabled in Cursor settings |
| Tests fail | Check `testCommand` in `.cursor/app-coder.config.json` |
| Complexity lint errors | Split functions or move logic to `*.helpers.ts` (max complexity 6) |

## Related plugins

- [github-ticket-generator](../github-ticket-generator/) — creates structured tickets with `app-coder` handoff metadata
