# MCP Server Setup for Confluence & Jira Server/Data Center

## Overview

MCP (Model Context Protocol) is a bridge between Claude Code and external systems. The MCP server gives Claude Code tools to work with Jira/Confluence directly (search, read, create, update pages/issues).

For Server/Data Center deployments, use the community MCP server: [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian).

## Prerequisites

- `uv` installed (`brew install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`)
- Access to Jira Server/DC (v8.14+) and Confluence Server/DC (v6.0+)
- Permission to create Personal Access Tokens

## Step 1: Create Personal Access Token in Jira

1. Open `https://jira.your-company.com`
2. Click avatar → **Profile** → **Personal Access Tokens**
3. **Create token** → name: `mcp-atlassian` → set expiration
4. Copy the token (shown only once!)

## Step 2: Create Personal Access Token in Confluence

1. Open `https://confluence.your-company.com`
2. Avatar → **Profile** → **Personal Access Tokens**
3. **Create token** → name: `mcp-atlassian` → copy

## Step 3: Create `.mcp.json` in project root

In the project where you use spec-kit + Confluence:

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "uvx",
      "args": ["mcp-atlassian"],
      "env": {
        "JIRA_URL": "https://jira.your-company.com",
        "JIRA_PERSONAL_TOKEN": "<YOUR_JIRA_TOKEN>",
        "CONFLUENCE_URL": "https://confluence.your-company.com",
        "CONFLUENCE_PERSONAL_TOKEN": "<YOUR_CONFLUENCE_TOKEN>",
        "JIRA_SSL_VERIFY": "true",
        "CONFLUENCE_SSL_VERIFY": "true"
      }
    }
  }
}
```

> If you have self-signed certificates and SSL fails, set `*_SSL_VERIFY` to `"false"`.

## Step 4: Add `.mcp.json` to `.gitignore`

```bash
echo ".mcp.json" >> .gitignore
```

The file contains tokens — never commit it.

## Step 5: Verify

Launch Claude Code in the project:

```bash
claude
```

Type `/mcp` — you should see `atlassian` in the server list with tools:

```
atlassian
  confluence_search       — Search Confluence with CQL
  confluence_get_page     — Get page content
  confluence_create_page  — Create page
  confluence_update_page  — Update page
  jira_search             — Search with JQL
  jira_get_issue          — Get issue details
  jira_create_issue       — Create issue
  jira_update_issue       — Update issue
  ... (72 tools total)
```

## Step 6: Test

Ask Claude to read a Confluence page:

```
Read the Confluence page with id 12345678
```

Or search Jira:

```
Find all ENG issues with status Open
```

## File Layout

```
your-project/
├── .mcp.json                          ← tokens (DO NOT commit)
├── .gitignore                         ← .mcp.json added
├── .specify/
│   ├── extensions/
│   │   └── confluence/
│   │       ├── confluence-config.template.yml
│   │       └── confluence-config.yml  ← page mappings
│   └── ...
└── specs/
    └── 001-limit-booster/
        └── ...
```

The MCP server (`mcp-atlassian`) is not installed globally — `uvx` downloads and runs it automatically when Claude Code starts.

## Environment Variables Reference

| Variable | Description |
|----------|-------------|
| `JIRA_URL` | Jira Server/DC base URL |
| `JIRA_PERSONAL_TOKEN` | Jira Personal Access Token |
| `CONFLUENCE_URL` | Confluence Server/DC base URL |
| `CONFLUENCE_PERSONAL_TOKEN` | Confluence Personal Access Token |
| `JIRA_SSL_VERIFY` | SSL verification for Jira (`true`/`false`) |
| `CONFLUENCE_SSL_VERIFY` | SSL verification for Confluence (`true`/`false`) |

## Troubleshooting

### "MCP server not found" or "uvx: command not found"

Install uv: `brew install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`

### SSL certificate errors

Set `JIRA_SSL_VERIFY` and/or `CONFLUENCE_SSL_VERIFY` to `"false"` in `.mcp.json`.

### "Authentication failed"

- Verify your PAT has not expired
- Confirm the token was copied correctly (no trailing spaces)
- Check that your user has access to the target space/project

### "Space not found" or "Page not found"

- Verify space key is correct (case-sensitive)
- Confirm your user has read permissions on the space/page

## References

- [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) — MCP server for Jira + Confluence (Server/DC/Cloud)
- [Authentication docs](https://mcp-atlassian.soomiles.com/docs/authentication) — token creation
- [Tools Reference](https://mcp-atlassian.soomiles.com/docs/tools-reference) — all 72 tools
- [Configuration docs](https://mcp-atlassian.soomiles.com/docs/configuration) — IDE setup, env vars
