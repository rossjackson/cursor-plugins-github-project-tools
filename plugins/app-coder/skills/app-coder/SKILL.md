---
name: app-coder
description: >-
  Implements features and GitHub tickets for TypeScript apps using backend-coder
  and frontend-coder agents. Use when the user wants to build or implement a
  feature, code a ticket, run /app-coder or /implement-ticket, consume an
  app-coder metadata block, or hand off from github-ticket-generator.
---

# App Coder

Orchestrates implementation work by routing to **frontend-coder** or **backend-coder** agents and enforcing app-coder coding standards.

Slash commands: `/app-coder`, `/implement-ticket`

Also activate when the user describes implementation intent (e.g. "build this feature", "implement the ticket", "add the API endpoint from issue #42").

## Prerequisites

Before fetching GitHub issues:

1. `GITHUB_PERSONAL_ACCESS_TOKEN` must be set with `repo` scope.
2. GitHub MCP from this plugin must be enabled in Cursor.
3. Read plugin rules: `typescript-standards.mdc`, `frontend-component-structure.mdc`, `backend-express-structure.mdc`.

Read workspace config when present:

- `.cursor/app-coder.config.json` — paths, test/lint commands
- `.cursor/github-ticket.config.json` — default repo for issue lookup

## Phase 1: Resolve work item

Determine what to implement. Check in order:

1. **User message** — issue URL, issue number, pasted ticket body, or feature description
2. **GitHub issue** — if URL or `#number` given, fetch via GitHub MCP `issues` toolset
3. **Workspace git remote** — infer `owner/repo` if needed
4. **Config** — `defaultRepo` from `.cursor/github-ticket.config.json`

### Parse app-coder metadata block

Tickets from github-ticket-generator end with a fenced block:

````markdown
```app-coder
{
  "targetRepo": "owner/repo",
  "issueNumber": 42,
  "type": "feature",
  "priority": "P2",
  "labels": ["enhancement", "frontend"],
  "branchHint": "feat/short-description",
  "acceptanceCriteria": [
    "Criterion 1",
    "Criterion 2"
  ]
}
```
````

Extract:

- `acceptanceCriteria` — implementation checklist
- `labels` — agent routing
- `branchHint` — suggest branch name to user (do not create unless asked)
- `targetRepo` — confirm code lands in the open workspace or ask user

If no metadata block exists, derive requirements from the issue body sections (Summary, Acceptance Criteria, Technical Notes) or the user's message.

## Phase 2: Plan

Present a brief plan before coding:

- Scope (frontend, backend, or both)
- Files to create or modify
- Mapping of each acceptance criterion to concrete changes

Keep the plan concise. Proceed to implementation when the user confirms or when the request is clearly actionable.

## Phase 3: Route agents

| Signal | Agent |
|--------|-------|
| Labels `frontend`, `ui`, or title prefix `[ui]` | **frontend-coder** |
| Labels `backend`, `api`, or title prefix `[api]` | **backend-coder** |
| Both label sets or full-stack scope | **Both** in parallel |

When spawning work:

- Use the **Task** tool with `subagent_type: generalPurpose` and paste the relevant agent instructions from `agents/frontend-coder.md` or `agents/backend-coder.md`
- Or instruct the user to select the custom agent if Task is unavailable

Each agent must follow plugin rules and the validation checklists in their agent files.

## Phase 4: Implement

Agents implement against acceptance criteria:

1. Scaffold folders and files per structure rules
2. Write implementation with arrow functions, complexity ≤ 6, no barrel files
3. Add co-located unit tests for every source file
4. Frontend: Emotion/css in `*.styles.ts`, no `sx` prop
5. Backend: thin routes, logic in services

Do not skip tests. Do not create `index.ts` barrel files.

## Phase 5: Verify

1. Run `lintCommand` from `.cursor/app-coder.config.json` if set (else `npm run lint` if package.json exists)
2. Run `testCommand` from config if set (else `npm test` if available)
3. Fix failures before reporting done
4. Report summary mapping each acceptance criterion to what was implemented

Return:

- Files created/changed
- Test and lint results
- Any criteria not fully met and why
- Suggested branch name from `branchHint` if present

## Error handling

| Situation | Action |
|-----------|--------|
| Token missing / MCP unavailable | Implement from pasted ticket or conversation; note GitHub fetch was skipped |
| Issue not found | Ask user to confirm repo and issue number |
| Ambiguous scope | Ask whether work is frontend, backend, or both |
| Workspace path mismatch | Confirm target repo matches open workspace |

## Agent routing examples

**Frontend only** — labels include `frontend`, ticket title `[ui] Fix mobile navigation`:

→ Spawn frontend-coder only

**Backend only** — labels include `api`, ticket title `[api] Add rate limiting`:

→ Spawn backend-coder only

**Full stack** — labels include both `frontend` and `api`, or acceptance criteria span UI and API:

→ Spawn frontend-coder and backend-coder in parallel; merge results in summary

## Quality gate

Do not mark work complete unless:

- [ ] All acceptance criteria addressed or explicitly deferred with reason
- [ ] No `sx` prop in new frontend code
- [ ] Complexity ≤ 6 in all new functions
- [ ] Unit tests exist for every new/modified source file
- [ ] No barrel files introduced
