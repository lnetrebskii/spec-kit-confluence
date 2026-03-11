# Confluence Extension Usage Guide

## Installation

### From Git Repository

```bash
cd your-speckit-project/
specify extension add confluence --from https://github.com/lnetrebskii/spec-kit-confluence/archive/refs/tags/v1.0.0.zip
```

### From Local Directory (Development)

```bash
git clone https://github.com/lnetrebskii/spec-kit-confluence.git
cd your-speckit-project/
specify extension add confluence --dev ../spec-kit-confluence
```

## Setup

### 1. Configure Confluence Connection

After installation, a config template is available at:
`.specify/extensions/confluence/confluence-config.template.yml`

Copy and configure:

```bash
cp .specify/extensions/confluence/confluence-config.template.yml \
   .specify/extensions/confluence/confluence-config.yml
```

Edit `confluence-config.yml`:

```yaml
mcp_server: "atlassian"

space:
  key: "ENG"
  root_page: "My Feature"

pages:
  spec:
    title_template: "{feature_name} - Business Requirements"
    enabled: true
  plan:
    title_template: "{feature_name} - Technical Plan"
    enabled: true
  tasks:
    title_template: "{feature_name} - Tasks"
    enabled: true
```

### 2. Configure MCP Server

The extension requires an MCP server that provides Confluence tools. Configure it in your MCP settings.

Example for Atlassian MCP server:

```json
{
  "mcpServers": {
    "atlassian": {
      "command": "npx",
      "args": ["-y", "@anthropic/atlassian-mcp-server"],
      "env": {
        "CONFLUENCE_URL": "https://confluence.your-company.com",
        "CONFLUENCE_TOKEN": "${CONFLUENCE_TOKEN}"
      }
    }
  }
}
```

Set the token as an environment variable:

```bash
export CONFLUENCE_TOKEN="your-api-token"
```

### 3. Configure Freeze (Optional)

If you want to lock pages after pushing:

```yaml
freeze:
  enabled: true
  allowed_users: ["svc-speckit"]
  allowed_groups: ["spec-kit-editors"]
  label: "managed-by-speckit"
```

## Workflows

### Initial Migration (Confluence → Spec-Kit)

Pull existing content from Confluence into a new spec:

```
/speckit.confluence.pull --search "My Feature"
```

This will:
1. Search Confluence for matching pages
2. Let you select which pages to pull
3. Convert to markdown and save in your spec directory
4. Create mapping file for future sync

### Ongoing Publishing (Spec-Kit → Confluence)

After editing specs locally:

```
/speckit.confluence.push
```

Only changed files are pushed. Use `--dry-run` to preview.

### Checking for Drift

If you suspect someone edited Confluence directly:

```
/speckit.confluence.diff
```

Shows unified diff between local files and Confluence content.

### Locking Pages

After initial push, freeze pages to prevent external edits:

```
/speckit.confluence.freeze
```

Check status anytime:

```
/speckit.confluence.freeze --status
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `SPECKIT_CONFLUENCE_MCP_SERVER` | Override MCP server name |
| `SPECKIT_CONFLUENCE_SPACE_KEY` | Override Confluence space key |
| `SPECKIT_CONFLUENCE_ROOT_PAGE` | Override root page title |
| `SPECKIT_CONFLUENCE_LANGUAGE` | Override language setting |
| `CONFLUENCE_TOKEN` | API token for authentication |

## Troubleshooting

### "MCP server not found"

Ensure the MCP server is configured and running. Check your MCP configuration file.

### "Space not found"

Verify `space.key` matches an existing Confluence space. Space keys are case-sensitive.

### "Permission denied"

The API token must belong to a user with:
- **Read** access to the space (for pull/diff)
- **Write** access to pages (for push)
- **Space admin** or **page restriction** permissions (for freeze)

### "Page conflict"

If Confluence was edited since last push:
1. Run `/speckit.confluence.diff` to see changes
2. Run `/speckit.confluence.pull` to update local copy if needed
3. Run `/speckit.confluence.push --force` to overwrite Confluence

### Round-Trip Formatting Differences

Markdown → Confluence → Markdown conversion is not perfectly lossless. Minor formatting differences (whitespace, line breaks) are expected and ignored by the diff command. Focus on content changes.
