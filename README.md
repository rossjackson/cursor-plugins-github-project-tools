# GitHub Project Tools — Cursor Plugin Marketplace

A local Cursor plugin marketplace for GitHub project workflows and app development tooling. Install plugins from this repo into any project you work on.

## Plugins

| Plugin | Description |
|--------|-------------|
| [github-ticket-generator](plugins/github-ticket-generator/) | Plan-mode workflow to gather requirements and create GitHub Issues on a Project (v2) board |

### Planned plugins

| Plugin | Description |
|--------|-------------|
| `app-coder` | Reads tickets created by `github-ticket-generator` and implements them |

## How it works

```mermaid
flowchart LR
    marketplace["This repo (marketplace)"] --> install["Install into target repo"]
    install --> ticketGen["github-ticket-generator"]
    ticketGen --> github["GitHub Issue + Project board"]
    github --> appCoder["app-coder (future)"]
    appCoder --> code["Implements the ticket"]
```

1. **github-ticket-generator** — you describe work in Plan mode; it files a structured GitHub ticket.
2. **app-coder** (future) — picks up the ticket via the `app-coder` metadata block and writes the code.

## Installation

### Option A: Local development (symlink)

Best for iterating on plugins in this repo:

```bash
# Symlink the whole marketplace for team/private marketplace import, or
# symlink individual plugins for quick local testing:

ln -s "$(pwd)/plugins/github-ticket-generator" \
  ~/.cursor/plugins/local/github-ticket-generator
```

Restart Cursor or run **Developer: Reload Window**.

### Option B: Team marketplace (GitHub repo import)

For Teams/Enterprise plans:

1. Push this repo to GitHub
2. Go to **Cursor Dashboard → Settings → Plugins → Team Marketplaces**
3. Click **Add Marketplace → Import from Repo**
4. Select this repository
5. Team members install `github-ticket-generator` from the marketplace panel

### Option C: Install per project

Some Cursor versions support installing plugins scoped to a specific project. Check **Cursor Settings → Plugins** after adding the marketplace.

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

## Repository structure

```
.
├── .cursor-plugin/
│   └── marketplace.json          # Marketplace manifest (lists all plugins)
├── plugins/
│   └── github-ticket-generator/  # First plugin
│       ├── .cursor-plugin/
│       │   └── plugin.json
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

4. Symlink or publish via the team marketplace

## Development

```bash
# Clone the marketplace
git clone <this-repo-url>
cd cursor-plugins-github-project-tools

# Symlink a plugin for local testing
ln -s "$(pwd)/plugins/github-ticket-generator" \
  ~/.cursor/plugins/local/github-ticket-generator

# Reload Cursor, then test with /create-github-ticket in Plan mode
```

## License

Private / internal use. Add a license file when ready to share publicly.
