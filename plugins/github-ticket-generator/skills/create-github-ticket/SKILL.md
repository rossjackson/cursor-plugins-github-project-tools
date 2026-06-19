---
name: create-github-ticket
description: >-
  Gather feature or bug requirements in Plan mode, then create a GitHub Issue
  and add it to a GitHub Project (v2) board. Use when the user wants to create
  a ticket, file an issue, scope work, or plan a task for the app-coder plugin.
disable-model-invocation: true
---

# Create GitHub Ticket

Interactive Plan-mode workflow that gathers requirements, presents a reviewable ticket draft, and on approval creates a GitHub Issue and adds it to a GitHub Project (v2) board.

## When to use

- User runs `/create-github-ticket`
- User asks to "create a ticket", "file an issue", "add to the project board", or "scope work for app-coder"
- User is in Plan mode and wants to turn a conversation into a tracked GitHub ticket

## Prerequisites

Before executing (not during planning):

1. `GITHUB_PERSONAL_ACCESS_TOKEN` must be set in the environment with `repo` and `project` scopes.
2. The GitHub MCP server from this plugin must be enabled and approved in Cursor.
3. Read `rules/ticket-conventions.mdc` from this plugin for ticket structure and app-coder handoff format.

## Phase 1: Plan mode — gather requirements

Stay in **Plan mode** until the user explicitly approves the ticket draft.

### Step 1: Resolve target repo and project

Determine where the ticket will be created. Check in this order:

1. **User's message** — did they name a repo, org, or project?
2. **Workspace context** — infer `owner/repo` from the git remote if the workspace is a git repo.
3. **Project config** — read `.cursor/github-ticket.config.json` from the workspace root if it exists:

```json
{
  "owner": "my-org-or-username",
  "ownerType": "org",
  "projectNumber": 3,
  "defaultRepo": "my-org-or-username/my-repo",
  "defaultLabels": ["enhancement"]
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `owner` | Yes | GitHub username or organization login |
| `ownerType` | Yes | `"user"` or `"org"` |
| `projectNumber` | Yes | GitHub Project (v2) number |
| `defaultRepo` | Yes | `owner/repo` where issues are created |
| `defaultLabels` | No | Labels applied to every ticket |

4. **Ask the user** — if repo or project is still unknown, use AskQuestion to collect:
   - Target repository (`owner/repo`)
   - Project owner type (personal account vs organization)
   - Project owner login
   - Project number or project title (use GitHub MCP `projects` tools to list and resolve)
   - Whether to save answers to `.cursor/github-ticket.config.json` for future runs

Use GitHub MCP tools to validate the repo exists and resolve the project:

- For **org** projects: list projects for the org, match by number or title.
- For **user** projects: list projects for the user, match by number or title.

Do not proceed to drafting until `owner/repo` and `projectNumber` are confirmed.

### Step 2: Gather ticket content

Use AskQuestion when choices are unclear. Collect:

| Field | Guidance |
|-------|----------|
| **Title** | Imperative, concise, under 72 chars. Format: `[area] Short summary` |
| **Type** | `feature`, `bug`, `chore`, or `spike` — drives default labels |
| **Priority** | `P0` (critical) through `P3` (nice-to-have) |
| **Summary** | One paragraph: what and why |
| **Background** | Context, motivation, links to related issues/PRs |
| **Acceptance criteria** | Testable checkbox items (`- [ ] ...`) |
| **Technical notes** | Implementation hints, affected areas, constraints |
| **Out of scope** | What this ticket explicitly does NOT cover |
| **Test plan** | How to verify the work is complete |
| **Labels** | Beyond defaults — e.g. `frontend`, `api`, `breaking-change` |
| **Assignee** | Optional GitHub username |
| **Branch hint** | Optional branch name suggestion for app-coder |

Infer reasonable defaults from the conversation. Only ask about fields that are missing or ambiguous.

### Step 3: Present the plan

Present the full ticket as a structured plan using the format in `rules/ticket-conventions.mdc`. Include:

- Target repo and project
- Issue title and body (all sections)
- Labels, priority, and project field values to set
- The `app-coder` metadata block

Ask the user to **approve**, **refine**, or **cancel**.

- **Refine** — return to Step 2 with their feedback.
- **Cancel** — stop without creating anything.
- **Approve** — proceed to Phase 2.

## Phase 2: Execute — create the ticket

Switch to **Agent mode** (or continue with tool access if already in Agent mode) only after explicit approval.

### Step 4: Create the GitHub Issue

Call the GitHub MCP `issues` toolset to create an issue in the confirmed `owner/repo`:

- **title**: gathered title
- **body**: full markdown body per ticket conventions (include the `app-coder` metadata block)
- **labels**: type label + any gathered labels + config defaults (deduplicated)
- **assignees**: if specified

If creation fails, report the error and suggest fixes (token scopes, repo access, label existence).

### Step 5: Add to GitHub Project (v2)

Use the GitHub MCP `projects` toolset to:

1. Add the created issue to the target project (`owner`, `ownerType`, `projectNumber`).
2. Set project fields where supported:
   - **Status** → `Todo` (or the project's equivalent backlog column)
   - **Priority** → mapped from gathered priority (P0–P3)

If field names differ on the project, list available fields via MCP and map to the closest match. Tell the user if a field could not be set.

### Step 6: Report results

Return a concise summary:

- Issue URL (link)
- Issue number
- Project name and item URL if available
- Labels and priority applied
- Reminder that `app-coder` can consume this ticket via the metadata block

## Error handling

| Situation | Action |
|-----------|--------|
| Token missing or MCP unavailable | Stop before Phase 2; explain setup in plugin README |
| Repo not found | Ask user to confirm `owner/repo` spelling and access |
| Project not found | List nearby projects via MCP; ask user to pick |
| Label does not exist | Create issue without that label; warn user |
| Project field mismatch | Set what you can; list unmapped fields |

## Config file template

Offer to write this when the user confirms project/repo details:

```json
{
  "owner": "OWNER_LOGIN",
  "ownerType": "org",
  "projectNumber": 1,
  "defaultRepo": "OWNER_LOGIN/REPO_NAME",
  "defaultLabels": ["enhancement"]
}
```

Save to `.cursor/github-ticket.config.json` in the consuming workspace only when the user agrees.
