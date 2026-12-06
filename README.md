# mega-brain-oauth

**Public home page and privacy policy for the Google OAuth client of my personal knowledge system.**

This repository is not a product and contains no application code. It exists for one reason: Google requires every OAuth app in production to publish a home page and a privacy policy at public URLs. These two static pages, served by GitHub Pages, are exactly that.

- Home page: https://joaoviniciusdf.github.io/mega-brain-oauth/
- Privacy policy: https://joaoviniciusdf.github.io/mega-brain-oauth/privacy.html

## Context

I keep a private "second brain": a Git repository of Markdown notes, specs and AI agent skills that I operate with [Claude Code](https://claude.com/claude-code). It is indexed into a Neo4j knowledge graph and connected to my own tools through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io).

One of those connections is a local MCP server ([workspace-mcp](https://github.com/taylorwilsdon/google_workspace_mcp)) that lets the agent organize **my own** Gmail and Google Drive. It signs in through an OAuth client in my personal Google Cloud project, `mega-brain-pessoal`. While that client is in Google's "Testing" status, its sign-in expires every 7 days. Publishing it requires the pages in this repository.

## Scope and safeguards

- Single user: the only account that signs in is mine.
- Gmail: the agent can read, label and **draft**. The MCP server runs with its send-email tool disabled, so the agent has no function to send email; I review and send drafts myself.
- Google Drive: the file sharing tools are disabled.
- Tokens and client secrets stay on my machine and are never committed to any repository.

## Contents

| File | Purpose |
|---|---|
| `index.html` | Home page shown on the Google consent screen |
| `privacy.html` | Privacy policy required by Google |

Maintained by [João Vinicius](https://github.com/JoaoViniciusDF).
