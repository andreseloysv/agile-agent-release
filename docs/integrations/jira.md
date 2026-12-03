# Jira Integration

Fetch tickets, generate stories, and write back to Jira — all from a single prompt.

## What It Does

The Jira integration powers ticket review, story generation, and sprint automation:

- **Fetch tickets** with full details (description, Acceptance Criteria, links)
- **Traverse ticket trees** (Epic → Features → Stories → Subtasks)
- **Search with JQL** for advanced queries
- **Write back** comments, transitions, story points, and field updates

> **For POs & Scrum Masters:** Ask the agent "review PVG-4523" and it fetches the ticket, all linked stories, and gives you a structured quality assessment — INVEST scoring, Definition of Ready gaps, and suggested improvements.

## Setup

### Sign in with your browser (recommended)

There is nothing to configure. The first time Jira is needed, for example when you ask Copilot about a ticket, a browser window opens:

1. If Agile Agent does not know your Jira yet, enter its address (for example `https://jira.example.com`). A link to any Jira page works too.
2. Sign in as usual.

Agile Agent then creates a personal access token named `Agile Agent (<your computer>)` in your Jira profile, valid for 90 days, and saves it on this computer. The window closes by itself and your request continues. When the token expires or is revoked, the window opens again.

You can revoke the token at any time in your Jira profile under **Personal Access Tokens**. You can also start the sign-in from **Settings → Jira → Sign in with browser**, or by asking Copilot to run `jira_login`.

This works with Jira Data Center and Server 8.14 or later. Browser sign-in needs Microsoft Edge, Google Chrome, Chromium or Brave on the computer that runs Agile Agent. It can be switched off with the environment variable `AGILE_AGENT_BROWSER_SIGN_IN=0`.

### Or enter a token yourself

Go to **Settings → Jira** and set:
- `JIRA_DOMAIN` — your Jira URL (e.g., `https://jira.example.com`)
- `JIRA_TOKEN` — a personal access token from your Jira profile

## Available Tools

| Tool | What It Does |
|------|-------------|
| `fetch_jira_ticket` | Get full ticket details by key |
| `fetch_jira_ticket_tree` | Traverse the complete ticket hierarchy |
| `search_jira_jql` | Search tickets via JQL queries |
| `find_jira_user_comments` | Find the most recent comments a person wrote ("when did Maria last comment?") |
| `add_jira_comment`, `transition_jira_ticket`, `create_jira_subtask` | Add comments, change status, create sub-tasks |
| `jira_login` | Open the browser sign-in, for example to switch accounts |

## Example Prompts

```
Review ticket PVG-4523
```

```
Create user stories from epic BACKEND-891
```

```
Find all open bugs in sprint 42 assigned to the backend team
```

```
Add 5 story points to PVG-4523 and move it to "In Progress"
```
