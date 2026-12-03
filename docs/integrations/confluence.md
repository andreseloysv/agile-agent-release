# Confluence Integration

Read design documents and architecture docs directly from Confluence during reviews and analysis.

## What It Does

The Confluence integration allows the agent to cross-reference design documents when reviewing code or analyzing architecture:

- **Fetch pages** by ID or title
- **Search spaces** for relevant documentation
- **Read design documents** to validate implementation against specifications

> **For teams:** During a code review, the agent can automatically check if the implementation matches the design document in Confluence — catching drift between spec and code.

## Setup

### Sign in with your browser (recommended)

There is nothing to configure. The first time Confluence is needed, a browser window opens:

1. If Agile Agent does not know your Confluence yet, enter its address (for example `https://confluence.example.com`). A link to any Confluence page works too. Agile Agent never guesses the address, and an address that turns out to be a Jira site is refused with an explanation.
2. Sign in as usual.

Agile Agent then creates a personal access token named `Agile Agent (<your computer>)` in your Confluence profile, valid for 90 days, and saves it on this computer. The window closes by itself and your request continues. When the token expires or is revoked, the window opens again.

You can revoke the token at any time in your Confluence profile under **Personal Access Tokens**. You can also start the sign-in from **Settings → Confluence → Sign in with browser**, or by asking Copilot to run `confluence_login`.

This works with Confluence Data Center and Server 7.9 or later. Browser sign-in needs Microsoft Edge, Google Chrome, Chromium or Brave on the computer that runs Agile Agent. It can be switched off with the environment variable `AGILE_AGENT_BROWSER_SIGN_IN=0`.

### Or enter a token yourself

Go to **Settings → Confluence** and set:
- `CONFLUENCE_URL` — your Confluence URL (e.g., `https://confluence.example.com`)
- `CONFLUENCE_TOKEN` — a personal access token from your Confluence profile

## Example Prompts

```
Review MR !42 and check it against the authentication design doc in Confluence
```

```
Search Confluence for the API migration guide
```
