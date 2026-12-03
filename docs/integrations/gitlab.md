# GitLab Integration

Connect Agile Agent to your GitLab repositories for code search, file reading, MR reviews, and automated comments.

## What It Does

GitLab is the primary code platform integration. Once configured, the agent can:

- **Search code** across your repositories
- **Read files** from any branch
- **Fetch MR diffs** for code review
- **Post inline comments** on Merge Requests
- **Create and update files** for automated code changes

> **For teams:** The agent reads your code directly from GitLab — no need to copy-paste. Just paste a MR link and it reviews the code, or ask it to find where a function is used across your projects.

## Setup

1. In your project configuration, set **GitLab Project** to the full URL:
   ```
   https://gitlab.com/my-group/my-project
   ```
   The base URL and project path are auto-parsed.
2. Sign in, in one of the two ways below.

### Sign in with your browser (recommended)

The first time GitLab is needed, a browser window opens on your GitLab's sign-in page. If Agile Agent does not know your GitLab yet, it first asks for its address (for example `https://gitlab.com`; a link to a project or merge request works too). Sign in as usual.

Agile Agent then creates a personal access token named `Agile Agent (<your computer>)` with the `api` scope in your GitLab account, valid for 90 days, and saves it on this computer. The window closes by itself and your request continues. When the token expires or is revoked, the window opens again.

You can revoke the token at any time in GitLab under **User settings → Access tokens**. You can also start the sign-in from **Settings → GitLab → Sign in with browser**, or by asking Copilot to run `gitlab_login`.

This works with gitlab.com and self-managed GitLab. Browser sign-in needs Microsoft Edge, Google Chrome, Chromium or Brave on the computer that runs Agile Agent. It can be switched off with the environment variable `AGILE_AGENT_BROWSER_SIGN_IN=0`.

### Or enter a token yourself

Go to **Settings → GitLab** and set `GITLAB_TOKEN` to a personal access token (and `GITLAB_URL` if your GitLab is not gitlab.com).

| Scope | Required For |
|-------|-------------|
| `read_api` | Code search, file reading, MR diffs |
| `api` | Posting comments, creating files |

## Available Tools

| Tool | What It Does |
|------|-------------|
| `search_gitlab` | Full-text search across repository code |
| `get_gitlab_file` | Read a specific file from any branch |
| `get_mr_diff` | Get the diff of a Merge Request |
| `find_merge_request` | Get MR metadata (title, branches, status) |
| `post_mr_comment` | Post inline or general comments on MRs |
| `create_branch`, `commit_files`, `create_merge_request` | Create branches, commit files and open Merge Requests |
| `gitlab_login` | Open the browser sign-in, for example to switch accounts |

## URL Auto-Parsing

The agent automatically parses GitLab URLs in your prompts:

```
Review https://gitlab.com/my-group/my-project/-/merge_requests/42
```

It extracts the base URL, project path, and MR ID — no additional configuration needed.
