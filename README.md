# GitHub Project Tools — Cursor Plugin Marketplace

A local Cursor plugin marketplace for GitHub project workflows and app development tooling. Install plugins from this repo into any project you work on.

## Plugins

| Plugin | Description |
|--------|-------------|
| [github-ticket-generator](plugins/github-ticket-generator/) | Plan-mode workflow to gather requirements and create GitHub Issues on a Project (v2) board |
| [app-coder](plugins/app-coder/) | Implements tickets and features using backend-coder and frontend-coder agents |

## How it works

```mermaid
flowchart LR
    marketplace["This repo (marketplace)"] --> install["Install into target repo"]
    install --> ticketGen["github-ticket-generator"]
    ticketGen --> github["GitHub Issue + Project board"]
    github --> appCoder["app-coder"]
    appCoder --> code["Implements the ticket"]
```

1. **github-ticket-generator** — you describe work in Plan mode; it files a structured GitHub ticket.
2. **app-coder** — picks up the ticket via the `app-coder` metadata block (or ad-hoc feature requests) and writes the code.

## Installation

### Option A: Local development (recommended)

Use this when you are iterating on plugins in a local clone. Cursor picks up marketplace and plugin changes without pushing to GitHub.

Set your marketplace path once (adjust to your clone location):

```bash
export MARKETPLACE="$HOME/repos/cursor-plugins-github-project-tools"
```

#### 1. Register the marketplace

Add an entry to `~/.claude/plugins/known_marketplaces.json`. Merge this into the existing JSON object (create the file if it does not exist):

```json
"github-project-tools": {
  "source": {
    "source": "directory",
    "path": "/Users/you/repos/cursor-plugins-github-project-tools"
  },
  "installLocation": "/Users/you/repos/cursor-plugins-github-project-tools",
  "lastUpdated": "2026-06-19T18:45:00.000Z"
}
```

Replace both path values with your clone path (same directory as `$MARKETPLACE`). Cursor watches this file for plugin marketplaces. A `directory` source means edits in your local repo are reflected without a GitHub push.

#### 2. Symlink the plugin for local dev

```bash
mkdir -p ~/.cursor/plugins/local

ln -sf "$MARKETPLACE/plugins/github-ticket-generator" \
  ~/.cursor/plugins/local/github-ticket-generator

ln -sf "$MARKETPLACE/plugins/app-coder" \
  ~/.cursor/plugins/local/app-coder
```

#### 3. Reload and install

1. **Reload Cursor** — run **Developer: Reload Window** (or restart Cursor).
2. **Install the plugin** — open the **Marketplace** panel and install `github-ticket-generator` from **github-project-tools** (if it does not load automatically from the symlink).
3. **Set your GitHub token** (see [Quick start](#quick-start) below).
4. **Try it** — in Plan mode on a target repo, run `/create-github-ticket`; then run `/app-coder` to implement the ticket.

### Option B: Team marketplace (GitHub repo import)

For Teams/Enterprise plans, share the marketplace from GitHub instead of a local directory:

Repo: `rossjackson/cursor-plugins-github-project-tools`

1. Push this repo to GitHub (if not already).
2. Go to **Cursor Dashboard → Settings → Plugins → Team Marketplaces**.
3. Click **Import from Repo** and select this repository.
4. Team members install `github-ticket-generator` from the marketplace panel.

## Quick start

### 1. Set up GitHub access

```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_your_token_here"
```

Token needs `repo` and `project` scopes. See the [plugin README](plugins/github-ticket-generator/README.md) for details.

### 2. Install the plugin

Use one of the installation options above.

### 3. Configure your target repo (optional)

In the workspace where you create tickets, add:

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

### 4. Create a ticket

Open your target project in Cursor, switch to **Plan mode**, and run:

```
/create-github-ticket
```

Describe the work, review the draft, approve — and the issue appears on your GitHub Project board.

### 5. Implement the ticket

Open the target project where code lives and run:

```
/app-coder
```

Reference the GitHub issue URL or number, or describe the feature in natural language. See the [app-coder README](plugins/app-coder/README.md) for configuration and coding standards.

## Repository structure

```
.
├── .cursor-plugin/
│   └── marketplace.json          # Marketplace manifest (lists all plugins)
├── plugins/
│   ├── github-ticket-generator/
│   │   ├── .cursor-plugin/
│   │   │   └── plugin.json
│   │   ├── skills/
│   │   ├── rules/
│   │   ├── mcp.json
│   │   └── README.md
│   └── app-coder/
│       ├── .cursor-plugin/
│       │   └── plugin.json
│       ├── agents/
│       ├── skills/
│       ├── rules/
│       ├── mcp.json
│       └── README.md
└── README.md                     # This file
```

## Adding a new plugin

1. Create `plugins/your-plugin-name/` with a `.cursor-plugin/plugin.json` manifest
2. Add skills, rules, agents, hooks, or MCP config as needed
3. Register it in `.cursor-plugin/marketplace.json`:

```json
{
  "name": "your-plugin-name",
  "source": "plugins/your-plugin-name",
  "description": "What your plugin does"
}
```

4. Register the marketplace and symlink the plugin ([Option A](#option-a-local-development-recommended)), or publish via the [team marketplace](#option-b-team-marketplace-github-repo-import)

## Development

```bash
git clone <this-repo-url> "$HOME/repos/cursor-plugins-github-project-tools"
cd "$HOME/repos/cursor-plugins-github-project-tools"
```

Follow [Option A: Local development](#option-a-local-development-recommended) to register the marketplace and symlink plugins. After **Developer: Reload Window**, test with `/create-github-ticket` in Plan mode and `/app-coder` in Agent mode on a target repo.

## License

Private / internal use. Add a license file when ready to share publicly.
