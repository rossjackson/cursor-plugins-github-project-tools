# GitHub Ticket Generator

A Cursor plugin that guides you through **Plan mode** to gather requirements for a new ticket, then creates a **GitHub Issue** and adds it to a **GitHub Project (v2)** board. Tickets are structured for handoff to the future `app-coder` plugin.

## What it does

1. **Plan** — interactively gathers title, description, acceptance criteria, priority, labels, target repo, and target project.
2. **Review** — presents a structured ticket draft as a plan for your approval.
3. **Execute** — creates the GitHub Issue and adds it to your Project board with Status and Priority fields set.

## Prerequisites

### GitHub Personal Access Token

Create a [GitHub fine-grained or classic PAT](https://github.com/settings/tokens) with these scopes:

| Scope | Why |
|-------|-----|
| `repo` | Create issues in repositories |
| `project` | Add issues to GitHub Projects (v2) and set fields |

Set the token in your environment:

```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_your_token_here"
```

Add this to your shell profile (`~/.zshrc`, `~/.bashrc`) so Cursor inherits it on launch.

### GitHub MCP server

This plugin bundles the [official GitHub MCP server](https://github.com/github/github-mcp-server) (remote). On first use, Cursor will prompt you to approve the MCP server and its tools. Ensure the `github` server from this plugin is enabled in **Cursor Settings → MCP**.

## Installation

Install via the parent marketplace ([../README.md](../README.md)) or symlink for local development:

```bash
ln -s /path/to/cursor-plugins-github-project-tools/plugins/github-ticket-generator \
  ~/.cursor/plugins/local/github-ticket-generator
```

Restart Cursor or run **Developer: Reload Window**.

## Configuration (optional)

To avoid re-entering repo and project details on every run, add a config file to the **consuming workspace** (the repo where you run the skill):

**`.cursor/github-ticket.config.json`**

```json
{
  "owner": "my-org",
  "ownerType": "org",
  "projectNumber": 3,
  "defaultRepo": "my-org/my-app",
  "defaultLabels": ["enhancement"]
}
```

| Field | Description |
|-------|-------------|
| `owner` | GitHub username or organization login |
| `ownerType` | `"user"` for personal projects, `"org"` for organization projects |
| `projectNumber` | GitHub Project (v2) number (visible in the project URL) |
| `defaultRepo` | `owner/repo` where issues are created |
| `defaultLabels` | Labels applied to every ticket (optional) |

If this file is missing, the skill asks for repo and project details and can offer to create the config for you.

## Usage

### 1. Open the target workspace

Open the repository where you want to track the ticket (or any workspace — the skill will ask for the target repo if it cannot infer it).

### 2. Run the skill in Plan mode

Type in Cursor chat:

```
/create-github-ticket
```

Or switch to **Plan mode** and say:

> I want to create a ticket for [describe the work]

### 3. Answer the questions

The agent gathers:

- What you want built or fixed
- Acceptance criteria and test plan
- Target repository and GitHub Project
- Priority, labels, and type (feature / bug / chore / spike)

### 4. Review and approve

The agent presents a structured ticket draft. Review it, request changes, or approve.

### 5. Ticket is created

On approval, the agent:

1. Creates a GitHub Issue in the target repo
2. Adds it to your GitHub Project (v2) board
3. Sets Status → `Todo` and Priority from your input
4. Returns the issue URL

## Ticket format

Issues follow a standard structure defined in [`rules/ticket-conventions.mdc`](rules/ticket-conventions.mdc):

- `## Summary`
- `## Background / Context`
- `## Acceptance Criteria` (checkboxes)
- `## Technical Notes`
- `## Out of Scope`
- `## Test Plan`
- `app-coder` metadata block (for the future coding plugin)

## app-coder handoff

Each ticket ends with a machine-readable metadata block:

```app-coder
{
  "targetRepo": "my-org/my-app",
  "issueNumber": 42,
  "type": "feature",
  "priority": "P2",
  "labels": ["enhancement", "api"],
  "branchHint": "feat/add-rate-limiting",
  "acceptanceCriteria": [
    "Rate limit returns 429 after threshold",
    "Limit is configurable via env var"
  ]
}
```

The future `app-coder` plugin will read this block to implement the ticket automatically.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| MCP tools not available | Enable the `github` MCP server in Cursor Settings; reload window |
| `401 Unauthorized` | Check `GITHUB_PERSONAL_ACCESS_TOKEN` is set and has `repo` + `project` scopes |
| Repo not found | Verify `defaultRepo` spelling and that your token has access |
| Project not found | Confirm `projectNumber` and `ownerType`; check project URL |
| Label does not exist | Create the label in the repo first, or remove it from defaults |
| Plan mode won't call MCP | Switch to Agent mode after approving the plan |

## Plugin contents

```
github-ticket-generator/
├── .cursor-plugin/plugin.json
├── skills/create-github-ticket/SKILL.md
├── rules/ticket-conventions.mdc
├── mcp.json
└── README.md
```
